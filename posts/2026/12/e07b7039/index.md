# Kyuubi 源码分析 08：并发控制


<!--more-->

06 篇讲过 Server 侧有三道闸门，07 篇讲过引擎内部每个 operation 一个线程。
两篇都只是路过，没把它们当成一个整体看过。

这一篇补上这个整体：**Kyuubi 的并发控制不是一个功能，是四道各管一段的闸门，
用了三种不同的背压策略，而且闸门里的计数器归属并不严谨。**

先摆三个场景，都是运维时真会遇到的那种。

**场景一**：用户 A 反馈连不上 Kyuubi，报错是 `Connection limit per user reached`。
翻他的会话列表，一个会话都没有。他自己也困惑：他压根没连上过。

**场景二**：限流按 IP 配了 100，集群前面还挂了个网关，所有人的连接都从同一个 IP 出来。
限额看着像没配——200 个人同时连，一个都没被拦。

**场景三**：某条查询报 `Error submitting query in background, query rejected`，
客户端拿到的是失败。可 Spark UI 上那个 job 还在跑，占着 executor 不放。

**场景四**：集群前面挂了网关，某个用户反复重连若干次之后开始报
`Connection limit per user reached`，哪怕他一个会话都没成功建起来。

四个场景的根因不一样：第一个是计数器没归还，第二个是计数器被多减，
第三个是拒绝发生在语句已经发出去之后，第四个是连接被拒时留下的计数没人清。

本文的源码基线还是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），
路径相对仓库根目录。

| 章节 | 回答的问题 |
|---|---|
| 一、"并发"其实是四件事 | Kyuubi 管的是哪几种并发，哪一种完全不管 |
| 二、四道闸门 | 每道闸门归谁管、管到哪个维度、满了会怎样 |
| 三、三种背压策略 | 拒绝、超时失败、排队，症状各是什么 |
| 四、限额是"每实例"的 | 三台 Server 到底有几份额度 |
| 五、v1.12.0 的四个缺陷 | 限额为什么会失效，或者为什么把用户锁死 |
| 六、想按人限并发得自己拼 | FAIR pool 管什么、不管什么，业界怎么选 |
| 七、卡在哪一层 | 三个指标定位并发问题 |

## 一、"并发"其实是四件事

谈并发之前得先把它拆开。Kyuubi 源码里跟并发沾边的东西分属四个对象，
而这四个对象的并发度，分别由不同的一方决定。

| 并发对象 | 说的是什么 | 并发度由谁决定 |
|---|---|---|
| 连接并发 | 同一个用户能同时开几个会话 | Server 侧的连接限额 |
| 语句并发 | 同一个引擎里能同时跑几条语句 | Server 与引擎两侧的 execPool |
| 引擎并发 | 能同时启动几个引擎、能同时存活几个引擎 | 启动许可信号量（只管前者） |
| 任务并发 | 一条 SQL 内部 Spark 的 task 能并行到什么程度 | 集群 core 数与 Spark 调度模式 |

这张表里最值得看的是最后一行：**Kyuubi 的并发控制止步于 Spark 之前**。
一条 SQL 拆成多少个 task、这些 task 怎么抢 core，是 Spark 的事，Kyuubi 一个字都不管。
换句话说，前面几层的"并发 100"落到 Spark 这一层，完全可能同时只有 1 个 job 在跑。

这张图是全文的骨架，后面每一道闸门都对应其中一格：

```mermaid
flowchart TB
    A["连接并发<br/>同时开几个会话"] --> A1["闸门一 连接限额<br/>SessionLimiter"]
    B["语句并发<br/>同时跑几条语句"] --> B1["闸门二 执行线程池<br/>execPool"]
    C["引擎并发<br/>同时启动几个引擎"] --> C1["闸门三 启动许可<br/>Semaphore"]
    D["引擎并发<br/>同时存活几个引擎"] --> D1["没有闸门<br/>只能靠引擎自己退出"]
    E["任务并发<br/>一条 SQL 拆几个 task"] --> E1["闸门四 Spark 调度器<br/>FAIR pool"]
    classDef gap fill:#fde2e2,stroke:#c0504d
    class D1 gap
```

### 1.1 引擎并发只管了一半

「同时启动几个引擎」有闸门，`kyuubi.server.limit.engine.startup` 管的就是它。
「同时存活几个引擎」没有闸门——Server 侧没有一个按用户或全局计数的引擎数上限。

它只有三个间接的约束：

- 引擎空闲太久会自己退出（06 篇）；
- 引擎池 `kyuubi.engine.pool.size` 决定复用哪个现成引擎，不是限制有几个（06 篇）；
- 启动要走启动许可，所以"起得多"会被限速，"活得久"不会。

所以"某个用户开了 50 个引擎把集群打爆"这种事，Kyuubi 原生不管。
真要防，得靠引擎侧的资源隔离，或者在 Kyuubi 前面放一层配额网关。

## 二、四道闸门

四道闸门分布在请求链的不同位置上，管的东西也不一样。
这一节逐个拆开，先不管它们之间的配合问题。

### 2.1 闸门一：连接限额

这是唯一一道**按人**设限的闸门，配置项在 `KyuubiConf` 里是三个维度加三个名单：

| 配置项 | 维度 | 默认值 |
|---|---|---|
| `kyuubi.server.limit.connections.per.user` | 单个用户 | 不限 |
| `kyuubi.server.limit.connections.per.ipaddress` | 单个 IP | 不限 |
| `kyuubi.server.limit.connections.per.user.ipaddress` | 用户 + IP 组合 | 不限 |
| `kyuubi.server.limit.connections.user.unlimited.list` | 白名单，不计入限额 | 空 |
| `kyuubi.server.limit.connections.user.deny.list` | 黑名单，直接拒绝 | 空 |
| `kyuubi.server.limit.connections.ip.deny.list` | IP 黑名单 | 空 |

实现是三个计数器（用户、IP、用户+IP 各一个），检查发生在 `openSession`：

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

这里有四个容易忽略的性质，后面第五章要用到：

1. **超限即拒**，在 OpenSession 阶段就失败，语句还没开始跑；
2. **被拒的连接不占额度**——但只对拒绝它的那个 key 成立，
   排在它前面几个 key 的加法没退回去（见 5.2 节）；
3. **白名单用户整体跳过**，三个计数器一个都不加；
4. **它数的是会话，不是语句**。一个用户开一个会话跑一百条 SQL，限额一次都不涨。

第 4 条意味着：**连接限额不是语句并发限流**。想限制"一个用户最多同时跑几条 SQL"，
这个配置帮不上忙。

### 2.2 闸门二：执行线程池

Server 侧和引擎侧各有一个 execPool，配置项成对出现，引擎侧默认回落到 Server 侧：

| 配置项 | 默认值 | 管什么 |
|---|---|---|
| `kyuubi.backend.server.exec.pool.size` | 100 | Server 侧执行线程数 |
| `kyuubi.backend.server.exec.pool.wait.queue.size` | 100 | Server 侧等待队列长度 |
| `kyuubi.backend.engine.exec.pool.size` | 回落到 Server 侧 | 引擎侧执行线程数 |
| `kyuubi.backend.engine.exec.pool.wait.queue.size` | 回落到 Server 侧 | 引擎侧等待队列长度 |

线程池的实现是有界队列加固定线程：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/util/ThreadUtils.scala
def newDaemonQueuedThreadPool(
    poolSize: Int,
    poolQueueSize: Int,
    keepAliveMs: Long,
    threadPoolName: String): ThreadPoolExecutor = {
  val nameFactory = new NamedThreadFactory(threadPoolName, daemon = true)
  val queue = new LinkedBlockingQueue[Runnable](poolQueueSize)
  val executor = new ThreadPoolExecutor(
    poolSize, poolSize, keepAliveMs, TimeUnit.MILLISECONDS, queue, nameFactory)
  executor.allowCoreThreadTimeOut(true)
  executor
}
```

线程池满了任务进队列，队列也满了直接抛 `RejectedExecutionException`。

这里有个容易被忽略的细节：**Server 侧这 100 个线程不是在跑 SQL，是在等。**
往这个池子里 submit 的任务有两类：

- `LaunchEngine`——启动引擎，占住线程直到引擎注册成功或失败；
- `ExecuteStatement` 的轮询任务——盯着引擎那边的查询，占住线程直到查询结束。

也就是说，一条跑十分钟的查询，会占住 Server 一个线程十分钟；
一次引擎启动也会占住一个线程，启动慢的时候这个占用还会拉长。
两类任务在同一个池子里，谁也不比谁优先。

### 2.3 闸门三：引擎启动许可

引擎启动是重活：要拉起一个 JVM、连上 YARN 或 K8s、等应用注册成功。
几十个用户同时第一次查询，Server 同一时刻发起几十个启动请求，很容易把自己压垮。

`kyuubi.server.limit.engine.startup` 给这道闸门用的，它是个信号量：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
if (!startupProcessSemaphore.forall(_.tryAcquire(timeout, TimeUnit.MILLISECONDS))) {
  MetricsSystem.tracing(_.incCount(MetricRegistry.name(ENGINE_TIMEOUT, appUser)))
  throw KyuubiSQLException(
    s"Timeout($timeout ms, you can modify ${ENGINE_INIT_TIMEOUT.key} to change it) to" +
      s" acquires a permit from engine builder semaphore.")
}
```

三个细节：

1. **许可的边界在"提交进程返回"这里**。集群部署（YARN / K8s）下提交进程很快就返回，许可随之释放，
   后面"等引擎注册成功"那段不再占着；本地部署没有单独的提交进程，许可一直占到引擎注册成功。
   引擎正常跑着的时候不占许可。
2. **等待是有限时的**，拿不到就抛异常，不会一直排下去。
3. **等待用的超时和引擎注册用的超时是同一个值**：`kyuubi.session.engine.initialize.timeout`，默认 180 秒。

第 3 条有个副作用：排队等许可的时间会吃掉引擎注册的时间。
许可抢不到时报的错，和"引擎启动超时"报的是同一句模板，
排查时很容易把"启动许可不够"误判成"引擎起不来"。

### 2.4 闸门四：Spark 调度器

最后一道在 Spark 那边。Kyuubi 把一个 pool 名字塞进 Spark 的 local property：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/
// SparkOperation.scala
schedulerPool match {
  case Some(pool) =>
    spark.sparkContext.setLocalProperty(SPARK_SCHEDULER_POOL_KEY, pool)
  case None =>
}
```

`SPARK_SCHEDULER_POOL_KEY` 就是 `spark.scheduler.pool`，
配置项是 `kyuubi.operation.scheduler.pool`，没配就不设。
而这个配置项自己的文档里写得很清楚：**必须先把 `spark.scheduler.mode` 改成 FAIR 才生效**，
FIFO 模式下 Spark 根本不看 pool。

## 三、三种背压策略

四道闸门在"满了"的时候，行为并不一样。归纳下来是三种策略：拒绝、超时失败、排队。

| 闸门 | 满了会怎样 | 客户端看到什么 |
|---|---|---|
| 连接限额 | 当场拒绝 | `Connection limit per user reached` |
| execPool（Server / 引擎） | 排队 100 个，再满就拒绝 | `Error submitting query in background, query rejected` |
| 启动许可 | 等待，超时放弃 | `Timeout(...) to acquires a permit from engine builder semaphore` |
| Spark 调度器 | 一直排队 | 不报错，Spark UI 上排队 |

**Kyuubi 层基本不排队。** 唯一能排的地方是 execPool 那 100 个位置的等待队列，
超出这个数就是失败。真正会无限期排队的只有 Spark。

这个差别决定了重试策略：Kyuubi 层报出来的失败，重试只会再失败一次；
但重试也不是没代价——下一次重试会真的多跑一份作业。

### 3.1 拒绝发生在语句发出去之后

Server 侧 `ExecuteStatement` 的执行顺序值得单独看一眼：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/ExecuteStatement.scala
override protected def runInternal(): Unit = {
  if (isTimeoutMonitorEnabled) {
    addTimeoutMonitor(queryTimeout)
  }
  executeStatement()
  val sessionManager = session.sessionManager
  val asyncOperation: Runnable = () => waitStatementComplete()
  try {
    val opHandle = sessionManager.submitBackgroundOperation(asyncOperation)
    setBackgroundHandle(opHandle)
  } catch onError("submitting query in background, query rejected")

  if (!shouldRunAsync) getBackgroundHandle.get()
}
```

`executeStatement()` 排在前面，它做的事是把语句**发给引擎**（引擎侧收到的 `runAsync` 固定是 true）。
真正提交到线程池的，是后面那个"盯着这条查询"的轮询任务。

于是 Server 的 execPool 满了的时候，顺序是这样的：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant KS as Kyuubi Server
    participant E as 引擎
    participant P as Server execPool
    C->>KS: ExecuteStatement
    KS->>E: 转发语句，异步
    E-->>KS: 引擎开始执行
    KS->>P: 提交盯查询的任务
    P--xKS: 队列已满，拒绝
    KS-->>C: query rejected
    Note over E: job 继续在集群里跑
```

走到最后一步，客户端拿到的是失败，引擎那边的 job 却还在跑，占着 executor 不放。
客户端如果照着"失败就重试"的常规做法处理，集群上就会多出一份重复作业。

引擎侧的拒绝是干净的：任务没进池，`spark.sql` 根本没被执行。
Server 侧这个顺序问题，是 Kyuubi 并发控制里最需要提醒使用者注意的一处。

## 四、限额是"每实例"的

三道 Kyuubi 自己的闸门，作用域都是**单个 Kyuubi Server 进程**：

- 连接限额的计数器是进程内的一个 `ConcurrentHashMap`；
- execPool 是进程内的线程池；
- 启动许可是进程内的 `Semaphore`。

Kyuubi 里真正跨实例共享的，主要是两样东西：引擎注册表（ZooKeeper 或 etcd）和批处理作业的 metadata 表。
交互式会话这条链上，没有任何全局计数器。

所以三台 Kyuubi Server 各配 `per.user = 10`，实际额度是 30，不是 10。
想在集群层面限住总量，Kyuubi 交互式会话这条链给不了这个能力，
得自己在前面放一层网关，或者把配额做进引擎侧（YARN 队列、K8s ResourceQuota）。

批处理那条链不一样：它先写 metadata 表再由实例提交，
调度状态落在数据库里，跨实例可见。05 篇讲过那条链，这里不重复。

## 五、v1.12.0 的四个缺陷

这一节是本文的重点。前两篇讲过 Server 侧有闸门，但没讲闸门里的计数器怎么加减。
读 v1.12.0 的 `SessionLimiter` 会发现：**加和减并不对称**。

它的全貌是这样的：`increment` 给用户、IP、用户+IP 三个计数器各加一，
`decrement` 给这三个各减一。两个方法看起来是对称的，问题出在调用它们的时机上。

四个缺陷分两种症状：前两个让用户被**锁在门外**（他没开会话，却被说超限），
后两个让限额**悄悄放松**（该拦的没拦住）。

```mermaid
flowchart TB
    OPEN["openSession 先加计数"] --> INC["increment<br/>依次给三个 key 加一"]
    OPEN --> CREATE["再建会话"]
    CREATE -->|"成功"| CLOSE["closeSession 时减一"]
    CREATE -->|"失败：配置校验不过"| LEAK["计数留在原地<br/>缺陷一"]
    INC -->|"中途被拒：前面几个 key 不回滚"| LEAK2["前面几个 key 的计数留下<br/>缺陷二"]
    INC -->|"unlimited.list 用户直接跳过"| SKIP["三个计数器都不加"]
    SKIP --> CLOSE
    CLOSE -->|"但 closeSession 照减不误"| OVER["同 IP 的额度被白名单用户吃掉<br/>缺陷三"]
    CLOSE -->|"两个线程同时关一个会话"| RACE["减了两次<br/>缺陷四"]
```

### 5.1 缺陷一：会话创建失败，额度不归还

`openSession` 的顺序是先加计数，再建会话：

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
    ...
  }
}
```

而"建会话"这一步会做配置校验。`AbstractSession` 里那行 `normalizedConf` 是个 `val`，
校验不通过就直接在构造函数里抛异常：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/AbstractSession.scala
val normalizedConf: Map[String, String] = sessionManager.validateAndNormalizeConf(conf)
```

`validateKey` 遇到被禁掉的配置项会抛异常，比如命中 `kyuubi.session.conf.restrict.list` 的键，
或者带 `env:` 前缀的键。

问题出在这个会话**从来没进过 `handleToSession`**——它死在构造函数里。
归还计数的 `closeSession` 只对已登记的会话跑，所以这一次加的计数留在了原地。

后果是：用户每次带一个被禁掉的配置项来连接，计数就 +1 且不归还。
失败次数攒到 `kyuubi.server.limit.connections.per.user` 之后，
这个用户**即使一个会话都没开**，也会被 `Connection limit per user reached` 拒在门外，
一直拒到 Server 重启。

上游把它记成了 KYUUBI #7759，标题是
"Reduce the connection limit count when session creation fails"。

### 5.2 缺陷二：连接被拒时，前面几个 key 的计数不回滚

`increment` 是挨着给三个 key 加计数的：先 `user:ipaddress`，再 `user`，最后 `ipaddress`。
而 `incrLimitCount` 一旦发现某个 key 超限就抛异常，它只把**自己那一个** key 的加法退回去：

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

排在它前面、已经加过的 key 就留在那里了。而这个会话根本没开起来，
`closeSession` 不会为它跑，那部分计数也就没人还。

于是有两条独立的锁死路径：

- 被 `per.ipaddress` 拒掉的每一次连接，都会给这个用户的 `user` 和 `user:ipaddress`
  各留下一个计数；
- 被 `per.user` 拒掉的每一次连接，会给 `user:ipaddress` 留下一个计数。

攒够了，同样是"用户没开会话却被拒在门外"，一直拒到 Server 重启。
这个在网关后面尤其明显：共享出口 IP 被打满的时候，每个还在尝试连接的用户
都在悄悄消耗自己的额度。

上游把它记成了 KYUUBI #7802，
"Give back the counted keys when the session limiter rejects a session"。
修法是记下已经加过哪些 key，后面那个 key 拒绝时把前面的都还回去。

### 5.3 缺陷三：白名单用户把别人的额度减没了

白名单用户的处理在 `increment` 里：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/SessionLimiter.scala
override def increment(userIpAddress: UserIpAddress): Unit = {
  val user = userIpAddress.user
  ...
  if (!unlimitedUsers.contains(user)) {
    super.increment(userIpAddress)
  }
}
```

白名单里的用户，`super.increment` 整个跳过——用户、IP、用户+IP 三个计数器一个都不加。

但 `decrement` 没有被重写，它不看白名单，照减不误：

```scala
override def decrement(userIpAddress: UserIpAddress): Unit = {
  val user = userIpAddress.user
  val ipAddress = userIpAddress.ipAddress
  if (userLimit > 0 && StringUtils.isNotBlank(user)) {
    decrLimitCount(user)
  }
  if (ipAddressLimit > 0 && StringUtils.isNotBlank(ipAddress)) {
    decrLimitCount(ipAddress)
  }
  ...
}
```

一个无限额用户关掉会话：用户计数被减（本来就没加，减到 0 停住，无害），
但 IP 计数和用户+IP 计数也被减了（本来就没加）。于是**同一个 IP 上其他用户的额度，
被白名单用户"吃掉"了**。

在网关后面（所有人共用一个出口 IP），白名单用户一多，
IP 计数就长期被压在 0 附近，`kyuubi.server.limit.connections.per.ipaddress` 也就形同虚设。

这是 KYUUBI #7804（"Give back the session limiter count only for a session that holds it"）
里列的第二条。

### 5.4 缺陷四：并发关闭同一个会话，额度被减两次

`closeSession` 是在 `finally` 里减计数的：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala
override def closeSession(sessionHandle: SessionHandle): Unit = {
  val session = getSession(sessionHandle)
  try {
    super.closeSession(sessionHandle)
  } finally {
    session match {
      case _: KyuubiBatchSession =>
        batchLimiter.foreach(_.decrement(UserIpAddress(session.user, session.ipAddress)))
      case _ =>
        limiter.foreach(_.decrement(UserIpAddress(session.user, session.ipAddress)))
    }
  }
}
```

`getSession` 拿到会话之后、真正从 `handleToSession` 里 remove 之前，有一个窗口。
空闲会话检查器、引擎探活检查器、客户端自己，三个都可能同时去关同一个会话：
两个都通过了 `getSession`，其中一个 remove 时拿到 null，抛 `Invalid SessionHandle`——
但 `finally` 里的减法照样执行了。

结果是额度被多减一次，限额比配置的松。这条同样是 #7804 里列的。

### 5.5 修到哪一步了

| 版本或分支 | 缺陷一 #7759 | 缺陷二 #7802 | 缺陷三、四 #7804 |
|---|---|---|---|
| v1.12.0（本文基线） | 有 | 有 | 有 |
| v1.13.0 | 已修 | 已修 | 有 |
| master | 已修 | 已修 | 已修 |
| branch-1.12 | 已修 | 已修 | 已修 |
| branch-1.13 | 已修 | 已修 | 已修 |

三个补丁在 GitHub 上对应 apache/kyuubi 的 #7760、#7803、#7806，都已合入 master。
截至目前最新的正式版本是 v1.13.0，它修掉了 #7759 和 #7802；
#7804 已经在 master 和 1.12、1.13 维护分支上，但还没进任何正式版本。

修法的思路都一样：**给额度一个明确的归属**。

`#7759` 的做法比较直接——在 `createSession` 里把会话包一层 try，
构造失败就把 `openSession` 加的计数还回去。

`#7802` 的做法是记下已经加过哪些 key，拒绝时把前面的都还回去。

`#7804` 最彻底：它给会话加了一个 `AtomicBoolean` 标记，
表示"这次连接确实被限额计过数"，只有带标记的会话在关闭时才归还额度；
白名单用户因为压根没被计数，关闭时也不会再减。
这个标记用 `getAndSet(false)` 取，所以多个线程同时关一个会话，也只会归还一次。

`#7804` 的提交说明里还顺手记了一件事：限额被拒绝时抛的是一种新的
`SessionLimiterRejectedException`，`openSession` 原样透传给客户端，
既保留限额自己的报错文案，也不计入 `kyuubi.connection.failed`。

### 5.6 四个缺陷的共同点

四个缺陷指向同一件事：**计数器的归属没定义清楚**。
谁加了、谁该减、什么时候减，三者对不上。

这是并发控制里很典型的一类 bug——闸门本身没毛病，
毛病出在闸门外面那几行负责加减计数的代码。
Kyuubi 这段代码不长，却刚好踩在坑上。

## 六、想按人限并发，得自己拼

把前面几节串起来，Kyuubi 原生能给的并发控制就这些：
连接数上限、会话数上限、语句数上限（靠线程池间接实现），还有 Spark 侧的 pool 划分。
**"每个用户最多同时跑 N 条语句"这件事，原生做不到。**

要做，得自己拼三块：Spark 的 FAIR 调度池、资源队列、引擎隔离。
这三块的作用范围不一样，先把边界划清楚，再决定要不要开。

### 6.1 FAIR 调度池：怎么配

Kyuubi 侧只做一件事——把 pool 名字塞进 Spark 的 local property：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/
// SparkOperation.scala
schedulerPool match {
  case Some(pool) =>
    spark.sparkContext.setLocalProperty(SPARK_SCHEDULER_POOL_KEY, pool)
  case None =>
}
```

`SPARK_SCHEDULER_POOL_KEY` 是 `spark.scheduler.pool`，
取值来自会话参数 `kyuubi.operation.scheduler.pool`。
要让这套东西跑起来，三处得同时对上：

**引擎侧**（引擎的 `conf` 里）：

```properties
spark.scheduler.mode FAIR
spark.scheduler.allocation.file /path/to/fairscheduler.xml
```

`spark.scheduler.allocation.file` 不配的话，Spark 会去 classpath 上找
`fairscheduler.xml`，一般就放在引擎的 `conf` 目录里。

**引擎侧**（pool 的定义）：

```xml
<?xml version="1.0"?>
<allocations>
  <pool name="team_a">
    <minShare>2</minShare>
    <weight>1</weight>
    <schedulingMode>FIFO</schedulingMode>
  </pool>
  <pool name="team_b">
    <minShare>4</minShare>
    <weight>2</weight>
    <schedulingMode>FIFO</schedulingMode>
  </pool>
</allocations>
```

三个字段是 Spark 的 schema，语义都在 `FairSchedulableBuilder` 里：

| 字段 | 含义 |
|---|---|
| `minShare` | 集群再忙也保证给这个 pool 的 core 数 |
| `weight` | 满足 minShare 之后，几个 pool 分剩余资源的权重 |
| `schedulingMode` | pool 内部是 FIFO 还是 FAIR |

**会话侧**（指定用哪个 pool）：

```sql
SET kyuubi.operation.scheduler.pool=team_a;
```

这是会话参数，可以从 JDBC URL 传，也可以像上面这样在连接后用 `SET` 切。
Kyuubi 自己的测试用例就是这么写的：先 `SET` 成 `p0` 跑一个长查询，
再 `SET` 成 `p1` 跑另一个，验证后者不用等前者结束。

三个默认值行为要留意，它们都不报错：

- **没放 xml 文件**：Spark 建一个叫 `default` 的池，`minShare=0`、`weight=1`，
  调度模式跟随 `spark.scheduler.mode`；
- **pool 名字和 xml 对不上**：Spark 动态建一个同名的新池，参数还是那三个默认值。
  看起来配置生效了，实际一点隔离都没拿到。Spark 自己的测试用例 `PoolSuite`
  里把这个行为写得很明白；
- **不管怎样**，Spark 最后都会保证存在一个 `default` 池。

### 6.2 FAIR 能管什么，不能管什么

FAIR 调度管的是 **task 级的资源分配**：哪个 pool 先拿 core、每个 pool 分到多少。
它不管 executor 数量、不管单个 job 内部的并行度，也不管队列和 namespace 那一层。

真正决定隔离效果的是**引擎边界**，不是 pool。
Kyuubi 自己的文档把这件事说得很直接：

> Fair Scheduler Pools can only provide low isolation within a Spark application.

> In essence, resource isolation such as CPU/memory/IO should be something that resource
> managers like YARN and Kubernetes should do. Doing logical isolation at the computing layer
> is unlikely to work well.

——出自 Kyuubi 官方文档 `docs/overview/kyuubi_vs_thriftserver.md`。
同一份文档给出的 Kyuubi 路线是"按租户隔离引擎"：
每个用户拿到属于自己的引擎，资源来自用户有权限的队列或 namespace。

社区里的分析口径跟官方一致：FAIR pool 解决的是公平调度，不是资源隔离。

所以"业界推荐 Kyuubi 开启 FAIR 吗"这个问题，答案是分层的：

- **拿 FAIR 当多租户隔离手段**——官方文档没有这个推荐，官方明确说这条路不好走；
- **拿 FAIR 治某个租户的大查询压住其他人**——这是它该干的活，
  但前提是这些人的查询确实跑在同一个引擎里。

而默认配置下，`kyuubi.engine.share.level` 是 `USER`：每个用户一个引擎，
跨用户的隔离已经由引擎边界提供了，FAIR 的作用域只剩引擎内部。
换句话说，**默认配置下开 FAIR，多半是在解决一个不存在的问题**。

值得开的两类场景：

- `share level` 调到了 `GROUP` 或 `SERVER`，多个租户共用一个引擎，
  需要防止某个租户的大查询把引擎吃干；
- 保持 `USER` 级，但一个用户自己有几类负载（报表 ETL 和交互查询）互相挤占，
  想在引擎内部分开。

不值得开的场景：保持默认的 `USER` 级，跨用户之间本来就不共享引擎，
再配 FAIR 只会多一层需要维护的 xml。

### 6.3 资源队列：按人切集群资源

YARN 队列、K8s ResourceQuota，这是集群侧的事。
Kyuubi 这一层能做的只是把 `spark.yarn.queue` 之类的配置透传给引擎。

按 Kyuubi 官方文档的说法，这一层才是资源隔离该待的地方。

### 6.4 引擎隔离：让"按人"有落点

`kyuubi.engine.share.level` 决定谁共用一个引擎（03 篇），五档从
`CONNECTION`（一连接一引擎）到 `SERVER`（全集群一个引擎），
隔离程度递减，复用程度递增，默认是 `USER`。

共享级别越低，隔离越好，但引擎数越多。
这跟并发控制是一对权衡：**隔离了，同样的集群资源能承载的并发总数反而下降**。

### 6.5 三块怎么配

| 想要的效果 | 靠哪一块 |
|---|---|
| 一个用户最多开 N 个会话 | Kyuubi 的连接限额（原生） |
| 一个用户在引擎内最多占 N 个 core | FAIR 调度池 |
| 一个部门独占一部分集群资源 | YARN 队列 / K8s ResourceQuota |
| 一个用户的数据别人看不见 | 引擎隔离（share level）+ 权限 |

## 七、卡在哪一层

排查并发问题，先看三个指标，它们分别对应三道闸门：

| 指标 | 对应闸门 | 说明什么 |
|---|---|---|
| `kyuubi.exec.pool.threads.active` | 执行线程池 | 长期贴着上限，Server 侧线程不够用 |
| `kyuubi.exec.pool.work_queue.size` | 执行线程池 | 长期不为零，有任务在排队 |
| `kyuubi.engine.startup.permit.waiting` | 启动许可 | 有线程在等许可，引擎起得慢 |

然后按报错信息定位到具体哪一层：

1. 报 `Connection limit per user reached`——连接闸门，跟线程池无关；
2. 报 `query rejected`——execPool 满了，看错误来自 Server 侧还是引擎侧；
3. 报 `Timeout ... acquires a permit`——启动许可，注意它和"引擎启动超时"是同一句模板；
4. 什么都不报，只是慢——到 Spark 层去看排队。

第 2 条有个坑：Server 侧的拒绝发生在语句已经发给引擎之后（3.1 节），
所以在 Spark UI 上找到对应的 job 还活着，是正常现象，不是看错了。

## 结语

> **Kyuubi 的并发控制是四道闸门、三种背压策略，而闸门里的计数器在 v1.12.0 里并不可靠。**

如果只能带走三句话：

1. **Kyuubi 基本不排队。** 线程池满了就是失败，重试只会让集群多干一份活。
2. **限额是每实例的。** 多台 Server 的配额要自己乘，全局限额得靠网关或者引擎侧。
3. **计数器必须有明确的归属。** v1.12.0 的四个缺陷全都出在"谁加了、谁该减"没对上，
   v1.13.0 修掉了前两个，#7804 修掉的两个已经在 master 和 1.12、1.13 维护分支上，
   但还没进任何正式发布版本。

## 源码坐标

| 位置 | 内容 |
|---|---|
| `kyuubi-common/.../config/KyuubiConf.scala:3477` | 三个连接限额配置项 |
| `kyuubi-common/.../config/KyuubiConf.scala:4224` | `kyuubi.server.limit.engine.startup` |
| `kyuubi-common/.../config/KyuubiConf.scala:2739` | `kyuubi.operation.scheduler.pool` |
| `kyuubi-common/.../config/KyuubiConf.scala:2578` | `kyuubi.engine.share.level`（默认 `USER`） |
| `kyuubi-server/.../session/SessionLimiter.scala` | 三个计数器与名单逻辑 |
| `kyuubi-server/.../session/KyuubiSessionManager.scala:115` | `openSession` 里先加计数 |
| `kyuubi-server/.../session/KyuubiSessionManager.scala:135` | `closeSession` 里归还计数 |
| `kyuubi-server/.../engine/EngineRef.scala:274` | 启动许可的 `tryAcquire` |
| `kyuubi-server/.../operation/ExecuteStatement.scala` | 先转发语句，再提交轮询任务 |
| `kyuubi-server/.../operation/LaunchEngine.scala` | 引擎启动同样占用 execPool |
| `kyuubi-common/.../util/ThreadUtils.scala:40` | 有界队列线程池 |
| `externals/kyuubi-spark-sql-engine/.../SparkOperation.scala:124` | `schedulerPool` 的读取与设置 |
| `externals/kyuubi-spark-sql-engine/.../KyuubiSparkUtil.scala:38` | `spark.scheduler.pool` 的常量 |

## 参考资料

- Apache Kyuubi 源码 `v1.12.0`（commit `bca17a7b`）
- [KYUUBI #7759：Reduce the connection limit count when session creation fails](https://issues.apache.org/jira/browse/KYUUBI-7759)
- [KYUUBI #7802：Give back the counted keys when the session limiter rejects a session](https://issues.apache.org/jira/browse/KYUUBI-7802)
- [KYUUBI #7804：Give back the session limiter count only for a session that holds it](https://issues.apache.org/jira/browse/KYUUBI-7804)
- Kyuubi 官方文档 `docs/overview/kyuubi_vs_thriftserver.md`（资源隔离那一节的原话）
- Apache Spark `PoolSuite`（FAIR 调度池的行为定义）

