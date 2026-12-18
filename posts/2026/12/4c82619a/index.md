# Kyuubi 全景：一个多租户 SQL 网关的内部结构


<!--more-->

在 Hive 时代，给 BI 工具一个查询入口的标准做法是 HiveServer2：客户端连上去，执行 SQL，拿回结果。
Spark 出来之后，Spark Thrift Server 提供了同样的接口，BI 工具换个连接串就能查 Spark。

但用着用着，会撞上三堵墙。

**第一，所有人共用一个 JVM。** Spark Thrift Server 进程就是一个 Spark 应用——一个 driver、一个 JVM，
所有连上来的用户共享它。某个用户跑一条大查询，整个服务卡住，别的用户一起陪着卡。

**第二，引擎被写死了。** 客户端认的是 Thrift/HiveServer2 协议，可服务端只能是 Spark。
想换成 Trino 或 Flink，客户端接入方式、权限模型、运维手段要全部重做一遍。

**第三，资源没法按人分。** 认证可以在连接时做完，但所有用户的 SQL 都跑在同一个 driver 里，
谁的查询重、谁的查询多，服务端区分不了，也就谈不上配额、按人限并发，
或者给某个部门单独留一份资源。

Kyuubi 解决的就是这三件事。它的做法不是去修补 Spark Thrift Server，
而是**把「协议层」和「引擎运行时」拆成两段**，中间用两种抽象衔接：
Session 是一次连接，Operation 是一次可执行单元。

拆开之后的直接结果是：**Kyuubi Server 自己不跑任何 SQL**，
它只做协议终结、会话管理和操作调度，真正的执行发生在独立的引擎进程里。
引擎那一侧跑的又是一个精简版的 Kyuubi Server，这是第三章要讲的事。

本文的源码基线是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），
下文所有类名与文件路径都对应这个版本。

| 层次 | 回答的问题 | 核心标识 | 本文对应章节 |
|---|---|---|---|
| 协议层 | 客户端连的是谁 | `TFrontendService` | 第二章 |
| 会话层 | 一次连接对应什么 | `KyuubiSessionImpl` | 第二章 |
| 操作层 | 一次执行的状态怎么管 | `Operation` | 第四章 |
| 引擎层 | SQL 到底谁在跑 | `EngineRef` / `Engine` | 第三章 |

## 一、四个角色

先分清四个角色，后面所有讨论都建立在这四个词上。它们在 Kyuubi 里不是同一层的概念，
混用容易在读源码时踩坑。

| 角色 | 一句话职责 | 关键类 |
|---|---|---|
| Kyuubi Server | 面向客户端的多租户 SQL 网关，不承载引擎运行时 | `KyuubiServer` |
| Session | 客户端与 Kyuubi Server 的一次会话，绑定身份与配置 | `KyuubiSessionImpl` |
| Operation | 会话内的一次可执行单元，有独立句柄与状态 | `ExecuteStatement` |
| Engine | 由 Kyuubi 启动的后端引擎应用 | `SparkSQLEngine` 等 |

```mermaid
flowchart TB
    C["BI 工具 / JDBC 客户端"]
    subgraph KS["Kyuubi Server 进程"]
        F["TFrontendService<br/>Thrift Binary / Thrift HTTP / REST / Trino"]
        SM["SessionManager<br/>KyuubiSessionImpl"]
        OM["OperationManager<br/>Operation"]
        F --> SM --> OM
    end
    subgraph EP["Engine 进程"]
        EF["精简版 Kyuubi Server<br/>TBinaryFrontendService"]
        RT["Spark / Flink / Trino 运行时"]
        EF --> RT
    end
    C -->|"Thrift，标准 JDBC 协议"| F
    OM -->|"Thrift 协议"| EF
```

图里最值得看的是最下面那条箭头：**Kyuubi Server 访问引擎时是客户端**，
不是服务端。引擎对外暴露一个 Thrift 前端服务，Kyuubi Server 反过来当客户端连上去。
第三章会展开这件事——Kyuubi 能支持多种引擎，靠的是这条边界。

## 二、一次查询的五段链路

把一条 `SELECT` 从客户端到结果完整的路径拆开，一共五段，每一段都能落到具体的源码位置。

```mermaid
sequenceDiagram
    participant C as JDBC 客户端
    participant F as TFrontendService
    participant S as KyuubiSessionImpl
    participant R as EngineRef
    participant E as Engine 进程
    C->>F: OpenSession
    F->>S: openSession()
    S->>R: LaunchEngine operation
    R->>E: spark-submit 拉起引擎
    E-->>R: 注册到服务发现
    R-->>S: 返回 host:port
    S->>E: Thrift OpenSession
    C->>F: ExecuteStatement
    F->>S: executeStatement()
    S->>E: Thrift ExecuteStatement
    loop 引擎执行期间
        S->>E: GetOperationStatus
    end
    C->>F: FetchResults
```

### 2.1 连接：四种前端协议

Kyuubi Server 对外提供哪几种协议，是在 `KyuubiServer` 里直接枚举的：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiServer.scala
override lazy val frontendServices: Seq[AbstractFrontendService] =
  conf.get(FRONTEND_PROTOCOLS).map(FrontendProtocols.withName).map {
    case THRIFT_BINARY => new KyuubiTBinaryFrontendService(this)
    case THRIFT_HTTP   => new KyuubiTHttpFrontendService(this)
    case REST          => new KyuubiRestFrontendService(this)
    case TRINO         => new KyuubiTrinoFrontendService(this)
    case other =>
      throw new UnsupportedOperationException(
        s"Frontend protocol $other is not supported yet.")
  }
```

`THRIFT_BINARY` 是主力，也是绝大多数客户端走的路——JDBC 驱动、Beeline、Trino CLI 都走它。
后面的 REST 和 Trino 前端在 `v1.12.0` 里还带着 `experimental` 的警告日志，
用之前要先掂量一下稳定性。

### 2.2 开会话：引擎是在这一步起来的

`OpenSession` 落到 `SessionManager.openSession`，最终建出一个 `KyuubiSessionImpl`。
这个会话对象一建出来就**不是空的**，带着一个待运行的 `LaunchEngine` 操作：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
override def open(): Unit = handleSessionException {
  traceMetricsOnOpen()
  checkSessionAccessPathURIs()
  super.open()
  sessionManager.tempFileService.addPathToExpiration(operationalLogRootDir.get)
  runOperation(launchEngineOp)
}
```

**「连上来」和「引擎起来」是同一个操作的前后半段**。
引擎没起来之前，会话不算打开成功——这一点和 Spark Thrift Server 正好相反：
后者的引擎就是它自己，前者要现拉一个进程。

`LaunchEngine` 本身也是个 Operation，它调的是 `session.openEngineSession()`，
后者才是与引擎握手的地方：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
val (host, port) = engine.getOrCreate(discoveryClient, extraEngineLog)
engineClient =
  KyuubiSyncThriftClient.createClient(user, passwd, host, port, sessionConf)
_engineSessionHandle =
  engineClient.openSession(protocol, user, passwd, openEngineSessionConf)
_client = engineClient
```

注意这里有**两层会话**：客户端到 Kyuubi Server 一层，Kyuubi Server 到引擎又一层。
外层会话的身份、配置、租户信息，要在这一步翻译成内层会话的入参。

### 2.3 交语句：先看是不是服务端自己能干的

`ExecuteStatement` 最终落到会话上。`KyuubiSessionImpl` 对它做了一次改写：
先把 SQL 解析成一个语法树，判断这条语句是不是 `SET`、`ADD JAR` 这类**根本不需要引擎**的命令。

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
override def executeStatement(
    statement: String,
    confOverlay: Map[String, String],
    runAsync: Boolean,
    queryTimeout: Long): OperationHandle = withAcquireRelease() {
  val kyuubiNode = parser.parsePlan(statement)
  kyuubiNode match {
    case command: RunnableCommand =>
      val operation = sessionManager.operationManager.newExecuteOnServerOperation(
        this, runAsync, command)
      runOperation(operation)
    case _ => super.executeStatement(statement, confOverlay, runAsync, queryTimeout)
  }
}
```

命中 `RunnableCommand` 的走 `ExecutedCommandExec`，在 Kyuubi Server 进程内执行完就返回，
根本不用惊动引擎。没命中的才走通用路径，交给 `OperationManager` 建 Operation：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/AbstractSession.scala
override def executeStatement(
    statement: String,
    confOverlay: Map[String, String],
    runAsync: Boolean,
    queryTimeout: Long): OperationHandle = withAcquireRelease() {
  val operation = sessionManager.operationManager
    .newExecuteStatementOperation(this, statement, confOverlay, runAsync, queryTimeout)
  runOperation(operation)
}
```

`runAsync` 是 HiveServer2 协议自带的参数：异步执行时服务端立刻返回 OperationHandle，
客户端自己轮询状态；同步执行时服务端阻塞到出结果。

### 2.4 跑与等：一个 Operation 的后台线程

`ExecuteStatement.runInternal` 先把语句交给引擎，**再起一个后台线程轮询状态**：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/ExecuteStatement.scala
private def executeStatement(): Unit = {
  _remoteOpHandle =
    client.executeStatement(statement, confOverlay ++ operationHandleConf, true, queryTimeout)
  setHasResultSet(_remoteOpHandle.isHasResultSet)
}

override protected def runInternal(): Unit = {
  if (isTimeoutMonitorEnabled) addTimeoutMonitor(queryTimeout)
  executeStatement()
  val asyncOperation: Runnable = () => waitStatementComplete()
  val opHandle = sessionManager.submitBackgroundOperation(asyncOperation)
  setBackgroundHandle(opHandle)
  if (!shouldRunAsync) getBackgroundHandle.get()
}
```

这里有个容易看错的地方：`client` 是 `KyuubiSyncThriftClient`，名字里的 Sync 指的是
**RPC 调用本身同步返回**，不是指 SQL 同步执行完。传进去的第三个参数 `true` 才是
「引擎侧异步执行」的开关。所以真实节奏是：**RPC 同步返回句柄，SQL 在引擎里异步跑，
Kyuubi Server 用后台线程轮询**。轮询的循环体在 `waitStatementComplete` 里，
按引擎返回的状态推进自己的状态机。

### 2.5 取结果与收尾

`FetchResults` 从引擎拉数据，`CloseOperation` 释放这次执行占用的资源，
`CloseSession` 关掉会话——顺带把这次会话复用的引擎引用也还回去。
这一段没有额外的抽象层，Operation 的生命周期就是这四个动作的序列。

## 三、引擎侧其实也是一个 Kyuubi Server

前面反复出现的那句「Kyuubi Server 是引擎的 Thrift 客户端」，在这里展开：
这一层决定了 Kyuubi 能不能换引擎而不动客户端。

看 Spark 引擎的实现，抽象和 Kyuubi Server 侧几乎一模一样：

```scala
// externals/kyuubi-spark-sql-engine/.../spark/SparkSQLEngine.scala
case class SparkSQLEngine(spark: SparkSession) extends Serverable("SparkSQLEngine") {
  override val backendService = new SparkSQLBackendService(spark)
  override val frontendServices = Seq(new SparkTBinaryFrontendService(this))
}
```

同一个 `Serverable` 基类，同样的 `frontendServices` + `backendService` 结构，
只是把后端从通用的 `KyuubiBackendService` 换成了 `SparkSQLBackendService(spark)`。
Trino 引擎、JDBC 引擎、Hive 引擎都是这个套路，各自提供一个 `TBinaryFrontendService` 实现。

引擎进程是怎么起来的，以 Spark 为例：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkProcessBuilder.scala
class SparkProcessBuilder(...) extends ProcBuilder(...) {
  override def mainClass: String = "org.apache.kyuubi.engine.spark.SparkSQLEngine"
}
```

`EngineRef.create` 按 `EngineType` 选不同的 `ProcBuilder`，Spark 这一支最终拼出一条
`spark-submit` 命令，把 `SparkSQLEngine` 作为主类拉起来。

**引擎跑在 Spark driver 的 JVM 里，SparkSQLEngine 在这个 JVM 内起一个 Thrift 前端服务，
Kyuubi Server 作为 Thrift 客户端连进去。**

这个设计的收益很直接：引擎侧暴露的是标准 Thrift 接口，
所以前端（BI 工具、JDBC 驱动）完全不需要知道底下跑的是 Spark、Flink 还是 Trino。
换一个引擎，换的是 Kyuubi Server 内部的 `EngineRef` 分支，不是客户端。

### 3.1 两种形态：引擎自己算，还是引擎只转发

六种引擎在「谁真正执行 SQL」这件事上分成两类。

**自包含型**：引擎进程本身就是计算引擎的 driver，SQL 在这个进程里被解析、编译、提交。
Spark、Flink、Hive 属于这一类。

**转发型**：引擎进程只是一个客户端替身，把语句转成另一种协议发出去，真正的计算在别处。
Trino 和 JDBC 属于这一类。

Spark 是自包含型里最典型的一个——引擎进程就是 driver，Thrift 前端和 driver 是同一个 JVM：

```mermaid
flowchart TB
    KS["Kyuubi Server<br/>Thrift 客户端"]
    subgraph SP["引擎进程（spark-submit 拉起）= Spark Driver JVM"]
        TF["SparkTBinaryFrontendService<br/>Thrift 服务"]
        SS["SparkSession<br/>Catalyst / DAGScheduler"]
        TF --> SS
    end
    KS -->|"Thrift Binary<br/>OpenSession / ExecuteStatement"| TF
    SS -->|"Task"| EX["Executor 进程 × N"]
```

图里要看出的是两件事：Kyuubi Server 连的是 Thrift 接口，不是 Spark 的内部 API；
而这个接口就住在 driver JVM 里，和 DAGScheduler 是同一个进程的邻居。

启动命令由 `SparkProcessBuilder` 拼出来：

```bash
$SPARK_HOME/bin/spark-submit --class org.apache.kyuubi.engine.spark.SparkSQLEngine <conf...> <kyuubi-spark-sql-engine.jar>
```

`SparkSQLEngine.main` 里自己建 `SparkSession`（`SparkSession.builder.config(...).getOrCreate`），
所以「引擎」和「driver」不是两个角色，是同一个进程的两种身份。

### 3.2 Flink：同一种协议，两种启动方式

Flink 引擎的实现结构和 Spark 一样（`FlinkSQLEngine` 同样是 `Serverable`），差别在怎么被拉起来：

```mermaid
flowchart TB
    KS["Kyuubi Server"] -->|"Thrift"| FE["FlinkSQLEngine<br/>FlinkTBinaryFrontendService"]
    FE --> TE["TableEnvironment<br/>Flink SQL 解析 / 优化"]
    TE -->|"模式一：flink run-application"| YARN["YARN 上的 Flink 作业<br/>JobManager / TaskManager"]
    TE -->|"模式二：本地 java 进程 + FLINK_CONF_DIR"| CL["已有的 Flink 集群<br/>Flink Client 连过去"]
```

`FlinkProcessBuilder` 按 `flink.execution.target` 分叉：`yarn-application` 时拼 `flink run-application`，
把引擎当成一个 Flink 作业提交；其它情况拼一条普通 `java -cp` 命令，classpath 里塞进 Flink 的
`opt/flink-sql-client-*.jar`、`lib/*` 和 `FLINK_CONF_DIR`，由引擎自己当 Flink 客户端去连集群。

### 3.3 Trino：引擎是 Trino 的客户端

Trino 这条支容易被误解。`TrinoSqlEngine` 也是一个 `Serverable`，
Thrift 前端照样对外暴露，但它**不跑 Trino 集群**：

```mermaid
flowchart LR
    KS["Kyuubi Server<br/>Thrift 客户端"] -->|"Thrift Binary"| TE["TrinoSqlEngine<br/>普通 Java 进程"]
    TE -->|"Trino 客户端协议<br/>io.trino.client.StatementClient"| CO["远端 Trino Coordinator"]
    CO --> W["Trino Workers"]
```

引擎启动时必须配 `kyuubi.engine.trino.connection.url` 和 `.catalog`（`TrinoProcessBuilder` 里是 `require`），
执行语句时用 Trino 自己的客户端库 `io.trino.client.StatementClient` 去连这个 URL。

所以 Kyuubi 在 Trino 这条链路上是**协议转换器加权限边界**，不是计算引擎的替代品：
BI 工具连 Kyuubi，Kyuubi 连 Trino，Trino 集群照旧由它自己的 coordinator 调度。

### 3.4 Hive、JDBC、Data Agent：三个轻量引擎

```mermaid
flowchart TB
    KS["Kyuubi Server"] -->|"Thrift"| HE["HiveSQLEngine<br/>java -cp + $HIVE_HOME/lib/*"]
    KS -->|"Thrift"| JE["JdbcSQLEngine<br/>java -cp + JDBC 驱动"]
    JE -->|"JDBC"| DB[("外部数据库")]
    KS -->|"Thrift"| DA["DataAgentEngine"]
    DA -->|"jdbc:kyuubi:// 回连"| KS
```

- **Hive**：`java -cp` 拉起 `HiveSQLEngine`，classpath 里带 Hive 的 lib 和 `HIVE_CONF_DIR`，
  行为对齐 HiveServer2。Kyuubi 早期就是拿它来兼容老客户端的。
- **JDBC**：`JdbcSQLEngine` 不解析 SQL 计划，语句直接转成 JDBC 调用发给
  `kyuubi.engine.jdbc.connection.url` 指向的数据库，MySQL、PostgreSQL 都能挂。
- **Data Agent**：`v1.12.0` 新增的引擎，面向 LLM 的工具调用而不是人写的 SQL。
  它是唯一**反向**依赖 Kyuubi Server 的引擎——引擎要连回 Kyuubi 才能拿到会话上下文，
  地址由 `EngineRef.deriveDataAgentJdbcUrl` 拼成 `jdbc:kyuubi://<host>:<port>/default`。

### 3.5 引擎和 Kyuubi 的三段关系

把上面的图收成一张表，六种引擎对 Kyuubi 的关系就清楚了：

| 引擎 | 进程怎么起 | Kyuubi Server → 引擎 | 引擎 → 真正执行者 |
|---|---|---|---|
| `SPARK_SQL` | `spark-submit --class` | Thrift Binary | 引擎进程内的 SparkSession，也就是 driver |
| `FLINK_SQL` | `flink run-application` 或 `java -cp` | Thrift Binary | Flink 作业，或已有的 Flink 集群 |
| `TRINO` | `java -cp` | Thrift Binary | 远端 Trino Coordinator（Trino 客户端协议） |
| `HIVE_SQL` | `java -cp` | Thrift Binary | 引擎进程内的 Hive 运行时 |
| `JDBC` | `java -cp` | Thrift Binary | 外部数据库（JDBC） |
| `DATA_AGENT` | `java -cp` | Thrift Binary | 反向回连 Kyuubi Server |

**中间那列是所有引擎都一样的一列**：Kyuubi Server 连引擎永远是 Thrift Binary，
`KyuubiSyncThriftClient.createClient(user, passwd, host, port, sessionConf)` 建连接，
之后 `openSession`、`executeStatement` 走的是和客户端连 Kyuubi Server 时同一套 Thrift IDL。
变的只有最后一列——引擎往哪儿转发。

### 3.6 远端引擎：引擎不一定在本机

「远端」在这套架构里指三件不同的事，容易混。

**一、计算远端。** 引擎进程和计算不在一处。Spark 引擎由 `spark-submit` 拉起，
但 Task 跑在 YARN 或 K8s 的 Executor 上；引擎进程本身也可能落在 K8s Pod 里——
`SparkProcessBuilder.completeMasterUrl` 会检测 `KUBERNETES_SERVICE_HOST`，
自动把 `spark.master` 补成 `k8s://https://...`。

**二、引擎主机远端。** 引擎跑在另一台机器上，接到会话的 Kyuubi Server 只是转发方。
这在引擎共享（`SERVER` / `GROUP` / `USER` 三档 ShareLevel）下必然发生：
先创建引擎的那台 Kyuubi Server 拉起进程，引擎把地址注册进 ZooKeeper 的 engineSpace，
别的 Kyuubi Server 按同一个 engineSpace 取地址再连过去。`SERVER_LOCAL` 这一档
就是专门把引擎摁在本机的。

```mermaid
flowchart TB
    KS1["Kyuubi Server A"] -->|"Thrift 客户端"| ENG["引擎进程<br/>SparkSQLEngine"]
    KS2["Kyuubi Server B"] -->|"Thrift 客户端"| ENG
    ENG -->|"注册 host:port"| ZK[("ZooKeeper<br/>engineSpace")]
    KS1 -.->|"按 engineSpace 取地址"| ZK
    KS2 -.->|"按 engineSpace 取地址"| ZK
    ENG -.->|"Task"| CL["YARN / K8s"]
```

engineSpace 的路径规则写在 `EngineRef` 里：
`{serverSpace}_{version}_{shareLevel}_{engineType}/{routingUser}/{subdomain}`。
Kyuubi Server 拿到地址后连引擎；如果引擎进程还没就绪，连接会拿到 `Connection refused`，
`KyuubiSessionImpl.openEngineSession` 按 `kyuubi.engine.open.max.attempts` 重试。

**三、目标集群远端。** Trino 和 JDBC 引擎指向的是本来就存在的集群（Trino Coordinator、MySQL），
Kyuubi 只做中间人。

最后一点值得单独强调：**Kyuubi 不会复用已经跑着的 Spark Thrift Server**。
`v1.12.0` 的六种 `EngineType` 全都要 Kyuubi 自己拉一个引擎进程，
想复用算力只能靠引擎共享（ShareLevel），而不是接一个现成的 Thrift Server。

## 四、Operation 的状态机

Operation 是一台状态机，状态定义集中在 `OperationState`：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/operation/OperationState.scala
object OperationState extends Enumeration {
  type OperationState = Value
  val INITIALIZED, PENDING, RUNNING, COMPILED, FINISHED,
    TIMEOUT, CANCELED, CLOSED, ERROR, UNKNOWN = Value

  val terminalStates: Seq[OperationState] =
    Seq(FINISHED, TIMEOUT, CANCELED, CLOSED, ERROR)
}
```

十个状态里，`COMPILED` 值得单独说一句：它表示语句已经编译成可执行计划、
但还没开始跑。像 Spark 里的 `COMPILE` 阶段、Trino 里的分析阶段，都落在这个状态上。
分开之后，慢查询的耗时可以拆开看——这段时间花在了计划还是执行上，
排查性能问题时用得上。

状态转换不是随便跳的，`validateTransition` 把非法转换直接挡掉：

```scala
def validateTransition(oldState: OperationState, newState: OperationState): Unit = {
  oldState match {
    case INITIALIZED if Set(PENDING, RUNNING, TIMEOUT, CANCELED, CLOSED).contains(newState) =>
    case PENDING if Set(RUNNING, COMPILED, FINISHED, TIMEOUT, CANCELED, CLOSED, ERROR)
        .contains(newState) =>
    case RUNNING if Set(COMPILED, FINISHED, TIMEOUT, CANCELED, CLOSED, ERROR)
        .contains(newState) =>
    case FINISHED | CANCELED | TIMEOUT | ERROR if CLOSED.equals(newState) =>
    case _ => throw KyuubiSQLException(
        s"Illegal Operation state transition from $oldState to $newState")
  }
}
```

从这段代码能读出两条协议级的约束：

- 终态（`FINISHED`/`CANCELED`/`TIMEOUT`/`ERROR`）之后只能再走一步到 `CLOSED`，
  也就是「结果已经收干净了」；
- `INITIALIZED` 不能直接跳到 `FINISHED` 或 `ERROR`，必须先经过 `PENDING` 或 `RUNNING`。
  这条约束挡住了「操作还没开始就被判失败」的时序错误。

`ExecuteStatement` 里的状态推进就是照着这个状态机走的：
引擎返回 `RUNNING_STATE` 就继续轮询，返回 `FINISHED_STATE` 就置 `FINISHED`，
返回 `ERROR_STATE` 就抛 `KyuubiSQLException`。

## 五、引擎共享：五档 ShareLevel

引擎怎么共享，由 `ShareLevel` 给出，一共五档，定义在 `kyuubi-common` 的 `ShareLevel` 里：

| 共享级别 | 共享范围 |
|---|---|
| `CONNECTION` | 一个 Session 一个引擎，用完即毁 |
| `USER` | 同一用户的所有 Session 共享一个引擎 |
| `GROUP` | 同一用户主组的所有 Session 共享一个引擎 |
| `SERVER_LOCAL` | 同一 Kyuubi Server 实例内的所有 Session 共享一个引擎 |
| `SERVER` | 跨多个 Kyuubi Server 实例共享一个引擎 |

共享这件事有个前提：**会话必须被路由到正确的引擎上去**。
`EngineRef` 里的 `routingUser` 就是干这个的——共享级别是 `USER` 时用会话用户，
是 `GROUP` 时用用户的主组，是 `SERVER`/`SERVER_LOCAL` 时用发起请求的 Kyuubi Server 进程用户。
引擎在服务发现里按这个路由键注册，会话按同一个键查找，两边对得上才复用得上。

这五档的实现细节（引擎池、进程标签、共享引擎的过期与回收）单独展开一篇。

## 源码坐标

最后把这一篇提到的类集中列一遍，方便按图索骥。
路径相对 Kyuubi 仓库根目录，版本 `v1.12.0`。

| 角色 | 关键类 | 路径 |
|---|---|---|
| 服务入口 | `KyuubiServer` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiServer.scala` |
| 协议层 | `TFrontendService` | `kyuubi-common/src/main/scala/org/apache/kyuubi/service/TFrontendService.scala` |
| 会话层 | `KyuubiSessionManager`、`KyuubiSessionImpl` | `kyuubi-server/src/main/scala/org/apache/kyuubi/session/` |
| 操作层 | `KyuubiOperationManager`、`ExecuteStatement` | `kyuubi-server/src/main/scala/org/apache/kyuubi/operation/` |
| 状态机 | `OperationState` | `kyuubi-common/src/main/scala/org/apache/kyuubi/operation/OperationState.scala` |
| 引擎层 | `EngineRef`、`ProcBuilder` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/` |
| 引擎枚举 | `EngineType`、`ShareLevel` | `kyuubi-common/src/main/scala/org/apache/kyuubi/engine/` |
| 引擎实现 | `SparkSQLEngine` 等 | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/` |
| 引擎启动 | `SparkProcessBuilder`、`FlinkProcessBuilder`、`TrinoProcessBuilder`、`HiveProcessBuilder`、`JdbcProcessBuilder`、`DataAgentProcessBuilder` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/` |
| 引擎前端 | `SparkTBinaryFrontendService`、`TrinoTBinaryFrontendService` 等 | `externals/kyuubi-*-engine/src/main/scala/org/apache/kyuubi/engine/` |
| 引擎发现 | `DiscoveryClient` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/` |
| 引擎客户端 | `KyuubiSyncThriftClient` | `kyuubi-server/src/main/scala/org/apache/kyuubi/client/` |

> **一句话总结**：Kyuubi 把「客户端连谁」和「SQL 谁来跑」拆成两段，
> 中间用 Session 和 Operation 两种抽象衔接——Kyuubi Server 只管协议和调度，
> 引擎跑在独立进程里，而引擎那一侧又是一个精简版的 Kyuubi Server。

如果只能带走三句话：

1. **Kyuubi Server 自己不跑 SQL。** 它是协议终结器加调度器，
   引擎是独立进程，客户端看到的永远是同一套 Thrift 接口。
2. **会话打开就意味着引擎启动。** `openSession` 内部跑的是一个 `LaunchEngine` Operation，
   引擎没起来，会话就不算打开成功。
3. **引擎侧跑的是精简版的 Kyuubi Server。** 同一套 frontend/backend 抽象，
   只换后端实现——这是 Kyuubi 支持多引擎而不改客户端的原因。

## 参考资料

- [Apache Kyuubi 官方文档（v1.12.0）](https://kyuubi.readthedocs.io/en/v1.12.0/)
- [Kyuubi 配置项手册](https://kyuubi.readthedocs.io/en/v1.12.0/configuration/settings.html)
- [Spark 官方文档：Running the Thrift JDBC/ODBC server](https://spark.apache.org/docs/3.5.10/sql-distributed-sql-engine.html#running-the-thrift-jdbcodbc-server)
- 源码：`apache/kyuubi` 仓库 `v1.12.0`（commit `bca17a7b`）

