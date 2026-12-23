# Kyuubi 源码分析 07：Spark Engine 内部


<!--more-->

前六篇的视角都在 Kyuubi Server 这一侧：谁启动了引擎、引擎注册到哪、引擎怎么共享、
引擎什么时候死。引擎进程本身始终隔着一层玻璃。

这一篇把玻璃擦掉，进到 `kyuubi-spark-sql-engine` 这个模块里看四件事：

**引擎进程里装了什么。** 它同时是一个 Spark 应用（有自己的 `SparkContext`）
和一个精简版的 Kyuubi Server（有自己的 Thrift 前端、会话管理、操作管理）。
两个身份共处一个 JVM，这个安排决定了后面所有的行为。

**一条 SQL 在里面怎么跑。** 从 Kyuubi Server 转过来的 `ExecuteStatement` 请求，
怎么变成 `spark.sql(...)`，怎么变成 Spark 的 job，又怎么把结果变回客户端吃得下的行。

**会话与 SparkSession 怎么对应。** 这是隔离能不能真正落地的地方，
也是「两个用户连同一个引擎，为什么临时视图互相看不见」这种问题的答案所在。

**operation 之间是并发还是串行。** 答案不是「并发」两个字就完了：
Kyuubi 放开、Spark 排队、会话状态共享，三层叠在一起才是实际行为。

本文的源码基线是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），
下文所有类名与文件路径都对应这个版本。

| 层次 | 回答的问题 | 核心标识 | 本文对应章节 |
|---|---|---|---|
| 进程装配 | 引擎进程由谁组成 | `Serverable`、`SparkSQLEngine` | 第一章 |
| 启动 | 引擎怎么从命令行变成服务 | `SparkSQLEngine.main` | 第二章 |
| 会话 | 一个连接对应几个 SparkSession | `SparkSQLSessionManager` | 第三章 |
| 执行 | 一条 SQL 怎么跑起来 | `ExecuteStatement` | 第四章 |
| 并发 | operation 之间并发还是串行 | `SessionManager.execPool`、`KyuubiStatement` | 第五章 |
| 编码 | 结果怎么送回客户端 | `SparkTRowSetGenerator` | 第六章 |
| 观测 | 进度、事件、UI 从哪来 | `SparkProgressMonitor` | 第七章 |

## 一、一个进程，两副面孔

引擎进程的核心类只有几行，但这几行把两种身份钉在了一起：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/
// SparkSQLEngine.scala
case class SparkSQLEngine(spark: SparkSession) extends Serverable("SparkSQLEngine") {

  override val backendService = new SparkSQLBackendService(spark)
  override val frontendServices = Seq(new SparkTBinaryFrontendService(this))
}
```

`Serverable` 是 Kyuubi 服务框架的装配基类，一个可服务对象由三部分组成：

| 部分 | 职责 | 引擎侧的实现 |
|---|---|---|
| frontend service | 对外暴露协议端点 | `SparkTBinaryFrontendService` |
| backend service | 管会话与操作 | `SparkSQLBackendService` |
| discovery service | 把自己在服务发现里登记出来 | `EngineServiceDiscovery` |

和 Kyuubi Server 对比，差别很明显：Server 挂四种前端协议
（Thrift Binary、Thrift HTTP、REST、Trino），引擎只挂一种——
Thrift Binary。原因是双边的定位不同：**用户连的是 Server，
Server 连引擎走的是 Kyuubi 自己的 Thrift 协议**。
引擎不需要 REST，不需要 Trino 协议，它只需要一个能让 Server 说话的端口。

```mermaid
flowchart TB
    subgraph EP["引擎进程（一个 JVM）"]
        SSE["SparkSQLEngine<br/>Serverable"]
        subgraph SVC["Kyuubi 服务框架"]
            FE["SparkTBinaryFrontendService<br/>Thrift Binary"]
            BE["SparkSQLBackendService<br/>会话与操作管理"]
            DS["EngineServiceDiscovery<br/>注册到 ZK / etcd"]
        end
        SSE --> FE
        SSE --> BE
        FE --> DS
        subgraph SP["Spark 运行时"]
            SC["SparkContext"]
            SS["SparkSession"]
            SC --> SS
        end
        BE --> SS
    end
    KS["Kyuubi Server"] -->|"Thrift：ExecuteStatement"| FE
    KS -->|"服务发现：查引擎地址"| DS
```

图里最值得看的是最左边那条线：**Kyuubi Server 在引擎面前是客户端**。
引擎对外暴露的 Thrift 端口，等于一个只给 Kyuubi 用的服务端口，
和 HiveServer2 对外暴露给 BI 工具的那个端口，性质上不是一回事。

服务发现那一块在 04 篇讲过，这里只补一句引擎侧的落点：
`SparkTBinaryFrontendService` 覆写了 `discoveryService`，
当 HA 层支持服务发现时，它会挂一个 `EngineServiceDiscovery` 上去，
引擎启动后把自己登记进 ZK（或 etcd）里的引擎空间。

## 二、引擎是怎么起来的

引擎由 Kyuubi Server 用 `spark-submit` 拉起，主类是
`org.apache.kyuubi.engine.spark.SparkSQLEngine`。命令行怎么拼是 05 篇的内容，
这里从进程内部往下看。

```mermaid
sequenceDiagram
    participant KS as Kyuubi Server
    participant SS as spark-submit
    participant SE as SparkSQLEngine
    participant SC as SparkContext
    participant ZK as ZooKeeper
    KS->>SS: 拉起引擎（拼 spark-submit 命令行）
    SS->>SE: 启动 JVM，进入 main()
    SE->>SE: setupConf() 改写 Spark 配置
    SE->>SC: createSpark() 建 SparkSession
    SE->>SE: 执行引擎级与会话级初始化 SQL
    SE->>ZK: 注册到引擎空间
    KS->>SE: Thrift OpenSession
    SE-->>KS: 返回 engineId 与 engineUrl
```

### 2.1 两个超时，一个量提交，一个量启动

`SparkSQLEngine.main` 的第一件事是算时间：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/
// SparkSQLEngine.scala
val submitTime = kyuubiConf.getOption(KYUUBI_ENGINE_SUBMIT_TIME_KEY) match {
  case Some(t) => t.toLong
  case _ => startedTime
}
val initTimeout = kyuubiConf.get(ENGINE_INIT_TIMEOUT)
val totalInitTime = startedTime - submitTime
if (totalInitTime > initTimeout) {
  throw new KyuubiException(s"The total engine initialization time ($totalInitTime ms)" +
    s" exceeds ${ENGINE_INIT_TIMEOUT.key} ($initTimeout ms)," +
    s" and submitted at $submitTime.")
}
```

`KYUUBI_ENGINE_SUBMIT_TIME_KEY` 是 Server 侧写进配置里的提交时刻。
这个口径算的是「从 Server 决定启动这个引擎，到引擎进程跑起来」的总时长，
默认上限 `kyuubi.session.engine.initialize.timeout` 是 180 秒。
注意它把 `spark-submit` 拉起进程的时间也算进去了——
集群资源紧张、镜像拉取慢的那段时间，都记在这 180 秒里。

进程内部还有一个独立的计时器，口径不同：

```scala
private def startInitTimeoutChecker(startTime: Long, timeout: Long): Unit = {
  val mainThread = Thread.currentThread()
  val checker = new Thread(
    () => {
      while (System.currentTimeMillis() - startTime < timeout && !sparkSessionCreated.get()) {
        Thread.sleep(500)
      }
      if (!sparkSessionCreated.get()) {
        mainThread.interrupt()
      }
    },
    "CreateSparkTimeoutChecker")
  checker.setDaemon(true)
  checker.start()
}
```

这个守护线程每 500 毫秒问一次「`SparkSession` 建出来没有」。
建出来了就什么也不做；没建出来就 `interrupt` 主线程，
主线程随后抛出 `InterruptedException`，错误信息里明写「可能是 `createSpark` 超时」。
这个线程只管 `createSpark` 这一段，默认也是 180 秒，
但计时起点是引擎进程自己的启动时刻。

两个计时器看起来重复，其实保护的东西不一样：一个防「集群太慢，引擎迟迟起不来」，
一个防「`SparkSession` 创建卡死，进程既不报错也不退出」。

### 2.2 setupConf：引擎改写自己的 Spark 配置

`setupConf` 在 `SparkSQLEngine` 这个 object 初始化时执行，
也就是在任何 session 之前，引擎先按自己的需要改一遍 Spark 配置。
这一段做的事情有点杂，但每一条都有理由：

| 配置 | 引擎改了什么 | 为什么 |
|---|---|---|
| `spark.master` | 默认 `local` | 真正的主地址由 Server 侧以 `--conf spark.master=...` 传进来 |
| `spark.app.name` | 兜底成 `kyuubi_<user>_spark_<时间戳>` | Server 侧一般已经设过 `kyuubi_<共享级别>_spark_<用户>_...`，这里只是保底 |
| `spark.sql.catalogImplementation` | 有 Hive 类就是 `hive`，否则 `in-memory` | 引擎包里带不带 Hive 决定默认 catalog |
| `spark.ui.port` | 非 K8s 集群模式下设为 `0` | 随机端口，避免同一台机器上多个引擎撞端口 |
| `spark.driver.host` | 非 K8s 集群模式下设成本机 IP | 集群模式下 Pod 名解析不了 |
| `spark.redaction.regex` | 追加 `zookeeper.auth.digest` | 日志脱敏别把 ZK 摘要漏出去 |

还有两条转换规则值得单独说。

**第一条是配置前缀的翻译。** 引擎把 SparkConf 里所有 `spark.kyuubi.` 开头的键
翻译成 Kyuubi 的配置：

```scala
val sparkToKyuubiPrefix = "spark.kyuubi."
_sparkConf.getAllWithPrefix(sparkToKyuubiPrefix).foreach { case (k, v) =>
  kyuubiConf.set(s"kyuubi.$k", v)
}
```

这意味着 `spark-submit` 传进来的 `spark.kyuubi.xxx` 会变成引擎内部的 `kyuubi.xxx`。
用户想改引擎行为，在 Spark 配置里写 `spark.kyuubi.operation.result.max.rows` 即可。

**第二条是 Thrift 端口默认随机。** `FRONTEND_THRIFT_BINARY_BIND_PORT` 默认设成 `0`，
端口由操作系统分配。为什么不固定？因为一个引擎进程只需要一个 Thrift 端口，
而机器上可能同时跑着好几个引擎，固定端口必然撞车。

另外，K8s 上有个容易被忽略的细节——executor 的 Pod 名前缀有 253 字符的硬限制，
而引擎默认的 app name 里带着用户和时间戳，很容易撞上：

```scala
@VisibleForTesting
def generateExecutorPodNamePrefixForK8s(
    userName: String,
    namespace: String = KUBERNETES_NAMESPACE.defaultValStr): String = {
  val resolvedUserName =
    userName.trim.toLowerCase(Locale.ROOT)
      .replaceAll("[^a-z0-9\\-]", "-")
      .replaceAll("-+", "-")
      .replaceAll("^-", "")
  val podNamePrefixWithUser = s"kyuubi-$resolvedUserName-${Instant.now().toEpochMilli}"
  if (podNamePrefixWithUser.length <= executorPodNamePrefixMaxLength(namespace)) {
    podNamePrefixWithUser
  } else {
    s"kyuubi-${UUID.randomUUID()}"
  }
}
```

超长就退化成随机 UUID。用户名字越长、越特殊，越容易走到这条兜底路径。

### 2.3 createSpark：凭据、初始化 SQL、引擎地址

`createSpark` 是引擎启动路径上最需要小心的一段，顺序不能乱：

```scala
def createSpark(): SparkSession = {
  val engineCredentials = kyuubiConf.getOption(KyuubiReservedKeys.KYUUBI_ENGINE_CREDENTIALS_KEY)
  kyuubiConf.unset(KyuubiReservedKeys.KYUUBI_ENGINE_CREDENTIALS_KEY)
  _sparkConf.set(s"spark.${KyuubiReservedKeys.KYUUBI_ENGINE_CREDENTIALS_KEY}", "")

  val session = SparkSession.builder.config(_sparkConf).getOrCreate

  engineCredentials.filter(_.nonEmpty).foreach { credentials =>
    SparkTBinaryFrontendService.renewDelegationToken(session.sparkContext, credentials)
  }

  KyuubiSparkUtil.initializeSparkSession(
    session,
    kyuubiConf.get(ENGINE_SPARK_INITIALIZE_SQL) ++ kyuubiConf.get(
      ENGINE_SESSION_SPARK_INITIALIZE_SQL))
  session.sparkContext.setLocalProperty(KYUUBI_ENGINE_URL, KyuubiSparkUtil.engineUrl)
  session
}
```

三步各管一件事：

**凭据先取出来再 unset。** Hadoop  delegation token 是从 Server 侧传过来的，
编码在配置项里。引擎把它从配置中摘掉、塞进 SparkConf 的对应键，
然后调 `renewDelegationToken` 注入 `SparkContext`。
先 unset 再操作，是为了让这个 token 不留在会打印配置的日志里。

**初始化 SQL 执行两批。** `ENGINE_SPARK_INITIALIZE_SQL` 是引擎级的，
`ENGINE_SESSION_SPARK_INITIALIZE_SQL` 是会话级的，两者拼在一起执行。
前者适合放建 UDF、设默认参数这类跟具体用户无关的语句；
后者适合放按用户组定制的东西。

**引擎地址写进 local property。** `KYUUBI_ENGINE_URL` 会被挂到 SparkContext 上，
之后 `engine_url()` 这个 UDF 就是从这儿取值（见 3.3）。

### 2.4 启动完成后，引擎开始自顾自

`startEngine` 里除了装配服务，还挂了三样东西：

```scala
override def start(): Unit = {
  super.start()
  backendService.sessionManager.startTerminatingChecker(() => {
    currentEngine.get.stop()
  })
  startLifetimeTerminatingChecker(() => {
    currentEngine.get.stop()
  })
  val maxInitTimeout = conf.get(ENGINE_SPARK_MAX_INITIAL_WAIT)
  if (conf.get(ENGINE_SHARE_LEVEL) == ShareLevel.CONNECTION.toString &&
    maxInitTimeout > 0) {
    startFastFailChecker(maxInitTimeout)
  }
}
```

三个退出检查器：

| 检查器 | 触发条件 | 默认值 |
|---|---|---|
| session manager 的 terminating checker | 引擎空闲且无活跃会话 | 30 分钟 |
| lifetime checker | 引擎存活超过上限 | `kyuubi.session.engine.spark.max.lifetime`，默认 0，即不自杀 |
| fast fail checker | `CONNECTION` 共享级别下，超过等待窗口仍无初始连接 | 60 秒 |

这三条在 06 篇里展开过，这里只补引擎侧的视角：它们全都跑在引擎进程内，
Server 侧对引擎的生死没有投票权。Server 唯一能做的是从服务发现里
把引擎摘掉——但引擎注销自己时用的是 `gracefulStop`，
它会先注销、等会话跑完、再退出：

```scala
def gracefulStop(): Unit = if (gracefulStopDeregistered.compareAndSet(false, true)) {
  val stopTask: Runnable = () => {
    if (!shutdown.get) {
      info(s"Spark engine is de-registering from engine discovery space.")
      frontendServices.flatMap(_.discoveryService).foreach(_.stop())
      while (backendService.sessionManager.getActiveUserSessionCount > 0) {
        Thread.sleep(TimeUnit.SECONDS.toMillis(10))
      }
      info(s"Spark engine has no open session now, terminating.")
      stop()
    }
  }
  ...
}
```

注意它是每 10 秒轮询一次会话数，不是事件驱动的。
一个长查询挂在引擎上，引擎就会一直等下去。

## 三、会话与 SparkSession 的映射

这一章讲的是隔离怎么落地。
Kyuubi 的 **Session** 是协议层的概念（一次连接），
Spark 的 **SparkSession** 是运行时的概念（一个 SQL 上下文，
带临时视图、函数注册表、SQL 配置、当前库）。
两者**不是一一对应**。

决定映射关系的有两个开关：
`ENGINE_SINGLE_SPARK_SESSION`（`kyuubi.engine.single.spark.session`）
和 `ENGINE_USER_ISOLATED_SPARK_SESSION`（`kyuubi.engine.user.isolated.spark.session`），
再加上引擎的 ShareLevel。

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/session/
// SparkSQLSessionManager.scala
private def getOrNewSparkSession(user: String, sessionConf: Map[String, String]): SparkSession = {
  if (singleSparkSession) {
    spark
  } else {
    shareLevel match {
      // it's unnecessary to create a new spark session in connection share level
      // since the session is only one
      case CONNECTION => spark
      case USER => newSparkSession(spark, sessionConf)
      case GROUP | SERVER if userIsolatedSparkSession => newSparkSession(spark, sessionConf)
      case GROUP | SERVER =>
        userIsolatedCacheLock.synchronized {
          if (userIsolatedCache.containsKey(user)) {
            val (count, _) = userIsolatedCacheCount.get(user)
            userIsolatedCacheCount.put(user, (count + 1, System.currentTimeMillis()))
            userIsolatedCache.get(user)
          } else {
            userIsolatedCacheCount.put(user, (1, System.currentTimeMillis()))
            val newSession = newSparkSession(spark, sessionConf)
            userIsolatedCache.put(user, newSession)
            newSession
          }
        }
    }
  }
}
```

整理成表：

| `single.spark.session` | ShareLevel | `user.isolated.spark.session` | 一个 Kyuubi 连接拿到什么 |
|---|---|---|---|
| `true` | 任意 | 任意 | 全部连接共用引擎启动时那一个 `SparkSession` |
| `false` | `CONNECTION` | 任意 | 同上（这个级别本来只有一个会话） |
| `false` | `USER` | 任意 | 新建一个独立的 `SparkSession` |
| `false` | `GROUP` / `SERVER` | `true` | 新建一个独立的 `SparkSession` |
| `false` | `GROUP` / `SERVER` | `false` | 按用户缓存，同一用户的连接共享一个 |

这张表解释了几个常见困惑：

**「为什么我建了临时视图，别的连接看不见？」**
默认配置下（`single=false`、`user.isolated=true`）每个连接一个独立 `SparkSession`，
临时视图自然隔离。反过来，如果把 `kyuubi.engine.single.spark.session` 设成 `true`，
所有连接共享同一个上下文，谁建的临时视图谁都能看到。

**「同一个用户的两个连接，能不能共享会话省点资源？」**
在 `GROUP` / `SERVER` 共享级别下把 `user.isolated.spark.session` 设成 `false`，
同一个用户的连接会复用缓存里的 `SparkSession`。

**「不同用户之间会不会串？」**
不会。缓存是以 user 为键的，不同用户拿到的是不同的 `SparkSession`。
这就是这个配置名字里 `user isolated` 的含义——
隔离的粒度是用户，不是连接。

### 3.1 缓存的引用计数与回收

走缓存分支时，引擎维护两张表：`userIsolatedCache` 存会话对象，
`userIsolatedCacheCount` 存 `(引用计数, 最后访问时间)`。
每分配一个会话计数加一，会话关闭计数减一，归零之后等待超时才回收：

```scala
private def startUserIsolatedCacheChecker(): Unit = {
  if (!userIsolatedSparkSession) {
    userIsolatedSparkSessionThread =
      Some(ThreadUtils.newDaemonSingleThreadScheduledExecutor("user-isolated-cache-checker"))
    userIsolatedSparkSessionThread.foreach { thread =>
      scheduleTolerableRunnableWithFixedDelay(
        thread,
        () => {
          userIsolatedCacheLock.synchronized {
            val iter = userIsolatedCacheCount.entrySet().iterator()
            while (iter.hasNext) {
              val kv = iter.next()
              if (kv.getValue._1 == 0 &&
                kv.getValue._2 + userIsolatedIdleTimeout < System.currentTimeMillis()) {
                userIsolatedCache.remove(kv.getKey)
                iter.remove()
              }
            }
          }
        },
        userIsolatedIdleInterval,
        userIsolatedIdleInterval,
        TimeUnit.MILLISECONDS)
    }
  }
}
```

两个默认值要记住：
`kyuubi.engine.user.isolated.spark.session.idle.timeout` 是 6 小时，
`...idle.interval` 是 1 分钟，也就是检查器每分钟跑一次。
一个用户断开连接后，他那份 `SparkSession` 最长还会占着位置 6 小时。
这个「占着」指的是缓存里还留着引用，不是资源被独占——
`SparkSession.newSession()` 出来的会话共享同一个 `SparkContext` 和 executor，
闲置时并不额外吃集群资源，但会一直占着 driver 侧的会话状态。

注意回收条件里的 `_1 == 0`：引用计数必须归零。
只要还有一个连接开着，这份会话就一直留在缓存里。

### 3.2 会话打开时做了什么

`SparkSessionImpl.open` 分三段处理配置：

```scala
override def open(): Unit = {
  val (useCatalogAndDatabaseConf, otherConf) = normalizedConf.partition { case (k, _) =>
    Array(USE_CATALOG, USE_DATABASE).contains(k)
  }

  useCatalogAndDatabaseConf.get(USE_CATALOG).foreach { catalog =>
    try {
      SparkCatalogUtils.setCurrentCatalog(spark, catalog)
    } catch {
      case e if e.getMessage.contains("Cannot find catalog plugin class for catalog") =>
        warn(e.getMessage())
    }
  }
  ...
  otherConf.foreach {
    case (key, value) => setModifiableConfig(key, value)
  }
  KDFRegistry.registerAll(spark)
  EventBus.post(sessionEvent)
  super.open()
}
```

`use:catalog` 和 `use:database` 走专门路径，因为它们不是普通配置，
要调 Spark 的 catalog 与 namespace API。其余配置逐条 `spark.conf.set`，
遇到 `AnalysisException` 只警告不报错——**一个改不掉的配置不该让连接失败**。

会话关闭时做的事情正好对称：

```scala
override def close(): Unit = {
  ...
  super.close()
  spark.sessionState.catalog.getTempViewNames().foreach(spark.catalog.uncacheTable)
  sessionManager.operationManager.asInstanceOf[SparkSQLOperationManager].closeILoop(handle)
  sessionManager.operationManager.asInstanceOf[SparkSQLOperationManager].closePythonProcess(
    handle)
}
```

清临时视图、关 Scala REPL、关 Python worker。
最后两项容易漏：如果不关，一个会话留下的 REPL 解释器和 Python 进程会一直挂在引擎里。

### 3.3 引擎自带的 UDF

`KDFRegistry` 在会话打开时注册一批 Kyuubi 定义的 UDF：

| UDF | 返回什么 |
|---|---|
| `kyuubi_version()` | Kyuubi 版本 |
| `engine_name()` | 引擎的 Spark application name |
| `engine_id()` | 引擎的 Spark application id |
| `system_user()` | 运行引擎的操作系统用户 |
| `session_user()` | 发起这条语句的连接用户 |
| `engine_url()` | 引擎的 Web UI 地址 |

`session_user` 的取法值得看一眼：

```scala
val session_user: KyuubiDefinedFunction = create(
  "session_user",
  udf { () =>
    Option(TaskContext.get()).map(_.getLocalProperty(KYUUBI_SESSION_USER_KEY))
      .getOrElse(throw new RuntimeException("Unable to get session_user"))
  },
  ...)
```

它不是从 `UserGroupInformation` 拿的，而是从 task 的 local property 里读的。
这个 local property 是 4.2 节要讲的 `withLocalProperties` 铺进去的。
`system_user` 才是引擎进程本身的 OS 用户。
这两个经常被搞混：一个说「这条语句是谁发的」，一个说「引擎是谁跑起来的」。

另外，Spark 4.0 自带了 `session_user`（SPARK-44860），
注册时 Kyuubi 会主动跳过自己的同名 UDF，免得覆盖内置实现：

```scala
def registerAll(spark: SparkSession): Unit = {
  for (func <- registeredFunctions) {
    if (func.name == "session_user" && SPARK_ENGINE_RUNTIME_VERSION >= "4.0") {
      // skip
    } else {
      spark.udf.register(func.name, func.udf)
    }
  }
}
```

## 四、一条 SQL 的完整旅程

一条 `SELECT` 从 Server 转到引擎之后，要穿过三道门：
操作分派、执行上下文、结果收集。

```mermaid
sequenceDiagram
    participant C as JDBC 客户端
    participant KS as Kyuubi Server
    participant E as 引擎 execPool 线程
    participant S as SparkSession
    participant X as Executor
    C->>KS: ExecuteStatement
    KS->>E: Thrift ExecuteStatement（runAsync 固定 true）
    E-->>KS: 立刻返回 operation handle
    KS-->>C: 返回 handle，客户端转入轮询
    E->>S: spark.sql(statement)
    S->>X: 提交 Spark job
    X-->>S: 结果分区
    S-->>E: collect 或 toLocalIterator
    loop 客户端取结果
        C->>KS: FetchResults
        KS->>E: FetchResults
        E-->>KS: TRowSet
        KS-->>C: TRowSet
    end
```

### 4.1 分派：SQL、Scala、Python，还有 plan only

引擎收到 `ExecuteStatement` 后，先看语言，再看模式：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/
// SparkSQLOperationManager.scala
val lang = OperationLanguages(confOverlay.getOrElse(
  OPERATION_LANGUAGE.key,
  spark.conf.get(OPERATION_LANGUAGE.key, operationLanguageDefault)))
val operation =
  lang match {
    case OperationLanguages.SQL =>
      val mode = PlanOnlyMode.fromString(spark.conf.get(
        OPERATION_PLAN_ONLY_MODE.key,
        planOnlyModeDefault))
      spark.conf.set(OPERATION_PLAN_ONLY_MODE.key, mode.name)
      mode match {
        case NoneMode =>
          val resultFormat = spark.conf.get(OPERATION_RESULT_FORMAT.key, "thrift")
          resultFormat.toLowerCase match {
            case "arrow" =>
              new ArrowBasedExecuteStatement(...)
            case _ =>
              new ExecuteStatement(...)
          }
        case mode =>
          new PlanOnlyStatement(session, statement, mode, opHandle)
      }
    case OperationLanguages.SCALA =>
      val repl = sessionToRepl.getOrElseUpdate(session.handle, KyuubiSparkILoop(spark))
      new ExecuteScala(session, repl, statement, runAsync, queryTimeout, opHandle)
    case OperationLanguages.PYTHON =>
      ...
  }
```

三条分支各自对应一类客户端：

| 语言 | 执行载体 | 生命周期 |
|---|---|---|
| SQL | `ExecuteStatement`（默认）或 `ArrowBasedExecuteStatement` | 每次语句一个 operation |
| Scala | `KyuubiSparkILoop`，即 `SparkILoop` | 按会话缓存，退出才关 |
| Python | `SessionPythonWorker`，走 Py4J Gateway | 按会话缓存，退出才关 |

Scala 和 Python 都是按会话维度缓存的（`sessionToRepl`、`sessionToPythonProcess`
两张 `ConcurrentHashMap`），所以解释器里的变量能跨语句存活。
这也是为什么会话关闭时必须显式清理它们。

SQL 这边还有一个特殊模式：`kyuubi.operation.plan.only.mode`。
取值可以是 `parse`、`analyze`、`optimize`、`optimize_with_stats`、`physical`、
`execution`、`lineage`、`none`。除了 `none` 之外，语句只走分析优化、不真正执行：

```scala
override protected def runInternal(): Unit =
  try {
    withLocalProperties {
      SQLConf.withExistingConf(spark.sessionState.conf) {
        val parsed = spark.sessionState.sqlParser.parsePlan(statement)
        parsed match {
          case cmd if planExcludes.contains(cmd.getClass.getSimpleName) =>
            result = spark.sql(statement)
            iter = new ArrayFetchIterator(result.collect())
          case plan => style match {
              case PlainStyle => explainWithPlainStyle(plan)
              case JsonStyle => explainWithJsonStyle(plan)
              ...
          }
        }
      }
    }
  } catch {
    onError()
  }
```

`planExcludes` 是个逃生舱：某些命令（`SHOW TABLES` 之类）没法只解析不执行，
把它们列进 `kyuubi.operation.plan.only.excludes` 就能让它们照常跑。

### 4.2 withLocalProperties：把「谁在跑」写进 Spark

Spark 本身是单租户的，
所有查询共享一个 `SparkContext`；Kyuubi 要把它变成多租户，
靠的就是在每条语句执行期间往 Spark 的线程上下文里铺一层属性：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/
// SparkOperation.scala
protected def withLocalProperties[T](f: => T): T = {
  SparkSQLExecutionHelper.withSQLConfPropagated(spark) {
    val originalSession = SparkSession.getActiveSession
    try {
      SparkSession.setActiveSession(spark)
      spark.sparkContext.setJobGroup(statementId, redactedStatement, forceCancel)
      spark.sparkContext.setLocalProperty(KYUUBI_SESSION_USER_KEY, session.user)
      spark.sparkContext.setLocalProperty(KYUUBI_STATEMENT_ID_KEY, statementId)
      // Set the session (proxy) user as the current user so that Spark built-in functions
      // current_user() (SPARK-21957, 3.2.0), session_user() (SPARK-44860, 4.0.0) and user
      // return it instead of the engine user.
      CURRENT_USER.set(session.user)
      schedulerPool match {
        case Some(pool) =>
          spark.sparkContext.setLocalProperty(SPARK_SCHEDULER_POOL_KEY, pool)
        case None =>
      }
      if (isSessionUserSignEnabled) {
        setSessionUserSign()
      }
      f
    } finally {
      spark.sparkContext.setLocalProperty(SPARK_SCHEDULER_POOL_KEY, null)
      spark.sparkContext.setLocalProperty(KYUUBI_SESSION_USER_KEY, null)
      spark.sparkContext.setLocalProperty(KYUUBI_STATEMENT_ID_KEY, null)
      CURRENT_USER.remove()
      spark.sparkContext.clearJobGroup()
      ...
    }
  }
}
```

铺进去的有五样东西，每一样都有明确用途：

| 属性 | 值 | 作用 |
|---|---|---|
| job group | `statementId` | 把这条语句的 Spark job 归成一组，进度统计和取消都靠它 |
| `kyuubi.session.user` | 连接用户 | `session_user()` UDF 的来源，也是执行器侧审计的依据 |
| `kyuubi.statement.id` | 语句 id | Spark event 里把 job 关联回 Kyuubi operation 的钥匙 |
| `CURRENT_USER` | 连接用户 | 让 Spark 内置的 `current_user()` 返回连接用户而不是引擎用户 |
| `spark.scheduler.pool` | 调度池 | 配合 `spark.scheduler.mode=FAIR` 做资源隔离 |

`CURRENT_USER.set(session.user)` 这一行尤其值得注意。
不加这一行，Spark 里 `SELECT current_user()` 返回的是跑引擎的 OS 用户，
所有人在 SQL 里看到的都是同一个名字。数据权限按用户过滤的逻辑，
如果写在 Spark 侧，靠的就是这行。

清理在 `finally` 里做，属性逐个置回 `null`。
这一步不能省：执行器线程会被复用，上一条语句残留的 `session_user`
会污染下一条。

### 4.3 spark.sql 与三种取结果方式

执行本体很短：

```scala
protected def executeStatement(): Unit =
  try {
    withLocalProperties {
      setState(OperationState.RUNNING)
      info(diagnostics)
      Thread.currentThread().setContextClassLoader(spark.sharedState.jarClassLoader)
      addOperationListener()
      result = spark.sql(statement)
      iter = collectAsIterator(result)
      setCompiledStateIfNeeded()
      setState(OperationState.FINISHED)
    }
  } catch {
    onError(cancel = true)
  } finally {
    shutdownTimeoutMonitor()
    if (!spark.sparkContext.isStopped) {
      if (!incrementalCollect ||
        getSessionConf(ENGINE_SPARK_OPERATION_INCREMENTAL_COLLECT_CANCEL_JOB_GROUP, spark)) {
        spark.sparkContext.cancelJobGroup(statementId)
      }
    }
  }
```

三件事值得单独拎出来：

**`spark.sql(statement)` 只是建了个 DataFrame。** Spark SQL 是惰性的，
这一步只做解析、分析、优化，物理计划还没跑。真正触发执行的是下一行
`collectAsIterator`。中间还有个 `setCompiledStateIfNeeded`，
它从 `queryExecution.tracker.phases` 里读出解析和优化的耗时，
把 operation 状态从 `RUNNING` 推进到 `COMPILED`——
这正是「查询卡在编译阶段」能被区分出来的原因。

**`setContextClassLoader` 不能省。** 引擎的 classloader 里
有 UDF、catalog plugin 这些用户侧加载的类，不换过去的话
用户 jar 里的类会找不到。

**`finally` 里取消 job group。** 语句结束（或失败）后，
同一个 job group 里还挂着的 job 一并取消。默认配置下增量收集模式**不**取消，
因为取消可能让查询失败；这个行为由
`kyuubi.engine.spark.operation.incremental.collect.cancelJobGroupAfterExecutionFinished`
控制，默认 `false`。

取结果有三条路：

```scala
private def collectAsIterator(resultDF: DataFrame): FetchIterator[_] = {
  val resultMaxRows: Int = getSessionConf(OPERATION_RESULT_MAX_ROWS, spark)
  if (incrementalCollect) {
    ...
    new IterableFetchIterator[Any](new Iterable[Any] {
      override def iterator: Iterator[Any] = incrementalCollectResult(resultDF)
    })
  } else {
    val resultSaveEnabled = getSessionConf(OPERATION_RESULT_SAVE_TO_FILE, spark)
    ...
    val internalArray = if (resultMaxRows <= 0) {
      fullCollectResult(resultDF)
    } else {
      takeResult(resultDF, resultMaxRows)
    }
    new ArrayFetchIterator(internalArray)
  }
}
```

| 模式 | 触发条件 | 引擎侧动作 | 代价 |
|---|---|---|---|
| 增量收集 | `kyuubi.engine.spark.operation.incremental.collect=true` | `toLocalIterator`，逐分区算逐批回 | `kyuubi.operation.result.max.rows` 被忽略 |
| 全量收集 | 默认 | `collect()`，全部拉回 driver | driver 内存压力大 |
| 截断收集 | `kyuubi.operation.result.max.rows > 0` | `take(maxRows)` | 只拿前 N 行，扫描量可能不减少 |

增量收集的价值是**结果集不落地**。全量收集时，
一亿行结果要先全部汇聚到 driver 的堆上，再分批发给客户端，
driver 很容易先被 OOM 打死。增量收集让 executor 边算边传，
driver 只保留一个分区。

### 4.4 大结果落盘

还有第三条路：结果大到某个程度，直接写成文件，客户端再从文件读。

```scala
if (hasResultSet && resultSaveEnabled && shouldSaveResultToFs(
    resultMaxRows,
    resultSaveSizeThreshold,
    resultSaveRowsThreshold,
    result)) {
  saveFilePath =
    Some(
      session.sessionManager.asInstanceOf[SparkSQLSessionManager].getOperationResultSavePath(
        session.handle,
        handle))
  // Rename all col name to avoid duplicate columns
  val colName = range(0, result.schema.size).map(x => "col" + x)

  // df.write will introduce an extra shuffle for the outermost limit, and hurt performance
  if (resultMaxRows > 0) {
    result.toDF(colName: _*).limit(resultMaxRows).write
      .option("compression", "zstd").format("orc").save(saveFilePath.get.toString)
  } else {
    result.toDF(colName: _*).write
      .option("compression", "zstd").format("orc").save(saveFilePath.get.toString)
  }
  info(s"Save result to ${saveFilePath.get}")
  fetchOrcStatement = Some(new FetchOrcStatement(spark))
  return fetchOrcStatement.get.getIterator(saveFilePath.get.toString, resultSchema)
}
```

三个细节：

**列名被改成 `col0`、`col1`……** 因为 Hive 的表结构不允许重复列名，
而 Spark 的 `SELECT a, a` 会产生两个同名列。改完名之后，
`FetchOrcStatement` 按 schema 逐列还原。

**ORC + zstd。** 不是 Parquet，因为读回来用的是 Spark 自己的
`OrcDeserializer` 和 `GenerateUnsafeProjection`，省掉一层类型转换的麻烦。

**注释里那句警告是真的。** `df.write` 会给最外层的 `limit` 引入额外一次 shuffle。
所以「先 limit 再落盘」比「落盘再 limit」贵。

落盘的判定写在 `SparkDatasetHelper.shouldSaveResultToFs` 里，
比「超过某个大小」要讲究：

- 命令类语句（`CommandResultExec` 这类）不落盘；
- 优化计划的估算行数不到 `kyuubi.operation.result.saveToFile.minRows`
  （默认 10000 行）就不落盘；
- 语句自带 `limit`、且 limit 小于这个行数门槛，同样不落盘；
- 最后还要估算大小达到 `kyuubi.operation.result.saveToFile.minSize`
  （默认 200MB），两个门槛都过才落盘。

行数和大小用的是优化计划的统计信息，不是精确值。
总开关是 `kyuubi.operation.result.saveToFile.enabled`，默认关闭。

文件落在 `kyuubi.operation.result.saveToFile.dir/<engineId>/<sessionId>/<opId>/`，
引擎退出会删掉整个引擎目录，会话退出会删掉会话目录，
operation 关闭时会删掉自己的目录。

## 五、并发模型：operation 之间是并发还是串行

先给答案：**并发**。但这个答案要拆成三层才准确——
Kyuubi 层放开，Spark 层按调度模式排队，会话层看是不是同一个 `SparkSession`。

### 5.1 一个引擎里的层级关系

![引擎进程里的 SparkSession、Kyuubi Session 与 operation 的对应关系](fig01-engine-session-mapping.webp)

图里画的是默认配置（`kyuubi.engine.single.spark.session=false`、
`kyuubi.engine.user.isolated.spark.session=true`）下的样子：
一个 Kyuubi Session 对应一个独立的 `SparkSession`，
一个 `SparkSession` 下挂着若干 operation。

Kyuubi Session 与 `SparkSession` 的对应关系由第三章那三个开关决定；
operation 则是「一条可执行语句」的载体，
一个 Kyuubi Session 下可以同时挂多个。

### 5.2 引擎侧：每个 operation 一个线程

引擎侧执行语句的入口是 `ExecuteStatement.runInternal`：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/
// ExecuteStatement.scala
override protected def runInternal(): Unit = {
  addTimeoutMonitor(queryTimeout)
  if (shouldRunAsync) {
    val asyncOperation = new Runnable {
      override def run(): Unit = {
        OperationLog.setCurrentOperationLog(operationLog)
        executeStatement()
      }
    }

    try {
      val sparkSQLSessionManager = session.sessionManager
      val backgroundHandle = sparkSQLSessionManager.submitBackgroundOperation(asyncOperation)
      setBackgroundHandle(backgroundHandle)
    } catch {
      case rejected: RejectedExecutionException =>
        setState(OperationState.ERROR)
        val ke =
          KyuubiSQLException("Error submitting query in background, query rejected", rejected)
        setOperationException(ke)
        shutdownTimeoutMonitor()
        throw ke
    }
  } else {
    executeStatement()
  }
}
```

`submitBackgroundOperation` 落到 `SessionManager` 的线程池上：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala
def submitBackgroundOperation(r: Runnable): Future[_] = execPool.submit(r)
```

这个 `execPool` 是 `SessionManager` 级的——**整个引擎进程只有一个**，
所有会话的 operation 挤在同一个池子里。它在 `SessionManager` 初始化时按配置创建：

```scala
execPool = ThreadUtils.newDaemonQueuedThreadPool(
  poolSize,
  waitQueueSize,
  keepAliveMs,
  s"$name-exec-pool")
```

池大小取 `kyuubi.backend.engine.exec.pool.size`，没配就回落到
`kyuubi.backend.server.exec.pool.size`，默认 100；
等待队列是 `kyuubi.backend.engine.exec.pool.wait.queue.size`，默认 100；
空闲线程 60 秒回收。

再往上一层看：引擎收到的 `ExecuteStatement`，`runAsync` 参数**永远是 true**。
Server 侧是这么写的：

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

注释解释了原因：Thrift 协议没有心跳机制，同步模式下，
在 socket 读超时之前没有响应，没法区分「查询还在跑」和「引擎已经崩了」。
所以引擎侧一律异步——收到请求、建好 operation、丢进线程池、立刻返回 handle，
Thrift 处理线程自己从不执行 SQL。

```mermaid
sequenceDiagram
    participant KS as Kyuubi Server
    participant F as 引擎 Thrift 线程
    participant P as 引擎 execPool
    participant X as 引擎 execPool 线程
    KS->>F: ExecuteStatement（Thrift）
    F->>F: 建 operation，登记进 OperationManager
    F->>P: submitBackgroundOperation
    P-->>F: 立刻返回 handle
    F-->>KS: operation handle
    P->>X: 线程接手执行
    X->>X: spark.sql(statement) + collect
```

### 5.3 客户端侧：多数人看到的「串行」卡在这里

引擎有并发能力，但语句得先到引擎才有机会并发。
而 Kyuubi JDBC 驱动里，最常用的同步写法天然是一条接一条：

```java
// kyuubi-hive-jdbc/src/main/java/org/apache/kyuubi/jdbc/hive/KyuubiStatement.java
@Override
public boolean execute(String sql) throws SQLException {
  return executeWithConfOverlay(sql, null);
}

private boolean executeWithConfOverlay(String sql, Map<String, String> confOverlay)
    throws SQLException {
  runAsyncOnServer(sql, confOverlay);
  TGetOperationStatusResp status = waitForOperationToComplete();
  ...
}
```

语句在服务端是异步发起的（`runAsyncOnServer` 里 `execReq.setRunAsync(true)`），
但客户端这一行会阻塞在 `waitForOperationToComplete()` 上，直到查询跑完。
于是这样的代码天然是一条接一条：

```java
stmt.execute("SELECT 1");   // 阻塞到语句 1 结束
stmt.execute("SELECT 2");   // 语句 1 没结束，这行根本走不到
```

语句 2 不是在 Kyuubi 里排上了队，而是压根没发出去——
它在客户端的线程里等着。

驱动也给了异步入口：

```java
public boolean executeAsync(String sql) throws SQLException {
  runAsyncOnServer(sql);
  TGetOperationStatusResp status = waitForResultSetStatus();
  if (!status.isHasResultSet()) {
    return false;
  }
  ...
}
```

`executeAsync` 只等到 operation 报出结果集元数据就返回，不等执行结束；
后面取数据靠 `ResultSet.next()` 或 `Statement.getUpdateCount()` 阻塞。
有两个细节要留意：

- 它返回的是 boolean（有没有结果集），不是 OperationHandle；
  handle 藏在 `stmtHandle` 字段里。
- 同一个 Statement 对象上再调一次 `execute*`，上一个还没跑完的异步查询会被杀掉：

```java
private void reInitState() throws SQLException {
  closeStatementIfNeeded();
  isCancelled = false;
  isQueryClosed = false;
  ...
}
```

`runAsyncOnServer` 开头就是 `reInitState()`，而 `closeStatementIfNeeded()`
会把上一个语句关掉。想在一条连接上并发两条语句，
得用两个不同的 `Statement` 对象（各自持有一个 stmtHandle），
不是同一个对象调两次。

所以真正让语句并发起来的路子有两条：

| 方式 | 做法 | 引擎侧落点 |
|---|---|---|
| 多连接并发 | 线程 A 用连接 1，线程 B 用连接 2 | 不同 `SparkSession`（默认配置） |
| 单连接多 Statement | 同一连接开多个 Statement，各自 `executeAsync` | 同一个 `SparkSession`，状态共享 |

这两条路的差别不在引擎，而在会话隔离——后者共用一份会话状态，
就是下一节要说的事。

### 5.4 同一个会话里的多条语句：状态是共享的

Kyuubi 不做会话内串行化。`AbstractSession.runOperation` 只是把 operation 跑起来：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/AbstractSession.scala
protected def runOperation(operation: Operation): OperationHandle = {
  try {
    val opHandle = operation.getHandle
    opHandleSet.add(opHandle)
    operation.run()
    opHandle
  } catch {
    case e: KyuubiSQLException =>
      opHandleSet.remove(operation.getHandle)
      sessionManager.operationManager.closeOperation(operation.getHandle)
      throw e
  }
}
```

没有会话级锁，也没有「一个会话同时只允许一条语句」的限制
（那是 HiveServer2 的做法，Kyuubi 没继承）。
所以同一个 Kyuubi Session 里并发跑多条语句在引擎侧是允许的：
每个 operation 各拿一个引擎线程，各自 `spark.sql`。

但有两个副作用要留意。

**会话状态是共享的。** 同一个 `SparkSession` 上的 `USE db`、`SET`、
临时视图都是这个 `SparkSession` 的状态。一条语句改了当前库，
另一条语句看到的当前库就跟着变了。
Kyuubi 的隔离粒度是 `SparkSession`，Session 内部没有更细的一层。

**调度池也是会话级的。** `spark.scheduler.pool` 来自
`kyuubi.operation.scheduler.pool`，而它是从会话配置里读的：

```scala
protected val schedulerPool = getSessionConf(KyuubiConf.OPERATION_SCHEDULER_POOL, spark)
```

同一个 `SparkSession` 下的所有 operation 拿到的是同一个 pool 名。
想按语句区分 pool，只能靠不同的会话。

这两条合起来就是一条实践建议：
**一个并发查询配一个独立会话**（连接池里的连接各自一个 `SparkSession`）。
会话状态互不干扰，多个查询又能在同一个引擎里并发跑。

### 5.5 两级并行：Driver 端多线程，Executor 端 task 交错

![Driver 端线程与 Executor 端 task 的两级并行](fig03-two-level-parallelism.webp)

前面几节讲的都是 Kyuubi 这一侧。语句进了引擎之后，还有第二级并行：

**Driver 端。** 线程 T1、T2 各自在 Driver 里完成解析、Analyzer、
Optimizer、生成物理计划，然后各自调用 `SparkContext.runJob()`。
`SparkContext` 本身是线程安全的，两个 job 提交上去互不干扰。
这一步的并行度由引擎的 execPool 决定。

**Executor 端。** `DAGScheduler` 把每个 job 切成 stage，
每个 stage 再拆成一批 task，`TaskScheduler` 负责把这些 task 分给 executor。
这一步的并行度由调度模式决定：FAIR 下两个 job 的 task 在 executor 上交错执行，
算力真正被两个查询分着走；Spark UI 上能看到两个 Active Job 同时是 RUNNING。

默认 FIFO 下，两个 job 是同时跑还是排队，取决于资源够不够。
FIFO 约束的是**分配顺序**，不是「一次只服务一个 job」。
Spark 的调度器按顺序遍历所有待调度的 TaskSet，先来的先挑，
挑剩下的富余资源继续分给后面的：

```scala
// Spark core/src/main/scala/org/apache/spark/scheduler/TaskSchedulerImpl.scala
val sortedTaskSets = rootPool.getSortedTaskSetQueue
// Take each TaskSet in our scheduling order, and then offer it to each node in increasing order
for (taskSet <- sortedTaskSets) {
  ...
}
```

所以两种情况都会出现：

- **大 job 吃满资源。** Job 1 的 task 数超过集群 core 数时，它先把 core 占满。
  Job 2 在 Spark UI 上也是 RUNNING，但 Active Tasks 为 0，
  要等 Job 1 释放 core 才能开始算。这时整体看起来就是串行。
- **小 job 吃不满资源。** Job 1 只有 10 个 task、集群有 100 个 core 时，
  它用掉 10 个，剩下 90 个立刻分给 Job 2，两个 job 真正同时在算。

两种情况下 Driver 端的线程都还活着，卡在 `collect` 里等自己那个 job 的结果。

所以「看起来串行」有两种成因，排查时得分开：

| 现象 | 成因 | 怎么确认 |
|---|---|---|
| 语句 2 根本没进引擎 | 客户端同步 `execute()` 阻塞 | 看客户端日志里有没有第二条 ExecuteStatement |
| 语句进了引擎但排队 | Spark FIFO 调度 | 看 Spark UI：两个 Active Job 是否同时 RUNNING |

### 5.6 Kyuubi 并发不等于 Spark 并发

引擎层放开，不代表 Spark 层也放开。

引擎侧 100 个线程可以同时向同一个 `SparkContext` 提交 100 个 job，
但这些 job 能不能同时跑，取决于集群资源够不够，以及调度模式：

| 模式 | 行为 |
|---|---|
| FIFO（默认） | 按提交顺序分配资源。先来的 job 优先，资源富余时后面的 job 照样拿得到；大 job 吃满资源时会把后来的小 job 堵住 |
| FAIR | 按 pool 的权重分配资源，一个大 job 占着 core 时也能给别的 pool 分一份 |

所以「Kyuubi 并发 100，Spark 实际并发 1」这种说法并不准确：
真正决定并发的是集群 core 数量和 job 的 task 数。
FIFO 保证的是先来先得，不是互斥。

Kyuubi 的调度池是这样传下去的：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/
// SparkOperation.scala
schedulerPool match {
  case Some(pool) =>
    spark.sparkContext.setLocalProperty(SPARK_SCHEDULER_POOL_KEY, pool)
  case None =>
}
```

`SPARK_SCHEDULER_POOL_KEY` 就是 Spark 的 `spark.scheduler.pool`，
配置项是 `kyuubi.operation.scheduler.pool`，没配就不设。
而这个配置项自己的文档里写得很清楚：**必须先把 `spark.scheduler.mode`
改成 FAIR 才生效**，FIFO 模式下 Spark 根本不看 pool。

![语句经过的三个并发层](fig02-concurrency-layers.webp)

### 5.7 背压：队列满了是失败，不是等待

两个池都是固定大小加有界队列：

| 池 | 线程数 | 等待队列 | 满了会怎样 |
|---|---|---|---|
| Server execPool | 100 | 100 | `RejectedExecutionException` |
| Engine execPool | 100 | 100 | `RejectedExecutionException` |

引擎侧被拒时，operation 直接进 `ERROR` 状态，异常消息是
「Error submitting query in background, query rejected」。
所以引擎能同时接下的语句数上限是池大小加队列长度，200 条左右；
再多不是排队等着，而是直接失败。

调大这两个值能提高并发上限，但每个线程都要占 driver 的内存
（尤其 `collect` 模式下结果还要在 driver 上堆着），不是免费的。
而即便引擎层放开到 100，FIFO 下它们还是一个个跑，
线程全卡在 `collect` 里等着——这才是并发上不去时该先看的地方。

### 5.8 四层并发放在一起看

| 层 | 并发度由谁决定 | 默认 | 调大的后果 |
|---|---|---|---|
| 客户端 | 调用方是否并发提交 | 单线程阻塞 | 改代码，不是改配置 |
| Kyuubi Server | Server execPool 线程数 | 100 | Server 侧内存与线程开销 |
| Kyuubi 引擎 | 引擎 execPool 线程数 | 100 | driver 内存与线程开销 |
| Spark | 集群 core 数、job 的 task 数、调度模式 | FIFO（按顺序分配资源） | 要切 FAIR 并划分 pool |

四层要同时满足，查询才会真正并发。
缺了客户端那一层，后三层调得再大也没用；
缺了 Spark 那一层的改造，前三层调得再大，
也只是让更多线程排队等一个 job。

## 六、结果怎么回到客户端

Server 发过来的是 Thrift 请求，客户端要的是 Thrift 行集。
中间的转换有两条路，由 `kyuubi.operation.result.format` 决定。

### 6.1 Thrift 格式

默认路径。`ExecuteStatement.fullCollectResult` 拿到 `Array[Row]`，
再由 `SparkTRowSetGenerator` 逐行转成 `TRowSet`：

```scala
val taken = iter.take(rowSetSize)
new SparkTRowSetGenerator().toTRowSet(
  taken.toSeq.asInstanceOf[Seq[Row]],
  resultSchema,
  getProtocolVersion)
resultRowSet.setStartRowOffset(iter.getPosition)
```

一行一个 `TRow`，列值按 Thrift 的类型系统编码。
简单类型（int、string、double）各走各的 `TColumn`，
其余类型统一落到 `RowSet.toHiveString`——按 Hive 的字符串形式写，
复杂类型（array、map、struct）也在这里被摊平成字符串。

### 6.2 Arrow 格式

`kyuubi.operation.result.format=arrow` 时走另一条路：
结果在 **executor 侧**就编码成 Arrow 字节流，driver 侧只拿到二进制，
客户端再自己解码。

```scala
class ArrowBasedExecuteStatement(...) extends ExecuteStatement(...) {

  override protected def incrementalCollectResult(resultDF: DataFrame): Iterator[Any] = {
    toArrowBatchLocalIterator(convertComplexType(resultDF))
  }

  override protected def fullCollectResult(resultDF: DataFrame): Array[_] = {
    executeCollect(convertComplexType(resultDF))
  }
  ...
  override val resultFormat = "arrow"
}
```

优势是省掉了 driver 侧逐列构造 Thrift 值的开销：
整个结果集是一个二进制块，driver 拿到就转发。
代价有两个：一是只对 `kyuubi-hive-jdbc` 客户端有效，
二是 Arrow 的大字段类型（`useLargeVarType`）暂不支持，引擎会直接抛异常。

两种格式下，`TRowSet` 里装的东西完全不同：Thrift 格式是一行一个 `TRow`，
Arrow 格式是一个只含 `binary` 列的 `TRowSet`。

### 6.3 类型映射的边角

`SchemaHelper.toTTypeId` 负责把 Spark 的 `DataType` 映射成 Thrift 的 `TTypeId`。
大部分类型是一一对应，几个特殊的有专门处理：

| Spark 类型 | Thrift 类型 | 原因 |
|---|---|---|
| `TimestampNTZType` | `TIMESTAMP` | Spark 3.4 引入，Thrift 侧没有对应类型 |
| `VariantType` | `STRING` | Spark 4.0 引入，转成字符串 |
| `CalendarIntervalType` | `STRING` | 区间类型没有 Thrift 对应物 |
| `DayTimeIntervalType` | `INTERVAL_DAY_TIME_TYPE` | 精确对应 |
| `YearMonthIntervalType` | `INTERVAL_YEAR_MONTH_TYPE` | 精确对应 |

时间戳还会带上会话时区的限定符：

```scala
case _: TimestampType =>
  Map("session.timeZone" -> TTypeQualifierValue.stringValue(timeZone)).asJava
```

时区取自 `spark.sql.session.timeZone`，取不到就用系统默认时区。
这个值会被写进结果集的 schema，客户端据此解释时间戳。
跨时区场景下改错这一项，数据不会报错，只会偏几个钟头。

## 七、进度、事件与 Spark UI

引擎侧有三条观测线：进度条、事件、Spark UI 扩展。

### 7.1 进度：从 job group 反推 stage 状态

`SparkProgressMonitor` 的原理很直接——按 job group 找出这条语句的 job，
再从 job 找出 stage，最后从 stage 读 task 计数：

```scala
private lazy val progressMap: Map[SparkStage, SparkStageProgress] = {
  val stages = statusStore.jobsList(null)
    .filter(_.jobGroup == Option(jobGroup))
    .flatMap(_.stageIds)
    .flatMap(stageId => statusStore.asOption(statusStore.lastStageAttempt(stageId)))
    .map(stage => {
      ...
      val sparkStageProgress = SparkStageProgress(
        stage.numTasks,
        completedTasksCount,
        stage.numActiveTasks,
        stage.numFailedTasks)
      (sparkStage, sparkStageProgress)
    })
  SortedMap(stages: _*)
}
```

整体进度是所有 stage 的完成 task 之和除以总 task 之和；
状态是 `COMPLETE` 或 `IN_PROGRESS`，拼成 Thrift 的 `TJobExecutionStatus`。

这个进度是在 `SparkOperation.getStatus` 被调用时才现算的：

```scala
override def getStatus: OperationStatus = {
  if (progressEnable && supportProgress) {
    val progressMonitor = new SparkProgressMonitor(spark, statementId)
    setOperationJobProgress(new TProgressUpdateResp(
      progressMonitor.headers,
      progressMonitor.rows,
      progressMonitor.progressedPercentage,
      progressMonitor.executionStatus,
      progressMonitor.footerSummary,
      startTime))
  }
  super.getStatus
}
```

也就是说，进度是**查的时候现算**，不是持续更新的状态。
代价是每次查状态都要扫一遍 status store。

这里有个已知的漏统计：`SQLOperationListener` 里有一段注释——
Spark 3.5 之前（SPARK-43952），广播 job 用的是另一个 group id，
所以按 group id 匹配会漏掉它们。

### 7.2 事件：三条事件，各有去处

引擎里发三类事件：

| 事件 | 什么时候发 | 内容 |
|---|---|---|
| `EngineEvent` | 引擎初始化、启动、停止 | 引擎级元信息 |
| `SessionEvent` | 会话打开、关闭 | 会话 id、运行时间、CPU 时间、语句数 |
| `SparkOperationEvent` | operation 每次状态变化 | 语句 id、执行 id、运行时间、CPU 时间 |

事件的去向有两条：

**第一条是 EventBus → 日志。** `SparkEventHandlerRegister` 注册两种 handler：
History 格式和 JSON 格式，写到引擎日志目录。JSON 日志路径由
`kyuubi.engine.event.json.log.path` 指定，默认落在 `file:///tmp/kyuubi/events`。

**第二条是 EventBus → Spark KVStore → Spark UI。**
`EngineEventsStore` 挂在 Spark 的 `KVStore` 上：

```scala
class EngineEventsStore(store: KVStore) {
  def getSessionList: Seq[SessionEvent] = {
    store.view(classOf[SessionEvent]).asScala.toSeq
  }
  def getStatementList: Seq[SparkOperationEvent] = {
    store.view(classOf[SparkOperationEvent]).asScala.toSeq
  }
  def getSessionCount: Long = store.count(classOf[SessionEvent])
  def getStatementCount: Long = store.count(classOf[SparkOperationEvent])
}
```

这个 store 是个**内存**存储，引擎进程死了就没了。
它服务的是 `org.apache.spark.ui` 下的 `EngineTab` 和 `EngineSessionPage`
——引擎在 Spark UI 里多出来的两个页签，能看到本引擎的会话和语句列表。
`KyuubiHistoryServerPlugin` 通过 Spark 的 `AppHistoryServerPlugin` SPI
把这套页签挂进 Spark History Server。

引擎启动完成后是这样挂上去的：

```scala
engine.start()
val kvStore = SparkContextHelper.getKvStore(spark.sparkContext)
val store = new EngineEventsStore(kvStore)
ui.EngineTab(
  Some(engine),
  SparkContextHelper.getSparkUI(spark.sparkContext),
  store,
  kyuubiConf)
```

另外，`SparkOperation.setState` 每次状态变化都会 post 一次事件，
并在 operation 进入终态时累计运行时间和 CPU 时间：

```scala
override protected def setState(newState: OperationState): Unit = {
  super.setState(newState)
  if (eventEnabled) {
    EventBus.post(SparkOperationEvent(
      this,
      operationListener.flatMap(_.getExecutionId),
      operationListener.map(_.getOperationRunTime),
      operationListener.map(_.getOperationCpuTime)))
    if (OperationState.isTerminal(newState)) {
      operationListener.foreach(l => {
        ...
        session.asInstanceOf[SparkSessionImpl].increaseRunAndCpuTime(
          l.getOperationRunTime,
          l.getOperationCpuTime)
      })
    }
  }
}
```

这些时间最终汇总到 `SessionEvent`，会话关闭时打印出来。
它们是「这个会话到底占了多少资源」的答案。

### 7.3 引擎日志里的进度条

`SQLOperationListener` 是个 `SparkListener`，
干两件事：把 Spark 的 stage/task 日志按语句 id 归类写进 operation log，
以及统计 operation 的运行时间和 CPU 时间。

它还可以往引擎日志里打进度条：

```scala
private lazy val consoleProgressBar =
  if (getSessionConf(ENGINE_SPARK_SHOW_PROGRESS, spark)) {
    Some(new SparkConsoleProgressBar(
      operation,
      activeJobs,
      activeStages,
      getSessionConf(ENGINE_SPARK_SHOW_PROGRESS_UPDATE_INTERVAL, spark),
      getSessionConf(ENGINE_SPARK_SHOW_PROGRESS_TIME_FORMAT, spark)))
  } else {
    None
  }
```

开关是 `kyuubi.session.engine.spark.showProgress`，默认关闭。
更新间隔默认 1000 毫秒，时间格式默认 `yyyy-MM-dd HH:mm:ss.SSS`。

## 八、Spark 引擎相关配置速查

把这一篇涉及的配置汇总一下，按作用分组。

| 配置 | 默认值 | 作用 |
|---|---|---|
| `kyuubi.session.engine.initialize.timeout` | 180 秒 | 从提交时刻算起的引擎初始化总时限 |
| `kyuubi.session.engine.spark.max.initial.wait` | 60 秒 | `CONNECTION` 级别下等待初始连接的上限 |
| `kyuubi.session.engine.spark.max.lifetime` | 0 | 引擎寿命上限，0 表示不自终止 |
| `kyuubi.session.engine.spark.max.lifetime.gracefulPeriod` | 0 | 寿命到期后等待会话结束的宽限期 |
| `kyuubi.engine.single.spark.session` | `false` | 所有连接是否共用一个 `SparkSession` |
| `kyuubi.engine.user.isolated.spark.session` | `true` | `GROUP`/`SERVER` 级别下是否按用户隔离会话 |
| `kyuubi.engine.user.isolated.spark.session.idle.timeout` | 6 小时 | 用户会话缓存的空闲回收时间 |
| `kyuubi.engine.user.isolated.spark.session.idle.interval` | 1 分钟 | 缓存回收检查间隔 |
| `kyuubi.operation.result.format` | `thrift` | 结果编码格式，可选 `arrow` |
| `kyuubi.operation.incremental.collect` | `false` | 是否增量收集结果 |
| `kyuubi.operation.result.max.rows` | 0 | 结果最大行数，0 表示不限 |
| `kyuubi.operation.result.saveToFile.enabled` | `false` | 大结果是否落盘 |
| `kyuubi.operation.result.saveToFile.minSize` | 200MB | 落盘的大小阈值 |
| `kyuubi.operation.result.saveToFile.minRows` | 10000 | 落盘的行数阈值 |
| `kyuubi.operation.plan.only.mode` | `none` | 只做计划不执行 |
| `kyuubi.session.engine.spark.showProgress` | `false` | 引擎日志里是否打进度条 |
| `kyuubi.engine.spark.initialize.sql` | 空 | 引擎级初始化 SQL |
| `kyuubi.session.engine.spark.initialize.sql` | 空 | 会话级初始化 SQL |
| `kyuubi.backend.engine.exec.pool.size` | 100 | 引擎侧执行线程池大小（回落到 Server 侧） |
| `kyuubi.backend.engine.exec.pool.wait.queue.size` | 100 | 引擎侧执行线程池的等待队列长度 |
| `kyuubi.operation.scheduler.pool` | 空 | 语句所属的 Spark 调度池，需配合 FAIR 调度 |
| `spark.scheduler.mode` | `FIFO` | Spark 调度模式：FIFO 按顺序分配资源，FAIR 按权重分配 |

最后两行的 key 只差一段，容易写错：
引擎级是 `kyuubi.engine.spark.initialize.sql`，
会话级是 `kyuubi.session.engine.spark.initialize.sql`。
两者在源码里分别对应 `ENGINE_SPARK_INITIALIZE_SQL` 和
`ENGINE_SESSION_SPARK_INITIALIZE_SQL`，配置项本身存在 fallback 关系，
两者没配都会回落到 `kyuubi.engine.initialize.sql`。

## 九、如果只能带走十句话

1. **引擎进程既是 Spark 应用也是 Kyuubi Server。** 它只对外暴露 Thrift Binary，
    用户永远连不到这个端口，看到的永远是 Server 的地址。
2. **两个初始化超时口径不同。** 一个从提交时刻算（含拉起进程的时间），
    一个从进程启动算（只管 `createSpark`）。
3. **`SparkSession` 的隔离粒度由三个开关共同决定**：单会话模式、共享级别、
    用户隔离模式。想知道自己的环境里两个连接会不会共享临时视图，
    把这三个值对上第三章那张表就行。
4. **同一用户的多个连接可以共享一个 `SparkSession`**（`GROUP`/`SERVER` 级别下
    关闭用户隔离模式），不同用户之间始终隔离。
5. **`session_user()` 返回连接用户，`system_user()` 返回引擎的 OS 用户。**
    前者靠 task 的 local property 传递，靠的是 `withLocalProperties` 铺进去。
6. **Spark 的 `current_user()` 也返回连接用户**，前提是语句走了
    `withLocalProperties`。数据权限写在 Spark 侧的话，这行是关键。
7. **结果收集有三种方式，代价差很多。** 全量 `collect()` 把结果全拉回 driver，
    大结果要配 `kyuubi.operation.result.saveToFile.enabled=true`，
    或者打开增量收集。
8. **引擎侧的进度是查的时候现算的**，不是持续更新的状态；广播 job 在 Spark 3.5
    之前还会漏统计。
9. **operation 之间是并发的，但并发要分四层看。** 客户端层决定语句发不发得出去，
    Kyuubi 层每个 operation 占一个引擎线程，Spark 层由 core 数和 task 数决定
    能不能真并发，会话层同一 `SparkSession` 内的会话状态是共享的。
10. **多数人看到的「串行」卡在客户端。** 同步 `execute()` 会阻塞到语句结束，
    第二条语句压根没发出去；`executeAsync` 只等语句被接受，
    但同一个 Statement 对象再调一次会把上一个异步查询杀掉，
    并发要用多个 Statement 或多条连接。

## 源码坐标

| 环节 | 关键类 | 路径 |
|---|---|---|
| 引擎入口 | `SparkSQLEngine` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/SparkSQLEngine.scala` |
| 后端服务 | `SparkSQLBackendService` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/SparkSQLBackendService.scala` |
| Thrift 前端 | `SparkTBinaryFrontendService` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/SparkTBinaryFrontendService.scala` |
| 会话管理 | `SparkSQLSessionManager`、`SparkSessionImpl` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/session/` |
| 操作分派 | `SparkSQLOperationManager` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/SparkSQLOperationManager.scala` |
| SQL 执行 | `ExecuteStatement`、`ArrowBasedExecuteStatement` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/ExecuteStatement.scala` |
| 执行上下文 | `SparkOperation.withLocalProperties` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/SparkOperation.scala` |
| 计划模式 | `PlanOnlyStatement` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/PlanOnlyStatement.scala` |
| 结果落盘读取 | `FetchOrcStatement` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/FetchOrcStatement.scala` |
| 类型与行集 | `SchemaHelper`、`SparkTRowSetGenerator` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/schema/` |
| 引擎 UDF | `KDFRegistry` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/udf/KDFRegistry.scala` |
| 进度统计 | `SparkProgressMonitor`、`SQLOperationListener` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/spark/kyuubi/` |
| 事件与存储 | `EngineEventsStore`、`SparkEventHandlerRegister` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/events/` |
| Spark UI 扩展 | `EngineTab`、`EngineSessionPage`、`KyuubiHistoryServerPlugin` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/spark/ui/` |
| Scala REPL | `KyuubiSparkILoop` | `externals/kyuubi-spark-sql-engine/src/main/scala-2.12/org/apache/kyuubi/engine/spark/repl/KyuubiSparkILoop.scala` |
| Python 网关 | `KyuubiPythonGatewayServer` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/spark/api/python/KyuubiPythonGatewayServer.scala` |
| 引擎启动命令 | `SparkProcessBuilder` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkProcessBuilder.scala` |
| 客户端同步与异步 | `KyuubiStatement` | `kyuubi-hive-jdbc/src/main/java/org/apache/kyuubi/jdbc/hive/KyuubiStatement.java` |
| Server 侧转发语句 | `ExecuteStatement` | `kyuubi-server/src/main/scala/org/apache/kyuubi/operation/ExecuteStatement.scala` |

## 参考资料

- [Apache Kyuubi 官方文档（v1.12.0）](https://kyuubi.readthedocs.io/en/v1.12.0/)
- [Kyuubi 配置项总览](https://kyuubi.readthedocs.io/en/v1.12.0/deployment/settings.html)
- [Spark SQL Execution](https://spark.apache.org/docs/latest/sql-performance.html)
- [Spark JobGroup 与本地属性](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/SparkContext.html)
- 源码：`apache/kyuubi` 仓库 `v1.12.0`（commit `bca17a7b`）
- 系列上一篇：[Kyuubi 源码分析 06：资源治理与可观测](/posts/2026/12/867a8e37/)

