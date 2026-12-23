# Kyuubi 源码分析 03：引擎共享与 Share Level


<!--more-->

02 篇把会话和操作的生命周期走完了。现在往回退一步，问一个更靠前的问题：

**两个不同的用户连上同一个 Kyuubi Server，一个跑 `SELECT`，一个跑 `INSERT`。这两个查询跑在同一个引擎进程里吗？**

答案由一个配置项决定：`kyuubi.engine.share.level`，五档可选。

但这个枚举只是入口。读完源码会发现，**「共享」这件事在 Kyuubi 里不是一个 if 判断，
而是一条路径**——引擎启动时把自己注册到 ZooKeeper 的某个节点下，
后来的会话算出同一条路径，就找到了同一个引擎。

这一篇就把这条路径和它周围的东西摊开：五档的区别、路径怎么拼、
三个身份各管什么、抢锁、引擎池。

本文的源码基线还是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），
路径相对仓库根目录。

| 章节 | 回答的问题 |
|---|---|
| 一、五档共享级别 | 每档共享到什么范围，引擎归谁 |
| 二、共享的真正机制 | engineSpace 这条路径是怎么拼出来的 |
| 三、找引擎和注册引擎 | 为什么两条路径必然是同一条 |
| 四、三个身份 | sessionUser、routingUser、appUser 各管什么 |
| 五、锁 | 怎么避免同一个引擎被起两份 |
| 六、引擎池 | 一个用户怎么用上多个引擎 |

## 一、五档共享级别

枚举定义在 `ShareLevel`：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/engine/ShareLevel.scala
object ShareLevel extends Enumeration {
  type ShareLevel = Value
  val
  /**
   * In this level, An APP will not be shared and used only for a single session
   */
  CONNECTION,
  /*
   * DEFAULT level, An APP will be shared for all sessions created by a user
   */
  USER,
  /**
   * In this level, An APP will be shared for all sessions created by a user's default group
   */
  GROUP,
  /**
   * In this level, All sessions of the same engine type from one Kyuubi server's will share
   * one single APP launched on the same server
   */
  SERVER_LOCAL,
  /**
   * In this level, All sessions from one or more Kyuubi server's will share one single APP
   */
  SERVER = Value
}
```

五档的对照：

| 档位 | 共享范围 | 引擎进程以谁的身份跑 |
|---|---|---|
| `CONNECTION` | 只给当前这一个会话用 | 会话用户 |
| `USER` | 同一个用户名的所有会话共用一个 | 会话用户 |
| `GROUP` | 同一个主组名下的所有用户共用一个 | 主组名 |
| `SERVER_LOCAL` | 同一个 Kyuubi Server 内的同类型会话共用一个 | Kyuubi Server 的用户 |
| `SERVER` | 所有 Kyuubi Server 的同类型会话共用一个 | Kyuubi Server 的用户 |

默认值是 `USER`。它写在废弃的老配置项上：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val LEGACY_ENGINE_SHARE_LEVEL: ConfigEntry[String] =
  buildConf("kyuubi.session.engine.share.level")
    .doc(s"(deprecated) - Using kyuubi.engine.share.level instead")
    .version("1.0.0")
    .stringConf
    .transformToUpperCase
    .checkValues(ShareLevel)
    .createWithDefault(ShareLevel.USER.toString)

val ENGINE_SHARE_LEVEL: ConfigEntry[String] = buildConf("kyuubi.engine.share.level")
  ...
  .version("1.2.0")
  .fallbackConf(LEGACY_ENGINE_SHARE_LEVEL)
```

**默认是 `USER` 档。** 意味着默认配置下，**同一个用户名的所有会话共用一个引擎**。
多租户隔离靠的不是这个默认值，而是用户名本身——每个用户在自己的引擎里跑。

还有一个坑：新配置项 `kyuubi.engine.share.level` **没有** `.transformToUpperCase`，
老配置项有。所以写成小写 `kyuubi.engine.share.level=user` 会在
`ShareLevel.withName(...)` 那一步抛 `NoSuchElementException`。
这一档的值必须是大写的枚举名。

### SERVER_LOCAL 和 SERVER 差在哪

两档都是「Kyuubi Server 的用户」，但共享边界差一截：

- `SERVER_LOCAL` 的路径里带上了 **Kyuubi Server 所在机器的 IP**。
  同一个 Kyuubi Server 内的会话共用一个引擎；换个 Kyuubi Server 实例，
  路径就变了，是另一个引擎。
- `SERVER` 的路径里**不带 IP**。多个 Kyuubi Server 算出来是同一条路径，
  抢到同一个引擎。

区别在于部署形态：`SERVER_LOCAL` 是单台 Kyuubi Server 的场景，
`SERVER` 是多台 Kyuubi Server 组成集群、一起抢同一个引擎。
分布式环境下要让多个 Kyuubi Server 共用一个引擎，靠的就是 `SERVER` 档——
但引擎具体跑在哪台机器上，取决于谁先抢到。

## 二、共享的真正机制：engineSpace

现在进正题。五档的区别，最终都落在**一条 ZooKeeper 路径**上。

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
/**
 * The EngineSpace used to expose itself to the KyuubiServers in `serverSpace`
 *
 * For `CONNECTION` share level:
 *   /`serverSpace_version_CONNECTION_engineType`/`user`/`engineRefId`
 * For `USER` share level:
 *   /`serverSpace_version_USER_engineType`/`user`[/`subdomain`]
 * For `GROUP` share level:
 *   /`serverSpace_version_GROUP_engineType`/`primary group name`[/`subdomain`]
 * For `SERVER_LOCAL` share level:
 *   /`serverSpace_version_SERVER_LOCAL_engineType`/`kyuubi server user`/`hostAddress_subdomain`
 * For `SERVER` share level:
 *   /`serverSpace_version_SERVER_engineType`/`kyuubi server user`[/`subdomain`]
 */
private[kyuubi] lazy val engineSpace: String = {
  val commonParent = s"${serverSpace}_${KYUUBI_VERSION}_${shareLevel}_$engineType"
  shareLevel match {
    case CONNECTION => DiscoveryPaths.makePath(commonParent, routingUser, engineRefId)
    case SERVER_LOCAL =>
      DiscoveryPaths.makePath(commonParent, routingUser, s"${localHostAddr}_$subdomain")
    case _ => DiscoveryPaths.makePath(commonParent, routingUser, subdomain)
  }
}
```

源码注释里那张表就是全部答案。拆开看，路径是三段：

```
/ {serverSpace}_{version}_{ShareLevel}_{engineType} / {routingUser} / {最后一段}
```

第一段是固定前缀。`serverSpace` 是 `kyuubi.ha.namespace`（默认 `kyuubi`），
`version` 是 Kyuubi 自己的版本号——**版本不同就路径不同，升级期间两套 Kyuubi 不会串**。

第二段是 `routingUser`，也就是「这个引擎归谁」。

第三段是各档的差别所在：

| 档位 | 第三段 | 效果 |
|---|---|---|
| `CONNECTION` | `engineRefId` | 每次会话一个路径，永远不共享 |
| `USER` / `GROUP` / `SERVER` | `subdomain` | 同一个用户（或组、服务器）算出同一条路径 |
| `SERVER_LOCAL` | `{本机 IP}_{subdomain}` | 路径里多一段 IP，把不同 Kyuubi Server 分开 |

```mermaid
flowchart TB
    P["serverSpace_version_ShareLevel_engineType"]
    P -->|"CONNECTION"| P1["routingUser / engineRefId<br/>每次会话一条新路径"]
    P -->|"USER"| P2["routingUser / subdomain"]
    P -->|"GROUP"| P3["主组名 / subdomain"]
    P -->|"SERVER_LOCAL"| P4["服务器用户 / 本机IP_subdomain"]
    P -->|"SERVER"| P5["服务器用户 / subdomain"]
    P2 --> E1["同一个用户的会话<br/>都落到这里"]
    P3 --> E2["同组用户的会话<br/>都落到这里"]
    P5 --> E3["所有 Kyuubi Server<br/>的会话都落到这里"]
```

所以「共享」的判定条件其实只有一句话：**两个会话算出来的 `engineSpace` 相同，
它们就会用同一个引擎。**

`CONNECTION` 档是最直白的：第三段是 `engineRefId`，
而 `engineRefId` 是会话 handle 的标识符，每次会话都不一样，路径必然不同。

`USER` 档下，`routingUser` 是会话用户名，`subdomain` 默认是字符串 `default`，
所以同一个用户的两次会话算出的是同一条路径。

`subdomain` 是留给用户的一个二级分区，可以按会话设置——
客户端在连接参数里带上 `kyuubi.engine.share.level.subdomain=team_a` 即可。
带 `team_a` 的会话落到另一条路径上，跟 `default` 的引擎互不干扰。
同一个用户用不同的 subdomain 开两个会话，就是两个引擎。

## 三、找引擎和注册引擎用同一条路径

上一节说了「路径相同就共享」，但路径是谁写进去的？

分两端看。

**服务端这一端**，先找，找不到才起：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
def getOrCreate(
    discoveryClient: DiscoveryClient,
    extraEngineLog: Option[OperationLog] = None): (String, Int) = {
  discoveryClient.getServerHost(engineSpace)
    .getOrElse {
      create(discoveryClient, extraEngineLog)
    }
}
```

`getServerHost` 是列出 `engineSpace` 底下的子节点，取**最后一个**：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
override def getServerHost(namespace: String): Option[(String, Int)] = {
  // TODO: use last one because to avoid touching some maybe-crashed engines
  // We need a big improvement here.
  getServiceNodesInfo(namespace, Some(1), silent = true) match {
    case Seq(sn) => Some((sn.host, sn.port))
    case _ => None
  }
}
```

源码里那句 TODO 很实在——取最后一个是为了避开可能已经崩掉的引擎，
但这也意味着同一个路径下如果积了多个引擎节点，用的是最后注册的那个。

**引擎那一端**，把自己注册到同一条路径下。注册用的 namespace 来自配置：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
private def create(
    discoveryClient: DiscoveryClient,
    extraEngineLog: Option[OperationLog]): (String, Int) = tryWithLock(discoveryClient) {
  // Get the engine address ahead if another process has succeeded
  var engineRef = discoveryClient.getServerHost(engineSpace)
  if (engineRef.nonEmpty) return engineRef.get

  conf.set(HA_NAMESPACE, engineSpace)
  conf.set(HA_ENGINE_REF_ID, engineRefId)
  ...
```

关键就是 `conf.set(HA_NAMESPACE, engineSpace)` 这一行。
**服务端把引擎要注册到的路径写进了引擎的配置里**，然后才拉起进程。
引擎进程继承这份配置，起来之后注册到自己该在的位置。

两条路径必然是同一条，因为它们本来就是同一个变量。

```mermaid
sequenceDiagram
    participant S as Kyuubi Server
    participant ZK as ZooKeeper
    participant E as 引擎进程
    S->>ZK: getServerHost(engineSpace)
    ZK-->>S: 空, 没有可用引擎
    S->>S: 抢锁, 拼启动命令, 注入 HA_NAMESPACE
    S->>E: 拉起引擎进程
    E->>ZK: 注册到 engineSpace 下
    S->>ZK: 轮询 getEngineByRefId
    ZK-->>S: 找到 host:port
    S-->>S: 返回给会话
```

引擎起来之后，服务端不是等在那儿被动接收，而是轮询：

```scala
engineRef = discoveryClient.getEngineByRefId(engineSpace, engineRefId)
```

按 `refId` 找，不是按路径的第一个子节点找。节点名长这样：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
val session = conf.get(HA_ENGINE_REF_ID)
  .map(refId => s"refId=$refId;").getOrElse("")
val extraInfo = attributes.map(kv => kv._1 + "=" + kv._2).mkString(";", ";", "")
val pathPrefix = ZKPaths.makePath(
  namespace,
  s"serverUri=$instance;version=${version.getOrElse(KYUUBI_VERSION)}" +
    s"${extraInfo.stripSuffix(";")};${session}sequence=")
```

节点名是一串用 `;` 隔开的键值对，末尾 `sequence=` 后面跟一个自增序号。
`getServerHost` 取「最后一个」就是靠这个序号——**序号最大的那个是最晚注册的**。

02 篇说过「引擎侧跑的也是一个 Kyuubi Server」。这一节是那句话的闭环：
引擎侧那个 Kyuubi Server 启动时会读 `HA_NAMESPACE`，
把自己注册到服务端指定的那条路径上。

## 四、三个身份

路径的第二段是 `routingUser`，引擎进程的身份是 `appUser`，这两个不是一回事。

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
// user for routing session to the engine
private[kyuubi] val routingUser: String = shareLevel match {
  case SERVER | SERVER_LOCAL => Utils.currentUser
  case GROUP => groupProvider.primaryGroup(sessionUser, conf.getAll.asJava)
  case _ => sessionUser
}

// user for launching engine
private[kyuubi] val appUser: String = if (doAsEnabled) routingUser else Utils.currentUser
```

三个身份：

| 身份 | 是什么 | 管什么 |
|---|---|---|
| `sessionUser` | 客户端认证出来的用户 | 输入 |
| `routingUser` | 路由用的用户 | **决定引擎注册到哪条路径** |
| `appUser` | 拉起引擎用的用户 | **决定引擎进程以谁的身份跑** |

```mermaid
flowchart LR
    U["sessionUser<br/>客户端认证出来的身份"] --> R["routingUser<br/>决定注册到哪条路径"]
    R --> A["appUser<br/>决定引擎进程以谁的身份跑"]
    A --> P["引擎进程"]
```

多数档位下 `routingUser` 就是 `sessionUser`。两个例外：

**`SERVER` 和 `SERVER_LOCAL`**：`routingUser` 是 Kyuubi Server 自己的操作系统用户
（`Utils.currentUser`）。这两个档位是「服务器共享」，路径上挂的是服务器的身份，
不是客户端的。

**`GROUP`**：`routingUser` 是用户所属的主组名。

`appUser` 取决于 `kyuubi.engine.doAs.enabled`（默认 `true`）：

- 开着（`doAsEnabled = true`）：`appUser = routingUser`。
  `USER` 档下引擎以会话用户的身份跑；`GROUP` 档下以组名的身份跑；
  `SERVER` 档下以服务器身份跑。
- 关掉：`appUser = Utils.currentUser`，**不管什么档位，引擎都以 Kyuubi Server 的身份跑**。
  隔离没了，但引擎不需要 Hadoop 代理用户那套配置。

`GROUP` 档的组名从哪来？走插件：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/HadoopGroupProvider.scala
class HadoopGroupProvider extends GroupProvider with Logging {
  override def primaryGroup(user: String, sessionConf: JMap[String, String]): String =
    groups(user, sessionConf).head

  override def groups(user: String, sessionConf: JMap[String, String]): Array[String] =
    UserGroupInformation.createRemoteUser(user).getGroupNames match {
      case Array() =>
        warn(s"There is no group for $user, use the client user name as group directly")
        Array(user)
      case groups => groups
    }
}
```

默认实现是 `HadoopGroupProvider`，按 Hadoop 的 GroupsMapping 规则查组。
查不到组的时候返回用户自己当组名——**`GROUP` 档自动退化成 `USER` 档**。
配置项是 `kyuubi.session.group.provider`，可以换成自己的实现。

## 五、锁：别把同一个引擎起两份

共享有个直接的并发问题：十个用户同时连上来，都发现路径上没有引擎，
于是都去起一个，起出十份。

`tryWithLock` 就是防这个的：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
private def tryWithLock[T](discoveryClient: DiscoveryClient)(f: => T): T =
  shareLevel match {
    case CONNECTION => f
    case SERVER_LOCAL =>
      val lockPath = DiscoveryPaths.makePath(
        s"${serverSpace}_${KYUUBI_VERSION}_${shareLevel}_${engineType}_lock",
        routingUser,
        s"${localHostAddr}_$subdomain")
      discoveryClient.tryWithLock(
        lockPath,
        timeout + (LOCK_TIMEOUT_SPAN_FACTOR * timeout).toLong)(f)
    case _ =>
      val lockPath = DiscoveryPaths.makePath(
        s"${serverSpace}_${KYUUBI_VERSION}_${shareLevel}_${engineType}_lock",
        routingUser,
        subdomain)
      discoveryClient.tryWithLock(
        lockPath,
        timeout + (LOCK_TIMEOUT_SPAN_FACTOR * timeout).toLong)(f)
  }
```

三点值得看：

**`CONNECTION` 档不加锁。** 本来就是每个会话一条独立路径，起多少份都不冲突。

**锁路径跟 engineSpace 是同构的**，只是把中间那段换成了 `_lock`，
并且第三段也一样（`SERVER_LOCAL` 也带 IP）。**锁的粒度跟共享的粒度严格一致**——
共享到什么程度，锁就锁到什么程度。

**超时是 `ENGINE_INIT_TIMEOUT` 乘 1.1**。多出来的 10% 是给「多个 Kyuubi Server
实例的启动时间有微小差距」留的余量。

`ENGINE_INIT_TIMEOUT` 对应的配置项是 `kyuubi.session.engine.initialize.timeout`，
默认 180 秒。这个值同时也是引擎启动等待的上限——
锁等不到引擎、引擎起不来，报的都是这个超时。

锁是 ZooKeeper 上的分布式信号量：

```scala
// kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/zookeeper/ZookeeperDiscoveryClient.scala
override def tryWithLock[T](lockPath: String, timeout: Long)(f: => T): T = {
  ...
  lock = new InterProcessSemaphoreMutex(zkClient, lockPath)
```

源码注释里画了一张图，讲的是三个客户端抢两个 Kyuubi Server 的场景：

```
 * Let's say we have three clients with same request lock to two kyuubi server instances.
 *
 *  client A  --->  kyuubi X  -- first acquired  \
 *  client B  --->  kyuubi X  -- second acquired --  zookeeper
 *  client C  --->  kyuubi Y  -- third acquired  /
 *
 * The first client A acqiured the lock then B and C are blocked until A release the lock,
 * with the A created engine state:
 *   - SUCCESS
 *     B acquired the lock then get engine ref and release the lock.
 *     C acquired the lock then get engine ref and release the lock.
 *   - FAILED or TIMEOUT
 *     B acquired the lock then try to create engine again if not timeout.
 *     C should be timeout and throw exception back to client. This fast fail
 *     to avoid client too long to waiting in concurrent.
```

**抢到锁之后还要再查一次**——这是 `create` 开头那一行的用意：

```scala
var engineRef = discoveryClient.getServerHost(engineSpace)
if (engineRef.nonEmpty) return engineRef.get
```

A 抢到锁起了引擎，B 抢到锁之后先查，发现有了，直接拿走用。
这段代码写在 `tryWithLock` 的**里面**，所以是持锁状态下的查询，不会漏。

## 六、引擎池：一个用户多个引擎

`USER` 档默认一个用户只有一个引擎。有时候需要更多——比如一个大团队共用一个用户身份，
但希望有多个引擎并行。

这就是引擎池。池子不靠新的 share level 实现，而是**改 `subdomain`**：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala
case subdomain if clientPoolSize > 0 && (subdomain.isEmpty || enginePoolIgnoreSubdomain) =>
  val poolSize = math.min(clientPoolSize, poolThreshold)
  if (poolSize < clientPoolSize) {
    warn(s"Request engine pool size($clientPoolSize) exceeds, fallback to " +
      s"system threshold $poolThreshold")
  }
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

`subdomain` 从固定的 `default` 变成了 `engine-pool-0`、`engine-pool-1`……
**路径第三段一变，引擎就成了不同的引擎**。机制还是那套，只是路径不同。

```mermaid
flowchart TB
    U["用户 alice 的多个会话"] --> D{"subdomain 怎么选"}
    D -->|"POLLING"| P0["engine-pool-0"]
    D -->|"POLLING"| P1["engine-pool-1"]
    D -->|"RANDOM"| R0["engine-pool-0 或 engine-pool-1<br/>随机"]
    P0 --> EA["引擎 A"]
    P1 --> EB["引擎 B"]
    R0 --> EA
    R0 --> EB
```

两个选池策略：

| 策略 | 行为 |
|---|---|
| `POLLING` | 在 ZooKeeper 上取一个自增序号再对池大小取模，轮着来 |
| `RANDOM` | 本地随机取一个 |

`POLLING` 的序号存在 ZooKeeper 上，所以**多个 Kyuubi Server 实例之间也是轮着来的**，
不会都挤到同一个引擎上。`RANDOM` 是每个 Kyuubi Server 各自随机，
多实例下分布会不太均匀。

池子大小有两个上限：

- `kyuubi.engine.pool.size`（客户端侧，默认 `-1`，也就是**默认不开池**）
- `kyuubi.engine.pool.size.threshold`（服务端侧，默认 9，
  `immutable`，改了要重启）

实际池大小是两者的较小值。请求的比阈值大时会打一条 warn 然后按阈值走。

```scala
val poolSize = math.min(clientPoolSize, poolThreshold)
if (poolSize < clientPoolSize) {
  warn(s"Request engine pool size($clientPoolSize) exceeds, fallback to " +
    s"system threshold $poolThreshold")
}
```

## 配置速查

这一篇涉及到的配置项：

| 配置项 | 默认值 | 管什么 |
|---|---|---|
| `kyuubi.engine.share.level` | `USER` | 五档共享级别，值必须大写 |
| `kyuubi.engine.share.level.subdomain` | 不设置时取 `default` | 用户自选的二级分区 |
| `kyuubi.ha.namespace` | `kyuubi` | 引擎注册路径的根目录（ZooKeeper） |
| `kyuubi.engine.doAs.enabled` | `true` | 引擎是否以会话用户身份跑 |
| `kyuubi.session.group.provider` | `hadoop` | `GROUP` 档怎么查组 |
| `kyuubi.session.engine.initialize.timeout` | 180 秒 | 引擎启动超时，锁等待也用这个值 |
| `kyuubi.engine.pool.size` | `-1` | 引擎池大小，-1 表示不开 |
| `kyuubi.engine.pool.name` | `engine-pool` | 池的名字，参与路径拼接 |
| `kyuubi.engine.pool.selectPolicy` | `RANDOM` | `POLLING` 或 `RANDOM` |
| `kyuubi.engine.pool.size.threshold` | `9` | 服务端侧的池大小上限，`immutable` |
| `kyuubi.server.limit.engine.startup` | 无限制 | 单个 Kyuubi Server 同时起几个引擎 |

最后一项跟共享无关，但同属「引擎起多少」这件事：
`kyuubi.server.limit.engine.startup` 配了之后，Kyuubi Server 上会起一个信号量，
限制同时进行的引擎启动进程数。防止一批用户同时连上来把机器打满。

## 源码坐标

| 环节 | 关键类 | 路径 |
|---|---|---|
| 共享级别枚举 | `ShareLevel` | `kyuubi-common/src/main/scala/org/apache/kyuubi/engine/ShareLevel.scala` |
| 引擎引用 | `EngineRef` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/EngineRef.scala` |
| 引擎构建器 | `SparkProcessBuilder` 等 | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/` |
| 组映射 | `GroupProvider`、`HadoopGroupProvider` | `extensions/server/kyuubi-server-plugin/`、`kyuubi-server/src/main/scala/org/apache/kyuubi/session/` |
| 服务发现客户端 | `DiscoveryClient`、`ZookeeperDiscoveryClient` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/` |
| 引擎侧注册 | `EngineServiceDiscovery` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/` |
| 路径拼接 | `DiscoveryPaths` | `kyuubi-ha/src/main/scala/org/apache/kyuubi/ha/client/DiscoveryPaths.scala` |
| 配置项 | `KyuubiConf` | `kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala` |

> **一句话总结**：Kyuubi 的「引擎共享」不是一个开关，是一条 ZooKeeper 路径——
> 引擎启动时按 `engineSpace` 注册自己，后来的会话算出同一条路径就找到了它。
> 五档共享级别的区别，就是这条路径第二段（`routingUser`）和第三段（`subdomain`/`engineRefId`）怎么拼。

如果只能带走五句话：

1. **共享的判定条件只有一条：两个会话算出的 `engineSpace` 路径相同。**
   五档共享级别的区别，最终都落在路径怎么拼。
2. **默认是 `USER` 档。** 同一用户名的所有会话共用一个引擎，多租户隔离靠用户名。
3. **路径第一段带 Kyuubi 版本号**，所以升级期间两套 Kyuubi 不会共用引擎。
4. **`routingUser` 决定路径，`appUser` 决定引擎进程以谁的身份跑。**
   `kyuubi.engine.doAs.enabled` 关掉后，不管什么档位引擎都以服务器身份跑。
5. **锁的粒度跟共享的粒度严格一致**，而且抢到锁之后还要再查一次路径——
   所以并发连上来的用户只会起一个引擎。

## 参考资料

- [Apache Kyuubi 官方文档（v1.12.0）](https://kyuubi.readthedocs.io/en/v1.12.0/)
- [Kyuubi 配置项手册](https://kyuubi.readthedocs.io/en/v1.12.0/configuration/settings.html)
- 源码：`apache/kyuubi` 仓库 `v1.12.0`（commit `bca17a7b`）
- 系列上一篇：[Kyuubi 源码分析 02：会话与操作的完整生命周期](/posts/2026/12/0c28a952/)

