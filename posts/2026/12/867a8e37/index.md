# Kyuubi 源码分析 06：资源治理与可观测


<!--more-->

05 篇讲完批处理作业怎么提交、状态记在哪。这一篇往上抬一层，看整个 Kyuubi
怎么管住自己的资源。

先摆三个场景：

**场景一**：一个用户查完就走，连接断了。引擎还留在集群里吃内存吗？谁去收它？

**场景二**：200 个人同时点查询，Kyuubi Server 会不会被引擎启动过程拖垮？Server 侧有没有闸门？

**场景三**：Kyuubi Server 被 `kill -9`，进程留下的 operation 日志、Spark on K8s 的 Driver Pod、
没人认领的批作业记录，谁来清？

三个问题的答案分散在四个互不相同的层次上。Kyuubi 没有一个统一的「资源管理器」，
它的做法是让每个层次各自管自己那段：

- **引擎自己会了断**。引擎进程里跑着一个检查器，空闲够久就自己退出。
- **Server 侧设闸门**。启动引擎的并发、进来的连接数、执行操作的线程数，都有上限。
- **引擎池做路由**。池子不限制引擎数量，它决定的是「这个会话用哪个现成的引擎」。
- **残留有人清**。临时文件、Driver Pod、数据库里的记录，各有各的清理器。

观测侧是两条线：**指标**走 Prometheus，**日志**落在本地目录和 Web UI 上。
Kyuubi 不提供告警规则，只提供原料——这一点和其他多数系统的做法不一样。

本文源码基线还是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），路径相对仓库根目录。

| 章节 | 回答的问题 |
|---|---|
| 一、治理的四个层次 | 谁管谁，四层各管什么 |
| 二、引擎的自我了断 | 引擎在什么条件下自己退出 |
| 三、Server 侧的闸门 | 启动许可、连接限额、线程池、引擎探活 |
| 四、引擎池 | 池子管的是路由，不是限流 |
| 五、残留 | 进程走了之后留下的东西谁清 |
| 六、指标 | Prometheus 端点和指标分组 |
| 七、日志与 Web UI | 日志落在哪、UI 能看什么 |

## 一、治理的四个层次

先把四层的关系画出来。这张图是全文的骨架，后面每一章都在放大其中一块。

```mermaid
flowchart TB
    subgraph client["客户端"]
        C1["交互式会话<br/>Thrift over HTTP"]
        C2["批处理作业<br/>REST"]
    end

    subgraph server["Kyuubi Server"]
        G1["连接闸门<br/>SessionLimiter"]
        G2["启动许可<br/>Semaphore"]
        G3["执行线程池<br/>exec pool"]
        SESS["会话与 Operation"]
        ALIVE["引擎存活探测<br/>alive checker"]
        BATCH["批作业管理<br/>KubernetesApplicationOperation"]
    end

    subgraph engine["引擎进程（内部也是一套 Kyuubi Server）"]
        E1["引擎自我了断<br/>idle / lifetime"]
        E2["引擎执行线程池"]
    end

    subgraph registry["注册表 ZK / etcd"]
        REG["引擎注册与注销"]
    end

    subgraph cleanup["清理"]
        CL1["临时文件与 operation log"]
        CL2["Spark on K8s 的 Driver Pod"]
        CL3["metadata 里的记录"]
    end

    C1 --> G1
    C2 --> G1
    G1 --> SESS
    SESS --> G2
    G2 --> REG
    SESS --> G3
    G3 --> E2
    ALIVE --> SESS
    E1 --> REG
    SESS --> CL1
    SESS --> BATCH
    BATCH --> CL2
    SESS --> CL3
```

四层各自独立，谁也不认识谁：

| 层次 | 谁执行 | 管什么 | 默认行为 |
|---|---|---|---|
| 引擎自我了断 | 引擎进程内的检查器 | 引擎什么时候退出 | 空闲 30 分钟自杀 |
| Server 闸门 | Kyuubi Server 进程 | 启动并发、连接数、线程数 | 全部不限 |
| 引擎池 | Server 侧的路由逻辑 | 会话落到哪个引擎 | 不启用 |
| 残留清理 | 各服务自己的清理器 | 文件、Pod、数据库记录 | 大部分不清理 |

「默认行为」那一列值得单独看一眼。Kyuubi 出厂配置在资源治理上几乎是全开的——
不设连接上限，不限启动并发，也没有告警。生产环境要靠自己在这些地方加约束。

## 二、引擎的自我了断

引擎是 Kyuubi 里最贵的资源：一份 Spark 进程动辄几 GB 内存，还占着集群里的
executor 槽位。所以最该被回收的是它。

回收的责任在引擎自己身上。引擎进程里跑着一段定时检查：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala:345
private[kyuubi] def startTerminatingChecker(stop: () => Unit): Unit = if (!isServer) {
  // initialize `_latestLogoutTime` at start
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
            error("Engine's SparkContext is stopped, terminating")
            stop()
          }
        }
      }
    }
    scheduleTolerableRunnableWithFixedDelay(
      timeoutChecker,
      checkTask,
      interval,
      interval,
      TimeUnit.MILLISECONDS)
  }
}
```

这段代码有三个容易看漏的点。

### 只有引擎侧会跑

`if (!isServer)` 是第一道门。`isServer` 在 `KyuubiSessionManager` 里返回 `true`，
在引擎侧的 `SparkSQLSessionManager` 里返回 `false`：

```scala
// externals/kyuubi-spark-sql-engine/.../session/SparkSQLSessionManager.scala:215
override protected def isServer: Boolean = false
```

所以这段检查只在引擎进程里生效。Kyuubi Server 侧没有对应的空闲自杀逻辑——
Server 上的会话什么时候关，是客户端的事，Server 不主动踢人。

### 空闲时间从「最后一个会话关掉」算起

`_latestLogoutTime` 只在 `closeSession` 里更新，而且会跳过保活探测用的会话：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala:124
def closeSession(sessionHandle: SessionHandle): Unit = {
  val session = handleToSession.remove(sessionHandle)
  if (session == null) {
    throw KyuubiSQLException(s"Invalid $sessionHandle")
  }
  if (!session.isForAliveProbe) {
    _latestLogoutTime = System.currentTimeMillis()
  }
  ...
}
```

判断条件是「空闲超过阈值」**并且**「当前没有活跃的用户会话」两个同时成立。
只满足前一个的时候不算空闲——引擎上还挂着会话，就不该自杀。

### 超时设成 0 会把整个检查器关掉

注意 `if (idleTimeout > 0)` 包住的是整个 `checkTask` 的调度，不只是空闲那个分支。
`kyuubi.session.engine.idle.timeout` 配成 0 或负数，「SparkContext 停了也自杀」这条
就不会再触发。要单独保留后者，得把 idle timeout 设成一个正数。

### 还有三个退出条件

上面这段是通用检查器，Spark 引擎另外加了三条。

**SparkContext 停了。** `isEngineContextStopped` 在基类里恒为 `false`，
Spark 引擎覆写成了 `spark.sparkContext.isStopped`：

```scala
// externals/kyuubi-spark-sql-engine/.../session/SparkSQLSessionManager.scala:231
override private[kyuubi] def isEngineContextStopped = {
  spark.sparkContext.isStopped
}
```

SparkContext 被人为停掉之后，引擎留着也没用，跟着退出。

**寿命到了。** `kyuubi.session.engine.spark.max.lifetime` 默认 0，表示不设上限。
设成比如 24 小时，引擎跑满 24 小时就开始退场：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/SparkSQLEngine.scala:165
private[kyuubi] def startLifetimeTerminatingChecker(stop: () => Unit): Unit = {
  val interval = conf.get(ENGINE_CHECK_INTERVAL)
  val maxLifetime = conf.get(ENGINE_SPARK_MAX_LIFETIME)
  val deregistered = new AtomicBoolean(false)
  if (maxLifetime > 0) {
    val gracefulPeriod = conf.get(ENGINE_SPARK_MAX_LIFETIME_GRACEFUL_PERIOD)
    val checkTask: Runnable = () => {
      val elapsedTime = System.currentTimeMillis() - getStartTime
      if (!shutdown.get && elapsedTime > maxLifetime) {
        if (deregistered.compareAndSet(false, true)) {
          info(s"Spark engine has been running for more than $maxLifetime ms," +
            s" deregistering from engine discovery space.")
          frontendServices.flatMap(_.discoveryService).foreach(_.stop())
        }
        ...
```

退场分两步。先从注册表里注销自己，不再接新会话；然后等现有会话跑完。
`kyuubi.session.engine.spark.max.lifetime.gracefulPeriod` 是给这个等待设的上限，
默认 0，表示永远等下去。宽限期到了还没断的连接会被强行断开。

**一直没等到第一个连接。** `kyuubi.session.engine.spark.max.initial.wait` 默认 60 秒，
只在 `CONNECTION` 共享级别下生效：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/SparkSQLEngine.scala:139
private[kyuubi] def startFastFailChecker(maxTimeout: Long): Unit = {
  val startedTime = System.currentTimeMillis()
  Utils.tryLogNonFatalError {
    ThreadUtils.runInNewThread("spark-engine-failfast-checker") {
      if (!shutdown.get) {
        while (backendService.sessionManager.getActiveUserSessionCount <= 0 &&
          System.currentTimeMillis() - startedTime < maxTimeout) {
          info("Waiting for the initial connection")
          Thread.sleep(Duration(10, TimeUnit.SECONDS).toMillis)
        }
```

按连接共享的引擎是「起一个等一个」的：客户端点一下才起引擎，等 60 秒没人来，
这个引擎就没必要存在了，直接退出省资源。

四个条件汇总成一张表：

| 条件 | 配置项 | 默认值 | 作用范围 |
|---|---|---|---|
| 空闲超时 | `kyuubi.session.engine.idle.timeout` | 30 分钟 | 所有引擎 |
| SparkContext 停止 | 无配置项 | — | Spark 引擎 |
| 寿命上限 | `kyuubi.session.engine.spark.max.lifetime` | 0（不限） | Spark 引擎 |
| 初始等待 | `kyuubi.session.engine.spark.max.initial.wait` | 60 秒 | 仅 `CONNECTION` 级别 |

检查间隔是 `kyuubi.session.engine.check.interval`，默认 1 分钟，最小 1 秒。
这个值决定了这四个条件的最小响应粒度——把空闲超时配成 5 分钟、检查间隔配成
1 分钟，实际的退出时间会在 5 到 6 分钟之间。

## 三、Server 侧的闸门

引擎自己会退，但 Server 侧的入口是不设防的。三个闸门分别管启动、连接和执行。

### 启动许可：一次最多起几个引擎

引擎启动是个重活——要拉起一个 JVM、连上 YARN 或 K8s、等应用注册成功。
几十个用户同时第一次查询，Server 同一时刻发起几十个启动请求，很容易把
Server 自己的机器压垮。

`kyuubi.server.limit.engine.startup` 是给这道闸门用的：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala:4223
val SERVER_LIMIT_ENGINE_CREATION: OptionalConfigEntry[Int] =
  buildConf("kyuubi.server.limit.engine.startup")
    .internal
    .doc("The maximum engine startup concurrency of kyuubi server. Highly concurrent engine" +
      " startup processes may lead to high load on the kyuubi server machine," +
      " this configuration is used to limit the number of engine startup processes" +
      " running at the same time to avoid it.")
    .version("1.8.0")
    .audience(SERVER)
    .immutable
    .intConf
    .createOptional
```

它是个 `OptionalConfigEntry`，**没设就不限**。设成 N 之后，Server 侧建一个
`Semaphore(N)`：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala:497
private def initEngineStartupProcessSemaphore(conf: KyuubiConf): Unit = {
  val engineCreationLimit = conf.get(KyuubiConf.SERVER_LIMIT_ENGINE_CREATION)
  engineCreationLimit.filter(_ > 0).foreach { limit =>
    engineStartupProcessSemaphore = Some(new Semaphore(limit))
  }
}
```

启动引擎时先抢许可，抢不到就等，等不到就超时：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala:272
MetricsSystem.tracing(_.incCount(ENGINE_TOTAL))
var acquiredPermit = false
try {
  if (!startupProcessSemaphore.forall(_.tryAcquire(timeout, TimeUnit.MILLISECONDS))) {
    MetricsSystem.tracing(_.incCount(MetricRegistry.name(ENGINE_TIMEOUT, appUser)))
    throw KyuubiSQLException(
      s"Timeout($timeout ms, you can modify ${ENGINE_INIT_TIMEOUT.key} to change it) to" +
        s" acquires a permit from engine builder semaphore.")
  }
  acquiredPermit = true
```

等的是 `kyuubi.session.engine.initialize.timeout`，默认 3 分钟。超时之后客户端拿到的是一个
明确报错的异常，而不是一个永远转圈的查询。

这里有个容易忽略的细节：`tryAcquire` 等待的时间上限和引擎启动的超时是同一个值。
许可一直拿不到时，等许可的时间会把整个启动预算耗光。

```mermaid
sequenceDiagram
    participant S as Session
    participant R as EngineRef
    participant M as Semaphore
    participant E as 引擎进程

    S->>R: 请求引擎
    R->>M: tryAcquire(init.timeout)
    alt 拿到许可
        M-->>R: permit
        R->>E: 启动进程
        E-->>R: 注册到 ZK
        R->>M: release()
        R-->>S: EngineRef
    else 超时
        M-->>R: false
        R-->>S: KyuubiSQLException
    end
```

许可的三个量都能从指标里读到：`kyuubi.engine.startup.permit.limit`、
`kyuubi.engine.startup.permit.available`、`kyuubi.engine.startup.permit.waiting`。
`waiting` 是队列长度，排队的人多说明闸门收紧了。

### 连接限额：谁能连、能连多少

连接数在会话打开的时候检查。三个维度各有一个上限：

| 配置项 | 维度 | 默认值 |
|---|---|---|
| `kyuubi.server.limit.connections.per.user` | 单个用户 | 不限 |
| `kyuubi.server.limit.connections.per.ipaddress` | 单个 IP | 不限 |
| `kyuubi.server.limit.connections.per.user.ipaddress` | 用户 + IP 组合 | 不限 |

限流的实现是三个计数器，超了就抛异常：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/SessionLimiter.scala
private def incrLimitCount(key: String, limit: Int, errorMsg: String): Unit = {
  val count = _counters.computeIfAbsent(key, _ => new AtomicInteger())
  if (count.incrementAndGet() > limit) {
    count.decrementAndGet()
    throw KyuubiSQLException(errorMsg)
  }
}
```

计数器是 `ConcurrentHashMap` 加 `AtomicInteger`，会话关闭时减回去。

限额之外还有三张名单：

- `kyuubi.server.limit.connections.user.unlimited.list`——名单里的用户不受任何上限约束。
- `kyuubi.server.limit.connections.user.deny.list` 和 `kyuubi.server.limit.connections.ip.deny.list`——
  名单里的用户或 IP 直接连不上。

同一个用户同时出现在两张名单里，deny 优先：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/SessionLimiter.scala:113
override def increment(userIpAddress: UserIpAddress): Unit = {
  val user = userIpAddress.user
  if (StringUtils.isNotBlank(user) && denyUsers.contains(user)) {
    val errorMsg =
      s"Connection denied because the user is in the deny user list. (user: $user)"
    throw KyuubiSQLException(errorMsg)
  }
  ...
  if (!unlimitedUsers.contains(user)) {
    super.increment(userIpAddress)
  }
}
```

限流器只在有限额或有黑名单时才创建，三个上限和两张黑名单全空的话，
`SessionLimiter` 根本不存在，每次连接也就没有额外的开销：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala:452
private def applySessionLimiter(
    userLimit: Int,
    ipAddressLimit: Int,
    userIpAddressLimit: Int,
    userUnlimitedList: Set[String],
    userDenyList: Set[String],
    ipDenyList: Set[String]): Option[SessionLimiter] = {
  if (Seq(userLimit, ipAddressLimit, userIpAddressLimit).exists(_ > 0) ||
    userDenyList.nonEmpty || ipDenyList.nonEmpty) {
    Some(SessionLimiter(...))
  } else {
    None
  }
}
```

批处理作业有自己的一套限额，配置项带 `batch`：
`kyuubi.server.limit.batch.connections.per.user`、
`kyuubi.server.limit.batch.connections.per.ipaddress`、
`kyuubi.server.limit.batch.connections.per.user.ipaddress`。
交互式和批处理各用一个 `SessionLimiter` 实例，互不干扰。

### 线程池：执行操作的地方有多少条线程

操作（Operation）的执行走线程池。Server 侧和引擎侧各有一组配置，
引擎侧的默认值回落到 Server 侧：

| 配置项 | 默认值 | 管什么 |
|---|---|---|
| `kyuubi.backend.server.exec.pool.size` | 100 | Server 侧执行线程数 |
| `kyuubi.backend.server.exec.pool.wait.queue.size` | 100 | Server 侧等待队列长度 |
| `kyuubi.backend.server.exec.pool.keepalive.time` | 60 秒 | 空闲线程存活时间 |
| `kyuubi.backend.server.exec.pool.shutdown.timeout` | 10 秒 | 关停等待时间 |
| `kyuubi.backend.engine.exec.pool.size` | 回落到 Server 侧 | 引擎侧执行线程数 |

线程池满了之后任务进等待队列，队列也满了就拒绝。三个量都进了指标：
`kyuubi.exec.pool.threads.alive`、`kyuubi.exec.pool.threads.active`、
`kyuubi.exec.pool.work_queue.size`。

这三个指标是排查「查询卡住」的第一站。`active` 长期贴着上限、`work_queue.size`
一直不为零，说明线程不够用——但也有可能是某个操作本身卡住了，把线程占死。

### 引擎探活：谁发现引擎不响应了

闸门管的是入口，还有个检查器管出口。Server 每隔一段时间检查所有会话的引擎连接：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala:472
private def startEngineAliveChecker(): Unit = {
  val interval = conf.get(KyuubiConf.ENGINE_ALIVE_PROBE_INTERVAL)
  val checkTask: Runnable = () => {
    allSessions().foreach {
      case session: KyuubiSessionImpl =>
        try {
          if (!session.checkEngineConnectionAlive()) {
            closeSession(session.handle)
            logger.info(s"The session ${session.handle} has been closed " +
              s"due to engine unresponsiveness (checked by the engine alive checker).")
          }
        } catch {
          case e: Throwable => warn(s"Error closing session ${session.handle}", e)
        }
```

检查间隔是 `kyuubi.session.engine.alive.probe.interval`，默认 10 秒。
判定「不响应」看两个条件：连接已经关了，或者对端标记了远端引擎异常。

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala:328
def checkEngineConnectionAlive(): Boolean = {
  if (client == null) return true // client has not been initialized
  if (client.engineConnectionClosed) return false
  !client.remoteEngineBroken
}
```

想更主动地探测，还有 `kyuubi.session.engine.alive.probe.enabled`——默认关闭，
打开后会额外建一个 companion Thrift 客户端，持续发简单请求探活。
相关的三个参数：`kyuubi.session.engine.alive.probe.interval`（默认 10 秒）、
`kyuubi.session.engine.alive.timeout`（默认 120 秒）、
`kyuubi.session.engine.alive.max.failures`（默认 3 次）。

## 四、引擎池

引擎池容易被误解成「预先起好 N 个引擎备用」。Kyuubi 不是这么做的。

池子里的引擎是别人（或别的 Server 实例）起好、注册到 ZK 里的现成引擎。
池子管的是**选哪个**，不是**起几个**。03 篇讲过引擎注册到 ZooKeeper 的那条路径，
这一篇只补池子的路由逻辑。

四个配置项：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `kyuubi.engine.pool.size` | -1 | 小于 1 不启用池子 |
| `kyuubi.engine.pool.name` | `engine-pool` | 池名，同时是 ZK 子路径 |
| `kyuubi.engine.pool.selectPolicy` | `RANDOM` | `RANDOM` 或 `POLLING` |
| `kyuubi.engine.pool.size.threshold` | 9 | 服务端上限，取值 `[1, 32]` |

池子的大小取两者的较小值：`min(kyuubi.engine.pool.size, threshold)`。
客户端配了 100、服务端阈值是 9，实际用的是 9，并且会打一条 warn：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala:133
case subdomain if clientPoolSize > 0 && (subdomain.isEmpty || enginePoolIgnoreSubdomain) =>
  val poolSize = math.min(clientPoolSize, poolThreshold)
  if (poolSize < clientPoolSize) {
    warn(s"Request engine pool size($clientPoolSize) exceeds, fallback to " +
      s"system threshold $poolThreshold")
  }
```

阈值存在的原因是：客户端连接串能填任何数，服务端需要一道上限来兜底。
`kyuubi.engine.pool.size.threshold` 是服务端配置（`audience(SERVER)`），
而且是 `immutable` 的——启动之后不能改。

选引擎的方式是算一个 subdomain。`RANDOM` 就是随机取一个下标，
`POLLING` 用注册表里的一个原子计数器轮着来：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala:141
val seqNum = enginePoolSelectPolicy match {
  case "POLLING" =>
    val snPath =
      DiscoveryPaths.makePath(
        s"${serverSpace}_${KYUUBI_VERSION}_${shareLevel}_${engineType}_seqNum",
        routingUser,
        clientPoolName)
    DiscoveryClientProvider.withDiscoveryClient(conf) { client =>
      client.getAndIncrement(snPath)
    }
  case "RANDOM" =>
    Random.nextInt(poolSize)
}
s"$clientPoolName-${seqNum % poolSize}"
```

`POLLING` 的计数器存在注册表里，不是本地内存。ZooKeeper 和 etcd 两套实现都提供了
`getAndIncrement`：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala:300
override def getAndIncrement(path: String, delta: Int = 1): Int = {
```

04 篇讲过这两套注册表的差别，这里补一句：正因为计数器在注册表里，
多台 Kyuubi Server 用 `POLLING` 时轮的是同一个序列，不会都从 0 开始抢同一个引擎。

池子还有一条容易忽略的生效前提：只有**没显式指定 subdomain**（或者显式设了
`kyuubi.engine.pool.ignoreSubdomain` 为 `true`）时，池子的路由才生效。
显式指定 subdomain 的会话会绕过池子，落到指定的那个引擎上。

## 五、残留

进程退出之后，磁盘上、集群里、数据库里还会剩下东西。这一章讲这些残留各自由谁清。

### 临时文件与 operation log

每次查询的 operation 日志都会落盘，目录结构是「会话目录 / 操作目录 / 日志文件」。
清理靠 `TempFileService`，它是个带过期时间的 Guava 缓存：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/service/TempFileService.scala
override def initialize(conf: KyuubiConf): Unit = {
  super.initialize(conf)
  val expireTimeInMs = conf.get(KyuubiConf.SERVER_TEMP_FILE_EXPIRE_TIME)
  val maxCountOpt = conf.get(KyuubiConf.SERVER_TEMP_FILE_EXPIRE_MAX_COUNT)
  expiringFiles = {
    val builder = CacheBuilder.newBuilder()
      .expireAfterWrite(expireTimeInMs, TimeUnit.MILLISECONDS)
      .removalListener((notification: RemovalNotification[String, String]) => {
        val pathStr = notification.getValue
        debug(s"Remove expired temp file: $pathStr")
        cleanupFilePath(pathStr)
      })
    maxCountOpt.foreach(builder.maximumSize(_))
    builder.build()
  }

  cleanupScheduler.scheduleAtFixedRate(
    () => expiringFiles.cleanUp(),
    0,
    Math.max(expireTimeInMs / 10, 100),
    TimeUnit.MILLISECONDS)
}
```

过期时间 `kyuubi.server.tempFile.expireTime` 默认 `P30D`，也就是 30 天。
清理线程的间隔是过期时间的十分之一，最少 100 毫秒。

`kyuubi.server.tempFile.maxCount` 是可选的上限，给缓存加个 `maximumSize`。
不设的话，磁盘上临时文件的数量上限就只由过期时间决定。

日志根目录有两套，Server 侧和引擎侧各一个：

| 配置项 | 默认值 | 谁用 |
|---|---|---|
| `kyuubi.operation.log.dir.root` | `server_operation_logs` | Server 侧 |
| `kyuubi.engine.operation.log.dir.root` | `engine_operation_logs` | 引擎侧 |

两个都是相对路径，实际落在工作目录下。

除了过期清理，JVM 退出时也会删——`TempFileCleanupUtils.deleteOnExit` 给每个路径
注册了退出钩子。所以正常重启不会留下垃圾，但 `kill -9` 除外，那条路走不到退出钩子。

### Spark on K8s 的 Driver Pod

Spark 自己收尾时会删掉 executor Pod 和 driver Service，Driver Pod 不在其列——
作业跑完，它只是变成 Completed 状态留在集群里。集群里没装 TTL-after-finished
控制器的话，Pod 不会自己消失，得有人去删。

Kyuubi 有一套定时清理机制来接手这件事。这里要分清两层：**清理任务默认就在跑，
但默认一个 Pod 都不删。**

机制在 `KubernetesApplicationOperation` 里。Server 初始化它的时候会起一个守护线程，
每隔 `kyuubi.kubernetes.spark.cleanupTerminatedDriverPod.checkInterval`
（默认 1 分钟）调一次 Guava cache 的 `cleanUp()`。这个 cache 用 `expireAfterWrite`
过期，保留期由 `kyuubi.kubernetes.terminatedApplicationRetainPeriod` 控制，默认 5 分钟。
应用终止时，Kyuubi 把应用状态塞进 cache；保留期一过，cache 淘汰这条记录，
淘汰回调（removal listener）才去调 K8s API 删 Pod。

Guava cache 的过期淘汰本来是惰性的，只有 cache 上发生读写时才会顺带清理。
这个定时线程就是来兜底的，保证没有新流量的时候也能按时腾出空间。

真正决定删不删的是策略配置：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala:1503
val KUBERNETES_SPARK_CLEANUP_TERMINATED_DRIVER_POD_KIND: ConfigEntry[String] =
  buildConf("kyuubi.kubernetes.spark.cleanupTerminatedDriverPod.kind")
    .doc("Kyuubi server will delete the spark driver pod after " +
      s"the application terminates for ${KUBERNETES_TERMINATED_APPLICATION_RETAIN_PERIOD.key}. " +
      "Available options are NONE, ALL, COMPLETED and " +
      "default value is None which means none of the pod will be deleted")
    .version("1.8.1")
    .stringConf
    .createWithDefault(KubernetesCleanupDriverPodStrategy.NONE.toString)
```

三个取值：

| 取值 | 删什么 |
|---|---|
| `NONE` | 什么都不删（默认） |
| `COMPLETED` | 只删跑完的 |
| `ALL` | 跑完的和失败的都删 |

淘汰回调每次都会触发，只是策略为 `NONE` 时算出来的 `shouldDelete` 是 false。
所以默认状态下用 Spark on K8s 跑批作业，Driver Pod 照样会一直堆着，
要显式把 `kind` 改成 `ALL` 或 `COMPLETED` 才有清理效果。

还有一条补漏的路径：Kyuubi 初始化 K8s client 的时候，会扫一遍带
`kyuubi_unique_key` 标签的存量 Pod，把已经终止的补登记进 cache
（`cleanTerminatedAppPodsOnKubernetesClientInitialize`）。
这样 Server 重启前留下的残留 Pod，也能被后来的清理器接住——前提仍然是 `kind` 不是 `NONE`。

### 数据库里的记录

metadata 表里记着批作业和会话这些信息。05 篇讲过批作业的记录怎么更新，
这一篇补一句清理：表里的记录不是自动全删的，
`kyuubi.metadata.search.window` 可以只返回最近一段时间内的记录，
但记录本身留在表里。

引擎注册信息走的是 ZooKeeper 的临时节点——Server 或引擎挂了，节点自动消失，
不需要谁去清。这是 Kyuubi 里用注册表机制代替清理任务的一个例子。

### 引擎日志

引擎启动日志是 spark-submit 的控制台输出。日志文件不是无限增长的——
旧文件会被回收重写，回收阈值是 `kyuubi.session.engine.log.timeout`，默认 1 天。
文件怎么放、怎么回收，第七章再展开。

## 六、指标

Kyuubi 用 Dropwizard 的 `MetricRegistry` 做指标收集，指标名统一带 `kyuubi.` 前缀。
采集链路是三段：业务代码埋点进注册表，注册表再分发给各个出口。

```mermaid
flowchart LR
    A["业务代码埋点<br/>MetricsSystem.tracing"] --> B["MetricRegistry"]
    B --> C1["Prometheus<br/>独立 Jetty :10019/metrics"]
    B --> C2["JMX"]
    B --> C3["JSON 文件"]
    B --> C4["Console"]
    B --> C5["SLF4J"]
    B --> C0["JVM 内建指标<br/>GC / 内存 / 线程 / 类加载"]
```

`kyuubi.metrics.enabled` 默认打开。`kyuubi.metrics.reporters` 决定用哪些出口，
默认只有 `PROMETHEUS`：

| Reporter | 出口 | 间隔配置项 |
|---|---|---|
| `PROMETHEUS` | HTTP 端点 | 无（拉模式） |
| `JMX` | MBean | 无 |
| `JSON` | JSON 文件 | `kyuubi.metrics.json.interval` |
| `CONSOLE` | 标准输出 | `kyuubi.metrics.console.interval` |
| `SLF4J` | 系统日志 | `kyuubi.metrics.slf4j.interval` |

三个带间隔的默认都是 5 秒。

### Prometheus 端点

Prometheus 的端点是一个**独立的 Jetty 实例**，不是挂在 Kyuubi Server 那个 REST
端口上的：

```scala
// kyuubi-metrics/src/main/scala/org/apache/kyuubi/metrics/PrometheusReporterService.scala
override def initialize(conf: KyuubiConf): Unit = {
  val port = conf.get(MetricsConf.METRICS_PROMETHEUS_PORT)
  val contextPath = conf.get(MetricsConf.METRICS_PROMETHEUS_PATH)
  ...
  httpServer = new Server()
  httpServerConnector = new ServerConnector(httpServer, new HttpConnectionFactory(httpConf))
  httpServerConnector.setPort(port)
```

端口 `kyuubi.metrics.prometheus.port` 默认 **10019**，路径
`kyuubi.metrics.prometheus.path` 默认 `/metrics`。端口有取值校验，
只能是 0（随机端口）或者 1024 到 65535 之间。

独立端口意味着 Prometheus 抓的是另一个进程监听地址，在多实例部署里要按实例
配不同的 target。开启 `kyuubi.metrics.prometheus.labels.instance.enabled` 之后，
每条指标会多一个 `instance` 标签，值是 `主机名:端口`：

```scala
if (conf.get(MetricsConf.METRICS_PROMETHEUS_LABELS_INSTANCE_ENABLED)) {
  val instanceLabel =
    Map("instance" -> s"${JavaUtils.findLocalInetAddress.getCanonicalHostName}:$port")
  context.addServlet(
    new ServletHolder(createPrometheusServletWithLabels(instanceLabel)),
    contextPath)
} else {
  val metricsServlet = new MetricsServlet(bridgeRegistry)
  context.addServlet(new ServletHolder(metricsServlet), contextPath)
}
```

这个功能是后加的（1.10.2），做法是自己拼 Prometheus 文本格式而不是用官方
servlet——因为官方 servlet 不支持加全局标签。

### 指标分组

指标常量集中在 `MetricsConstants` 一个文件里，按前缀分组：

| 前缀 | 组 | 典型指标 |
|---|---|---|
| `kyuubi.connection.` | 连接 | `opened`、`failed`、`total` |
| `kyuubi.thrift.http.connection.` | HTTP 连接 | 同上，按协议分 |
| `kyuubi.thrift.binary.connection.` | 二进制连接 | 同上 |
| `kyuubi.rest.connection.` | REST 连接 | 同上 |
| `kyuubi.engine.` | 引擎 | `total`、`failed`、`startup.time`、`timeout` |
| `kyuubi.engine.startup.permit.` | 启动许可 | `limit`、`available`、`waiting` |
| `kyuubi.operation.` | 操作 | `opened`、`failed`、`total`、`state`、`exec_time` |
| `kyuubi.backend_service.` | 后端服务调用 | `open_session`、`execute_statement`、`fetch_results` |
| `kyuubi.metadata.request.` | 元数据访问 | `opened`、`total`、`failed`、`retrying` |
| `kyuubi.exec.pool.` | 线程池 | `threads.alive`、`threads.active`、`work_queue.size` |
| `kyuubi.jetty.api.v1` | REST 接口 | 请求数 |
| `kyuubi.gc`、`kyuubi.memory_usage` 等 | JVM 内建 | GC 次数、堆内存、线程状态、类加载 |

JVM 那几组是自动注册的，不用埋点：

```scala
// kyuubi-metrics/src/main/scala/org/apache/kyuubi/metrics/MetricsSystem.scala
registry.registerAll(MetricsConstants.JVM, new JvmAttributeGaugeSet)
registry.registerAll(MetricsConstants.GC_METRIC, new GarbageCollectorMetricSet)
registry.registerAll(MetricsConstants.MEMORY_USAGE, new MemoryUsageGaugeSet)
registry.registerAll(
  MetricsConstants.BUFFER_POOL,
  new BufferPoolMetricSet(ManagementFactory.getPlatformMBeanServer))
registry.registerAll(MetricsConstants.THREAD_STATE, new ThreadStatesGaugeSet)
registry.registerAll(MetricsConstants.CLASS_LOADING, new ClassLoadingGaugeSet)
```

业务代码埋点用几个静态入口。计数用 `incCount`，耗时用 `timerTracing`：

```scala
// kyuubi-metrics/src/main/scala/org/apache/kyuubi/metrics/MetricsSystem.scala
def tracing[T](func: MetricsSystem => T): Unit = {
  maybeSystem.foreach(func(_))
}

@throws[Exception]
def timerTracing[T](name: String)(f: => T): T = {
  val startTime = System.nanoTime()
  try {
    f
  } finally {
    tracing(_.updateTimer(name, System.nanoTime() - startTime, TimeUnit.NANOSECONDS))
  }
}
```

`tracing` 在指标系统没起来时是空操作，所以埋点代码不需要判空。

## 七、日志与 Web UI

Kyuubi 的日志分三个地方。

**Server 侧的操作日志。** 每次查询在
`kyuubi.operation.log.dir.root`（默认 `server_operation_logs`）下建一个目录，
按会话 ID 和操作 ID 分层。日志内容是这条 operation 的执行过程。
05 篇讲过，批作业可以通过 `GET /api/v1/batches/{batchId}/localLog` 跟着日志。

**引擎侧的启动日志。** 引擎启动是 spark-submit，进程的标准输出被重定向到一个
文件里，文件名是 `<模块名>.log.<序号>`，比如 `kyuubi-spark-sql-engine.log.0`，
放在 `KYUUBI_WORK_DIR_ROOT` 下按代理用户分的目录里。

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/ProcBuilder.scala:178
private[kyuubi] lazy val engineLog: File = ProcBuilder.synchronized {
  val engineLogTimeout = conf.get(KyuubiConf.ENGINE_LOG_TIMEOUT)
  val currentTime = System.currentTimeMillis()
  val processLogPath = workingDir
  val totalExistsFile = processLogPath.toFile.listFiles { (_, name) => name.startsWith(module) }
  ...
  val newLogFile = new File(processLogPath.toFile, s"$module.log.$nextIndex")
```

旧文件不是删掉，是回收重写：找到一个修改时间早于
`kyuubi.session.engine.log.timeout`（默认 1 天）的文件，清空后拿它来写新日志。
所以引擎日志文件的数量是有上限的，不会无限增长。

**Kyuubi 自己的服务日志。** Server 进程走 log4j2，除了控制台输出还有三份审计日志：
`rest-audit.log`（REST 接口的审计）、`k8s-audit.log`（K8s 应用的审计）、
`operation-audit.log`（操作的审计）。日志目录是环境变量 `KYUUBI_LOG_DIR`，
默认 `${KYUUBI_HOME}/logs`。Server 进程的标准输出由启动脚本重定向成
`kyuubi-<用户>-<类名>-<主机名>.out`，也放在同一个目录里。

### Web UI

REST 前端默认带一个 Web UI，挂在 `/ui`：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiRestFrontendService.scala:136
server.addRedirectHandler("/", "/ui")
val servletHandler = JettyUtils.createStaticHandler("dist", "/ui")
```

`kyuubi.frontend.rest.ui.enabled` 默认打开，关掉之后 `/ui` 就只剩 REST 接口。
UI 里有 Engine UI 和 Batch UI 两个页面，分别对应 03 篇讲的引擎注册表和
05 篇讲的批作业。

### 没有内置告警

这一点单独拎出来说，因为很多人接完 Kyuubi 之后会去找告警配置，然后发现没有。

Kyuubi 只做两件事：把指标暴露出来，把日志写下来。什么时候该告警、
告警阈值定多少、告警发给谁，都不在它的职责范围内。

它自己只在日志里留了几条线索，最有用的是批作业的饥饿检测——
05 篇提过：作业提交之后超过 `kyuubi.batch.application.starvation.timeout`
（默认 3 分钟）还没起来，就打一条 warn。
剩下的都得靠自己的监控体系来做。

## 配置速查

这一篇涉及到的配置项：

| 配置项 | 默认值 | 管什么 |
|---|---|---|
| `kyuubi.session.engine.idle.timeout` | 30 分钟 | 引擎空闲自杀，0 或负数不自杀 |
| `kyuubi.session.engine.check.interval` | 1 分钟 | 引擎侧检查器的检查间隔 |
| `kyuubi.session.engine.spark.max.lifetime` | 0（不限） | Spark 引擎的寿命上限 |
| `kyuubi.session.engine.spark.max.lifetime.gracefulPeriod` | 0（一直等） | 退场时等会话断开多久 |
| `kyuubi.session.engine.spark.max.initial.wait` | 60 秒 | 等第一个连接的最长时间 |
| `kyuubi.session.engine.initialize.timeout` | 3 分钟 | 引擎启动超时，同时是抢许可的等待上限 |
| `kyuubi.session.engine.alive.probe.enabled` | `false` | 是否主动探测引擎存活 |
| `kyuubi.session.engine.alive.probe.interval` | 10 秒 | 探活间隔 |
| `kyuubi.session.engine.alive.timeout` | 120 秒 | 多久没探活成功算异常 |
| `kyuubi.session.engine.alive.max.failures` | 3 | 允许的探活失败次数 |
| `kyuubi.server.limit.engine.startup` | 未设置 | 同时启动的引擎数上限，internal |
| `kyuubi.server.limit.connections.per.user` | 未设置 | 单用户连接数上限 |
| `kyuubi.server.limit.connections.per.ipaddress` | 未设置 | 单 IP 连接数上限 |
| `kyuubi.server.limit.connections.per.user.ipaddress` | 未设置 | 用户 + IP 连接数上限 |
| `kyuubi.server.limit.connections.user.unlimited.list` | 空 | 不受连接数限制的用户 |
| `kyuubi.server.limit.connections.user.deny.list` | 空 | 禁止连接的用户，优先级高于白名单 |
| `kyuubi.server.limit.connections.ip.deny.list` | 空 | 禁止连接的 IP |
| `kyuubi.server.limit.batch.connections.per.user` | 未设置 | 批连接数上限，按用户 |
| `kyuubi.engine.pool.size` | -1 | 引擎池大小，小于 1 不启用 |
| `kyuubi.engine.pool.name` | `engine-pool` | 池名，也是注册表子路径 |
| `kyuubi.engine.pool.selectPolicy` | `RANDOM` | 选引擎的策略，`RANDOM` 或 `POLLING` |
| `kyuubi.engine.pool.size.threshold` | 9 | 服务端池大小上限，取值 `[1, 32]` |
| `kyuubi.engine.pool.ignoreSubdomain` | `false` | 忽略显式 subdomain，internal |
| `kyuubi.server.tempFile.expireTime` | `P30D` | 临时文件与 operation log 的过期时间 |
| `kyuubi.server.tempFile.maxCount` | 未设置 | 临时文件路径数量上限 |
| `kyuubi.operation.log.dir.root` | `server_operation_logs` | Server 侧操作日志根目录 |
| `kyuubi.engine.operation.log.dir.root` | `engine_operation_logs` | 引擎侧操作日志根目录 |
| `kyuubi.session.engine.log.timeout` | 1 天 | 引擎启动日志保留时间 |
| `kyuubi.kubernetes.spark.cleanupTerminatedDriverPod.kind` | `NONE` | Driver Pod 清理策略，默认不删 |
| `kyuubi.kubernetes.spark.cleanupTerminatedDriverPod.checkInterval` | 1 分钟 | 清理检查间隔 |
| `kyuubi.kubernetes.terminatedApplicationRetainPeriod` | 5 分钟 | 删除前保留多久 |
| `kyuubi.metrics.enabled` | `true` | 指标系统总开关 |
| `kyuubi.metrics.reporters` | `PROMETHEUS` | 指标出口，可多选 |
| `kyuubi.metrics.prometheus.port` | 10019 | Prometheus 端点端口 |
| `kyuubi.metrics.prometheus.path` | `/metrics` | Prometheus 端点路径 |
| `kyuubi.metrics.prometheus.labels.instance.enabled` | `false` | 是否加 instance 标签 |
| `kyuubi.metrics.console.interval` | 5 秒 | Console 出口间隔 |
| `kyuubi.metrics.json.interval` | 5 秒 | JSON 出口间隔 |
| `kyuubi.metrics.slf4j.interval` | 5 秒 | SLF4J 出口间隔 |
| `kyuubi.backend.server.exec.pool.size` | 100 | Server 侧执行线程数 |
| `kyuubi.backend.server.exec.pool.wait.queue.size` | 100 | Server 侧等待队列长度 |
| `kyuubi.backend.server.exec.pool.keepalive.time` | 60 秒 | 空闲线程存活时间 |
| `kyuubi.backend.server.exec.pool.shutdown.timeout` | 10 秒 | 关停等待时间 |
| `kyuubi.backend.engine.exec.pool.size` | 回落到 Server 侧 | 引擎侧执行线程数 |
| `kyuubi.frontend.rest.ui.enabled` | `true` | 是否启用 Web UI |

## 源码坐标

| 环节 | 关键类 | 路径 |
|---|---|---|
| 引擎自我了断 | `SessionManager` | `kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala` |
| Spark 引擎退出条件 | `SparkSQLEngine`、`SparkSQLSessionManager` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/` |
| 引擎启动许可 | `EngineRef`、`KyuubiSessionManager` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala` |
| 连接限流 | `SessionLimiter` | `kyuubi-server/src/main/scala/org/apache/kyuubi/session/SessionLimiter.scala` |
| 引擎探活 | `KyuubiSessionManager.startEngineAliveChecker` | `kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala` |
| 引擎池路由 | `EngineRef.subdomain` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala` |
| 注册表原子计数 | `ZookeeperDiscoveryClient`、`EtcdDiscoveryClient` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/` |
| 临时文件清理 | `TempFileService` | `kyuubi-common/src/main/scala/org/apache/kyuubi/service/TempFileService.scala` |
| 指标系统 | `MetricsSystem`、`MetricsConf` | `kyuubi-metrics/src/main/scala/org/apache/kyuubi/metrics/` |
| Prometheus 端点 | `PrometheusReporterService` | `kyuubi-metrics/src/main/scala/org/apache/kyuubi/metrics/` |
| 指标常量 | `MetricsConstants` | `kyuubi-metrics/src/main/scala/org/apache/kyuubi/metrics/` |
| 操作日志 | `OperationLog` | `kyuubi-common/src/main/scala/org/apache/kyuubi/operation/log/` |
| Web UI 挂载 | `KyuubiRestFrontendService` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiRestFrontendService.scala` |
| Driver Pod 清理 | `KubernetesApplicationOperation` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/KubernetesApplicationOperation.scala` |

> **一句话总结**：Kyuubi 的资源治理没有集中的管理器，它是分层的——引擎自己在空闲
> 30 分钟后退出，Server 侧用信号量、连接计数器和线程池设闸门，引擎池决定会话
> 落到哪个现成引擎上，残留物各由各的清理器处理；观测侧只有指标和日志，
> 告警得自己搭。

如果只能带走八句话：

1. **引擎自己会了断。** 空闲超过 `kyuubi.session.engine.idle.timeout`（默认 30 分钟）
    且没有活跃会话，引擎进程自己退出。检查器只在引擎侧生效，Server 侧不踢会话。
2. **把 idle timeout 设成 0 会连 SparkContext 检测一起关掉**，因为调度条件是
    `idleTimeout > 0`，不是只跳过空闲那个分支。
3. **引擎退出有四个条件**：空闲超时、SparkContext 停止、寿命上限、初始等待超时。
    后三个是 Spark 引擎特有的，其中初始等待只在 `CONNECTION` 共享级别下生效。
4. **启动许可和连接限额默认都不设。** `kyuubi.server.limit.engine.startup` 没配就是
    不限，这一项在源码里标了 `internal`；连接限额的三个上限也都得显式配。
5. **连接黑名单优先于白名单。** 同一个用户同时在 unlimited list 和 deny list 里，
    直接被拒绝连接。
6. **引擎池管的是路由，不是限流。** 池子里的引擎是注册表里现成的，
    池子只决定「用哪个」；池大小取 `min(size, threshold)`，服务端阈值 9 是硬上限。
7. **临时文件默认留 30 天，Driver Pod 默认一个都不删。** 后者的清理任务默认就在跑，
    是策略默认 `NONE` 让它不删。两个默认值都需要显式改，`kill -9` 之后退出钩子也指望不上。
8. **Kyuubi 不提供告警。** 它只暴露 Prometheus 指标和本地日志，告警规则要自己写。
    排查起步看 `kyuubi.exec.pool.threads.active` 和 `kyuubi.engine.startup.permit.waiting`。

## 参考资料

- [Apache Kyuubi 官方文档（v1.12.0）](https://kyuubi.readthedocs.io/en/v1.12.0/)
- [Kyuubi 配置项总览](https://kyuubi.readthedocs.io/en/v1.12.0/deployment/settings.html)
- [Kyuubi 监控与指标](https://kyuubi.readthedocs.io/en/v1.12.0/monitor/metrics.html)
- [Kyuubi Web UI](https://kyuubi.readthedocs.io/en/v1.12.0/client/ui/overview.html)
- 源码：`apache/kyuubi` 仓库 `v1.12.0`（commit `bca17a7b`）
- 系列上一篇：[Kyuubi 源码分析 05：批处理作业的提交与状态](/posts/2026/12/e0c9e820/)

