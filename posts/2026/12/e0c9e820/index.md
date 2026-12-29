# Kyuubi 源码分析 05：批处理作业的提交与状态


<!--more-->

04 篇讲完 Server 这一侧：多台实例怎么登记自己、一台掉了怎么退场。这一篇往下走一层，
看批处理作业。

先摆三个场景：

**场景一**：一个 Spark 作业要跑三小时。提交命令发出去之后客户端断了，作业还在跑吗？
谁在盯着它？

**场景二**：作业跑一半，Kyuubi Server 被 `kill -9`。作业还有救吗？

**场景三**：同时提交 100 个作业，集群只跑得动 10 个。谁先跑？

三个场景的答案都落在同一个地方——一张 metadata 表。批处理作业在 Kyuubi 里是
「先入库、再提交」的两段式：请求先变成数据库里的一行记录，再由某个实例把这行记录
变成 Resource Manager 上的一个应用。

本文顺着源码把这条链路拆开：提交入口长什么样、spark-submit 命令行是怎么拼出来的、
状态记在哪张表的哪两列、v1 与 v2 两条提交路径差在哪个环节、优先级和饥饿检测怎么工作，
以及 Server 重启后怎么把批作业接回去。

本文源码基线还是 Apache Kyuubi `v1.12.0`（commit `bca17a7b`），路径相对仓库根目录。

| 章节 | 回答的问题 |
|---|---|
| 一、批处理走的是另一条入口 | 批作业和交互式会话差在哪，为什么不用 Thrift |
| 二、一条 spark-submit 命令行 | 命令行是怎么拼出来的，每一段从哪来，jar 放在哪儿 |
| 三、metadata 表：批作业的账本 | 状态存在哪，两套状态分别是什么意思 |
| 四、v1 与 v2 两条提交路径 | 同步提交和先入库后提交，差别在哪个环节 |
| 五、优先级与饥饿检测 | 作业之间怎么排队，什么算「卡住了」 |
| 六、取消、失败与重启恢复 | 关掉一个批作业会发生什么，Server 重启后怎么接回去 |
| 七、运维：kyuubi-ctl 与 REST API | 怎么查、怎么杀、怎么跟日志 |

## 一、批处理走的是另一条入口

交互式会话走 HiveServer2 协议（Thrift over HTTP）：客户端连上 Kyuubi Server，
`OpenSession` 拿一个 handle，`ExecuteStatement` 提交语句，然后 `GetOperationStatus` 轮询、
`FetchResults` 取结果、`CloseSession` 收尾。02 篇讲的就是这条链路。

批处理作业不走这套，它走 REST：

```text
POST /api/v1/batches
```

请求体是一个 JSON（`BatchRequest`）：

```json
{
  "batchType": "SPARK",
  "resource": "hdfs:///jobs/etl.jar",
  "className": "com.example.EtlJob",
  "name": "nightly-etl",
  "configs": {"spark.executor.memory": "4g"},
  "args": ["2026-12-09"]
}
```

服务端收到之后做三件事：校验参数、把请求写进 metadata 表、返回一个 batchId。
**结果不在这条链路上返回**——作业跑成什么样，要去 Spark UI 或者 Resource Manager 看。
Kyuubi 只负责盯着它：状态变了就更新 metadata，作业挂了就把状态记成失败。

两者的差别摆成一张表：

| | 交互式会话 | 批处理作业 |
|---|---|---|
| 协议 | HiveServer2（Thrift） | REST（HTTP + JSON） |
| 会话类型 | `SessionType.INTERACTIVE` | `SessionType.BATCH` |
| 提交方式 | `ExecuteStatement` 拿 operationId | `POST /api/v1/batches` 拿 batchId |
| 结果 | `FetchResults` 拉回客户端 | 不返回，去 Spark UI 看 |
| 状态存哪 | 内存里的会话对象 | metadata 表 |
| 典型用途 | 交互式查询、BI 报表 | 定时 ETL、离线 Spark 作业 |

「状态存哪」那一行是这一篇的全部重点。交互式会话的状态在内存里，Server 一挂就没了；
批处理作业的状态在数据库里，所以 Server 挂了还能接回去——04 篇提过一句，
这一篇把它讲透。

### 入口的三个校验

`BatchesResource.openBatchSessionInternal` 在做任何事之前先校验：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
require(
  supportedBatchType(request.getBatchType),
  s"${request.getBatchType} is not in the supported list: $SUPPORTED_BATCH_TYPES}")
require(request.getResource != null, "resource is a required parameter")
if (request.getBatchType.equalsIgnoreCase("SPARK")) {
  require(request.getClassName != null, "classname is a required parameter for SPARK")
}
```

支持的类型就两种：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
private lazy val SUPPORTED_BATCH_TYPES = Set("SPARK", "PYSPARK")
```

`resource` 一定要有（要提交的 jar 或 py 文件路径）。`className` 只有 Java/Scala 作业要填，
PySpark 不用——这个区分在拼命令行时还会再出现一次。

### 请求里可以带 batchId

如果请求的 conf 里带了 `kyuubi.batch.id`，服务端就用它当 batchId，否则自己生成一个 UUID：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
val userProvidedBatchId = request.getConf.asScala.get(KYUUBI_BATCH_ID_KEY)
userProvidedBatchId.foreach { batchId =>
  try UUID.fromString(batchId)
  catch {
    case NonFatal(e) =>
      throw new IllegalArgumentException(s"$KYUUBI_BATCH_ID_KEY=$batchId must be an UUID", e)
  }
}
```

必须是 UUID，否则直接报错。这个能力给客户端重试留了门：请求超时了，客户端可以拿着
同一个 batchId 再发一次，服务端发现这个 id 已经存在，就不重复提交，而是把原来那条
返回回去，并在返回里标一个 `kyuubi.batch.duplicated=true`。

### 服务端往 conf 里塞了什么

批作业的 conf 不是原样透传给引擎的，服务端先往里塞了几个键：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
request.setConf(
  (request.getConf.asScala ++ Map(
    KYUUBI_BATCH_ID_KEY -> batchId,
    KYUUBI_BATCH_RESOURCE_UPLOADED_KEY -> isResourceFromUpload.toString,
    KYUUBI_CLIENT_IP_KEY -> ipAddress,
    KYUUBI_SERVER_IP_KEY -> fe.host,
    KYUUBI_SESSION_CONNECTION_URL_KEY -> fe.connectionUrl,
    KYUUBI_SESSION_REAL_USER_KEY -> fe.getRealUser())).asJava)
```

这几个键后面都要用：`kyuubi.batch.id` 是批的唯一标识，`kyuubi.server.ip` 和
`kyuubi.session.connection.url` 记录了是哪个实例接的单，`kyuubi.session.real.user` 记真实用户
（代理用户场景下 `user` 可能是代理名）。它们随请求一起写进 metadata 表，
所以重启恢复的时候拿得到。

## 二、一条 spark-submit 命令行是怎么拼出来的

批作业最终是变成一条 `spark-submit` 命令行，由 Kyuubi Server 拉起子进程执行。
拼命令行的类是 `SparkBatchProcessBuilder`，核心是它的 `commands`：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkBatchProcessBuilder.scala
override protected[kyuubi] lazy val commands: Iterable[String] = {
  val buffer = new mutable.ListBuffer[String]()
  buffer += executable
  Option(mainClass).foreach { cla =>
    buffer += CLASS
    buffer += cla
  }

  val batchKyuubiConf = new KyuubiConf(false)
  // complete `spark.master` if absent on kubernetes
  completeMasterUrl(batchKyuubiConf)
  batchConf.foreach(entry => { batchKyuubiConf.set(entry._1, entry._2) })
  // tag batch application
  KyuubiApplicationManager.tagApplication(batchId, "spark", clusterManager(), batchKyuubiConf)

  (batchKyuubiConf.getEngineConf(EngineType.SPARK_SQL) ++
    sparkAppNameConf() ++
    engineLogPathConf() ++
    appendPodNameConf(batchConf) ++
    prepareK8sFileUploadPath() ++
    engineWaitCompletionConf()).map { case (k, v) =>
    buffer ++= confKeyValue(convertConfigKey(k), v)
  }

  setupKerberos(buffer)

  assert(mainResource.isDefined)
  buffer += mainResource.get

  batchArgs.foreach { arg => buffer += arg }

  buffer
}
```

拼出来的东西大致长这样：

```text
<SPARK_HOME>/bin/spark-submit
  --class com.example.EtlJob
  --conf spark.executor.memory=4g
  --conf spark.yarn.submit.waitAppCompletion=true
  ...
  hdfs:///jobs/etl.jar
  2026-12-09
```

（`spark.yarn.submit.waitAppCompletion` 是引擎侧补的，只在 YARN 集群模式下加；
Kubernetes 上补的是 `spark.kubernetes.submission.waitAppCompletion`。）

每一段的来源不一样：

| 命令行片段 | 来自哪里 |
|---|---|
| `spark-submit` | `SparkProcessBuilder.executable`，拼的是 `SPARK_HOME/bin/spark-submit` |
| `--class` | `batchType=SPARK` 时用请求里的 `className`；`PYSPARK` 时没有这一段 |
| `--conf k=v` | 请求的 `configs`，加上引擎侧自己补的几组配置 |
| resource | 请求里的 `resource`，必填 |
| args | 请求里的 `args`，原样跟在最后 |

### jar 放在哪儿

命令行里那个 resource（jar 或 py 文件）**Kyuubi 自己不搬运**，路径原样交给
`spark-submit`。真正去读这个文件的是 `spark-submit` 进程，而它是 Kyuubi Server
在本机拉起来的子进程：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/ProcBuilder.scala
final def start: Process = synchronized {
  process = processBuilder.start()
  processLaunched = true
  ...
```

所以要求是「**接单的 Kyuubi Server 这台机器读得到**」，而不是「集群读得到」。
生产上最常见的做法是把 jar 放在 HDFS 上，Server 主机有 HDFS 客户端权限即可；
集群侧拿到的资源是 Spark 提交时自己分发过去的副本。

Kyuubi 对这个路径只做一件事检查——本地目录白名单：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiBatchSession.scala
override def checkSessionAccessPathURIs(): Unit = {
  KyuubiApplicationManager.checkApplicationAccessPath(
    batchType,
    optimizedConf,
    sessionManager.getConf)
  if (resource != SparkProcessBuilder.INTERNAL_RESOURCE) {
    KyuubiApplicationManager.checkApplicationAccessPath(resource, sessionManager.getConf)
  }
}
```

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/KyuubiApplicationManager.scala
private[kyuubi] def checkApplicationAccessPath(path: String, conf: KyuubiConf): Unit = {
  var localDirAllowList: Set[String] = conf.get(KyuubiConf.SESSION_LOCAL_DIR_ALLOW_LIST)
  if (localDirAllowList.nonEmpty) {
    localDirAllowList ++= Set(uploadWorkDir.toUri.getPath)
    val uri =
      try {
        new URI(path)
      } catch {
        case e: URISyntaxException => throw new IllegalArgumentException(e)
      }

    if (uri.getScheme == null || uri.getScheme == "file") {
      if (!uri.getPath.startsWith(File.separator)) {
        throw new KyuubiException(
          s"Relative path ${uri.getPath} is not allowed, please use absolute path.")
      }
      if (!localDirAllowList.exists(Paths.get(uri.getPath).normalize.startsWith(_))) {
        throw new KyuubiException(
          s"The file ${uri.getPath} to access is not in the local dir allow list" +
            s" [${localDirAllowList.mkString(",")}].")
      }
    }
  }
}
```

只管 `file:` 和没有 scheme 的路径，HDFS 路径不在检查范围内。
白名单是 `kyuubi.session.local.dir.allow.list`，默认空——空着就等于不限制；
一旦配了，相对路径直接报错，本地路径必须落在白名单里
（上传目录会被自动加进白名单）。

### 上传接口：jar 落在 Server 本机

不想自己往 HDFS 放 jar，可以用 multipart 那个入口把文件传上来。
服务端收到文件后落到本机的一个目录，然后把 `resource` 换成这个本机路径：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
private def handleUploadingResourceFile(
    request: BatchRequest,
    inputStream: InputStream,
    fileName: String,
    uploadFileFolderPath: JPath): Unit = {
  try {
    val tempFile = Utils.writeToTempFile(inputStream, uploadFileFolderPath, fileName)
    if (resourceFileMaxSize > 0 && Files.size(tempFile.toPath) > resourceFileMaxSize) {
      throw new RuntimeException(
        s"Resource file $fileName exceeds the maximum size limit $resourceFileMaxSize bytes")
    }
    fe.sessionManager.tempFileService.addPathToExpiration(tempFile.toPath)
    request.setResource(tempFile.getPath)
  } catch {
    case e: Exception =>
      throw new RuntimeException(
        s"Failed handling uploaded resource file $fileName: ${e.getMessage}",
        e)
  }
}
```

落盘的位置是 `upload/<batchId>/`，`upload` 这个根目录挂在工作目录下：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/KyuubiApplicationManager.scala
val uploadWorkDir: Path = {
  val path = Utils.getAbsolutePathFromWork("upload")
  val pathFile = path.toFile
  if (!pathFile.exists()) {
    Files.createDirectories(path)
  }
  path
}
```

`getAbsolutePathFromWork` 的规则是：绝对路径照用，相对路径拼到
`KYUUBI_WORK_DIR_ROOT` 底下（没设这个环境变量就用进程的工作目录）。
所以上传的 jar 在 `KYUUBI_WORK_DIR_ROOT/upload/<batchId>/` 里，
每个批一个子目录。

三件事值得留意：

1. **大小限制默认不设**。`kyuubi.batch.resource.file.max.size` 和
   `kyuubi.batch.extra.resource.file.max.size` 默认都是 `0`，`0` 表示不限。
2. **临时文件有到期清理**。上传的文件登记进 temp file service，
   `kyuubi.server.tempFile.expireTime`（默认 `P30D`，30 天）没人管就被删。
3. **批结束会删掉整个目录**：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
private def cleanupUploadedResourceIfNeeded(): Unit = {
  if (session.isResourceUploaded) {
    Utils.deleteDirectoryRecursively(session.resourceUploadFolderPath.toFile)
  }
}
```

这个清理在提交流程的 `finally` 里和关闭批作业的时候都会调用。

要注意的是，**上传得到的是 Server 本机路径，不是集群上的路径**。
提交时读它的是 Server 主机上的 `spark-submit`，所以这条路能用；
但如果作业自己再去读这个文件（比如 `Class-Path` 里引了同目录的其它 jar，
或者代码里按本地路径读配置），那些路径对跑在远端的 executor 就是无效的。

### Kubernetes 模式下的暂存目录

Spark 往集群分发本地文件时需要一个暂存目录，Kyuubi 会把路径传给 Spark：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkProcessBuilder.scala
final val KUBERNETES_FILE_UPLOAD_PATH = "spark.kubernetes.file.upload.path"
```

这个路径支持 `{{YEAR}}`、`{{MONTH}}`、`{{DAY}}` 三个占位符，按当天日期展开。
Kyuubi 还可以替用户把目录建出来，权限给 777：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val KUBERNETES_SPARK_AUTO_CREATE_FILE_UPLOAD_PATH: ConfigEntry[Boolean] =
  buildConf("kyuubi.kubernetes.spark.autoCreateFileUploadPath.enabled")
    .doc("If enabled, Kyuubi server will try to create the " +
      "`spark.kubernetes.file.upload.path` with permission 777 before submitting " +
      "the Spark application.")
    .version("1.11.0")
    .booleanConf
    .createWithDefault(false)
```

默认是关的——目录不存在时 Spark 自己会建，只是权限受 umask 影响，
别的用户可能建不了自己的暂存子目录，所以多用户场景通常打开它。

### conf 的键名怎么改写

请求里的配置键不一定是 Spark 的键名，Kyuubi 会改写一遍再放进命令行：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkProcessBuilder.scala
private[kyuubi] def convertConfigKey(key: String): String = {
  if (key.startsWith("spark.")) {
    key
  } else if (key.startsWith("hadoop.")) {
    "spark.hadoop." + key
  } else {
    "spark." + key
  }
}
```

规则很短：`spark.` 开头的原样保留，`hadoop.` 开头的加 `spark.hadoop.` 前缀，
其余的一律加 `spark.` 前缀。所以配置里写 `executor.memory` 和写
`spark.executor.memory`，落到命令行上是同一个东西。

### 作业名和日志目录

`batchName` 会变成 Spark 的应用名：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkBatchProcessBuilder.scala
private def sparkAppNameConf(): Map[String, String] = {
  Option(batchName).filterNot(_.isEmpty).map { appName =>
    Map(APP_KEY -> appName)
  }.getOrElse(Map())
}
```

`APP_KEY` 就是 `spark.app.name`。这个名字会出现在 Resource Manager 的应用列表里——
起批作业时给 `name` 起个好认的名字，比事后在一堆 `SparkApplication_1234` 里翻要省事。

批作业的日志目录跟交互式引擎不一样：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkBatchProcessBuilder.scala
override protected def module: String = "kyuubi-spark-batch-submit"
```

交互式引擎是 `kyuubi-spark-sql-engine`，批作业是 `kyuubi-spark-batch-submit`。
这个 module 名决定日志落在哪个目录底下。

### 两个 TODO

源码里这两处都留着没做完的注释。第一条在 `SparkBatchProcessBuilder` 的类定义上：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkBatchProcessBuilder.scala
class SparkBatchProcessBuilder(
    override val proxyUser: String,
    ...
    override val extraEngineLog: Option[OperationLog])
// TODO respect doAsEnabled
  extends SparkProcessBuilder(proxyUser, true, conf, batchId, extraEngineLog) {
```

`doAsEnabled` 是父类的构造参数，这里**写死成 `true`**，注释说明本来应该尊重这个开关。
换句话说，批作业这条路径上，代理用户的行为跟别处不一致。

另一条在 `BatchJobSubmission.monitorBatchJob` 里：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
// TODO: add limit for max batch job submission lifetime
while (_applicationInfo.isDefined && !applicationTerminated(_applicationInfo)) {
  Thread.sleep(applicationCheckInterval)
  updateApplicationInfoMetadataIfNeeded()
}
```

批作业的监控循环没有存活时间上限。作业在 Resource Manager 里挂住多久，
这个循环就转多久。源码里自己标了这条 TODO，说明这不是有意为之。

## 三、metadata 表：批作业的账本

批作业的状态不在内存里，在一张数据库表里。表结构在源码的 SQL 脚本里：

```sql
-- kyuubi-server/src/main/resources/sql/mysql/metadata-store-schema-1.11.0.mysql.sql
CREATE TABLE IF NOT EXISTS metadata(
    key_id bigint PRIMARY KEY AUTO_INCREMENT COMMENT 'the auto increment key id',
    identifier varchar(36) NOT NULL COMMENT 'the identifier id, which is an UUID',
    ...
    state varchar(128) NOT NULL COMMENT 'the session state',
    ...
    engine_open_time bigint COMMENT 'the engine open time',
    engine_id varchar(128) COMMENT 'the engine application id',
    engine_name mediumtext COMMENT 'the engine application name',
    engine_url varchar(1024) COMMENT 'the engine tracking url',
    engine_state varchar(32) COMMENT 'the engine application state',
    engine_error mediumtext COMMENT 'the engine application diagnose',
    end_time bigint COMMENT 'the metadata end time',
    priority int NOT NULL DEFAULT 10 COMMENT 'the application priority, high value means high priority',
    peer_instance_closed boolean default '0' COMMENT 'closed by peer kyuubi instance',
    UNIQUE INDEX unique_identifier_index(identifier),
    INDEX priority_create_time_index(priority DESC, create_time ASC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

（`session_type` 那列的注释写的是 'SQL or BATCH'，但 `SessionType` 枚举里
只有 `INTERACTIVE` 和 `BATCH` 两个值，实际写进表里的是这两个。）

表里记状态的是两列：`state` 和 `engine_state`。它们记的是**两套不同的状态**：

| 列 | 记的是什么 | 取值 |
|---|---|---|
| `state` | Kyuubi 侧的操作状态 | `INITIALIZED`、`PENDING`、`RUNNING`、`FINISHED`、`ERROR`、`CANCELED` |
| `engine_state` | 作业在 Resource Manager 上的应用状态 | `PENDING`、`RUNNING`、`FINISHED`、`FAILED`、`KILLED`、`NOT_FOUND`、`UNKNOWN`、`ZOMBIE` |

两套枚举的源码分别在 `OperationState` 和 `ApplicationState`：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/operation/OperationState.scala
val INITIALIZED, PENDING, RUNNING, COMPILED, FINISHED, TIMEOUT, CANCELED, CLOSED, ERROR, UNKNOWN =
  Value
```

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/ApplicationOperation.scala
object ApplicationState extends Enumeration {
  type ApplicationState = Value
  val PENDING, RUNNING, FINISHED, KILLED, FAILED, ZOMBIE, NOT_FOUND, UNKNOWN = Value
```

批作业的 `state` 不会走到 `CLOSED`，这是它跟别的操作不一样的地方。
`BatchJobSubmission` 的类注释把状态机画了出来：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
/**
 * The state of batch operation is special. In general, the lifecycle of state is:
 *
 *                        /  ERROR
 * PENDING  ->  RUNNING  ->  FINISHED
 *                        \  CANCELED (CLOSED)
 *
 * We can not change FINISHED/ERROR/CANCELED to CLOSED, and it's different with other operation
 * which final status is always CLOSED, so we do not use CLOSED state in this class.
 * To compatible with kill application we combine the semantics of `cancel` and `close`, so if
 * user close the batch session that means the final status is CANCELED.
 */
```

别的操作终态都是 `CLOSED`，批作业不这么干：取消和关闭合成一个动作，
终态落在 `CANCELED` 上。这么设计是为了让「杀掉一个批作业」这个动作有明确的落点——
客户端 `DELETE /api/v1/batches/{batchId}` 之后，状态就是 `CANCELED`。

### 终态的判定有两个口径

应用状态那边，「算不算结束」和「算不算失败」是两个函数：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/engine/ApplicationOperation.scala
def isFailed(state: ApplicationState, supportPersistedAppState: Boolean): Boolean = state match {
  case FAILED => true
  case KILLED => true
  case NOT_FOUND if supportPersistedAppState => true
  case _ => false
}

def isTerminated(state: ApplicationState): Boolean = {
  state match {
    case FAILED => true
    case KILLED => true
    case FINISHED => true
    case NOT_FOUND => true
    case _ => false
  }
}
```

`isTerminated` 有四个成员：`FINISHED`、`FAILED`、`KILLED`、`NOT_FOUND`。
`isFailed` 只有三个，而且 `NOT_FOUND` 算不算失败取决于引擎那边支不支持持久化的应用状态
（`supportPersistedAppState`）。这个区分有实际后果：YARN 上作业已经不在了，
但 RM 的记录还在，属于 `NOT_FOUND`，Kyuubi 不认为它是失败，只是结束了。

### 两个状态对不上的时候

操作状态和应用状态是两套东西，就可能出现对不上的情况。Kyuubi 有一条专门的规则：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
private def getAppState(
    opState: OperationState,
    appState: ApplicationState.ApplicationState): ApplicationState.ApplicationState = {
  if (opState == OperationState.ERROR && !ApplicationState.isTerminated(appState)) {
    withOperationLog(error(s"Batch $batchId state is $opState," +
      s" but the application state is $appState and not terminated, set to UNKNOWN."))
    ApplicationState.UNKNOWN
  } else {
    appState
  }
}
```

意思是：Kyuubi 侧已经判它失败了，但应用在 RM 上还没终止——这种情况应用状态记 `UNKNOWN`。
这个值是给「说不清」留的位置，不是正常状态。

### 一次状态更新写哪些列

每次状态变化，`updateBatchMetadata` 把内存里的状态写回表里：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
private def updateBatchMetadata(): Unit = {
  val endTime = if (isTerminalState(state)) lastAccessTime else 0L

  if (isTerminalState(state) && _applicationInfo.isEmpty) {
    _applicationInfo = Some(ApplicationInfo.NOT_FOUND)
  }

  _applicationInfo.foreach { appInfo =>
    val metadataToUpdate = Metadata(
      identifier = batchId,
      state = state.toString,
      engineOpenTime = appStartTime,
      engineId = appInfo.id,
      engineName = appInfo.name,
      engineUrl = appInfo.url.orNull,
      engineState = getAppState(state, appInfo.state).toString,
      engineError = appInfo.error,
      endTime = endTime)
    session.sessionManager.updateMetadata(metadataToUpdate)
  }
}
```

写的是两套状态，加上应用 id、名字、跟踪 URL、错误信息，以及结束时间。
`end_time` 只在终态才填——非终态写 0，这也是表上区分「还在跑」和「跑完了」的一个信号。

## 四、v1 与 v2 两条提交路径

批作业的提交有两条实现，配置项是这么写的：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val BATCH_SUBMITTER_ENABLED: ConfigEntry[Boolean] =
  buildConf("kyuubi.batch.submitter.enabled")
    .internal
    .audience(SERVER)
    .immutable
    .doc("Batch API v2 requires batch submitter to pick the INITIALIZED batch job " +
      "from metastore and submits it to Resource Manager. " +
      "Note: Batch API v2 is experimental and under rapid development, this configuration " +
      "is added to allow explorers conveniently testing the developing Batch v2 API, not " +
      "intended exposing to end users, it may be removed in anytime.")
    .version("1.8.0")
    .booleanConf
    .createWithDefault(false)
```

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val BATCH_IMPL_VERSION: ConfigEntry[String] =
  buildConf("kyuubi.batch.impl.version")
    .internal
    ...
    .doc("Batch API version, candidates: 1, 2. Only take effect when " +
      s"${BATCH_SUBMITTER_ENABLED.key} is true, otherwise always use v1 implementation. " +
      "Note: Batch API v2 is experimental and under rapid development, ...")
    .version("1.8.0")
    .stringConf
    .createWithDefault("1")
```

两个都是 `internal` 配置，默认关。判定逻辑在 REST 资源里：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
private def batchV2Enabled(reqConf: Map[String, String]): Boolean = {
  fe.getConf.get(BATCH_SUBMITTER_ENABLED) &&
  reqConf.getOrElse(BATCH_IMPL_VERSION.key, fe.getConf.get(BATCH_IMPL_VERSION)) == "2"
}
```

注意这里的两层：服务端的 `kyuubi.batch.impl.version` 是默认值，
请求 conf 里的同名键可以覆盖它——也就是说，**每个请求可以单独选走哪条路径**，
只要服务端的 submitter 开着。

官方文档里 v2 标着 experimental，配置项的注释也写着「随时可能删掉」。
所以这一节讲的是源码现状，不是推荐用法。

### v1：提交请求当场把作业拉起来

v1 的路径是同步的。REST 资源收到请求之后，直接开一个批会话：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
Try {
  sessionManager.openBatchSession(
    userName,
    "anonymous",
    ipAddress,
    request)
} match {
  case Success(sessionHandle) =>
    sessionManager.getBatchSession(sessionHandle) match {
      case Some(batchSession) => buildBatchFromSession(batchSession)
      ...
```

会话打开的时候把请求写进表里，状态直接是 `PENDING`：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiBatchSession.scala
case (None, _) =>
  // new batch job created using batch impl v1
  val newMetadata = Metadata(
    identifier = handle.identifier.toString,
    ...
    state = OperationState.PENDING.toString,
    ...
    priority = conf.get(KYUUBI_BATCH_PRIORITY).map(_.toInt).getOrElse(10))

  // there is a chance that operation failed w/ duplicated key error
  sessionManager.insertMetadata(newMetadata)
```

然后 `runOperation(batchJobSubmissionOp)` 把批提交这件事当成一个后台操作跑起来。
也就是说：**谁提交的谁负责跑**。这个实例一边返回响应，一边在后台盯着这个作业。

### v2：先入库，谁来领谁跑

v2 把「收下请求」和「发起提交」拆开了。请求进来只写一行记录：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala
def initializeBatchState(
    user: String,
    ipAddress: String,
    conf: Map[String, String],
    batchRequest: BatchRequest): String = {
  val realUser = conf.getOrElse(KYUUBI_SESSION_REAL_USER_KEY, user)
  val username = Option(user).filter(_.nonEmpty).getOrElse("anonymous")
  val batchId = conf(KYUUBI_BATCH_ID_KEY)
  val metadata = Metadata(
    identifier = batchId,
    sessionType = SessionType.BATCH,
    ...
    state = OperationState.INITIALIZED.toString,
    ...
    priority = conf.get(KYUUBI_BATCH_PRIORITY).map(_.toInt).getOrElse(10))

  // there is a chance that operation failed w/ duplicated key error
  metadataManager.foreach(_.insertMetadata(metadata, asyncRetryOnError = false))
  batchId
}
```

状态是 `INITIALIZED`，写完就返回。真正的提交由后台线程做。

后台线程在 `KyuubiBatchService` 里，它是一个独立的服务，只有 submitter 开着才起：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiRestFrontendService.scala
private[kyuubi] lazy val batchService: Option[KyuubiBatchService] =
  if (conf.get(BATCH_SUBMITTER_ENABLED)) {
    Some(new KyuubiBatchService(this, sessionManager))
  } else {
    None
  }
```

它的工作循环是这么写的：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiBatchService.scala
val submitTask: Runnable = () => {
  restFrontend.waitForServerStarted()
  while (running.get) {
    metadataManager.pickBatchForSubmitting(kyuubiInstance) match {
      case None => Thread.sleep(1000)
      case Some(metadata) =>
        val batchId = metadata.identifier
        info(s"$batchId is picked for submission.")
        val batchSession = sessionManager.createBatchSession(
          metadata.username,
          "anonymous",
          metadata.ipAddress,
          metadata.requestConf,
          metadata.engineType,
          Option(metadata.requestName),
          metadata.resource,
          metadata.className,
          metadata.requestArgs,
          Some(metadata),
          fromRecovery = false)
        sessionManager.openBatchSession(batchSession)
        ...
```

注意 `kyuubiInstance`：它用的是这个 Server 自己的 `connectionUrl`。
也就是说，一个实例领的活，记账就记在它自己名下。

### 三个状态，三个含义

v2 路径上，批作业在表里会经历三个状态：

| 状态 | 含义 | 谁推的 |
|---|---|---|
| `INITIALIZED` | 已经写进表，还没被任何实例领走 | 收到提交请求的那个实例 |
| `PENDING` | 被某个实例领走，正在提交引擎 | 领活的实例 |
| `RUNNING` | 已经提交到 Resource Manager，在跑 | 领活的实例 |

领活的动作就是一次带条件的更新：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/jdbc/JDBCMetadataStore.scala
override def pickMetadata(kyuubiInstance: String): Option[Metadata] = synchronized {
  JdbcUtils.executeQueryWithRowMapper(
    s"""SELECT identifier FROM $METADATA_TABLE
       |WHERE state=?
       |ORDER BY ${if (priorityEnabled) "priority DESC, " else ""}create_time ASC LIMIT 1
       |""".stripMargin) { stmt =>
    stmt.setString(1, OperationState.INITIALIZED.toString)
  } { resultSet =>
    resultSet.getString(1)
  }.headOption.filter { preSelectedBatchId =>
    JdbcUtils.executeUpdate(
      s"""UPDATE $METADATA_TABLE
         |SET kyuubi_instance=?, state=?
         |WHERE identifier=? AND state=?
         |""".stripMargin) { stmt =>
      stmt.setString(1, kyuubiInstance)
      stmt.setString(2, OperationState.PENDING.toString)
      stmt.setString(3, preSelectedBatchId)
      stmt.setString(4, OperationState.INITIALIZED.toString)
    } == 1
  }.map { pickedBatchId =>
    getMetadata(pickedBatchId)
  }
}
```

这段代码有两层保护。`SELECT` 先按顺序取一个 `INITIALIZED` 的，
然后 `UPDATE` 的 `WHERE` 里带上 `state='INITIALIZED'`——只有状态还是初始值、
更新行数等于 1 的那个才算领到。多实例同时抢同一个作业时，
只有一个能改成 `PENDING`，另一个更新行数是 0，直接放弃去领下一个。

这是个乐观锁，靠状态字段本身做仲裁，没有额外的锁表。

### 两条路径的差别

```mermaid
sequenceDiagram
    participant C as 客户端
    participant R as REST 资源
    participant S as 服务端实例
    participant M as metadata 表
    participant RM as Resource Manager

    C->>R: POST /api/v1/batches
    R->>M: v1 写 PENDING, 同步开会话 / v2 写 INITIALIZED
    R-->>C: batchId
    S->>M: v2: pickMetadata 领活, 改 PENDING
    S->>RM: v2: spark-submit 提交
    S->>M: 改 RUNNING, 记 appId
    RM-->>S: 应用状态变化
    S->>M: 回写 engine_state
```

差别摆成一张表：

| | v1 | v2 |
|---|---|---|
| 提交时机 | 请求线程当场开会话，作业由接单的实例跑 | 请求只入库，作业由领活的实例跑 |
| 谁在跑 | 接单的实例 | 任意一个抢到的实例 |
| 排队 | 提交线程直接被占住 | 在表里排队（`INITIALIZED`） |
| 恢复 | 靠表里的状态 | 靠表里的状态 + 领活机制 |

v2 的价值在于**把接单和跑活拆开**。接单的实例不用一直占着线程等作业跑完，
提交接口的响应时间跟作业时长脱钩了；而且多实例环境下，谁抢到谁跑，
负载天然分摊。

代价是 v2 的实现还带着明显的实验痕迹。`KyuubiBatchService` 里留着一条 TODO：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiBatchService.scala
// TODO handle dangling batches, e.g. batch is picked and changed state to pending,
//      but the Server crashed before submitting or updating status to metastore
```

说的是这个场景：作业被改成 `PENDING` 了，Server 却在提交之前挂了。
这行记录就卡在 `PENDING`——既没人跑，也没人恢复。v1 没有这个窗口，
因为写表和提交是同一个实例的同一条路径。

## 五、优先级与饥饿检测

### 优先级默认是不开的

批作业可以带一个优先级：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiReservedKeys.scala
final val KYUUBI_BATCH_PRIORITY = "kyuubi.batch.priority"
```

请求里带上 `kyuubi.batch.priority=20` 就设成 20，不带就是默认的 10。
取值的代码在两处，一处在 v2 写 metadata 的时候，一处在 v1 开会话的时候：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiSessionManager.scala
priority = conf.get(KYUUBI_BATCH_PRIORITY).map(_.toInt).getOrElse(10)
```

数越大优先级越高，`pickMetadata` 的排序就是按这个来的：

```sql
ORDER BY priority DESC, create_time ASC LIMIT 1
```

但**这段 SQL 只在优先级开关打开时才拼 `priority DESC`**。
开关是这么定义的：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/jdbc/JDBCMetadataStoreConf.scala
val METADATA_STORE_JDBC_PRIORITY_ENABLED: ConfigEntry[Boolean] =
  buildConf("kyuubi.metadata.store.jdbc.priority.enabled")
    .doc("Whether to enable the priority scheduling for batch impl v2. " +
      "When false, ignore kyuubi.batch.priority and use the FIFO ordering strategy " +
      "for batch job scheduling. Note: this feature may cause significant performance issues " +
      "when using MySQL 5.7 as the metastore backend due to the lack of support " +
      "for mixed order index. See more details at KYUUBI #5329.")
    .version("1.8.0")
    .audience(SERVER)
    .immutable
    .booleanConf
    .createWithDefault(false)
```

默认 `false`，也就是**默认走 FIFO，先到先跑**，`kyuubi.batch.priority` 被忽略。
想用优先级得显式开这个开关。

注释里还留了个警告：MySQL 5.7 不支持混合排序索引，
这个功能在 MySQL 5.7 上可能带来明显的性能问题（KYUUBI #5329）。
MySQL 8.0 才有 `priority DESC, create_time ASC` 这种索引，表脚本里的
`INDEX priority_create_time_index(priority DESC, create_time ASC)` 就是照着这个建的。

### 饥饿检测

优先级管的是「谁先跑」，另一个机制管的是「跑不动」。
提交之后，Kyuubi 会盯一段时间，看作业有没有真的起来：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
private def submitAndMonitorBatchJob(): Unit = {
  var appStatusFirstUpdated = false
  var lastStarvationCheckTime = createTime

  def doUpdateApplicationInfoMetadataIfNeeded(): Unit = {
    updateApplicationInfoMetadataIfNeeded()
    if (!appStatusFirstUpdated) {
      // only the ApplicationInfo with non-empty id indicates that batch is RUNNING
      if (applicationId(_applicationInfo).isDefined) {
        setStateIfNotCanceled(OperationState.RUNNING)
        updateBatchMetadata()
        appStatusFirstUpdated = true
      } else {
        val currentTime = System.currentTimeMillis()
        if (currentTime - lastStarvationCheckTime > applicationStarvationTimeout) {
          lastStarvationCheckTime = currentTime
          warn(s"Batch[$batchId] has not started, check the Kyuubi server to ensure" +
            s" that batch jobs can be submitted.")
        }
      }
    }
  }
```

超时的阈值是 `kyuubi.batch.application.starvation.timeout`，默认 3 分钟：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val BATCH_APPLICATION_STARVATION_TIMEOUT: ConfigEntry[Long] =
  buildConf("kyuubi.batch.application.starvation.timeout")
    .doc("Threshold above which to warn batch application may be starved.")
    .version("1.7.0")
    .timeConf
    .createWithDefault(Duration.ofMinutes(3).toMillis)
```

注意这个警告的措辞：它不说「作业失败了」，说的是「作业没起来，去看看 Kyuubi Server
能不能正常提交批作业」。Resource Manager 排不上队、YARN 队列满了，
表现出来都是这个样子——提交进程还活着，但拿不到 appId。

轮询间隔是另一个配置：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val BATCH_APPLICATION_CHECK_INTERVAL: ConfigEntry[Long] =
  buildConf("kyuubi.batch.application.check.interval")
    .doc("The interval to check batch job application information.")
    .version("1.6.0")
    .timeConf
    .createWithDefaultString("PT5S")
```

5 秒一次。这个值同时决定了状态回写的频率——作业状态变了，最多 5 秒后表里的
`engine_state` 才跟上。

## 六、取消、失败与重启恢复

### 关掉一个批作业

批作业没有「取消」和「关闭」两个动作，只有一个：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
override def close(): Unit = withLockRequired(withClosingOperationLog {
  if (!isClosedOrCanceled) {
    MetricsSystem.tracing(_.decCount(MetricRegistry.name(OPERATION_OPEN, opType)))
    // fast fail
    if (isTerminalState(state)) {
      killMessage = (false, s"batch $batchId is already terminal so can not kill it.")
      builder.close(true)
      cleanupUploadedResourceIfNeeded()
      return
    }
    try {
      killMessage = killBatchApplication()
      builder.close(true)
      cleanupUploadedResourceIfNeeded()
    } finally {
      if (state == OperationState.INITIALIZED) {
        // if state is INITIALIZED, it means that the batch submission has not started to run, set
        // the state to CANCELED manually and regardless of kill result
        setState(OperationState.CANCELED)
        updateBatchMetadata()
      } else {
        ...
```

`close()` 做的第一件事是去 Resource Manager 杀掉那个应用。杀成功之后状态置 `CANCELED`。

`state == INITIALIZED` 那个分支值得单独看：**作业还没被领走就被取消了**，
状态直接置 `CANCELED`，不管杀应用的结果如何。这是 v2 才有的状态，
对应的动作是 `transformMetadataState`：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/jdbc/JDBCMetadataStore.scala
override def transformMetadataState(
    identifier: String,
    fromState: String,
    targetState: String): Boolean = {
  val query = s"UPDATE $METADATA_TABLE SET state = ? WHERE identifier = ? AND state = ?"
  JdbcUtils.withConnection { connection =>
    withUpdateCount(connection, query, targetState, identifier, fromState) { updateCount =>
      updateCount == 1
    }
  }
}
```

REST 层对应的处理是：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
} else if (batchV2Enabled(metadata.requestConf) && metadata.state == "INITIALIZED" &&
  // there is a chance that metadata is outdated, then `cancelUnscheduledBatch` fails
  // and returns false
  fe.batchService.get.cancelUnscheduledBatch(batchId)) {
  new CloseBatchResponse(true, s"Unscheduled batch $batchId is canceled.")
}
```

### 杀掉没成功的时候，状态怎么算

杀应用不一定成功——RM 上找不到这个应用了、网络断了、权限不够。
这时候状态不能想当然地置成 `CANCELED`，代码分了几种情况：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
if (killMessage._1 && !isTerminalState(state)) {
  // kill success and we can change state safely
  setState(OperationState.CANCELED)
  // re-poll the resource manager so the persisted application state reflects the kill
  // rather than the last-seen (e.g. RUNNING) state; otherwise polling stops after close
  // and the stale state would be reported by the REST API forever.
  _applicationInfo = currentApplicationInfo()
  ...
} else if (killMessage._1) {
  // we can not change state safely
  killMessage = (false, s"batch $batchId is already terminal so can not kill it.")
} else if (!isTerminalState(state)) {
  _applicationInfo = currentApplicationInfo()
  _applicationInfo.map(_.state) match {
    case Some(ApplicationState.FINISHED) =>
      setState(OperationState.FINISHED)
    case Some(ApplicationState.FAILED) =>
      setState(OperationState.ERROR)
    case Some(ApplicationState.UNKNOWN) |
        Some(ApplicationState.NOT_FOUND) |
        Some(ApplicationState.KILLED) =>
      setState(OperationState.CANCELED)
    case _ => // failed to kill, the kill message is enough
  }
}
```

杀失败的时候去看 RM 上现在的实际状态：已经跑完了就是 `FINISHED`，
已经失败就是 `ERROR`，查不到或者已经被杀就是 `CANCELED`。
杀成功之后还要**再查一次 RM**，把 `engine_state` 刷成真实值——
否则表里会永远停在上一次看到的 `RUNNING`，REST 接口查出来的状态就是错的。
这段注释写得很直白，值得原样记住。

### Server 重启之后怎么接回去

这是批处理最有价值的地方。批作业的状态在表里，Server 重启后可以捞回来接着盯。
入口是这段：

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

恢复的范围是**本实例名下的** `PENDING` 和 `RUNNING` 状态的批。
注意 `kyuubiInstance` 这个条件——只有记账在自己名下的作业才恢复。
别的实例接的单，得由那个实例自己恢复，或者用第四章提到的改派接口转过来。

恢复之后按 metadata 里的状态分情况处理：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala
metadata match {
  case Some(metadata) if metadata.peerInstanceClosed =>
    setState(OperationState.CANCELED)
  case Some(metadata)
      // in case it has been updated by peer kyuubi instance, see KYUUBI #6278
      if StringUtils.isNotBlank(metadata.engineState) &&
        ApplicationState.isTerminated(ApplicationState.withName(metadata.engineState)) =>
    _applicationInfo = Some(new ApplicationInfo(
      id = metadata.engineId,
      name = metadata.engineName,
      state = ApplicationState.withName(metadata.engineState),
      url = Option(metadata.engineUrl),
      error = metadata.engineError))
    if (applicationFailed(_applicationInfo, appOperation)) {
      throw new KyuubiException(
        s"$batchType batch[$batchId] job failed: ${_applicationInfo}")
    }
  case Some(metadata) if metadata.state == OperationState.PENDING.toString =>
    // case 1: new batch job created using batch impl v2
    // case 2: batch job from recovery, do submission only when previous state is
    // PENDING and fail to fetch the status by appId from resource manager, which
    // is similar with case 1; otherwise, monitor the submitted batch application.
    _applicationInfo = currentApplicationInfo()
    applicationId(_applicationInfo) match {
      case None => submitAndMonitorBatchJob()
      case Some(appId) => monitorBatchJob(appId)
    }
  case Some(metadata) =>
    // batch job from recovery which was submitted
    monitorBatchJob(metadata.engineId)
  case None =>
    // brand-new job created using batch impl v1
    submitAndMonitorBatchJob()
}
```

理成一张表：

| 表里的状态 | 恢复时做什么 |
|---|---|
| `peer_instance_closed` 为真 | 别的实例已经把它关了，置 `CANCELED` |
| `engine_state` 已终止 | 应用已经跑完了，按终态处理，不再提交（KYUUBI #6278） |
| `state=PENDING`，RM 上查不到 appId | 当成新作业重新提交 |
| `state=PENDING`，RM 上能查到 appId | 只监控，不重复提交 |
| 其余（`RUNNING`） | 接着监控 `engineId` 指向的应用 |

第二行那个 `engine_state` 已终止的分支是个补丁，注释里挂着 issue 号
（KYUUBI #6278）：另一个实例可能已经把终态写回表里了，本实例恢复时得认这个事实，
不能再重新提交一遍。

### 跨实例关闭：peer_instance_closed

表里那个 `peer_instance_closed` 字段是给多实例场景准备的。
一个实例要关掉另一个实例接的活时，它没法直接操作对方进程里的会话，
只能往表里写一个标记：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
def forceKill(
    appMgrInfo: ApplicationManagerInfo,
    batchId: String,
    user: String): KillResponse = {
  val (killed, message) = sessionManager.applicationManager
    .killApplication(appMgrInfo, batchId, Some(user))
  info(s"Mark batch[$batchId] closed by ${fe.connectionUrl}")
  sessionManager.updateMetadata(Metadata(identifier = batchId, peerInstanceClosed = true))
  (killed, message)
}
```

被关的那一方有个后台线程在盯这个标记：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiRestFrontendService.scala
private def startBatchChecker(): Unit = {
  val interval = conf.get(KyuubiConf.BATCH_CHECK_INTERVAL)
  val task: Runnable = new Runnable {
    override def run(): Unit = {
      try {
        sessionManager.getPeerInstanceClosedBatchSessions(connectionUrl).foreach { batch =>
          Utils.tryLogNonFatalError {
            val sessionHandle = SessionHandle.fromUUID(batch.identifier)
            sessionManager.getBatchSession(sessionHandle).foreach(_.close())
          }
        }
      } catch {
        case e: Throwable => error("Error checking batch sessions", e)
      }
    }
  }
```

检查间隔是 `kyuubi.batch.check.interval`，默认 5 秒。
这个配置项的注释写得很清楚：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val BATCH_CHECK_INTERVAL: ConfigEntry[Long] =
  buildConf("kyuubi.batch.check.interval")
    .internal
    .doc("The interval to check the batch session state. For batch session, it is not" +
      " stateless, and some operations, such as close batch session, must be processed in the" +
      " local kyuubi instance. But sometimes, the kyuubi instance might be unreachable, we" +
      " need mark the batch session be CLOSED state in remote kyuubi instance. And the kyuubi" +
      " instance should check whether there are local batch session are marked as CLOSED" +
      " by remote kyuubi instance and close them periodically.")
    .timeConf
    .createWithDefault(Duration.ofSeconds(5).toMillis)
```

### 恢复的前提：表得是共享的

上面整套恢复机制有个硬前提——**metadata 表得是所有实例都能看到的同一张表**。
默认配置不满足：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/jdbc/JDBCMetadataStoreConf.scala
val METADATA_STORE_JDBC_URL: ConfigEntry[String] =
  buildConf("kyuubi.metadata.store.jdbc.url")
    .doc("The JDBC url for server JDBC metadata store. By default, it is a SQLite database " +
      "url, and the state information is not shared across Kyuubi instances. To enable high " +
      "availability for multiple kyuubi instances, please specify a production JDBC url. ...")
    .version("1.6.0")
    .audience(SERVER)
    .immutable
    .stringConf
    .createWithDefault("jdbc:sqlite:{{KYUUBI_HOME}}/kyuubi_state_store.db")
```

默认是本机 SQLite 文件——**多实例之间不共享**。配置项的注释直接说了这句。
所以单实例部署用默认的没问题，一旦要多实例协同，`kyuubi.metadata.store.jdbc.url`
就得指向一个大家都能访问的 MySQL 或 PostgreSQL。

## 七、运维：kyuubi-ctl 与 REST API

### REST 端点

批作业相关的 REST 接口集中在 `BatchesResource` 上：

| 方法 | 路径 | 干什么 |
|---|---|---|
| `POST` | `/api/v1/batches` | 提交一个批作业 |
| `POST` | `/api/v1/batches`（multipart） | 提交并上传 resource 文件 |
| `GET` | `/api/v1/batches` | 按条件列出批作业 |
| `GET` | `/api/v1/batches/{batchId}` | 查单个批作业的状态 |
| `GET` | `/api/v1/batches/{batchId}/localLog` | 取批作业的本地日志 |
| `DELETE` | `/api/v1/batches/{batchId}` | 关闭（并杀掉）批作业 |
| `POST` | `/api/v1/batches/reassign` | 把某实例的批作业转到当前实例 |

列批作业支持的条件不少：批类型、用户、状态、名称、创建时间区间，
外加 `from` / `size` 分页和 `desc` 排序：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
def getBatchInfoList(
    @QueryParam("batchType") batchType: String,
    @QueryParam("batchState") batchState: String,
    @QueryParam("batchUser") batchUser: String,
    @QueryParam("batchName") batchName: String,
    @QueryParam("createTime") createTime: Long,
    @QueryParam("endTime") endTime: Long,
    @QueryParam("from") from: Int,
    @QueryParam("size") @DefaultValue("100") size: Int,
    @QueryParam("desc") @DefaultValue("false") desc: Boolean): GetBatchesResponse = {
```

`batchState` 是要校验的，取值只能是这几个：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
private lazy val VALID_BATCH_STATES = Set(
  OperationState.PENDING,
  OperationState.RUNNING,
  OperationState.FINISHED,
  OperationState.ERROR,
  OperationState.CANCELED).map(_.toString)
```

另外还有个时间窗口的开关 `kyuubi.metadata.search.window`——
只返回最近一段时间内的记录，避免历史数据太多把查询拖慢。

### kyuubi-ctl 的批命令

`kyuubi-ctl` 是 Kyuubi 自带的命令行工具，批作业相关的动作有六个：
`create batch`、`submit batch`、`list batch`、`get batch`、`delete batch`、`log batch`。
命令的结构是「动作 + 资源」两段：

```shell
bin/kyuubi-ctl list batch --batchUser alice
bin/kyuubi-ctl get batch f7fd702c-e54e-11ec-8fea-0242ac120002
```

提交要写一个 YAML 文件：

```yaml
apiVersion: v1
user: alice
request:
  batchType: SPARK
  resource: hdfs:///jobs/etl.jar
  className: com.example.EtlJob
  name: nightly-etl
  configs:
    spark.executor.memory: 4g
  args:
    - "2026-12-09"
```

```shell
bin/kyuubi-ctl submit batch -f batch.yaml
```

命令的实现是三步：先 `CreateBatchCommand` 把 YAML 发出去拿到 batchId，
再 `LogBatchCommand` 跟日志，最后看终态：

```scala
// kyuubi-ctl/src/main/scala/org/apache/kyuubi/ctl/cmd/submit/SubmitBatchCommand.scala
def doRun(): Batch = {
  val map = CtlUtils.loadYamlAsMap(normalizedCliConfig)

  val createBatchCommand = new CreateBatchCommand(normalizedCliConfig)
  var batch = createBatchCommand.doRun()

  val logBatchCommand = new LogBatchCommand(
    normalizedCliConfig.copy(
      batchOpts = BatchOpts(
        batchId = batch.getId,
        waitCompletion = normalizedCliConfig.batchOpts.waitCompletion),
      logOpts = LogOpts(forward = true)),
    Some(batch),
    map)
  batch = logBatchCommand.doRun()

  if (BatchUtils.isTerminalState(batch.getState) && !BatchUtils.isFinishedState(batch.getState)) {
    error(s"Batch ${batch.getId} failed:")
    error(Render.renderBatchInfo(batch))
    throw ControlCliException(1)
  }

  batch
}
```

**作业到了终态但不是 `FINISHED`，就报错退出（退出码 1）**。
这一点在做 CI 集成时很关键：作业失败时 `kyuubi-ctl submit` 的退出码是非 0，
流水线能直接接住，不用再单独查一遍状态。终态的取值在客户端是这么定义的：

```java
// kyuubi-rest-client/src/main/java/org/apache/kyuubi/client/util/BatchUtils.java
public static final List<String> terminalBatchStates =
    Arrays.asList(FINISHED_STATE, ERROR_STATE, CANCELED_STATE);
```

这些命令的参数都定义在 `BatchOpts` 里：

```scala
// kyuubi-ctl/src/main/scala/org/apache/kyuubi/ctl/opt/CliConfig.scala
case class BatchOpts(
    batchId: String = null,
    batchType: String = null,
    batchUser: String = null,
    batchState: String = null,
    batchName: String = null,
    createTime: Long = 0,
    endTime: Long = 0,
    from: Int = -1,
    size: Int = 100,
    waitCompletion: Boolean = true,
    desc: Boolean = false)
```

`create batch` 和 `submit batch` 的区别是：`create` 只提交、不等，
`submit` 提交完还跟着日志等到终态。`--waitCompletion false` 可以让 `submit`
在作业离开 `PENDING` 之后就退出，不等它跑完。

常用的几条：

```shell
# 列出某个用户的批作业
bin/kyuubi-ctl list batch --batchUser alice

# 只看还在跑的
bin/kyuubi-ctl list batch --batchState RUNNING

# 按创建时间筛（时间格式是 yyyyMMddHHmmss）
bin/kyuubi-ctl list batch --createTime 20261209000000 --size 20

# 查单个批作业（batchId 是位置参数，不是选项）
bin/kyuubi-ctl get batch f7fd702c-e54e-11ec-8fea-0242ac120002

# 杀掉
bin/kyuubi-ctl delete batch f7fd702c-e54e-11ec-8fea-0242ac120002

# 跟日志
bin/kyuubi-ctl log batch f7fd702c-e54e-11ec-8fea-0242ac120002
```

`delete batch` 的实现里也有一层判断：删除失败时，如果批作业还没到终态，
命令报错退出；如果已经是终态了，只打个警告。

```scala
// kyuubi-ctl/src/main/scala/org/apache/kyuubi/ctl/cmd/delete/DeleteBatchCommand.scala
if (!result.isSuccess) {
  val batch = batchRestApi.getBatchById(batchId)
  if (!BatchUtils.isTerminalState(batch.getState)) {
    error(s"Failed to delete batch ${batch.getId}, its current state is ${batch.getState}")
    throw ControlCliException(1)
  } else {
    warn(s"Batch ${batch.getId} is already in terminal state ${batch.getState}.")
  }
}
```

### 跨实例的活怎么查

多实例部署时有个细节：批作业的状态在共享表里，但**实时状态**在提交它的那个实例的内存里。
所以查一个别的实例接的活，要走内部转发：

```scala
// kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala
if (!batchInfoInternalRedirect ||
  batchV2Enabled(metadata.requestConf) ||
  isOperationTerminated ||
  isApplicationTerminated ||
  metadata.kyuubiInstance == fe.connectionUrl) {
  // 直接从 metadata 拼
} else {
  val internalRestClient = getInternalRestClient(metadata.kyuubiInstance)
  try {
    internalRestClient.getBatch(userName, fe.getIpAddress, batchId)
  } catch {
    ...
  }
}
```

`kyuubi.batch.info.internal.redirect` 控制这个行为，默认 `true`。
配置项的注释建议多实例场景关掉它：

```scala
// kyuubi-common/src/main/scala/org/apache/kyuubi/config/KyuubiConf.scala
val BATCH_INFO_INTERNAL_REDIRECT = buildConf("kyuubi.batch.info.internal.redirect")
  .doc("When set to true, the batch info is retrieved by forwarding the request to the " +
    "Kyuubi instance that submitted this job via internal RPC. If false, the batch info is " +
    "constructed directly from the metadata store. It is recommended to set this to false to " +
    "reduce the RPC latency for multiple kyuubi instances HA mode.")
  .version("1.11.0")
  .booleanConf
  .createWithDefault(true)
```

改成 `false` 之后，查询直接读表，不再转发。代价是表里的状态最多有 5 秒的延迟
（`kyuubi.batch.application.check.interval`）。

## 配置速查

这一篇涉及到的配置项：

| 配置项 | 默认值 | 管什么 |
|---|---|---|
| `kyuubi.batch.submitter.enabled` | `false` | 批提交器（v2）总开关，`internal` |
| `kyuubi.batch.impl.version` | `1` | 批 API 版本，1 或 2；请求 conf 可覆盖 |
| `kyuubi.batch.submitter.threads` | `16` | 批提交线程数，只在 submitter 开启时生效 |
| `kyuubi.batch.application.check.interval` | `PT5S` | 轮询应用状态的间隔，也是状态回写延迟 |
| `kyuubi.batch.application.starvation.timeout` | 3 分钟 | 超过这个时间还没起来就告警 |
| `kyuubi.batch.check.interval` | `5000` ms | 周期检查别的实例标记为 closed 的批 |
| `kyuubi.batch.session.idle.timeout` | 回落到 `kyuubi.session.idle.timeout` | 批会话空闲超时 |
| `kyuubi.batch.info.internal.redirect` | `true` | 查批状态时是否转发给提交它的实例 |
| `kyuubi.batch.resource.upload.enabled` | `true` | 是否允许 multipart 上传 resource 文件 |
| `kyuubi.batch.resource.file.max.size` | `0` | 上传的 resource 文件大小上限，0 表示不限 |
| `kyuubi.batch.extra.resource.file.max.size` | `0` | 每个上传的 extra resource 文件大小上限，0 表示不限 |
| `kyuubi.session.local.dir.allow.list` | 空 | 允许访问的本地目录白名单，空着不限制 |
| `kyuubi.server.tempFile.expireTime` | `P30D` | 服务端临时文件的过期时间 |
| `kyuubi.kubernetes.spark.autoCreateFileUploadPath.enabled` | `false` | 是否自动创建 Spark 的文件上传暂存目录（权限 777） |
| `kyuubi.batch.priority` | `10` | 请求参数，批作业优先级，值越大越优先 |
| `kyuubi.metadata.store.jdbc.priority.enabled` | `false` | 是否启用优先级调度；关着就是 FIFO |
| `kyuubi.metadata.store.jdbc.url` | `jdbc:sqlite:{{KYUUBI_HOME}}/kyuubi_state_store.db` | 批作业元数据库；本机 SQLite 不跨实例共享 |
| `kyuubi.metadata.store.jdbc.database.type` | `SQLITE` | 元数据库类型，可选 `MYSQL`、`POSTGRESQL` 等 |
| `kyuubi.metadata.recovery.threads` | `10` | 重启后恢复批作业的并发度 |
| `kyuubi.metadata.recovery.waitEngineSubmission` | `false` | 恢复任务是否等引擎提交完成 |
| `kyuubi.metadata.search.window` | 未设置 | 只返回最近这段时间内的批作业记录 |

## 源码坐标

| 环节 | 关键类 | 路径 |
|---|---|---|
| REST 批接口 | `BatchesResource` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/api/v1/BatchesResource.scala` |
| 批作业操作 | `BatchJobSubmission` | `kyuubi-server/src/main/scala/org/apache/kyuubi/operation/BatchJobSubmission.scala` |
| 批会话 | `KyuubiBatchSession` | `kyuubi-server/src/main/scala/org/apache/kyuubi/session/KyuubiBatchSession.scala` |
| spark-submit 命令行 | `SparkBatchProcessBuilder` | `kyuubi-server/src/main/scala/org/apache/kyuubi/engine/spark/SparkBatchProcessBuilder.scala` |
| 批提交器（v2） | `KyuubiBatchService` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiBatchService.scala` |
| 元数据读写 | `MetadataManager`、`JDBCMetadataStore` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/metadata/` |
| 元数据表结构 | `metadata-store-schema-1.11.0.mysql.sql` | `kyuubi-server/src/main/resources/sql/` |
| 两套状态枚举 | `OperationState`、`ApplicationState` | `kyuubi-common/.../operation/`、`kyuubi-server/.../engine/ApplicationOperation.scala` |
| 重启恢复 | `KyuubiRestFrontendService` | `kyuubi-server/src/main/scala/org/apache/kyuubi/server/KyuubiRestFrontendService.scala` |
| 运维工具 | `kyuubi-ctl` | `kyuubi-ctl/src/main/scala/org/apache/kyuubi/ctl/` |
| 批作业客户端 | `BatchRestApi`、`BatchUtils` | `kyuubi-rest-client/src/main/java/org/apache/kyuubi/client/` |

> **一句话总结**：批处理作业在 Kyuubi 里是「先入库、再提交」的两段式——
> 请求先变成 metadata 表里的一行记录（`INITIALIZED`），再由某个实例领走它
> （`PENDING`）、拼出一条 spark-submit 命令行提交给 Resource Manager（`RUNNING`）；
> 状态记在数据库的两个字段里，所以 Kyuubi Server 意外重启之后，
> 还能把没跑完的批作业捞回来接着盯——前提是那张表是所有实例共享的。

如果只能带走七句话：

1. **批作业走 REST，不走 Thrift。** `POST /api/v1/batches` 提交，返回一个 batchId，
    结果不去 Kyuubi 拿，去 Spark UI 看。
2. **状态在 metadata 表里，不在内存里。** 交互式会话挂了就丢了，批作业挂了自己能接回去。
3. **表里有两个状态字段**：`state` 是 Kyuubi 侧的操作态，`engine_state` 是应用在
    Resource Manager 上的状态。批作业的终态没有 `CLOSED`，取消和关闭合成一个动作，
    落在 `CANCELED` 上。
4. **v2 是先入库后提交**：请求写一行 `INITIALIZED` 就返回，谁抢到谁跑；
    领活靠 `UPDATE ... WHERE state='INITIALIZED'` 的行数做乐观锁。
    v2 还是实验特性，配置项自己写着「随时可能删掉」。
5. **优先级默认不生效。** `kyuubi.metadata.store.jdbc.priority.enabled` 默认 `false`，
    走的是 FIFO；开了才有 `priority DESC, create_time ASC` 的排序，
    而 MySQL 5.7 不支持这个混合索引（KYUUBI #5329）。
6. **关掉一个批作业，要按杀应用的成败分别处理。** 杀成功了还要再查一次 RM 刷新状态，
    否则表里会永远停在上次看到的 `RUNNING`。
7. **恢复的前提是表得共享。** 默认的 `kyuubi.metadata.store.jdbc.url` 是本机 SQLite，
    多实例之间不共享——要协同就得换成大家都够得着的 MySQL 或 PostgreSQL。

## 参考资料

- [Apache Kyuubi 官方文档（v1.12.0）](https://kyuubi.readthedocs.io/en/v1.12.0/)
- [Kyuubi REST API v1（含 Batch Resource）](https://kyuubi.readthedocs.io/en/v1.12.0/client/rest/rest_api.html)
- [Kyuubi Batch UI](https://kyuubi.readthedocs.io/en/v1.12.0/client/ui/batch_ui.html)
- [kyuubi-ctl 工具文档](https://kyuubi.readthedocs.io/en/v1.12.0/tools/kyuubi-ctl.html)
- 源码：`apache/kyuubi` 仓库 `v1.12.0`（commit `bca17a7b`）
- 系列上一篇：[Kyuubi 源码分析 04：服务发现与多实例高可用](/posts/2026/12/9c833610/)

