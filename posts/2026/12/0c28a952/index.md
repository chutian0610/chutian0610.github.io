# Kyuubi 源码分析 02：会话与操作的完整生命周期


<!--more-->

上一篇《Kyuubi 全景》把四个角色和五段链路摊开了。那条链路是**空间上**的：
客户端连的是谁、引擎跑在哪、代码落在哪个模块。

这一篇换一条轴——**时间**。从客户端发起 TCP 连接的那一刻算起，到最后一个
Operation 被回收为止，这段时间里 Kyuubi Server 上有几个线程在动，谁在等谁。

| 章节 | 回答的问题 |
|---|---|
| 一、一次连接的时间轴 | `OpenSession` 做了哪几件事，失败时谁收场 |
| 二、引擎启动是一个 Operation | 引擎没起来之前，客户端交上来的语句去哪了 |
| 三、一条 SQL 的完整路径 | 为什么引擎侧永远是异步执行 |
| 四、取结果、取消、关闭 | 三个动作的区别和它们的级联关系 |
| 五、四层超时 | 一条语句、一次操作、一次会话、一个引擎分别由谁看着 |
| 六、并发模型 | 线程都在哪儿，谁在等谁 |

先把结论放在前面。

**Kyuubi Server 上跑着三类线程：处理客户端请求的 Thrift RPC 线程、跑 Operation 的后台线程、
巡检超时的定时线程。客户端的一次调用几乎总是「立刻返回一个句柄，真正的事交给后台线程」。
唯一会让客户端等着的是同步模式，而那个等待也被转嫁到了引擎侧。**

本文的源码基线还是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），
路径相对仓库根目录。

## 一、一次连接的时间轴

### 1.1 OpenSession 走到了哪

客户端连上来发的第一个请求是 `OpenSession`。它的落地路径不长：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant F as Thrift 前端服务
    participant SM as SessionManager
    participant S as KyuubiSessionImpl
    participant L as LaunchEngine 操作
    participant E as 引擎侧 Kyuubi Server
    C->>F: OpenSession
    F->>SM: openSession
    SM->>SM: limiter.increment(user, ip)
    SM->>S: createSession
    Note over S: 构造期就建好 launchEngineOp
    SM->>SM: setSession 登记
    SM->>S: session.open()
    S->>L: runOperation(launchEngineOp)
    L-->>S: 提交后台线程后立即返回
    S-->>SM: 返回 session handle
    SM-->>F: handle
    F-->>C: handle 加 引擎启动句柄
    L->>E: 后台线程才真正去握手
    E-->>L: 引擎侧 session handle
    L-->>L: 状态推进到 FINISHED
```

图里最值得停一下的是最后三步：**响应已经回到客户端了，引擎才刚开始握手。**
这是默认行为，不是异常路径。

`SessionManager.openSession` 本体只有四步——建对象、登记、开会话、记账：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala
def openSession(
    protocol: TProtocolVersion,
    user: String,
    password: String,
    ipAddress: String,
    conf: Map[String, String]): SessionHandle = {
  val session = createSession(protocol, user, password, ipAddress, conf)
  val handle = session.handle
  try {
    setSession(handle, session)
    session.open()
    logSessionCountInfo(session, "opened")
    handle
  } catch {
    case e: Exception =>
      try {
        closeSession(handle)
      } catch {
        case t: Throwable =>
          warn(s"Error closing session for $user client ip: $ipAddress", t)
      }
      throw KyuubiSQLException(e)
  }
}
```

`session.open()` 抛异常时，这段代码会先 `closeSession(handle)` 把已经登记进去的会话摘掉，
再把异常翻成 `KyuubiSQLException` 抛出去。登记和开会话之间留了这条退路，
就是为了处理「会话已经进了 map，但引擎没起来」这种半成品状态。

服务端这一层外面还包了一层限流：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala
override def openSession(
    protocol: TProtocolVersion,
    user: String,
    password: String,
    ipAddress: String,
    conf: Map[String, String]): SessionHandle = {
  val username = Option(user).filter(_.nonEmpty).getOrElse("anonymous")
  limiter.foreach(_.increment(UserIpAddress(username, ipAddress)))
  try {
    super.openSession(protocol, username, password, ipAddress, conf)
  } catch {
    case e: Throwable =>
      MetricsSystem.tracing { ms =>
        ms.incCount(CONN_FAIL)
        ms.incCount(MetricRegistry.name(CONN_FAIL, user))
        ms.incCount(MetricRegistry.name(CONN_FAIL, SessionType.INTERACTIVE.toString))
      }
      throw KyuubiSQLException(
        s"Error opening session for $username client ip $ipAddress, due to ${e.getMessage}",
        e)
  }
}
```

限流的计数单元是 `(user, ip)` 组合，先加后用。失败时除了抛异常，还记一笔
`CONN_FAIL` 指标——线上排查「为什么连不上」时，这三个指标（全局、按用户、
按会话类型）是最先要看的东西。

### 1.2 构造顺序不是随意的

`KyuubiSessionImpl` 的字段初始化顺序，决定了几件事谁先谁后：

| 顺序 | 字段 | 干了什么 |
|---|---|---|
| 1 | `optimizedConf` | 规范化后的配置，叠上 `sessionConfAdvisor` 插件给的覆盖 |
| 2 | `sessionConf` | 上面的结果逐条写进去，`USE_CATALOG`/`USE_DATABASE` 除外 |
| 3 | `engine: EngineRef` | `lazy`，真要启动引擎时才构造 |
| 4 | `launchEngineOp` | **构造期就建好**，一个待运行的 `LaunchEngine` |
| 5 | `sessionEvent` | 往事件总线上发一条会话创建事件 |

第 4 条是这一篇的支点。它不是一个方法调用，是实实在在的一个对象，
在 `KyuubiSessionImpl` 的构造函数里就已经躺在那儿了：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
private[kyuubi] val launchEngineOp = sessionManager.operationManager
  .newLaunchEngineOperation(this, sessionConf.get(SESSION_ENGINE_LAUNCH_ASYNC))
```

所以「引擎启动是一个 Operation」这句话，字面意思就是：**引擎启动这件事本身
被建模成了一个操作对象**。不是「某个操作顺带启动了引擎」，
而是「启动引擎就是这个操作的全部职责」。

对比一下第 3 条的 `engine`——它是 `lazy` 的。引擎引用（`EngineRef`）关心的是
共享级别、发现客户端、启动信号量这些重的东西，会话没用到就不该造。
而 `launchEngineOp` 一定会用到，所以它不 lazy。

配置合并那段也有个细节：

```scala
private[kyuubi] val optimizedConf: Map[String, String] = {
  val confOverlay = sessionManager.sessionConfAdvisor.map(_.getConfOverlay(
    user, normalizedConf.asJava).asScala).reduce(_ ++ _)
  if (confOverlay != null) normalizedConf ++ confOverlay
  else {
    warn("the server plugin return null value for user: $user, ignore it")
    normalizedConf
  }
}
```

`sessionConfAdvisor` 是服务端插件，可以按用户下发配置覆盖。
插件返回 `null` 时打一条 warn 就用原配置继续——插件的问题不该让连接建不起来。

### 1.3 session.open() 做了四件事

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
override def open(): Unit = handleSessionException {
  traceMetricsOnOpen()

  checkSessionAccessPathURIs()

  // we should call super.open before running launch engine operation
  super.open()

  sessionManager.tempFileService.addPathToExpiration(operationalLogRootDir.get)

  runOperation(launchEngineOp)
}
```

- `checkSessionAccessPathURIs()`：检查这次会话要访问的文件路径（比如 `ADD JAR`
  指向的 jar 包）有没有被应用管理器放行。它排在最前面，因为后面的动作会真的去碰这些路径。
- `super.open()`：`AbstractSession` 里只有一句
  `operationalLogRootDir = Option(OperationLog.createOperationLogRootDirectory(this))`，
  给这次会话开一个操作日志根目录。
- `addPathToExpiration`：把日志目录挂到临时文件清理服务上。少了这一步，
  Kyuubi Server 重启时会把历史日志目录当成临时垃圾清掉。
- `runOperation(launchEngineOp)`：跑引擎启动。

源码里那句注释 `we should call super.open before running launch engine operation`
不是废话。引擎启动的操作日志要写进这个目录，目录得先存在。

### 1.4 客户端拿到的响应里有什么

`OpenSession` 的响应除了 session handle，还塞了三样东西：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiTBinaryFrontendService.scala
val launchEngineOp = be.sessionManager.getSession(sessionHandle)
  .asInstanceOf[KyuubiSessionImpl].launchEngineOp

val opHandleIdentifier = Handle.toTHandleIdentifier(launchEngineOp.getHandle.identifier)
respConfiguration.put(
  KYUUBI_SESSION_ENGINE_LAUNCH_HANDLE_GUID,
  Base64.getEncoder.encodeToString(opHandleIdentifier.getGuid))
respConfiguration.put(
  KYUUBI_SESSION_ENGINE_LAUNCH_HANDLE_SECRET,
  Base64.getEncoder.encodeToString(opHandleIdentifier.getSecret))
respConfiguration.put(KYUUBI_SESSION_ENGINE_LAUNCH_SUPPORT_RESULT, true.toString)
```

前两个是**引擎启动这个 Operation 的句柄**，客户端可以拿它去查引擎启动到哪一步了。
第三个是个能力开关，告诉客户端「这个句柄支持查状态」。

这三个值是从 `launchEngineOp` 上取的。取的时候，这个 Operation 的 `run()` 早就返回了，
后台的握手多半还在跑。所以这段代码读的是「引擎启动这个操作对象」的句柄，
不是「引擎是否就绪」的状态。

## 二、引擎启动是一个 Operation

### 2.1 LaunchEngine 怎么跑

`LaunchEngine` 的骨架和普通 Operation 一样，但 `runInternal` 里做的是握手：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/LaunchEngine.scala
override protected def runInternal(): Unit = {
  val asyncOperation: Runnable = () => {
    setState(OperationState.RUNNING)
    try {
      session.openEngineSession(getOperationLog)
      setState(OperationState.FINISHED)
    } catch onError()
  }
  try {
    val opHandle = session.sessionManager.submitBackgroundOperation(asyncOperation)
    setBackgroundHandle(opHandle)
  } catch onError("submitting open engine operation in background, request rejected")

  if (!shouldRunAsync) getBackgroundHandle.get()
}
```

注意 `beforeRun` 把它置成了 `PENDING` 而不是 `RUNNING`——状态推进留给后台线程。
`RUNNING` 的语义是「引擎正在握手」，而握手发生在后台线程里。

最后那行 `if (!shouldRunAsync) getBackgroundHandle.get()` 是分水岭。
`shouldRunAsync` 来自配置 `kyuubi.session.engine.launch.async`，默认 `true`：

```
kyuubi.session.engine.launch.async
  When opening kyuubi session, whether to launch the backend engine asynchronously.
  When true, the Kyuubi server will set up the connection with the client without delay
  as the backend engine will be created asynchronously.
```

默认 `true` 意味着 `getBackgroundHandle.get()` 不执行，`runInternal` 立刻返回，
`operation.run()` 结束，`session.open()` 结束，`OpenSession` 响应返回。
**引擎启动完全在后台继续。**

把它改成 `false`，`OpenSession` 会一直阻塞到引擎握手完成。
代价是建连慢，收益是客户端拿到 handle 时引擎一定是热的。

这是 Kyuubi 一个很实际的设计取舍，也是下面这件事的前提。

### 2.2 握手和重试

真正去连引擎的是 `openEngineSession`：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
val maxAttempts = sessionManager.getConf.get(ENGINE_OPEN_MAX_ATTEMPTS)
val retryWait = sessionManager.getConf.get(ENGINE_OPEN_RETRY_WAIT)
val openOnFailure =
  EngineOpenOnFailure.withName(sessionManager.getConf.get(ENGINE_OPEN_ON_FAILURE))
var attempt = 0
var shouldRetry = true
while (attempt <= maxAttempts && shouldRetry) {
  val (host, port) = engine.getOrCreate(discoveryClient, extraEngineLog)
  ...
  engineClient = KyuubiSyncThriftClient.createClient(user, passwd, host, port, sessionConf)
  _engineSessionHandle = engineClient.openSession(protocol, user, passwd, openEngineSessionConf)
  _client = engineClient
  ...
  shouldRetry = false
} catch {
  case e: TTransportException
      if attempt < maxAttempts && e.getCause.isInstanceOf[java.net.ConnectException] &&
        e.getCause.getMessage.contains("Connection refused") =>
    ...
    Thread.sleep(retryWait)
    shouldRetry = true
  case e: Throwable =>
    ...
    openSessionError = Some(e)
    throw e
}
```

默认值：重试 9 次，每次间隔 10 秒。判断条件写得很窄——
**必须是 `TTransportException`，且底层 cause 是 `ConnectException`，且消息里含
`Connection refused`**。三个条件同时满足才重试。

这个条件针对的是引擎进程刚拉起来、端口还没监听的窗口期。
在共享引擎场景下，引擎可能已经注册在 ZooKeeper 上，但进程还没 ready，
第一次连过去被拒是正常的。

其余异常一律不重试，直接记账抛出去。

```mermaid
flowchart TD
    A["engine.getOrCreate 拿到 host 和 port"] --> B["KyuubiSyncThriftClient.createClient"]
    B --> C["engineClient.openSession 握手"]
    C --> D{"抛异常了?"}
    D -- "没有" --> E["握手成功, shouldRetry 置 false"]
    D -- "有" --> F{"是 TTransportException<br/>且 cause 是 ConnectException<br/>且消息含 Connection refused"}
    F -- "是" --> G{"attempt 小于 maxAttempts?"}
    G -- "是" --> H["按 onFailure 决定要不要注销引擎<br/>sleep retryWait 后重试"]
    H --> A
    G -- "否" --> I["记 openSessionError<br/>按 onFailure 注销引擎, 抛出"]
    F -- "否" --> I
```

`ENGINE_OPEN_ON_FAILURE` 有三个取值，决定失败后怎么处理那个已经起来的引擎：

| 取值 | 行为 |
|---|---|
| `RETRY` | 只重试，不管引擎在不在 |
| `DEREGISTER_IMMEDIATELY` | 一失败就立刻从服务发现里注销这个引擎 |
| `DEREGISTER_AFTER_RETRY` | 重试都失败了才注销 |

共享引擎场景下这个开关很关键。引擎分配错了、或者引擎进程状态不对，
留着不注销的话下一个会话还可能捡到它。

握手时还会带上几样东西：会话标识、引擎凭证、用户签名。
用户签名是把用户名用服务端私钥签一遍发给引擎，引擎侧用公钥验，
这样引擎不需要再单独做一次用户认证。

### 2.3 引擎没起来之前，语句去哪了

客户端连上很快，第一条语句却迟迟不返回——原因就在这一节。

`KyuubiSessionImpl` 重写了 `runOperation`：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
override protected def runOperation(operation: Operation): OperationHandle = {
  if (operation != launchEngineOp) {
    try {
      waitForEngineLaunched()
    } catch {
      case t: Throwable =>
        sessionManager.operationManager.closeOperation(operation.getHandle)
        throw t
    }
    sessionEvent.totalOperations += 1
  }
  super.runOperation(operation)
}
```

除了引擎启动自己，任何操作在跑之前都要先过 `waitForEngineLaunched()`：

```scala
private def waitForEngineLaunched(): Unit = {
  if (!engineLaunched) {
    Option(launchEngineOp).foreach { op =>
      val waitingStartTime = System.currentTimeMillis()
      op.getBackgroundHandle.get()
      val elapsedTime = System.currentTimeMillis() - waitingStartTime
      logSessionInfo(s"Engine has been launched, elapsed time: ${elapsedTime / 1000} s")
      if (_engineSessionHandle == null) {
        val ex = op.getStatus.exception.getOrElse(
          KyuubiSQLException(s"Failed to launch engine for $handle"))
        throw ex
      }
      engineLaunched = true
    }
  }
}
```

`op.getBackgroundHandle.get()` 是 `Future.get()`，阻塞直到后台线程跑完。
引擎没起来，这个 `get()` 就一直等。

于是 **「客户端连上很快，但第一条 SQL 很慢」** 这个现象就有了准确解释：
`OpenSession` 提前返回了，引擎启动的成本被推迟到了第一条语句上。
以 Spark 引擎为例，从进程拉起到 SparkContext ready，几十秒是常事。

日志里会记一句 `Engine has been launched, elapsed time: N s`，
这个 N 就是客户端第一条语句多花的时间。

启动失败时，`_engineSessionHandle` 保持为 `null`，`waitForEngineLaunched` 抛出
启动操作记录下来的异常；`runOperation` 的 catch 分支把这次操作关掉再抛。
**语句不会挂在半路上等，它会明确失败。**

### 2.4 启动失败，谁来善后

`KyuubiSessionImpl.close` 里有一段容易漏的逻辑：

```scala
override def close(): Unit = {
  super.close()
  sessionManager.credentialsManager.removeSessionCredentialsEpoch(handle.identifier.toString)
  try {
    if (_client != null) _client.closeSession()
  } finally {
    openSessionError.foreach { _ => if (engine != null) engine.close() }
    sessionEvent.endTime = System.currentTimeMillis()
    EventBus.post(sessionEvent)
    traceMetricsOnClose()
  }
}
```

`openSessionError` 是握手阶段记下的错误。它非空说明引擎没起来，
这时候要额外调一次 `engine.close()` 把引擎进程收掉。

为什么要单独判断？会话正常关闭时，引擎该不该退取决于共享级别——
共享的引擎不能被一个会话带走。启动失败的这次调用手里也攥着一个引擎引用：
私有引擎没人会用，不收掉就是个孤儿进程；共享引擎有下一段代码里的共享级别判断挡着，
不会被误杀。

判断依据放在 `engine.close()` 内部，按共享级别决定杀不杀进程：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
def close(): Unit = {
  if (shareLevel == CONNECTION && builder != null) {
    try {
      val appMgrInfo = builder.appMgrInfo()
      builder.close(true)
      engineManager.killApplication(appMgrInfo, engineRefId, Some(appUser))
    } catch {
      case e: Exception =>
        warn(s"Error closing engine builder, engineRefId: $engineRefId", e)
    }
  }
}
```

只有 `CONNECTION` 这一档——一个会话独占的引擎——才会真的杀进程。
共享的引擎返回一个会话的引用就完事，进程还得留着给下一个人用。

## 三、一条 SQL 的完整路径

### 3.1 先看是不是服务端自己能干的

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

SQL 先被解析成语法树。命中 `RunnableCommand` 的（`SET`、`ADD JAR`、`USE` 这类）
走 `ExecutedCommandExec`，在 Kyuubi Server 进程内执行完就返回，根本不惊动引擎。

`ExecutedCommandExec` 的 `runInternal` 结构上和 `LaunchEngine` 一模一样——
起一个后台线程执行，设状态，返回 handle：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/ExecutedCommandExec.scala
override protected def runInternal(): Unit = {
  val asyncOperation: Runnable = () => {
    setState(OperationState.RUNNING)
    try {
      command.run(session)
      setState(OperationState.FINISHED)
    } catch onError()
  }
  try {
    val opHandle = session.sessionManager.submitBackgroundOperation(asyncOperation)
    setBackgroundHandle(opHandle)
  } catch onError(...)
  if (!shouldRunAsync) getBackgroundHandle.get()
}
```

注意这类命令**也要过 `waitForEngineLaunched`**——`runOperation` 的判断依据是
「是不是 `launchEngineOp`」，不是「要不要用引擎」。
一个连引擎都没起来就发的 `SET`，照样会等。

### 3.2 ExecuteStatement 的两个阶段

没命中 `RunnableCommand` 的语句走通用路径，`AbstractSession` 建一个
`ExecuteStatement` 操作：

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

`ExecuteStatement` 的执行分两段，跑在两个不同的线程上：

**第一段，在 RPC 线程上。** 把语句交给引擎，拿到引擎侧的句柄：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/ExecuteStatement.scala
private def executeStatement(): Unit = {
  try {
    // We need to avoid executing query in sync mode, because there is no heartbeat mechanism
    // in thrift protocol, in sync mode, we cannot distinguish between long-run query and
    // engine crash without response before socket read timeout.
    _remoteOpHandle =
      client.executeStatement(statement, confOverlay ++ operationHandleConf, true, queryTimeout)
    setHasResultSet(_remoteOpHandle.isHasResultSet)
  } catch onError()
}
```

**第二段，在后台线程上。** 轮询引擎那边的状态：

```scala
override protected def runInternal(): Unit = {
  if (isTimeoutMonitorEnabled) addTimeoutMonitor(queryTimeout)
  executeStatement()
  val asyncOperation: Runnable = () => waitStatementComplete()
  try {
    val opHandle = sessionManager.submitBackgroundOperation(asyncOperation)
    setBackgroundHandle(opHandle)
  } catch onError("submitting query in background, query rejected")

  if (!shouldRunAsync) getBackgroundHandle.get()
}
```

整个结构是 `LaunchEngine` 和 `ExecutedCommandExec` 的第三个副本：
提交后台任务，同步模式下 `get()` 一下等它结束。

两段落在不同的线程上，这是理解后面所有行为的前提：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant R as Thrift RPC 线程
    participant P as exec-pool 线程
    participant K as 引擎侧 Kyuubi Server
    participant E as 引擎执行线程
    C->>R: ExecuteStatement
    R->>R: waitForEngineLaunched 等引擎就绪
    R->>R: 建 ExecuteStatement, 置 PENDING
    R->>K: executeStatement 引擎侧异步
    K-->>R: 返回引擎侧 handle
    R-->>C: 返回本地 OperationHandle
    P->>K: getOperationStatus 轮询
    K->>E: 提交给引擎执行
    E-->>K: 执行完成
    K-->>P: FINISHED_STATE
    P-->>P: 本地状态推进到 FINISHED
    C->>R: FetchResults
    R->>K: fetchResults
    K-->>R: 结果集
    R-->>C: TFetchResultsResp
```

图里 RPC 线程做了两件事：把语句交给引擎（阻塞一次 RPC），
以及把句柄交给客户端。后台线程只干一件——轮询。
客户端拿到句柄那一刻，语句可能还没开始跑。

### 3.3 为什么引擎侧永远是异步的

注意第一段里那个写死的 `true`：

```scala
client.executeStatement(statement, confOverlay ++ operationHandleConf, true, queryTimeout)
```

第三个参数是 `runAsync`，传给引擎的。**不管客户端要的是同步还是异步，
引擎那边一律按异步执行。**

源码注释解释了原因：

> We need to avoid executing query in sync mode, because there is no heartbeat mechanism
> in thrift protocol, in sync mode, we cannot distinguish between long-run query and
> engine crash without response before socket read timeout.

翻译一下：Thrift 协议里没有心跳。同步模式下，客户端发起请求后就干等 socket，
Kyuubi Server 也没法区分「引擎正在跑一条跑很久的 SQL」和「引擎已经崩了、
不响应了」。后者要等到 socket 读超时才能发现，那时候用户早就该知道出问题了。

改成异步之后，引擎立刻回一个句柄，Kyuubi Server 拿着句柄去轮询状态，
引擎崩了轮询立刻就发现。

所以**同步这个语义是在 Kyuubi Server 这一侧实现的，不是透传给引擎的**。
客户端说「同步执行」，Kyuubi Server 收下句柄之后照样异步提交给引擎，
然后在自己的后台线程上轮询，最后在 `runInternal` 末尾 `getBackgroundHandle.get()`
把客户端的这次 RPC 阻塞住。

这也解释了 `KyuubiSyncThriftClient` 里 `Sync` 的含义：它 sync 的是 **RPC 调用**，
不是 SQL 执行。

### 3.4 轮询循环

`waitStatementComplete` 是整个 Kyuubi Server 里最常跑的一个循环：

```scala
private def waitStatementComplete(): Unit =
  try {
    setState(OperationState.RUNNING)
    var statusResp: TGetOperationStatusResp = null

    // initialize operation status
    while (statusResp == null) {
      statusResp = client.getOperationStatus(_remoteOpHandle)
    }

    var isComplete = false
    var lastState: TOperationState = null
    var lastStateUpdateTime: Long = 0L
    val stateUpdateInterval =
      session.sessionManager.getConf.get(KyuubiConf.OPERATION_STATUS_UPDATE_INTERVAL)
    while (!isComplete && !isTerminalState(state)) {
      fetchQueryLog()
      verifyTStatus(statusResp.getStatus)
      if (statusResp.getProgressUpdateResponse != null) {
        setOperationJobProgress(statusResp.getProgressUpdateResponse)
      }
      val remoteState = statusResp.getOperationState
      if (lastState != remoteState ||
        System.currentTimeMillis() - lastStateUpdateTime > stateUpdateInterval) {
        lastStateUpdateTime = System.currentTimeMillis()
        info(s"Query[$statementId] in ${remoteState.name()}")
      }
      lastState = remoteState
      isComplete = true
      remoteState match {
        case INITIALIZED_STATE | PENDING_STATE | RUNNING_STATE =>
          isComplete = false
          statusResp = client.getOperationStatus(_remoteOpHandle)
        case FINISHED_STATE => setState(OperationState.FINISHED)
        case CLOSED_STATE => setState(OperationState.CLOSED)
        case CANCELED_STATE => setState(OperationState.CANCELED)
        case TIMEDOUT_STATE if isHive21OrLower => setState(OperationState.CANCELED)
        case TIMEDOUT_STATE => setState(OperationState.TIMEOUT)
        case ERROR_STATE => throw KyuubiSQLException(statusResp.getErrorMessage)
        case UKNOWN_STATE => throw KyuubiSQLException(s"UNKNOWN STATE for $statement")
      }
      sendCredentialsIfNeeded()
    }
    ...
  } catch onError()
  finally {
    shutdownTimeoutMonitor()
  }
```

几个细节：

**状态是单向映射的。** 引擎侧返回 `FINISHED_STATE`，本地就置 `FINISHED`；
返回 `ERROR_STATE` 不置状态，直接抛异常——错误由 `onError()` 统一处理成 `ERROR`。
本地的状态机从来不会比引擎跑得更快，也不会出现「引擎还在跑、本地已经 FINISHED」。

**日志有节流。** 状态没变的时候不重复打日志，除非超过了
`OPERATION_STATUS_UPDATE_INTERVAL`。否则一条跑两小时的查询能刷出几十万行。

**查询日志是顺带拉回来的。** `fetchQueryLog()` 每轮调一次引擎的 `fetchResults`，
把引擎侧的日志写到本地操作日志里。客户端后面查操作日志看到的，
是 Kyuubi Server 边轮询边攒出来的。

**`TIMEDOUT_STATE` 出现两次是有原因的。** Hive 2.1 及更早的客户端不认识
`TIMEDOUT` 这个状态，也不传 queryTimeout。服务端如果给它返回 `TIMEDOUT`，
老客户端会卡住。所以对老客户端一律降级成 `CANCELED`：

```scala
// Clients less than version 2.1 have no HIVE-4924 Patch,
// no queryTimeout parameter and no TIMEOUT status.
```

`isHive21OrLower` 判断的是 Thrift 协议版本，不是 Hive 的产品版本。

**凭证会被续期。** 循环里每轮都调 `sendCredentialsIfNeeded()`，但它不是每轮都真发。
Hadoop delegation token 由 `HadoopCredentialsManager` 里一个叫
「Delegation Token Renewal Thread」的单线程调度器按
`kyuubi.credentials.renewal.interval`（默认 2 分钟）续期，续期成功就把 epoch 往上加一位；
这里只在 epoch 变了的时候，才把新凭证推给引擎：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/credentials/HadoopCredentialsManager.scala
def sendCredentialsIfNeeded(
    sessionId: String,
    appUser: String,
    send: String => Unit): Unit = {
  ...
  if (userRef.getEpoch > sessionEpoch) {
    ...
    Try(send(currentCreds)) match {
      case Success(_) =>
        sessionCredentialsEpochMap.put(sessionId, currentEpoch)
      case Failure(exception) =>
        warn(s"Failed to send new credentials to SQL engine through session $sessionId", exception)
    }
  }
}
```

凭证是 Kyuubi Server 发出去的，引擎只负责用。续期得由服务端主动推过去，
这个轮询循环就是推送的时机。

## 四、取结果、取消、关闭

### 4.1 取结果有状态约束

`FetchResults` 走的是 `AbstractOperation.getNextRowSet`：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/operation/AbstractOperation.scala
override def getNextRowSet(order: FetchOrientation, rowSetSize: Int): TFetchResultsResp =
  withLockRequired {
    getNextRowSetInternal(order, rowSetSize)
  }
```

一把 `ReentrantLock` 包住整个取数过程。
`KyuubiOperation` 的实现里第一件事就是断言状态：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/KyuubiOperation.scala
override def getNextRowSetInternal(
    order: FetchOrientation,
    rowSetSize: Int): TFetchResultsResp = {
  validateDefaultFetchOrientation(order)
  assertState(OperationState.FINISHED)
  setHasResultSet(true)
  val rowset = client.fetchResults(_remoteOpHandle, order, rowSetSize, fetchLog = false)
  ...
}
```

**状态不是 `FINISHED` 就抛异常**（`IllegalStateException`）。
查询还在跑的时候客户端就去取结果，Kyuubi Server 不会替你等着。

这是 HiveServer2 协议的老规矩，Kyuubi 原样沿用：客户端先用 `GetOperationStatus`
轮询到 `FINISHED_STATE`，再调 `FetchResults` 取数据。
自己写过 Kyuubi JDBC 客户端的话，这两轮的先后顺序别搞反了。

`FetchOrientation` 支持 `FETCH_NEXT`、`FETCH_PRIOR`、`FETCH_ABSOLUTE`，
底层是 `FetchIterator` 那一套——从 Spark 的 `SPARK-33655` 抄来的，
支持按位置回退重取。

### 4.2 cancel 和 close 不是一回事

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/KyuubiOperation.scala
override def cancel(): Unit = withLockRequired {
  try {
    setState(OperationState.CANCELED)
    client.cancelOperation(_remoteOpHandle)
  } catch onError()
}

override def close(): Unit = withLockRequired {
  try {
    setState(OperationState.CLOSED)
    client.closeOperation(_remoteOpHandle)
  } catch onError()
}
```

| | cancel | close |
|---|---|---|
| 语义 | 放弃这次执行 | 释放这次执行占用的资源 |
| 状态 | `CANCELED` | `CLOSED` |
| 转给引擎 | `client.cancelOperation` | `client.closeOperation` |
| 重复调用 | 终态之后是空操作 | 再调一次会抛 `Invalid` |

`OperationManager` 这一层还加了一道保护：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/operation/OperationManager.scala
final def cancelOperation(opHandle: OperationHandle): Unit = {
  val operation = getOperation(opHandle)
  operation.getStatus.state match {
    case CANCELED | CLOSED | FINISHED | ERROR | UNKNOWN =>
    case _ => operation.cancel()
  }
}
```

已经结束的操作再发取消，就是个空操作。

`close` 则是真的把操作从 `handleToOperation` 里摘掉：

```scala
final def closeOperation(opHandle: OperationHandle): Unit = {
  val operation = removeOperation(opHandle)
  operation.close()
}
```

### 4.3 关会话是一串级联

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala
def closeSession(sessionHandle: SessionHandle): Unit = {
  val session = handleToSession.remove(sessionHandle)
  if (session == null) {
    throw KyuubiSQLException(s"Invalid $sessionHandle")
  }
  if (!session.isForAliveProbe) {
    _latestLogoutTime = System.currentTimeMillis()
  }
  logSessionCountInfo(session, "closed")
  try {
    session.close()
  } finally {
    deleteOperationLogSessionDir(sessionHandle)
  }
}
```

五步：从 map 里摘掉、记最后登出时间、记账、关会话、删日志目录。

`session.close()` 内部会把这次会话名下所有 Operation 逐个关掉：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/AbstractSession.scala
override def close(): Unit = withAcquireRelease() {
  if (_closed) return
  _closed = true
  opHandleSet.forEach { opHandle =>
    try {
      sessionManager.operationManager.closeOperation(opHandle)
    } catch {
      case e: Exception => warn(s"Error closing operation $opHandle during closing $handle for", e)
    }
  }
}
```

`opHandleSet` 是这次会话持有的操作集合，每个操作创建时加进来、结束时移除。
关会话时逐个关掉，某个操作关失败只打 warn，不影响其他操作——
关会话不能因为一个操作出问题就卡住。

`KyuubiSessionImpl.close` 在这之上再加两件事：关掉引擎侧的会话，
以及在启动失败时把引擎收掉（2.4 节讲过）。

## 五、四层超时

资源回收靠四个独立的计时器，各管一段。

```mermaid
flowchart TD
    subgraph S["语句级 · kyuubi.operation.query.timeout"]
        direction LR
        A1["语句提交"] --> A2["operation-timeout 调度池<br/>按 queryTimeout 起定时任务"]
        A2 --> A3["到点触发 cleanup<br/>置 TIMEOUT 并中断后台线程"]
        A3 --> A4["Hive 2.1 及更早客户端<br/>降级成 CANCELED"]
    end
    subgraph O["操作级 · kyuubi.operation.idle.timeout"]
        direction LR
        B1["操作进入终态"] --> B2["isTimedOut 判定<br/>终态且超过 idle 没人碰"]
        B2 --> B3["会话巡检线程<br/>removeExpiredOperations"]
        B3 --> B4["操作从 handleToOperation 移除"]
    end
    subgraph C["会话级 · kyuubi.session.idle.timeout"]
        direction LR
        C1["会话空闲<br/>且名下没有活动操作"] --> C2["session-check 线程<br/>SESSION_CHECK_INTERVAL"]
        C2 --> C3["closeSession 整条会话关掉"]
    end
    subgraph E["引擎级 · kyuubi.session.engine.idle.timeout"]
        direction LR
        E1["引擎侧没有活跃会话"] --> E2["engine-check 线程<br/>ENGINE_CHECK_INTERVAL"]
        E2 --> E3["引擎自终止"]
    end
    S ~~~ O
    O ~~~ C
    C ~~~ E
```

### 5.1 语句超时

`kyuubi.operation.query.timeout`，由一个独立的调度池看管：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/operation/AbstractOperation.scala
protected def addTimeoutMonitor(queryTimeout: Long): Unit = {
  if (queryTimeout > 0) {
    val action: Runnable = () =>
      if (isHive21OrLower) {
        cleanup(OperationState.CANCELED)
      } else {
        cleanup(OperationState.TIMEOUT)
      }
    val future = session.sessionManager.operationManager.scheduleTimeout(action, queryTimeout)
    timeoutFuture = Some(future)
  }
}
```

`cleanup` 干两件事：置终态，取消后台任务：

```scala
protected def cleanup(targetState: OperationState): Unit = withLockRequired {
  if (!isTerminalState(state)) {
    setState(targetState)
    Option(getBackgroundHandle).foreach(_.cancel(true))
  }
}
```

注意 `cancel(true)`——`Future.cancel(true)` 会中断正在跑的线程。
所以语句超时的实际效果是：先置成 `TIMEOUT`，再中断轮询线程。

线程被中断后抛出的异常会被 `onError` 吞掉。它先看一眼状态：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/KyuubiOperation.scala
protected def onError(action: String = "operating"): PartialFunction[Throwable, Unit] = {
  case e: Throwable =>
    withLockRequired {
      if (isTerminalState(state)) {
        warn(s"Ignore exception in terminal state with $statementId", e)
      } else {
        ...
        setState(OperationState.ERROR)
        ...
      }
    }
}
```

已经是终态就只打一条 warn。所以超时之后状态稳稳停在 `TIMEOUT`，
不会被随后到来的异常改写成 `ERROR`。

超时值是系统和客户端取小：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/KyuubiOperationManager.scala
private def getQueryTimeout(clientQueryTimeout: Long): Long = {
  queryTimeout match {
    case Some(systemQueryTimeout) if clientQueryTimeout > 0 =>
      math.min(systemQueryTimeout, clientQueryTimeout)
    case Some(systemQueryTimeout) => systemQueryTimeout
    case None => clientQueryTimeout
  }
}
```

客户端传的更短就听客户端的，否则听系统的。

### 5.2 操作空闲超时

`kyuubi.operation.idle.timeout`，默认 3 小时。判定条件：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/operation/AbstractOperation.scala
override def isTimedOut: Boolean = {
  if (operationTimeout <= 0) {
    false
  } else {
    OperationState.isTerminal(state) &&
    lastAccessTime + operationTimeout <= System.currentTimeMillis()
  }
}
```

两个条件：已经是终态（跑完了），并且从最后一次访问到现在超过阈值。

清理动作发生在会话巡检里：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala
private def startTimeoutChecker(): Unit = {
  val interval = conf.get(SESSION_CHECK_INTERVAL)
  val checkTask = new Runnable {
    override def run(): Unit = {
      ...
      for (session <- handleToSession.values().asScala) {
        try {
          if (session.lastAccessTime + session.sessionIdleTimeoutThreshold <= current &&
            session.getNoOperationTime > session.sessionIdleTimeoutThreshold) {
            closeSession(session.handle)
          } else {
            session.closeExpiredOperations()
          }
        } catch {
          case NonFatal(e) => warn(s"Error checking session ${session.handle} timeout", e)
        }
      }
    }
  }
  ...
}
```

巡检默认 5 分钟一次（`kyuubi.session.check.interval`，最小 3 秒）。
每个会话走两条路：空闲够久就关掉整个会话，否则清理它名下过期的操作。

### 5.3 会话空闲超时

`kyuubi.session.idle.timeout`，默认 6 小时。这个配置项本身没写默认值，
是 fallback 到已废弃的 `kyuubi.session.timeout` 上取的（6 小时写在那儿）。
新配置项不设时，老配置项照样生效。

判定用了两个时间：`lastAccessTime` 和 `getNoOperationTime`。

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/AbstractSession.scala
override def getNoOperationTime: Long = {
  if (lastIdleTime > 0) System.currentTimeMillis() - _lastIdleTime else 0
}
```

`_lastIdleTime` 的更新点在 `release`：

```scala
private def release(userAccess: Boolean): Unit = {
  ...
  if (userAccess) {
    _lastAccessTime = System.currentTimeMillis
  } else {
    _lastIdleTime = System.currentTimeMillis
  }
}
```

`acquire` / `release` 这对操作被 `withAcquireRelease` 包在几乎所有会话方法外面。
`userAccess = true` 表示「这是客户端主动发起的访问」，`false` 表示「这是系统内部的清理动作」。

这么分的意义在于：**系统自己清理操作，不应该让会话显得「刚被访问过」。**
否则巡检线程每分钟扫一次、每次都更新 `_lastAccessTime`，
会话就永远达不到空闲条件。

`_lastIdleTime` 只在 `opHandleSet` 为空时才更新——会话名下还有活动操作时，
它就不算空闲。

### 5.4 引擎自终止

最后是引擎自己退。这一段代码住在**引擎侧**的 Kyuubi Server 里：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala
private[kyuubi] def startTerminatingChecker(stop: () => Unit): Unit = if (!isServer) {
  _latestLogoutTime = System.currentTimeMillis()
  val interval = conf.get(ENGINE_CHECK_INTERVAL)
  val idleTimeout = conf.get(ENGINE_IDLE_TIMEOUT)
  if (idleTimeout > 0) {
    val checkTask = new Runnable {
      override def run(): Unit = {
        if (!shutdown) {
          if (System.currentTimeMillis() - latestLogoutTime > idleTimeout &&
            getActiveUserSessionCount <= 0) {
            info(s"Idled for more than $idleTimeout ms, terminating")
            stop()
          } else if (isEngineContextStopped) {
            error(s"Engine's SparkContext is stopped, terminating")
            stop()
          }
        }
      }
    }
    ...
  }
}
```

`if (!isServer)` 这个条件是关键：**这段逻辑只在引擎侧执行，Kyuubi Server 上不跑。**

01 篇说过「引擎侧跑的也是一个 Kyuubi Server」。这一段就是那句话的具体兑现：
引擎侧的 Kyuubi Server 用同一套 `SessionManager` 代码，但 `isServer` 是 `false`，
于是它多了一项职责——盯着自己有没有人用，没人用就把自己停掉。

默认 `kyuubi.session.engine.idle.timeout` 是 30 分钟，0 或负数表示不自终止。

`isEngineContextStopped` 是给 Spark 引擎留的钩子。引擎进程还在，但底下的
`SparkContext` 已经停了，这时候继续挂着只是浪费资源，主动退出。

## 六、并发模型

### 6.1 线程都在哪儿

把前面的线程摆到一起看。

```mermaid
flowchart TB
    subgraph Server["Kyuubi Server 进程"]
        direction LR
        subgraph RPC["Thrift RPC 线程 每个连接一个"]
            direction TB
            R1["OpenSession"]
            R2["ExecuteStatement"]
            R3["FetchResults"]
            R4["Cancel / Close"]
        end
        subgraph Exec["exec-pool 线程 每个 Operation 一个"]
            direction TB
            E1["LaunchEngine<br/>与引擎握手"]
            E2["ExecuteStatement<br/>轮询引擎状态"]
            E3["ExecutedCommandExec<br/>在服务端跑 SET"]
        end
        subgraph Timers["定时线程"]
            direction TB
            T1["session-check<br/>每 5 分钟巡检会话"]
            T2["operation-timeout 调度池<br/>到点中断语句"]
        end
    end
    subgraph Engine["引擎进程 引擎侧也是一个 Kyuubi Server"]
        direction TB
        K1["Kyuubi Server 前端"]
        K2["引擎执行线程"]
    end
    RPC -->|"提交后台任务, 立刻返回句柄"| Exec
    Timers -.->|"巡检会话与操作"| RPC
    Timers -.->|"语句超时"| Exec
    Exec -->|"Thrift 阻塞调用"| K1
    RPC -->|"取结果也是直接调引擎"| K1
    K1 --> K2
```

三类线程，职责分得很干净：

| 线程 | 谁在用 | 干什么 | 会不会阻塞 |
|---|---|---|---|
| Thrift RPC 线程 | 每个客户端连接一个 | 处理 OpenSession / ExecuteStatement / FetchResults / Cancel / Close | 会，但只阻塞在同步等待和引擎 RPC 上 |
| `exec-pool` 线程 | 每个 Operation 一个 | 跑 Operation 的后台逻辑：握手、轮询、执行服务端命令 | 会，轮询会一直转 |
| 定时线程 | 全局 | 会话空闲巡检、语句超时调度 | 不会 |

`exec-pool` 的线程名是 `KyuubiSessionManager-exec-pool`
（引擎侧 Spark 是 `SparkSQLSessionManager-exec-pool`），
大小由 `kyuubi.backend.server.exec.pool.size` 控制，默认 100。池子满了，新提交的操作会被拒绝——
`ExecuteStatement` 里那个 `onError("submitting query in background, query rejected")`
就是接这个的。

### 6.2 谁在等谁

把等待关系理一遍，这张表是排查卡顿的起点：

| 等待方 | 等谁 | 等多久 | 解除条件 |
|---|---|---|---|
| 客户端 | Kyuubi Server | 取决于同步还是异步 | 拿到 handle 或拿到结果 |
| RPC 线程 | 引擎 | 一次 RPC 的时间 | 引擎返回 |
| RPC 线程 | 引擎启动 | 到引擎握手完成 | `launchEngineOp` 结束 |
| RPC 线程（同步模式） | 后台线程 | 语句跑完 | `getBackgroundHandle.get()` 返回 |
| 后台线程 | 引擎 | 轮询周期 | 引擎返回终态 |
| 后台线程 | 语句超时 | `queryTimeout` | 定时任务触发后中断线程 |

有一条链要特别注意：

**RPC 线程 → 引擎启动 → 后台线程**。

`waitForEngineLaunched` 里的 `op.getBackgroundHandle.get()` 让 RPC 线程等在
后台线程上，而后台线程正在跟引擎握手。握手要多久（Spark 引擎通常几十秒），
客户端的第一条语句就等多久。

同步模式下还有一条：**RPC 线程 → 后台线程 → 引擎**。
后台线程轮询引擎，RPC 线程等后台线程。三层叠起来。

### 6.3 几个能直接用的观察

- **建连快不等于马上能干活。** `OpenSession` 默认不等待引擎启动，
  成本被推到了第一条语句上。要在连接时就把引擎拉热，把
  `kyuubi.session.engine.launch.async` 设成 `false`。
- **客户端拿到 handle 只说明 Operation 建好了，不说明引擎在跑。**
  引擎启动那个 Operation 有自己的 handle，服务端通过 `OpenSession` 的响应
  把它交给了客户端。
- **查引擎启动进度要用 launch handle，不是 session handle。**
  session handle 下看到的是各个语句操作的状态。
- **结果取早了会报错，不会等。** `getNextRowSetInternal` 里那句
  `assertState(OperationState.FINISHED)` 是硬的。
- **日志目录会先被创建，再被登记进过期服务。** 顺序反了的话，
  Kyuubi Server 重启会清掉还没写完的操作日志。

## 源码坐标

这一篇涉及的类，路径相对 Kyuubi 仓库根目录，版本 `v1.12.0`。

| 环节 | 关键类 | 路径 |
|---|---|---|
| 协议入口 | `KyuubiTBinaryFrontendService` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/` |
| 会话管理 | `SessionManager`、`KyuubiSessionManager` | `kyuubi-common/src/main/scala/org/apache/kyuubi/session/`、`kyuubi-server/src/main/scala/org/apache/kyuubi/session/` |
| 会话实现 | `AbstractSession`、`KyuubiSessionImpl` | `kyuubi-common/src/main/scala/org/apache/kyuubi/session/`、`kyuubi-server/src/main/scala/org/apache/kyuubi/session/` |
| 引擎启动 | `LaunchEngine`、`KyuubiApplicationOperation` | `kyuubi-server/src/main/scala/org/apache/kyuubi/operation/` |
| 语句执行 | `ExecuteStatement`、`ExecutedCommandExec` | `kyuubi-server/src/main/scala/org/apache/kyuubi/operation/` |
| 操作基类 | `AbstractOperation`、`KyuubiOperation` | `kyuubi-common/src/main/scala/org/apache/kyuubi/operation/`、`kyuubi-server/src/main/scala/org/apache/kyuubi/operation/` |
| 操作管理 | `OperationManager`、`KyuubiOperationManager` | `kyuubi-common/src/main/scala/org/apache/kyuubi/operation/`、`kyuubi-server/src/main/scala/org/apache/kyuubi/operation/` |
| 状态机 | `OperationState` | `kyuubi-common/src/main/scala/org/apache/kyuubi/operation/OperationState.scala` |
| 结果游标 | `FetchIterator` | `kyuubi-common/src/main/scala/org/apache/kyuubi/operation/FetchIterator.scala` |
| 引擎客户端 | `KyuubiSyncThriftClient` | `kyuubi-server/src/main/scala/org/apache/kyuubi/client/` |
| 引擎引用 | `EngineRef` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/` |
| 配置项 | `KyuubiConf`、`KyuubiReservedKeys` | `kyuubi-common/src/main/scala/org/apache/kyuubi/config/` |

> **一句话总结**：Kyuubi Server 自己不执行 SQL，它只是把「等引擎」和「等语句」
> 这两段等待拆到不同的线程上，再用一个统一的状态机把结果收敛回来——
> 引擎启动是一个 Operation，语句执行也是一个 Operation，
> 四个计时器各自盯着自己那一段。

如果只能带走五句话：

1. **`OpenSession` 默认不等引擎。** `kyuubi.session.engine.launch.async` 默认为 `true`，
   响应先回客户端，引擎在后台握手，成本被推到了第一条语句上。
2. **引擎启动是一个 Operation 对象。** `launchEngineOp` 在 `KyuubiSessionImpl` 的
   构造函数里就建好了，客户端拿到的 guid/secret 就是它的句柄。
3. **引擎侧永远是异步执行。** Thrift 没有心跳，同步模式分不清「长查询」和「引擎崩了」，
   所以 `client.executeStatement(..., true, ...)` 里那个 `true` 是写死的。
4. **同步是 Kyuubi Server 自己实现的。** 客户端要同步，Kyuubi Server 照样异步提交给引擎，
   然后在自己的后台线程上轮询，最后把这次 RPC 阻塞住。
5. **四个计时器各管一段。** 语句超时由 `operation-timeout` 调度池触发并中断后台线程；
   操作空闲超时在会话巡检里清理；引擎空闲自终止跑在**引擎侧**的 Kyuubi Server 上。

## 参考资料

- [Apache Kyuubi 官方文档（v1.12.0）](https://kyuubi.readthedocs.io/en/v1.12.0/)
- [Kyuubi 配置项手册](https://kyuubi.readthedocs.io/en/v1.12.0/configuration/settings.html)
- 源码：`apache/kyuubi` 仓库 `v1.12.0`（commit `bca17a7b`）
- 系列上一篇：[Kyuubi 全景：一个多租户 SQL 网关的内部结构](/posts/2026/12/4c82619a/)

