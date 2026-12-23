# Kyuubi 源码分析 04：服务发现与多实例高可用


<!--more-->

03 篇把引擎共享讲完了。那条共享规则有个前提：**所有 Kyuubi Server 都能看到同一份注册表**。
谁登记的、登记在哪儿、登记的节点长什么样，是这一篇的内容。

先摆出三个具体场景：

**场景一**：客户端连 `jdbc:kyuubi://zk1:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=kyuubi`，
这个地址是 ZooKeeper 的，不是 Kyuubi Server 的。客户端怎么知道要连哪一台 Kyuubi Server？

**场景二**：Kyuubi Server 上线时把自己写进 ZooKeeper。那它下线时怎么把自己擦掉？
进程被 `kill -9` 了，临时节点还在不在？

**场景三**：滚动升级。要把一台 Server 换掉，怎么让它「不再接新连接、但把手上的会话跑完」？
直接停进程就是在打断别人的查询。

三个场景的答案都在 ZooKeeper 里。本文顺着源码把注册、退场、意外重启、
客户端发现、运维这五段摊开，最后看一眼 etcd 那一版实现的差别。

本文的源码基线还是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），
路径相对仓库根目录。

| 章节 | 回答的问题 |
|---|---|
| 一、ZooKeeper 里的两类节点 | Server 和引擎各自登记在哪里，节点名长什么样 |
| 二、注册：两边各写一笔 | Server 怎么登记自己，没配外部 ZooKeeper 会怎样 |
| 三、优雅退场 | ZooKeeper 掉了、实例被摘掉了，Server 怎么退 |
| 四、Kyuubi Server 意外重启 | 会话丢了，引擎还在吗，谁来收拾它 |
| 五、客户端发现与高可用的边界 | 高可用到底保证了什么，没保证什么 |
| 六、运维视角 | 怎么用 kyuubi-ctl 和 REST API 管这些节点 |
| 七、Etcd 版 | 换一套实现，语义有什么差别 |

## 一、ZooKeeper 里的两类节点

先看一眼 ZooKeeper 里长什么样。整个 `kyuubi-ha` 模块围绕一件事展开：
把服务实例登记到 ZooKeeper
（也可以换成 etcd），并让别的进程能查到。

登记的东西有**两种**，分别属于 Kyuubi Server 和引擎。

### Kyuubi Server 登记的节点

Server 自己启动的时候，会在 `kyuubi.ha.namespace`（默认 `kyuubi`）底下写一个节点：

```text
/kyuubi/serverUri=kyuubi-host:10009;version=1.12.0;sequence=0000000000
```

节点名是一串用 `;` 隔开的键值对。`serverUri` 是对外暴露的地址，
`version` 是 Kyuubi 自己的版本号，最后的 `sequence` 是 ZooKeeper 给的十位顺序号。

写这段的代码在 `kyuubi-ha` 的 `ZookeeperDiscoveryClient` 里，
所有 Kyuubi Server 和引擎走的是同一个方法 `createPersistentNode`：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
val pathPrefix = ZKPaths.makePath(
  namespace,
  s"serverUri=$instance;version=${version.getOrElse(KYUUBI_VERSION)}" +
    s"${extraInfo.stripSuffix(";")};${session}sequence=")
```

`instance` 来自前端服务的 `connectionUrl`：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/service/TFrontendService.scala
override def connectionUrl: String = {
  val host = (conf.get(FRONTEND_ADVERTISED_HOST), serverHost) match {
    case (Some(advertisedHost), _) => advertisedHost
    case (None, Some(h)) => h
    ...
  }
  host + ":" + actualPort
}
```

`kyuubi.frontend.advertised.host` 就是为这个准备的：容器里绑的地址和对外公布的地址
不一样时，用它声明对外地址。

### 引擎登记的节点

引擎登记的位置，就是 03 篇那条 `engineSpace` 路径：

```text
/kyuubi_1.12.0_USER_SPARK_SQL/alice/default/serverUri=engine-host:10009;version=1.12.0;refId=<uuid>;sequence=0000000000
```

比 Server 那边多一个 `refId`——那是会话 handle 的标识符，
服务端靠它从一堆引擎里认出「这个引擎是我起的」。

这里补一句跟 03 篇的衔接：引擎侧的 `HA_NAMESPACE` 早就被 Kyuubi Server
改写成了 `engineSpace`（就是那行 `conf.set(HA_NAMESPACE, engineSpace)`），
所以引擎进程一起来，登记的路径就是服务端指定的那一条。

### 两棵树，同一个 ZooKeeper

值得留意的是这两类节点**不在同一棵子树下**。`serverSpace` 是 `kyuubi`，
引擎路径的第一段是 `kyuubi_<version>_<ShareLevel>_<engineType>`——
拼接时中间只加了 `_`，没有加 `/`。

```mermaid
flowchart TB
    R["ZooKeeper 根"] --> S["/kyuubi<br/>Server 自己登记在这里"]
    S --> S1["serverUri=host:10009<br/>version=1.12.0;sequence=..."]
    R --> E["/kyuubi_1.12.0_USER_SPARK_SQL<br/>引擎登记在这里"]
    E --> E1["alice / default/<br/>serverUri=...;refId=..."]
    E --> E2["bob / default/<br/>serverUri=...;refId=..."]
```

所以在 ZooKeeper 上找东西的时候，两类节点的路径形状不一样：
Server 的节点直接挂在 namespace 下面，引擎的节点挂在
`namespace` 派生出来的一串目录里。`kyuubi-ctl` 和 REST admin API
都是按这两套形状分别去找的。

### 节点类型：临时的还是持久的

`createPersistentNode` 里创建模式只有两种：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
val createMode =
  if (external) CreateMode.PERSISTENT_SEQUENTIAL
  else CreateMode.EPHEMERAL_SEQUENTIAL
```

| 模式 | 什么时候用 | 消失的时机 |
|---|---|---|
| `EPHEMERAL_SEQUENTIAL` | 默认。Server 自己、引擎，正常注册 | ZooKeeper 会话断开，节点自动删除 |
| `PERSISTENT_SEQUENTIAL` | `external = true`，即跨域暴露 | 只能显式删除 |

临时节点是 ZooKeeper 的一个便利：**进程死掉，节点跟着消失**，
不需要谁来擦。代价是这个节点的生命周期绑在 ZooKeeper 会话上——
会话断了，节点就没了，连同「进程还活着但连不上 ZooKeeper」这种情况。
这一点第三章会展开。

## 二、注册：两边各写一笔

注册这件事在 Kyuubi 里由一个抽象基类统一：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/ServiceDiscovery.scala
override def initialize(conf: KyuubiConf): Unit = {
  this.conf = conf
  _namespace = conf.get(HA_NAMESPACE)
  _discoveryClient = DiscoveryClientProvider.createDiscoveryClient(conf)
  discoveryClient.monitorState(this)
  discoveryClient.createClient()
  super.initialize(conf)
}

override def start(): Unit = {
  discoveryClient.registerService(conf, namespace, this)
  info(s"Registered $name in namespace ${_namespace}.")
  super.start()
}
```

Server 侧的实现是 `KyuubiServiceDiscovery`，引擎侧是 `EngineServiceDiscovery`，
两者只在退出行为上有差别，注册动作本身是同一套代码。

`DiscoveryClient` 是个 trait，把「登记自己」「查别人」「加分布式锁」
这些动作抽象出来，具体实现可以是 ZooKeeper，也可以是 etcd（第七章）。

### 什么情况下才启用服务发现

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/ServiceDiscovery.scala
def supportServiceDiscovery(conf: KyuubiConf): Boolean = {
  val zkEnsemble = conf.get(HA_ADDRESSES)
  zkEnsemble != null && zkEnsemble.nonEmpty
}
```

判据只有一条：`kyuubi.ha.addresses` 有没有填。

没填的时候，Kyuubi Server 会自己起一个内嵌的 ZooKeeper：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiServer.scala
if (!ServiceDiscovery.supportServiceDiscovery(conf)) {
  embeddedZkServer = Some(new EmbeddedZookeeper())
  embeddedZkServer.foreach(zkServer => {
    zkServer.initialize(conf)
    zkServer.start()
    conf.set(HA_ADDRESSES, zkServer.getConnectString)
    conf.set(HA_ZK_AUTH_TYPE, AuthTypes.NONE.toString)
  })
}
```

这就是所谓的**伪模式**（pseudo mode）：不配外部 ZooKeeper，Kyuubi 自带一个，
监听端口由 `kyuubi.zookeeper.embedded.client.port` 决定（默认 2181），
数据目录由 `kyuubi.zookeeper.embedded.data.dir` 决定（默认 `embedded_zookeeper`）。
客户端照样可以用 `zk quorum + namespace` 的方式连。

但这个模式没有高可用可言——内嵌 ZooKeeper 和 Kyuubi Server 在同一个进程里，
它挂了服务也就没了。官方部署文档里的说法很直接：
伪模式下「doesn't have any availability to being highly available」。
要多台 Kyuubi Server 协同，必须配外部 ZooKeeper 集群。

顺便一提，内嵌 ZooKeeper 关停时会删掉数据目录：

```scala
// kyuubi-zookeeper/src/main/scala/org/apache/kyuubi/zookeeper/EmbeddedZookeeper.scala
// TODO: Is it right in prod?
private val deleteDataDirectoryOnClose = true
```

源码里自己留了个问号——这个默认值在生产环境是否合适，显然存疑。

### Server 注册的时序

```mermaid
sequenceDiagram
    participant S as Kyuubi Server
    participant ZK as ZooKeeper
    participant C as 客户端
    S->>S: 前端服务算出 connectionUrl
    S->>ZK: 创建 namespace 父节点 (PERSISTENT)
    S->>ZK: 建临时顺序节点 serverUri=...
    ZK-->>S: 分配 sequence=0000000000
    S->>ZK: checkExists + watch 自己的节点
    C->>ZK: 读 /kyuubi 下的子节点
    ZK-->>C: host:port 列表
    C->>S: 连其中一台
```

最后那步 `checkExists` 带 watch，不是多余的——它保证「我以为注册上了」
这件事是真的。节点没建成功就直接抛异常启动失败，而不是悄悄上线一个
没人能发现的实例。

### 节点上的数据

节点的数据默认就是 `host:port`。有一处例外：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
val znodeData =
  if (conf.get(HA_ZK_PUBLISH_CONFIGS) && session.isEmpty) {
    addConfsToPublish(conf, instance)
  } else {
    instance
  }
```

`kyuubi.ha.zookeeper.publish.configs` 打开后，Server 登记的节点里塞的是
HiveServer2 风格的连接参数：

```scala
confsToPublish += ("hive.server2.thrift.bind.host" -> hostPort(0))
confsToPublish += ("hive.server2.transport.mode" -> "binary")
confsToPublish += ("hive.server2.thrift.port" -> hostPort(1))
confsToPublish += ("hive.server2.thrift.sasl.qop" -> conf.get(KyuubiConf.SASL_QOP))
confsToPublish += ("hive.server2.authentication" -> authenticationMethod)
```

这样老版本的 Hive JDBC 驱动也能从 ZooKeeper 里读出连接参数。
注意条件里的 `session.isEmpty`——只有 Server 自己登记时才会这么写，
引擎登记时节点里放的还是裸的 `host:port`。

## 三、优雅退场

登记容易，撤登记难。这一章是全文里最值得看的部分，
因为它决定了「一台 Server 挂掉」和「一个 Server 优雅退出」差别有多大。

代码里有两条退场路径。

### 路径一：连不上 ZooKeeper 了

ZooKeeper 客户端会收到连接状态变化。`LOST` 意味着会话丢了，
这时候那个临时节点大概率也已经消失——别的实例查不到它了。

Kyuubi 对这个状态的反应写在 `monitorState` 里：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
case LOST =>
  isConnected.set(false)
  val delay = getGracefulStopThreadDelay(conf)
  connectionChecker.schedule(
    new Runnable {
      override def run(): Unit = if (!isConnected.get()) {
        error(s"Zookeeper client connection state changed to: $newState," +
          s" but failed to reconnect in ${delay / 1000} seconds." +
          s" Give up retry and stop gracefully . ")
        serviceDiscovery.stopGracefully(true)
      }
    },
    delay,
    TimeUnit.MILLISECONDS)
```

逻辑是：**先等等看能不能重连，等不到再退**。
等的时长不是写死的，是照着连接重试策略算出来的：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperClientProvider.scala
def getGracefulStopThreadDelay(conf: KyuubiConf): Long = {
  val baseSleepTime = conf.get(HA_ZK_CONN_BASE_RETRY_WAIT)
  val maxSleepTime = conf.get(HA_ZK_CONN_MAX_RETRY_WAIT)
  val maxRetries = conf.get(HA_ZK_CONN_MAX_RETRIES)
  val retryPolicyName = conf.get(HA_ZK_CONN_RETRY_POLICY)
  RetryPolicies.withName(retryPolicyName) match {
    case ONE_TIME => baseSleepTime
    case N_TIME => maxRetries * baseSleepTime
    case BOUNDED_EXPONENTIAL_BACKOFF =>
      (0 until maxRetries).map { retryCount =>
        val retryWait = baseSleepTime * Math.max(1, Random.nextInt(1 << (retryCount + 1)))
        Math.min(retryWait, maxSleepTime)
      }.sum
    case UNTIL_ELAPSED => maxSleepTime
    case EXPONENTIAL_BACKOFF =>
      (0 until maxRetries).map { retryCount =>
        baseSleepTime * Math.max(1, Random.nextInt(1 << (retryCount + 1)))
      }.sum
  }
}
```

五种重试策略各对应一个等待时长。默认是 `EXPONENTIAL_BACKOFF`，
`kyuubi.ha.zookeeper.connection.max.retries` 默认 3、
`...base.retry.wait` 默认 1000 毫秒、`...max.retry.wait` 默认 30 秒。
这个策略每次等待的时长是 `1000 × 随机数` 毫秒，随机范围逐次翻倍，
三次重试加起来落在 3 秒到 11 秒之间。也就是说，默认配置下顶多等十一秒
就判定「救不回来了」。

### 路径二：自己的节点被别人删了

这条路径更微妙。注册完节点之后，Server 会在自己的节点上挂一个 watcher：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
private def watchNode(): Unit = {
  if (zkClient.checkExists
      .usingWatcher(watcher.asInstanceOf[Watcher]).forPath(serviceNode.getActualPath) == null) {
    throw new KyuubiException(s"Unable to create znode for this Kyuubi " +
      s"instance[${watcher.instance}] on ZooKeeper.")
  }
}
```

watcher 收到 `NodeDeleted` 时的反应是：

```scala
if (event.getType == Watcher.Event.EventType.NodeDeleted) {
  warn(s"This Kyuubi instance $instance is now de-registered from" +
    " ZooKeeper. The server will be shut down after the last client session completes.")
  ZookeeperDiscoveryClient.this.deregisterService()
  serviceDiscovery.stopGracefully()
}
```

**节点被删 = 这个实例被摘掉了 = 它该退场了。**
这条路径是滚动升级的操作基础，第六章会讲怎么触发它。

### 两条路径汇到同一处

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/ServiceDiscovery.scala
def stopGracefully(isLost: Boolean = false): Unit = {
  var activeSessionCount = fe.be.sessionManager.getActiveUserSessionCount
  while (activeSessionCount > 0) {
    info(s"$activeSessionCount connection(s) are active, delay shutdown")
    Thread.sleep(TimeUnit.SECONDS.toMillis(10))
    activeSessionCount = fe.be.sessionManager.getActiveUserSessionCount
  }
  isServerLost.set(isLost)
  gracefulShutdownLatch.countDown()
  fe.serverable.stop()
}
```

不论是哪种原因，退出前都要等活跃会话归零，每 10 秒查一次。

```mermaid
sequenceDiagram
    participant S as Kyuubi Server
    participant ZK as ZooKeeper
    participant U as 正在跑的会话
    Note over S,ZK: 情况一：ZK 连接丢失
    ZK--xS: ConnectionState LOST
    S->>S: 按重试策略等一个窗口
    S->>S: 仍未重连 -> stopGracefully(isLost=true)
    Note over S,ZK: 情况二：节点被删
    ZK--xS: NodeDeleted 事件
    S->>S: deregisterService + stopGracefully()
    S->>U: 等活跃会话归零, 每 10 秒查一次
    U-->>S: 会话结束
    S->>S: serverable.stop()
```

两种情况有个区别：`isLost` 标记为 true 时，`KyuubiServiceDiscovery.stop()`
会打一条 `The Zookeeper ensemble is LOST` 的警告并跳过清理——
ZK 都丢了，清理也做不了。

### 引擎退场不一样

引擎侧的 `EngineServiceDiscovery` 在退出时多一件事：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/EngineServiceDiscovery.scala
conf.get(ENGINE_SHARE_LEVEL) match {
  // For connection level, we should clean up the namespace in zk in case the disk stress.
  case "CONNECTION" =>
    try {
      if (discoveryClient.postDeregisterService(namespace)) {
        info("Clean up discovery service due to this is connection share level.")
      }
    } ...
  case _ =>
}
```

`CONNECTION` 档下每个会话一条独立路径，会话开一个引擎就在 ZooKeeper 里留一个目录。
引擎退出时把整条路径删掉，不然用得多了 ZooKeeper 里会堆一堆空目录。
其他档位不需要——路径是共享的，删了会影响别人。

## 四、Kyuubi Server 意外重启

第三章讲的是计划内的退场：摘掉节点，等会话跑完，进程退出。
真出事的时候没人来得及摘节点——进程被 `kill -9`、OOM、机器故障。
这一章讲这种情况。

### 会话丢了，引擎还在

Kyuubi Server 意外挂掉，客户端的 Thrift 连接直接断，正在执行的语句报连接错误。

引擎那边发生的事更重要。Kyuubi Server 对引擎来说是 Thrift 客户端，它一断，
引擎侧的会话被关闭，连带所有 operation 被 close：

```scala
// externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/SparkOperation.scala
override def cleanup(targetState: OperationState): Unit = withLockRequired {
  operationListener.foreach(_.cleanup())
  if (!isTerminalState(state)) {
    setState(targetState)
    Option(getBackgroundHandle).foreach(_.cancel(true))
  }
  if (!spark.sparkContext.isStopped) spark.sparkContext.cancelJobGroup(statementId)
}
```

**正在跑的 Spark job 是被取消，不是跑完。**
`kyuubi.operation.interrupt.on.cancel` 默认 `true`，连 task 一起 interrupt 掉。

「连接断了就关会话」这个行为由一个配置项控制：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val SESSION_CLOSE_ON_DISCONNECT: ConfigEntry[Boolean] =
  buildConf("kyuubi.session.close.on.disconnect")
    .doc("Session will be closed when client disconnects from kyuubi gateway. " +
      "Set this to false to have session outlive its parent connection.")
    .createWithDefault(true)
```

默认 `true`，会话跟着连接一起消失，作业随之被取消。设成 `false` 会话能比连接活得久，
作业不会被取消——但客户端手里已经没有那个 session handle 了，结果照样拿不回来。

而引擎本身还活着。它是独立进程，它在 ZooKeeper 里那个注册节点
跟着它自己的会话走，Kyuubi Server 挂了不影响它。

上面说的「会话丢了」只对交互式会话成立。批处理会话的状态是持久化的，
Server 重启之后能捞回来，下面单独讲。

### 交互式会话和批处理会话不一样

Kyuubi 有两种会话：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/SessionType.scala
object SessionType extends Enumeration {
  type SessionType = Value

  val INTERACTIVE, BATCH = Value
}
```

交互式会话就是 Thrift 连接建立的会话，状态只在 Kyuubi Server 的内存里——
`SessionManager` 的会话表一清就没了。客户端得自己重连重试。

批处理会话走 REST API 提交，状态落在 **metadata store** 里，
Server 重启之后能从数据库里捞回来接着跑。

批在 store 里是有状态机的，三档：

| 状态 | 含义 | 谁负责往下推 |
|---|---|---|
| `INITIALIZED` | 已写进 store，还没被任何实例领走 | 任意实例的后台提交线程都能领 |
| `PENDING` | 已被某个实例领走，正在提交引擎 | 该实例；它挂了由恢复流程接手 |
| `RUNNING` | 作业已提交到资源管理器，在跑 | 同上 |

「领走」是一条带条件的 UPDATE，靠状态当乐观锁：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/jdbc/JDBCMetadataStore.scala
UPDATE $METADATA_TABLE
SET kyuubi_instance=?, state=?
WHERE identifier=? AND state=?
```

`state` 从 `INITIALIZED` 换成 `PENDING` 的同时把 `kyuubi_instance` 写成领它的那个实例，
多实例并发领不会领重。

metadata store 是一个 JDBC 数据库，配置项在 `kyuubi.metadata.store.jdbc.*` 下。
默认那张表是本机 SQLite 文件：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/jdbc/JDBCMetadataStoreConf.scala
val METADATA_STORE_JDBC_URL: ConfigEntry[String] =
  buildConf("kyuubi.metadata.store.jdbc.url")
    .doc("The JDBC url for server JDBC metadata store. By default, it is a SQLite database " +
      "url, and the state information is not shared across Kyuubi instances. To enable high " +
      "availability for multiple kyuubi instances, please specify a production JDBC url. ...")
    .createWithDefault("jdbc:sqlite:{{KYUUBI_HOME}}/kyuubi_state_store.db")
```

**默认的 SQLite 是本机文件，状态不跨实例共享。** 想要多实例 HA，
得把 URL 指到一个共享的数据库。`kyuubi.metadata.store.jdbc.database.type`
可选 `SQLITE`（默认）、`MYSQL`、`POSTGRESQL`、`CUSTOM`。

恢复发生在 REST 前端启动的时候：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiRestFrontendService.scala
override def start(): Unit = synchronized {
  if (!isStarted.get) {
    try {
      server.start()
      startInternal()
      waitForServerStarted()
      isStarted.set(true)
      startBatchChecker()
      recoverBatchSessions()
      ...
```

`recoverBatchSessions()` 去 metadata store 里捞 `PENDING` 和 `RUNNING` 两种状态的批，
重建会话再重新提交：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala
def getBatchSessionsToRecover(kyuubiInstance: String): Seq[KyuubiBatchSession] = {
  Seq(OperationState.PENDING, OperationState.RUNNING).flatMap { stateToRecover =>
    metadataManager.map(_.getBatchesRecoveryMetadata(
      stateToRecover.toString,
      kyuubiInstance,
      0,
      Int.MaxValue).map { metadata =>
      createBatchSessionFromRecovery(metadata)
    }).getOrElse(Seq.empty)
  }
}
```

恢复的并发度由 `kyuubi.metadata.recovery.threads` 控制，默认 10。

两个细节值得留意。

**一、恢复是按实例标识匹配的。** 上面那个 `kyuubiInstance` 就是批记录下来的
`connectionUrl`。Server 重启后地址没变（host:port 固定）能直接对上；
地址变了（比如随机端口）就匹配不上，得手工改派：

```text
POST /api/v1/batches/reassign
```

这个接口把指定实例名下的批改派到当前实例，然后当场恢复。
它会先确认旧实例真的不在了：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
val internalRestClient = getInternalRestClient(kyuubiInstance)
if (!Utils.isTesting && internalRestClient.pingAble(userName, ipAddress)) {
  throw new IllegalStateException(s"KyuubiInstance is alive: $kyuubiInstance")
}
```

**二、这套机制依赖 REST 前端。** metadata store 只在 REST 前端开着的时候才初始化：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala
if (conf.isRESTEnabled) metadataManager = Some(new MetadataManager())
```

`kyuubi.frontend.protocols` 默认是 `THRIFT_BINARY,REST`，所以默认就开着。
关掉 REST，连提交批处理会话的入口都没了——批处理这条路整个不存在。

还有一层：批处理会话不是无状态的。别的实例发现某个批的宿主实例没了，
会把它的状态标成 CLOSED；本地实例再周期性地把这些 CLOSED 的批关掉。
这个周期由 `kyuubi.batch.check.interval` 控制。

### 新 Server 起来后会复用它

新 Kyuubi Server 启动、重新在 `/kyuubi` 下登记之后，同一个用户的新会话进来，
走的是 03 篇那条路径——算出同一条 `engineSpace`，`getOrCreate` 里
`getServerHost(engineSpace)` 找到那个遗留引擎，直接连上去用。

能不能复用，取决于路径跟机器有关还是无关：

| 档位 | 同一台机器重启 | 换一台机器重启 |
|---|---|---|
| `USER` / `GROUP` | 复用 | 复用 |
| `SERVER` | 复用 | 复用 |
| `SERVER_LOCAL` | 复用 | **不复用**——路径第三段带本机 IP |
| `CONNECTION` | 新引擎 | 新引擎 |

复用的收益不只是省掉引擎启动那几十秒到几分钟：SparkContext 还在，
缓存还在、加载过的表还在。

### 孤儿引擎怎么收拾自己

引擎侧有个 idle 自杀机制。注意它**只在引擎侧跑**：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala
private[kyuubi] def startTerminatingChecker(stop: () => Unit): Unit = if (!isServer) {
  ...
  if (System.currentTimeMillis() - latestLogoutTime > idleTimeout &&
      getActiveUserSessionCount <= 0) {
    info(s"Idled for more than $idleTimeout ms, terminating")
    stop()
  }
}
```

`kyuubi.session.engine.idle.timeout` 默认 30 分钟。这个计时从 Kyuubi Server
断开那一刻起算——引擎侧会话关闭时 `closeSession` 会更新 `latestLogoutTime`。

所以最坏情况是：Server 挂了，引擎还占着资源活半小时，然后自己退出、把节点注销掉。
不会永远留下一个孤儿引擎。

`SERVER_LOCAL` 档在 K8s 里要格外当心：Pod 漂移之后 IP 变了，
同一个用户的会话会落到另一个引擎上，旧引擎在原 Pod 上再活 30 分钟。
这种环境更适合用 `USER` 档。

### 遗留引擎连不上

`getOrCreate` 找到了节点，但引擎连不上——引擎正在退出，或者引擎也崩了但节点还没清。
这时候走的是开引擎会话时的重试逻辑：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala
val maxAttempts = sessionManager.getConf.get(ENGINE_OPEN_MAX_ATTEMPTS)
val retryWait = sessionManager.getConf.get(ENGINE_OPEN_RETRY_WAIT)
val openOnFailure =
  EngineOpenOnFailure.withName(sessionManager.getConf.get(ENGINE_OPEN_ON_FAILURE))
```

默认重试 9 次、每次间隔 10 秒。重试之后怎么办由
`kyuubi.session.engine.open.onFailure` 决定，三选一：

| 值 | 行为 |
|---|---|
| `RETRY`（默认） | 一直重试同一个节点 |
| `DEREGISTER_IMMEDIATELY` | 立刻把这个节点摘掉 |
| `DEREGISTER_AFTER_RETRY` | 重试用完了再摘 |

这个重试的触发条件很窄——只有连接被拒绝才算：

```scala
case e: TTransportException
    if attempt < maxAttempts && e.getCause.isInstanceOf[java.net.ConnectException] &&
      e.getCause.getMessage.contains("Connection refused") =>
```

### 客户端那边

分两段看。

**建连接阶段**：ZK 动态发现模式下连不上，驱动把这台记下来，换一台再试：

```java
// kyuubi-hive-jdbc/src/main/java/org/apache/kyuubi/jdbc/hive/KyuubiConnection.java
if (ZooKeeperHiveClientHelper.isZkDynamicDiscoveryMode(sessConfMap)) {
  errMsg = "Could not open client transport for any of the Server URI's in ZooKeeper: ";
  // Try next available server in zookeeper, or retry all the servers again if retry is
  // enabled
  while (!Utils.updateConnParamsFromZooKeeper(connParams) && ++numRetries < maxRetries) {
    connParams.getRejectedHostZnodePaths().clear();
  }
```

重试次数由连接参数 `retries` 决定，默认 1。

**连接建好之后 Server 挂了**：驱动不会自动重连。正在跑的那条语句直接失败，
应用侧要自己重连、重试。

还有一个时间差要留意：Server 进程死了，它在 `/kyuubi` 下的临时节点不会瞬间消失——
ZooKeeper 要等会话超时（`kyuubi.ha.zookeeper.session.timeout`，默认 60 秒）才清掉。
这期间客户端查 `/kyuubi` 还能查到这台已经死掉的 Server。

### 一张图

```mermaid
sequenceDiagram
    participant U as 客户端
    participant S as Kyuubi Server (旧)
    participant E as 引擎进程
    participant ZK as ZooKeeper
    participant S2 as Kyuubi Server (新)
    U->>S: 执行中的查询
    S--xE: Server 进程被杀, 连接断
    E->>E: 会话关闭, 操作 close
    E->>E: cancelJobGroup 中断 Spark job
    Note over U: 查询失败, 应用自己重连重试
    Note over E,ZK: 引擎节点还在, 跟着引擎自己的会话
    S2->>ZK: 新 Server 启动, 重新登记
    U->>S2: 重连, 开新会话
    S2->>ZK: getServerHost(engineSpace)
    ZK-->>S2: 找到遗留引擎
    S2->>E: 复用, 开新会话
```

## 五、客户端发现与高可用的边界

回到开头那个问题：客户端连的是 ZooKeeper 的地址，怎么知道要连哪台 Kyuubi Server？

答案是：**客户端自己去 ZooKeeper 查**。Hive JDBC 和 Kyuubi 的 Hive JDBC 驱动都支持
ZooKeeper 模式的连接串：

```shell
bin/kyuubi-beeline -u 'jdbc:kyuubi://zk-host:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=kyuubi' -n alice
```

驱动读 `/kyuubi` 下的子节点，把 `serverUri` 解析成地址列表，挑一个去连。
挑法是个可选的策略 SPI，内置两种实现：

```java
// kyuubi-hive-jdbc/src/main/java/org/apache/kyuubi/jdbc/hive/strategy/zk/RandomSelectStrategy.java
public class RandomSelectStrategy implements ServerSelectStrategy {
  public static final String strategyName = "random";

  @Override
  public String chooseServer(
      List<String> serverHosts, CuratorFramework zkClient, String namespace) {
    return serverHosts.get(ThreadLocalRandom.current().nextInt(serverHosts.size()));
  }
}
```

`random` 是默认，随机挑一台。`polling` 则在 ZooKeeper 上放一个原子计数器
`/{namespace}-counter`，用完自增再对实例数取模，轮着来——多客户端同时连进来时
比随机更均匀。策略名由会话参数 `serverSelectStrategy` 决定。

这里有个边界要说清楚：**ZooKeeper 里登记的是地址，不是流量**。
Kyuubi 服务端不参与请求分配，谁被选中完全由客户端（或者客户端前面的负载均衡器）决定。
「多实例高可用」在 Kyuubi 这里指的是另外几件事：

| 能力 | 靠什么实现 |
|---|---|
| 客户端能找到任意一台实例 | Server 自己在 ZooKeeper 里登记，客户端查 |
| 扩缩容 | 加减实例即可，不用改客户端配置 |
| 滚动升级 | `kyuubi-ctl delete server` 让实例自己退场 |
| 单实例故障不影响别人 | 临时节点随会话消失，别的实例照常服务 |
| 正在跑的查询不被硬打断 | 退场时等活跃会话归零 |
| Server 意外重启不丢引擎 | 引擎独立存活，新会话复用遗留引擎（第四章） |

最后一条是关键差别。传统做法是进程挂了、连接断了、查询报错；
Kyuubi 的退场路径是「不再接新连接，手上的活干完再走」。
这依赖客户端侧不主动断开——如果客户端自己断了，那会话也就没了。

## 六、运维视角

前面讲的都是机制。这一章讲怎么动手管这些东西。

### kyuubi-ctl

Kyuubi 自带一个命令行工具 `kyuubi-ctl`，直接对着 ZooKeeper 操作。
动作有 `create | get | delete | list`，另外还有 `log | submit | refresh`：

```shell
# 列出所有登记的 Server
bin/kyuubi-ctl list server

# 列出某个用户的引擎
bin/kyuubi-ctl list engine --user alice

# 查某台实例的节点信息
bin/kyuubi-ctl get server --host kyuubi-host --port 10009
```

连接参数是 `--zk-quorum`、`--namespace`、`--version`，
不指定 `--namespace` 时读 `kyuubi-defaults.conf` 里的 `kyuubi.ha.namespace`。

最有用的两个是 `delete` 和 `create`。

**摘除一台实例**：

```shell
bin/kyuubi-ctl delete server --host kyuubi-host --port 10009
```

这条命令删的是 ZooKeeper 里的节点。第三章那条路径随即被触发：
这个实例收到 `NodeDeleted`，停止接受新连接，等手上的会话跑完，进程退出。
这就是官方文档里说的平滑升级——
「delete a k.i. but not stop it immediately」。

**把实例暴露到另一个域**：

```shell
bin/kyuubi-ctl create server --namespace another-domain
```

这条命令把当前 namespace 下的 Server 实例复制一份到新 namespace 去，
用的是 `external = true`，也就是 `PERSISTENT_SEQUENTIAL` 节点——
不随创建它的那个进程消失。
命令会检查目标 namespace 跟默认 namespace 不同，否则报错：

```scala
// kyuubi-ctl/src/main/scala/org/apache/kyuubi/ctl/cmd/create/CreateServerCommand.scala
if (defaultNamespace.equals(normalizedCliConfig.zkOpts.namespace)) {
  fail(
    s"""
       |Only support expose Kyuubi server instance to another domain, a different namespace
       |than the default namespace [$defaultNamespace] should be specified.
    """.stripMargin)
}
```

这个功能是给跨安全域、跨集群的暴露场景准备的。

### REST admin API

另一条路是 Kyuubi Server 自己暴露的 REST 接口。引擎的增删查在
`/api/v1/admin/engine` 上：

```text
GET    /api/v1/admin/engine?type=SPARK_SQL&sharelevel=USER&subdomain=default&proxyUser=alice
DELETE /api/v1/admin/engine?type=SPARK_SQL&sharelevel=USER&subdomain=default&kill=true
```

`kill=true` 会在删节点之外，再走 `applicationManager.killApplication`
把引擎进程也干掉。不带 `kill` 就只清注册信息。

查引擎的时候要注意 `subdomain` 参数的处理，两种情况不一样：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/AdminResource.scala
Option(subdomain).filter(_.nonEmpty) match {
  case Some(_) =>
    engineNodes ++= discoveryClient.getServiceNodesInfo(engineSpace)
  case None if discoveryClient.pathNonExists(engineSpace) =>
    warn(s"Path $engineSpace does not exist. ...")
  case None =>
    discoveryClient.getChildren(engineSpace).map { child =>
      engineNodes ++= discoveryClient.getServiceNodesInfo(s"$engineSpace/$child")
    }
}
```

指定了 `subdomain` 就直接查那一条路径；没指定就把这个引擎空间下的
所有 subdomain 都列出来。

这些接口需要管理员权限。`kyuubi.server.administrators` 默认是空集，
但认证方式是 `NOSASL` 或 `NONE` 时，所有人都当管理员。

## 七、Etcd 版

前面所有实现都基于 ZooKeeper。Kyuubi 还提供了一套 etcd 实现，
换配置项就行：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/HighAvailabilityConf.scala
val HA_CLIENT_CLASS: ConfigEntry[String] =
  buildConf("kyuubi.ha.client.class")
    .doc("Class name for service discovery client.<ul>" +
      " <li>Zookeeper: org.apache.kyuubi.ha.client.zookeeper.ZookeeperDiscoveryClient</li>" +
      " <li>Etcd: org.apache.kyuubi.ha.client.etcd.EtcdDiscoveryClient</li></ul>")
    .version("1.6.0")
    .stringConf
    .checkValue(_.nonEmpty, "must not be empty")
    .createWithDefault("org.apache.kyuubi.ha.client.zookeeper.ZookeeperDiscoveryClient")
```

接口是同一个 `DiscoveryClient` trait，所以上层代码一行都不用改。
但两种实现的能力并不完全对等。

### 存活靠临时节点还是靠 lease

ZooKeeper 那边，「进程活着」这件事由临时节点托管：会话断了，节点自动消失。
etcd 没有临时节点，对应的东西是 **lease**：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/etcd/EtcdDiscoveryClient.scala
leaseTTL = conf.get(HighAvailabilityConf.HA_ETCD_LEASE_TIMEOUT) / 1000
...
leaseId = client.getLeaseClient.grant(leaseTTL).get().getID
client.getLeaseClient.keepAlive(
  leaseId,
  new StreamObserver[LeaseKeepAliveResponse] { ... })
client.getKVClient.put(
  ByteSequence.from(realPath.getBytes()),
  ByteSequence.from(znode.getBytes()),
  PutOption.newBuilder().withLeaseId(leaseId).build()).get()
```

客户端拿一个 TTL 为 10 秒的 lease（`kyuubi.ha.etcd.lease.timeout` 默认 10 秒），
持续 keepAlive 续约，节点挂在 lease 上。进程死了，续约断了，
lease 过期，节点自动消失。

语义上两边一致：谁活着谁续约，死了节点就没了。
差别在失效检测的时间粒度——etcd 这边是 lease TTL，10 秒；
ZooKeeper 那边的会话超时是 `kyuubi.ha.zookeeper.session.timeout`，默认 60 秒。

### 顺序号要自己造

ZooKeeper 的顺序节点自带自增序号，etcd 没有。所以 etcd 那边取序号得靠锁：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/etcd/EtcdDiscoveryClient.scala
override def getAndIncrement(path: String, delta: Int = 1): Int = {
  val lockPath = s"${path}_tmp_for_lock"
  tryWithLock(lockPath, 60 * 1000) {
    if (pathNonExists(path, isPrefix = false)) {
      create(path, "PERSISTENT")
      setData(path, String.valueOf(0).getBytes)
    }
    val s = new String(getData(path)).toInt
    setData(path, String.valueOf(s + delta).getBytes)
    s
  }
}
```

03 篇讲引擎池的时候提过这个方法——`POLLING` 策略要在多个 Kyuubi Server 之间
轮着分配引擎，靠的就是它。etcd 实现里这个方法要加锁、改成读-改-写，
ZooKeeper 实现直接用 Curator 的 `DistributedAtomicInteger`。

注册节点的序号也是同样的处理：etcd 版在创建时抢一把锁，
读出已有的序号取最大值加一。

### 少了一条退场路径

etcd 的 `monitorState` 是空的：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/etcd/EtcdDiscoveryClient.scala
override def monitorState(serviceDiscovery: ServiceDiscovery): Unit = {
  // not need with etcd
}
```

也就是说，第三章那条「ZK 连接丢了就优雅退场」的路径，etcd 实现里没有对应物。
etcd 那边节点靠 lease 自动消失，但 Server 进程本身不会因此主动退出——
它只是不再被别人发现，还照常接连接、照常起引擎。

这是两套实现之间一处实实在在的语义差别，不是配置能补上的。

## 配置速查

这一篇涉及到的配置项：

| 配置项 | 默认值 | 管什么 |
|---|---|---|
| `kyuubi.ha.addresses` | 空 | 外部 ZooKeeper 集群地址；不填则启用内嵌 ZK 伪模式 |
| `kyuubi.ha.namespace` | `kyuubi` | Server 注册路径的根目录 |
| `kyuubi.ha.client.class` | `...zookeeper.ZookeeperDiscoveryClient` | 换成 etcd 实现改这里 |
| `kyuubi.ha.zookeeper.publish.configs` | `false` | 节点里是否发布 HiveServer2 风格连接参数 |
| `kyuubi.ha.zookeeper.connection.max.retries` | `3` | 连接重试次数，也决定退场等待窗口 |
| `kyuubi.ha.zookeeper.connection.base.retry.wait` | `1000` ms | 重试基础间隔 |
| `kyuubi.ha.zookeeper.connection.max.retry.wait` | `30000` ms | 重试间隔上限 |
| `kyuubi.ha.zookeeper.connection.retry.policy` | `EXPONENTIAL_BACKOFF` | 重试策略，五选一 |
| `kyuubi.ha.zookeeper.session.timeout` | `60000` ms | ZooKeeper 会话超时 |
| `kyuubi.ha.etcd.lease.timeout` | `10000` ms | etcd lease TTL |
| `kyuubi.frontend.advertised.host` | 未设置 | 对外公布的地址，区别于绑定地址 |
| `kyuubi.server.administrators` | 空集 | REST admin 接口的管理员名单 |
| `kyuubi.zookeeper.embedded.client.port` | `2181` | 内嵌 ZK 监听端口（伪模式） |
| `kyuubi.session.engine.idle.timeout` | 30 分钟 | 引擎多久没人访问就自杀 |
| `kyuubi.session.engine.open.max.attempts` | `9` | 开引擎会话失败时的重试次数 |
| `kyuubi.session.engine.open.retry.wait` | `10000` ms | 重试间隔 |
| `kyuubi.session.engine.open.onFailure` | `RETRY` | 重试用完了怎么办 |
| `kyuubi.operation.interrupt.on.cancel` | `true` | 取消查询时是否中断正在跑的 task |
| `kyuubi.session.close.on.disconnect` | `true` | 连接断了要不要连带关会话 |
| `kyuubi.metadata.store.jdbc.url` | `jdbc:sqlite:{{KYUUBI_HOME}}/kyuubi_state_store.db` | 批处理会话的元数据库；本机 SQLite 不跨实例共享 |
| `kyuubi.metadata.store.jdbc.database.type` | `SQLITE` | 元数据库类型，可选 `MYSQL`、`POSTGRESQL` 等 |
| `kyuubi.metadata.recovery.threads` | `10` | 重启后恢复批处理会话的并发度 |
| `kyuubi.batch.check.interval` | `5000` ms | 周期检查别的实例标记为 CLOSED 的批 |

## 源码坐标

| 环节 | 关键类 | 路径 |
|---|---|---|
| 服务发现抽象 | `DiscoveryClient`、`ServiceDiscovery` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/` |
| ZooKeeper 实现 | `ZookeeperDiscoveryClient` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/` |
| etcd 实现 | `EtcdDiscoveryClient` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/etcd/` |
| 配置项 | `HighAvailabilityConf` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/HighAvailabilityConf.scala` |
| Server 侧注册 | `KyuubiServiceDiscovery` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/` |
| 引擎侧注册 | `EngineServiceDiscovery` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/` |
| 内嵌 ZooKeeper | `EmbeddedZookeeper` | `kyuubi-zookeeper/src/main/scala/org/apache/kyuubi/zookeeper/` |
| 运维工具 | `kyuubi-ctl` | `kyuubi-ctl/src/main/scala/org/apache/kyuubi/ctl/` |
| REST 管理接口 | `AdminResource` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/` |
| 引擎空闲自杀 | `SessionManager` | `kyuubi-common/src/main/scala/org/apache/kyuubi/session/SessionManager.scala` |
| 开引擎会话与重试 | `KyuubiSessionImpl` | `kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionImpl.scala` |
| Spark 作业取消 | `SparkOperation` | `externals/kyuubi-spark-sql-engine/src/main/scala/org/apache/kyuubi/engine/spark/operation/` |
| JDBC 选址策略 | `ServerSelectStrategy` | `kyuubi-hive-jdbc/src/main/java/org/apache/kyuubi/jdbc/hive/strategy/` |
| 批处理会话元数据 | `MetadataManager`、`JDBCMetadataStore` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/` |
| 重启恢复批会话 | `KyuubiRestFrontendService` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiRestFrontendService.scala` |
| 批会话改派 | `BatchesResource` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala` |

> **一句话总结**：Kyuubi 的多实例高可用建立在 ZooKeeper 的登记之上——
> Server 和引擎各自把地址写进 ZooKeeper，客户端从那儿查地址自己挑一台连，
> 实例要退场时先摘节点、再等手上的会话跑完；
> 引擎独立于 Server 存活，所以 Server 意外重启后，新会话能直接复用遗留引擎。

如果只能带走六句话：

1. **ZooKeeper 里两类节点，路径形状不一样。**
   Server 挂在 `/kyuubi` 下，引擎挂在 `/kyuubi_<版本>_<档位>_<引擎类型>/...` 下。
2. **默认是伪模式**——`kyuubi.ha.addresses` 不填，Kyuubi 自己起内嵌 ZooKeeper。
   这个模式没有高可用，要多实例协同必须配外部 ZooKeeper。
3. **退场有两条路径**：ZooKeeper 连接丢了（按重试策略等一个窗口再退），
   或者自己的节点被别人删了（立刻进入退场流程）。两者都会等活跃会话归零再退出。
4. **Server 意外重启丢的是交互式会话，不是引擎。** 引擎独立存活，新会话复用遗留引擎；
   孤儿引擎没人访问 30 分钟后自己退出。正在跑的 Spark job 则会被取消。
   批处理会话另有一手：状态在 metadata store 里，重启后能恢复——
   但前提是那张表是共享数据库，默认的本机 SQLite 不算。
5. **ZooKeeper 里登记的是地址，不是流量。** 客户端自己查、自己挑一台连，
   Kyuubi 服务端不做请求分配。
6. **etcd 版少一条退场路径**：`monitorState` 是空实现，
   ZooKeeper 连接丢失时主动退场的逻辑在 etcd 那版没有对应物。

## 参考资料

- [Apache Kyuubi 官方文档（v1.12.0）](https://kyuubi.readthedocs.io/en/v1.12.0/)
- [Kyuubi 高可用部署指南](https://kyuubi.readthedocs.io/en/v1.12.0/deployment/high_availability_guide.html)
- [kyuubi-ctl 工具文档](https://kyuubi.readthedocs.io/en/v1.12.0/tools/kyuubi-ctl.html)
- 源码：`apache/kyuubi` 仓库 `v1.12.0`（commit `bca17a7b`）
- 系列上一篇：[Kyuubi 源码分析 03：引擎共享与 Share Level](/posts/2026/12/efea34e0/)

