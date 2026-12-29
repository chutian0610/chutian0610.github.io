# Job 是怎么来的：一个 Action 如何变成 Job


<!--more-->

上一篇把 `spark-submit` 到 Task 执行拆成了八个环节，Task 怎么被调度、怎么在 Executor 上跑都讲过了。
但那篇跳过了两个问题：**Job 是从哪儿冒出来的？** 以及，**一个 Action 到 Task 之间隔着几层？**

答案有两层：**Job** 和 **Stage**。

```mermaid
graph TD
  A["Action<br/>collect / count / sum"] -->|"runJob"| J["Job<br/>ActiveJob"]
  J -->|"createResultStage"| S1["ResultStage"]
  S1 -->|"一个分区一个 Task"| T1["Task 0"]
  S1 --> T2["Task 1"]
  S1 --> T3["Task N"]
  S1 -->|"血缘里的 Shuffle 边界"| S2["ShuffleMapStage"]
  S2 --> T4["Task ..."]
```

这一篇就从 Action 出发，把这条链路走完，顺便说清 Job 要算的那些数据为什么是 RDD。

| 层次 | 回答的问题 | 核心标识 | 本文对应章节 |
|---|---|---|---|
| **触发** | 一个 Action 做了什么才开始跑？ | `runJob` / `submitJob` | 第一章 |
| **种类** | Job 有几种？ | result job / map-stage job | 第二章 |
| **展开** | Stage 是怎么来的？一个 Job 拆成几个 Stage、几个 Task？ | `createResultStage` / `submitMissingTasks` | 第三章 |
| **数据** | Job 要算的东西是什么？ | RDD 的五个属性 | 第四章 |

## 一、一个 Action 是怎么触发 Job 的

### 1.1 Action 最终都落到同一个方法

不管是 `collect()`、`count()` 还是 `sum()`，最后都会走到
`SparkContext.runJob`（`SparkContext.scala:2379`）：

```scala
def runJob[T, U: ClassTag](
    rdd: RDD[T],
    func: (TaskContext, Iterator[T]) => U,
    partitions: Seq[Int],
    resultHandler: (Int, U) => Unit): Unit = {
  val callSite = getCallSite
  val cleanedFunc = clean(func)
  logInfo("Starting job: " + callSite.shortForm)
  dagScheduler.runJob(rdd, cleanedFunc, partitions, callSite, resultHandler, localProperties.get)
  rdd.doCheckpoint()
}
```

三件事值得留意：

- **拿 `callSite`**——用户代码里调用 Action 的那一行。UI 上那个
  `sum at SubmitLifecycle.scala:81` 就是它，源码里靠回溯调用栈拿到，下一节展开。
- **`clean(func)`**——它把闭包整理一遍，并顺手校验可序列化，再下一节展开。
- **`rdd` 是第一个参数**——Job 要算的东西，从一开始就是个 RDD。

（中间还夹着一段 `spark.logLineage` 的血缘日志，默认关着。）

**「一个 Action 一个 Job」是常见情形，不是定律。** 三个例外：

- `take(0)` 直接返回空数组，一个 Job 都不提交（`rdd/RDD.scala:1467`）；
- `take(n)` 按批扫描分区，一批一次 `runJob`，可能提交好几个 Job
  （`rdd/RDD.scala:1492`）；
- `countApprox` 走的是 `runApproximateJob`（`SparkContext.scala:2503`），
  它提交 Job 的方式不一样，超时还会提前返回近似值。

### 1.2 getCallSite：回溯调用栈，把「用户在哪一行触发的」摘出来

`SparkContext.getCallSite()`（`SparkContext.scala:2361`）本身只有三行：

```scala
private[spark] def getCallSite(): CallSite = {
  lazy val callSite = Utils.getCallSite()
  CallSite(
    Option(getLocalProperty(CallSite.SHORT_FORM)).getOrElse(callSite.shortForm),
    Option(getLocalProperty(CallSite.LONG_FORM)).getOrElse(callSite.longForm)
  )
}
```

它自己只做一件事：**允许用本地属性覆盖抓栈结果**。
`CallSite.SHORT_FORM` 和 `LONG_FORM` 是两个属性名（`util/Utils.scala:86-87`），
用户可以自己设；没设才用 `Utils.getCallSite()` 抓出来的。

真正干活的是 `Utils.getCallSite()`（`util/Utils.scala:1452`）。
思路很朴素——**把当前线程的完整调用栈抓出来，逐帧判断这一帧是框架内部还是用户代码**：

```scala
val callStack = new ArrayBuffer[String]() :+ "<unknown>"
Thread.currentThread.getStackTrace().foreach { ste: StackTraceElement =>
  ...
}
```

判断标准写在 `sparkInternalExclusionFunction`（`util/Utils.scala:1436`）里：

| 判定 | 依据 |
|---|---|
| Spark 核心类 | `SPARK_CORE_CLASS_REGEX`（`:1431`）= `^org\.apache\.spark(\.api\.java)?(\.util)?(\.rdd)?(\.broadcast)?\.[A-Z]`——`org.apache.spark` 后面可跟 `api.java`／`util`／`rdd`／`broadcast` 之一，再跟一个大写字母开头的类名 |
| Spark SQL 类 | `SPARK_SQL_CLASS_REGEX`（`:1433`）匹配 `org.apache.spark.sql` 开头 |
| Scala 标准库 | 类名以 `scala` 开头 |

名单是白名单式的：`org.apache.spark.executor.*` 不在其中，所以 Executor 侧的类名会被当成用户代码。

遍历时维护两个变量：

- `lastSparkMethod`——**连续**内部帧里最浅的那个方法名。记「最浅」是有讲究的：
  `runJob` 上面还压着 `sum`、`count` 这类 RDD 方法，最浅的那一帧才是用户真正调的 Action。
- `firstUserFile` 和 `firstUserLine`——跳出内部帧之后遇到的第一帧用户代码的文件名与行号。

两处细节值得留意：内部帧如果方法名是 `<init>`（构造器），改记类名，
取 `ste.getClassName` 的最后一段；如果用户代码落在 `HiveSessionImpl.java` 里（JDBC 提交），
`shortForm` 会被换成 `Spark JDBC Server Query`。

最后拼成两个字符串（`util/Utils.scala:1495-1503`）：

```scala
val shortForm =
  if (firstUserFile == "HiveSessionImpl.java") {
    "Spark JDBC Server Query"          // JDBC 提交时换个说法
  } else {
    s"$lastSparkMethod at $firstUserFile:$firstUserLine"
  }
val longForm = callStack.take(callStackDepth).mkString("\n")
```

`callStackDepth` 来自系统属性 `spark.callstack.depth`，默认 20。
`CallSite` 是个两字段的 case class（`util/Utils.scala:83`），
shortForm 挂在栈顶，longForm 是整条栈。

```mermaid
graph TD
  A["Thread.currentThread.getStackTrace<br/>拿到完整调用栈"] --> B{"这一帧是框架内部吗<br/>skipClass 判定"}
  B -->|"是，仍在连续内部帧里"| C["lastSparkMethod = 方法名<br/>callStack 第 0 项 = 这一帧"]
  C --> B
  B -->|"否，第一帧用户代码"| D["firstUserFile / firstUserLine<br/>insideSpark = false"]
  D --> E["剩下的帧全部追加进 callStack"]
  C --> F["shortForm = lastSparkMethod at file:line"]
  D --> F
  E --> G["longForm = 前 20 帧"]
  F --> H["CallSite"]
  G --> H
```

于是 UI 上那句 `sum at SubmitLifecycle.scala:81` 就是这么来的：
`sum` 来自 `lastSparkMethod`，`SubmitLifecycle.scala:81` 来自 `firstUserFile:firstUserLine`。

shortForm 不只进日志，它会跟着 Stage 一路走下去——`Stage` 的名字就是它
（`scheduler/Stage.scala:75`：`val name: String = callSite.shortForm`）。

UI 上 Job 的显示名默认取**最后一个 Stage 的名字**
（`ui/jobs/AllJobsPage.scala:82`），所以普通 Job 看到的还是那句 `sum at X.scala:81`。

`DAGScheduler.submitJob` 里确实有一段把它写进 `spark.job.description` 的代码，
但那段只在**零分区的分支**里执行（`DAGScheduler.scala:939-950`）：

```scala
if (sc.getLocalProperty(SparkContext.SPARK_JOB_DESCRIPTION) == null) {
  clonedProperties.setProperty(SparkContext.SPARK_JOB_DESCRIPTION, callSite.shortForm)
}
```

这个属性是给「用户自己设了 `spark.job.description`」的场景留的
（`status/AppStatusListener.scala:438` 读它），没设时就回退到 Stage 的名字。

### 1.3 clean(func)：闭包捕获的是值，不是作用域

`SparkContext.clean`（`SparkContext.scala:2668`）：

```scala
private[spark] def clean[F <: AnyRef](f: F, checkSerializable: Boolean = true): F = {
  ClosureCleaner.clean(f, checkSerializable)
  f
}
```

注意它**返回的还是原来那个 `f`**。因为 `ClosureCleaner` 是**就地**改闭包的——
它可能重接 `f` 的外层指针，`f` 本身还是那个对象，并没有被换掉。

**先记住一条，它能省掉后面很多困惑：闭包捕获的是引用，不是字段。**

闭包里写 `holder.used`，被捕获的就是整个 `holder` 对象——
它内部那些从没被读到的字段，序列化时也会一起被写出去。
所以「我只用了其中一个字段，所以只会带走那个字段」是不成立的。

`ClosureCleaner.clean` 的注释（`util/ClosureCleaner.scala:169-173`）把机制说得很直白：

> The mechanism is to traverse the hierarchy of enclosing closures and null out any references
> along the way that are not actually used by the starting closure, but are nevertheless included
> in the compiled anonymous classes. Note that it is unsafe to simply mutate the enclosing
> closures in place, as other code paths may depend on them. Instead, we clone each enclosing
> closure and set the parent pointers accordingly.

拆开就是四步：

1. **找出闭包链**。`getInnerClosureClasses`（`:84`）用 ASM 扫字节码，找出闭包里还嵌套着的
   内层闭包类；`getOuterClassesAndObjects`（`:65`）沿外层指针往上爬，拿到外层闭包链。
2. **找出真正用到的字段**。`FieldAccessFinder`（`:816`）继承自 ASM 的 `ClassVisitor`，
   逐条字节码看 `GETFIELD` 指令，谁被读到了就记进 `accessedFields`。
   开了 `cleanTransitively` 时还会跟进方法调用，把间接引用到的字段也算进来。
3. **克隆外层闭包**。`cloneAndSetFields`（`:131`）用反射造一个空对象
   （不调构造器，见 `instantiateClass`，`:448`），只把 `accessedFields` 里有的字段值拷进去，
   其余字段保持 null。
4. **重接外层指针**。起始闭包要是压根没用到外层对象，指针直接置 null（`:333-337`）；
   否则指向克隆出来的父对象。

最外层如果不是闭包而是用户自己的对象（比如 `SparkContext`），**不会克隆**（`:296-300`）——
不想克隆用户的对象。

**但这套字段级清理并不是什么时候都会发生。** `ClosureCleaner` 一进来就分两支
（`util/ClosureCleaner.scala:216`）：

- 名字里含 `$anonfun$` 的闭包类 → 走上面这条经典路径；
- indy lambda → 走 `IndylambdaScalaClosures` 分支，那里**只有闭包声明在
  Scala REPL 行对象里时才会克隆清理**（`:374-408`）。

Scala 2.12 的普通 lambda 是 indy 生成的，编译成应用后第二条分支不做任何字段级清理——
`ClosureCleaner` 在这条路上只做最后的序列化校验。

**这就是「在 spark-shell 里能跑，提交成应用就 Task not serializable」的根源。**
shell 里那些定义被编译成 REPL 行对象，`ClosureCleaner` 会把行对象克隆一份、只保留闭包用到的字段；
编译成应用后行对象没了，清理也就没了。

```mermaid
graph TD
  F["用户闭包 func"] --> Q{"闭包是哪一类"}
  Q -->|"含 $anonfun$ 的闭包类"| G["找出闭包链<br/>找出真正被读取的字段"]
  G --> CL["cloneAndSetFields<br/>克隆外层闭包<br/>没用到的字段留 null"]
  CL --> NP["重接外层指针<br/>用不到就置 null"]
  Q -->|"indy lambda"| R{"声明在 REPL 行对象里？"}
  R -->|"是"| CL
  R -->|"否，编译后的应用"| ES["ensureSerializable<br/>试序列化一次"]
  NP --> ES["ensureSerializable<br/>试序列化一次"]
  ES -->|"通过"| OK["返回原闭包"]
  ES -->|"失败"| EX["抛 SparkException<br/>Task not serializable"]
```

最后是序列化校验（`:416` 调到 `ensureSerializable`，`:438`）：

```scala
private def ensureSerializable(func: AnyRef): Unit = {
  try {
    if (SparkEnv.get != null) {
      SparkEnv.get.closureSerializer.newInstance().serialize(func)
    }
  } catch {
    case ex: Exception => throw new SparkException("Task not serializable", ex)
  }
}
```

**序列化这道坎在哪一级暴露？** 这里有个容易记错的地方：
`runJob` 里 clean 的是 **task 函数** `(TaskContext, Iterator[T]) => U`，
不是你传给 `map` 的那个函数。`map` 的函数在**变换**阶段就已经 clean 过了——
`RDD.map`（`rdd/RDD.scala:417`）：

```scala
def map[U: ClassTag](f: T => U): RDD[U] = withScope {
  val cleanF = sc.clean(f)
  new MapPartitionsRDD[U, T](this, (_, _, iter) => iter.map(cleanF))
}
```

实测（`spark-demos` 的 `d7.ClosureCleaner`，Spark 3.5.10，`./scripts/run.sh demos.d7.ClosureCleaner`）：

| 场景 | 结果 |
|---|---|
| 闭包引用了外层对象的字段，而那个对象里另有一个没被用到的不可序列化字段 | `map` **当场**抛 `SparkException: Task not serializable` |
| 闭包直接捕获了一个不可序列化的值 | 同样**当场**抛 |
| 先把值取成局部变量，闭包只捕获这个值 | `map` 正常返回，`sum` 得到 65.0 |

抛异常的栈正好印证了上面的路径：

```text
at org.apache.spark.util.ClosureCleaner$.ensureSerializable(ClosureCleaner.scala:444)
at org.apache.spark.util.ClosureCleaner$.clean(ClosureCleaner.scala:416)
at org.apache.spark.util.ClosureCleaner$.clean(ClosureCleaner.scala:163)
at org.apache.spark.SparkContext.clean(SparkContext.scala:2669)
at org.apache.spark.rdd.RDD.$anonfun$map$1(RDD.scala:418)
```

栈停在 `RDD.scala:418`——**Action 还没调用**。
Task 提交是后面的事，序列化这道坎在 `map` 那一行就绊倒了。

对照组在 spark-shell 里（`spark-demos` 的 `src/main/scala/demos/d7/ReplProbe.scala`，
REPL 脚本，用 `spark-shell -i` 跑），同样的写法：

| 场景 | 结果 |
|---|---|
| shell 里定义了一个不可序列化的对象，闭包没用它 | **成功**，65.0 —— REPL 行对象被清理了 |
| 闭包引用了对象的字段 | 失败 |
| 先把值取成局部变量 | 成功，65.0 |

前两行对照着看，「shell 里能跑、打成 jar 就炸」就解释清楚了：
多出来的那行成功，靠的是 REPL 行对象被清理，而不是编译后的代码有什么特殊待遇。

于是有三条实践要点：

- **闭包别引用对象，把值先取出来。** 引用一个字段等于捕获整个对象。
- **不可序列化的闭包在 `map()` 那一行当场炸**，不用等 Task 发出去才发现。
- **大数据别放进闭包。** 要在算子里用一份大表，用 `broadcast` 把它变成广播变量，
  而不是让每个 Task 都拖一份过去。

### 1.4 submitJob：分 jobId，然后扔进事件队列

`DAGScheduler.submitJob`（`DAGScheduler.scala:918`）是真正「提交 Job」的地方：

```scala
val jobId = nextJobId.getAndIncrement()
...
val waiter = new JobWaiter[U](this, jobId, partitions.size, resultHandler)
eventProcessLoop.post(JobSubmitted(
  jobId, rdd, func2, partitions.toArray, callSite, waiter,
  JobArtifactSet.getActiveOrDefault(sc),
  Utils.cloneProperties(properties)))
waiter
```

**`eventProcessLoop.post` 是理解 DAGScheduler 的关键**：提交动作到此为止，
真正的工作是把一个 `JobSubmitted` 事件扔进队列。DAGScheduler 是**单线程事件循环**驱动的，
所有状态变更都在同一个线程里发生——这是它不需要锁的原因。

方法最后返回的是 `JobWaiter`：Action 调用者拿到的是一个「等着结果」的句柄，
真正的计算在另一个线程上进行。

### 1.5 handleJobSubmitted：建 Stage、建 Job 对象

事件循环处理到 `JobSubmitted` 时，调 `handleJobSubmitted`（`DAGScheduler.scala:1278`）：

```scala
finalStage = createResultStage(finalRDD, func, partitions, jobId, callSite)
...
val job = new ActiveJob(jobId, finalStage, callSite, listener, artifacts, properties)
logInfo("Got job %s (%s) with %d output partitions".format(
  job.jobId, callSite.shortForm, partitions.length))
logInfo("Final stage: " + finalStage + " (" + finalStage.name + ")")
```

这两行日志上一篇出现过，现在知道它们从哪来了：`ActiveJob` 对象建好，
`ResultStage` 也建好了。接下来才是上一篇讲的 Stage 提交与 Task 调度。

## 二、Job 有几种

答案写在 `scheduler/ActiveJob.scala:26-30` 的类注释里，Spark 自己说得很清楚：

> Jobs can be of two types: a **result job**, which computes a ResultStage to execute an action,
> or a **map-stage job**, which computes the map outputs for a ShuffleMapStage before any
> downstream stages are submitted. The latter is used for adaptive query planning...
> We distinguish between these two types of jobs using the `finalStage` field of this class.

**两种 Job，靠 `finalStage` 字段的类型区分：**

| Job 类型 | `finalStage` 是什么 | 谁提交 | 干什么 |
|---|---|---|---|
| **result job** | `ResultStage` | `submitJob`（Action 触发） | 执行一个 Action 的结果 |
| **map-stage job** | `ShuffleMapStage` | `submitMapStage` | 只算 map 端的输出统计，供 AQE 决定后续 stage 怎么切 |

map-stage job 是 AQE（自适应查询执行）用的：先把 map 阶段跑出来，
拿到每个分区的实际数据量，再决定要不要合并小分区、要不要拆分大分区——
这些判断需要真实统计，而不是提交时的估计值。

除了这两种，还有两个不走 `submitJob` 的入口：

- `runApproximateJob`（`DAGScheduler.scala:1012`）——近似计算，比如近似分位数。
- local 模式下的 `LocalSchedulerBackend`——Task 直接在 Driver 进程的线程里跑，
  没有独立的 Executor 进程（上一篇实测过线程名）。

`ActiveJob` 本身很轻（`ActiveJob.scala:45`）：

```scala
private[spark] class ActiveJob(
    val jobId: Int,
    val finalStage: Stage,
    val callSite: CallSite,
    val listener: JobListener,
    val artifacts: JobArtifactSet,
    val properties: Properties)
```

它记的是「最终阶段是哪个」和「从哪儿触发的」，**不记数据**。

## 三、一个 Job 展开成几个 Stage、几个 Task

### 3.1 Stage 是怎么来的：先造父 Stage，再造自己

`Stage` 有两个具体实现（`scheduler/Stage.scala`）：

- `ResultStage`——算 Action 的最终结果，result job 必然有一个；
- `ShuffleMapStage`——算 shuffle 的 map 端输出，个数取决于血缘里有几个 Shuffle 边界。

「血缘里出现 `ShuffleDependency` 的地方切一刀」不是一句规则总结，
是下面这段代码的必然结果。

上一节的 `handleJobSubmitted` 拿到 Job 后第一件事就是造 Stage：

```scala
finalStage = createResultStage(finalRDD, func, partitions, jobId, callSite)
```

`createResultStage`（`DAGScheduler.scala:636`）的六行里，顺序很关键：

```scala
private def createResultStage(
    rdd: RDD[_],
    func: (TaskContext, Iterator[_]) => _,
    partitions: Array[Int],
    jobId: Int,
    callSite: CallSite): ResultStage = {
  val (shuffleDeps, resourceProfiles) = getShuffleDependenciesAndResourceProfiles(rdd)
  ...
  val parents = getOrCreateParentStages(shuffleDeps, jobId)
  val id = nextStageId.getAndIncrement()
  val stage = new ResultStage(id, rdd, func, partitions, parents, jobId,
    callSite, resourceProfile.id)
  stageIdToStage(id) = stage
  updateJobIdStageIdMaps(jobId, stage)
  stage
}
```

**父 Stage 先造，自己后造**，所以 Stage id 是自底向上递增的：
上游的 `ShuffleMapStage` 拿到较小的 id，`ResultStage` 拿到较大的。

### 3.2 血缘遍历：走到 shuffle 边界就停

`getShuffleDependenciesAndResourceProfiles`（`DAGScheduler.scala:705`）是整条链路的关键。
它遍历最终 RDD 的整条血缘，但**遇到 `ShuffleDependency` 就停下**：

```scala
toVisit.dependencies.foreach {
  case shuffleDep: ShuffleDependency[_, _, _] =>
    parents += shuffleDep                          // 记下这个边界，不再往里走
  case dependency =>
    waitingForVisit.prepend(dependency.rdd)        // 窄依赖继续往里走
}
```

- 窄依赖（`NarrowDependency`）：父 RDD 进待访问队列，继续往下走——
  这些 RDD 属于**同一个 Stage**；
- `ShuffleDependency`：记进 `parents` 集合，**不再往里走**——这就是 Stage 的切割线。

遍历用的是显式队列（`ListBuffer`）而不是递归。同样的写法在
`getMissingAncestorShuffleDependencies`（`DAGScheduler.scala:668`）和
`getMissingParentStages`（`:754`）里，源码注释写明了原因（`:672`、`:757`）：
递归下去会 `StackOverflowError`。

### 3.3 每个 shuffle 边界 → 一个 ShuffleMapStage

`getOrCreateParentStages`（`DAGScheduler.scala:660`）把收集到的每个 shuffle 依赖变成一个 Stage：

```scala
private def getOrCreateParentStages(shuffleDeps: HashSet[ShuffleDependency[_, _, _]],
    firstJobId: Int): List[Stage] = {
  shuffleDeps.map { shuffleDep =>
    getOrCreateShuffleMapStage(shuffleDep, firstJobId)
  }.toList
}
```

`getOrCreateShuffleMapStage`（`DAGScheduler.scala:461`）分两种情况：

- `shuffleIdToMapStage` 里已经有了 → **直接复用**，不重建；
- 没有 → 先 `getMissingAncestorShuffleDependencies` 造上游缺失的 shuffle stage，
  再 `createShuffleMapStage` 造自己。

`createShuffleMapStage`（`DAGScheduler.scala:507`）和 `createResultStage` 是同一个套路：
再遍历一次 `shuffleDep.rdd` 的血缘找它自己的 shuffle 边界，递归造父 Stage，
然后 `new ShuffleMapStage(id, rdd, numTasks, parents, ...)`。

**递归靠什么终止？** 每往上一层，RDD 严格往上游走；
遇到没有 shuffle 的 RDD（`parallelize`、读文件）就自然停下。

```mermaid
graph TD
  R["最终 RDD"] --> W["getShuffleDependenciesAndResourceProfiles<br/>广度遍历血缘"]
  W --> N{"这条依赖是哪种"}
  N -->|"窄依赖"| W2["父 RDD 入队<br/>留在同一个 Stage"]
  W2 --> W
  N -->|"ShuffleDependency"| S["记进 parents 集合<br/>到此为止，不再往里走"]
  S --> M["getOrCreateShuffleMapStage<br/>已有则复用"]
  M --> C["createShuffleMapStage<br/>为这个 shuffle 造一个 ShuffleMapStage<br/>并递归造它自己的父 Stage"]
  C --> P["parents = 上游 Stage 列表"]
  P --> RS["new ResultStage<br/>parents = 刚才的 ShuffleMapStage 列表"]
```

### 3.4 两种 Stage 的字段对照

| | `ResultStage` | `ShuffleMapStage` |
|---|---|---|
| `rdd` | 最终 RDD | `shuffleDep.rdd`，map 端的上游 RDD |
| `numTasks` | `partitions.length`，要算的分区数 | `rdd.partitions.length`，map 端分区数 |
| `parents` | 每个直接 shuffle 边界对应的 ShuffleMapStage | 上游 shuffle 边界对应的 ShuffleMapStage |
| `callSite` | Action 的调用点 | **RDD 的创建点** |

最后一行容易看漏。`Stage.scala:53-55` 的类注释写得很明确：

> Location in the user program associated with this stage: either where the target RDD was
> created, for a shuffle map stage, or where the action for a result stage was called.

所以 UI 上不同 Stage 显示的名字不一样——`ShuffleMapStage` 显示的是造那个 RDD 的那一行，
`ResultStage` 显示的是调 Action 的那一行。

### 3.5 造完之后：按依赖顺序提交

`handleJobSubmitted` 最后调 `submitStage(finalStage)`（`DAGScheduler.scala:1343`）。
`submitStage`（`DAGScheduler.scala:1392`）的逻辑很直白：

```scala
val missing = getMissingParentStages(stage).sortBy(_.id)
if (missing.isEmpty) {
  submitMissingTasks(stage, jobId.get)
} else {
  for (parent <- missing) {
    submitStage(parent)
  }
  waitingStages += stage
}
```

父 Stage 没算完，当前 Stage 就进 `waitingStages` 排队等着。
父 Stage 全部完成，`waitingStages` 里的它才会被重新捞出来提交 Task。

### 3.6 实测：Stage 是怎么被造出来的

Spark 3.5.10，四个作业连着跑。
用 `SparkListener` 抓 `onStageSubmitted`
（跑法：`./scripts/run.sh demos.d6.StageCreation`）。

（demo 的原始输出每行带 `[d6] ` 前缀，下面去掉了。）

输出里的 `op` 是 `stageInfo.name` 的方法名部分——
完整名字形如 `count at X.scala:88`，带源码行号，代码挪一行就变了，所以只取方法名。

**场景 A：只有窄依赖**

```scala
val a = sc.parallelize(1 to 100, 4).map(_ + 1).filter(_ > 10)
a.sum()
```

```text
>> Stage  0 提交 | op=sum      | taskNum= 4 | parents=
<< Stage  0 完成 | op=sum
A 期间提交过的 Stage id = 0
```

一个 Stage，没有父 Stage。`taskNum=4` 是 `parallelize` 的分区数。
`map` 和 `filter` 都在这个 Stage 里，因为它们是窄依赖。

**场景 B：一个 shuffle 边界**

```scala
val b = sc.parallelize(1 to 100, 4).map(x => (x % 5, 1)).reduceByKey(_ + _)
b.count()
```

```text
>> Stage  1 提交 | op=map      | taskNum= 4 | parents=
<< Stage  1 完成 | op=map
>> Stage  2 提交 | op=count    | taskNum= 4 | parents=1
<< Stage  2 完成 | op=count
B 期间提交过的 Stage id = 0,1,2
```

三处细节：

- **Stage 1 的 id 比 Stage 2 小**——父 Stage 先造，符合 `createResultStage` 里的顺序；
- **Stage 1 的 `op` 是 `map`**，也就是 `map(x => (x % 5, 1))` 那个算子。
  它是 `ShuffleMapStage`，callSite 记的是 RDD 的创建点，不是 Action 的位置；
- **Stage 1 先完成，Stage 2 才提交**——`submitStage` 里的 `waitingStages` 起了作用。

**场景 C：同一个 shuffle 再跑一次**

```scala
b.count()   // 场景 B 那个 RDD，再来一次
```

```text
>> Stage  4 提交 | op=count    | taskNum= 4 | parents=3
<< Stage  4 完成 | op=count
C 期间提交过的 Stage id = 0,1,2,4
C 期间真正跑过 task 的 Stage id = 4
```

这次只提交了 Stage 4 一个 Stage，而它的父是 **Stage 3**——不是场景 B 里的 Stage 1。
Stage 3 既没出现在提交列表里，也没跑过任何一个 task。

Stage 3 是第二个 Job 新建的 `ShuffleMapStage`：建出来了，但用不上。
**map 端没有重算。** 机制留到 3.7 拆。

**场景 D：两个 shuffle 边界**

```scala
val d = sc.parallelize(1 to 100, 4).map(x => (x % 5, 1)).reduceByKey(_ + _)
  .map(t => (t._1, t._2)).reduceByKey(_ + _)
d.count()
```

```text
>> Stage  5 提交 | op=map      | taskNum= 4 | parents=
<< Stage  5 完成 | op=map
>> Stage  6 提交 | op=map      | taskNum= 4 | parents=5
<< Stage  6 完成 | op=map
>> Stage  7 提交 | op=count    | taskNum= 4 | parents=6
<< Stage  7 完成 | op=count
```

三个 Stage，`parents` 是一条链：`5 → 6 → 7`。
Stage 6 是第二个 shuffle 的 map 端，它的父是 Stage 5——
因为造 Stage 6 时要遍历它自己那份血缘，血缘上游撞到的第一个边界就是第一个 shuffle。

场景 B 和场景 D 的 Stage 链（场景 A 只有一个 Stage，场景 C 见 3.7）：

```mermaid
graph TD
  subgraph SB["场景 B：一个 shuffle 边界"]
    B1["Stage 1<br/>ShuffleMapStage, op=map"]
    B2["Stage 2<br/>ResultStage, op=count"]
    B1 -->|"map 输出"| B2
  end
  subgraph SD["场景 D：两个 shuffle 边界"]
    D5["Stage 5<br/>ShuffleMapStage, op=map"]
    D6["Stage 6<br/>ShuffleMapStage, op=map"]
    D7["Stage 7<br/>ResultStage, op=count"]
    D5 -->|"map 输出"| D6
    D6 -->|"map 输出"| D7
  end
```

### 3.7 复盘：Stage 重建了，map 端为什么不用重算

场景 C 那几个数字放在一起看：父 Stage 变成了 3（不是 1），
而 Stage 3 一个 task 都没跑。
这意味着第二个 Job 里 map 端**没有重算**——reduce task 直接去拉了现成的块。

```mermaid
graph TD
  subgraph JOB1["第一个 Job"]
    S1["Stage 1<br/>ShuffleMapStage<br/>4 个 map task"]
    R2["Stage 2<br/>ResultStage<br/>4 个 reduce task"]
    S1 -->|"map 输出"| R2
  end
  subgraph JOB2["第二个 Job"]
    S3["Stage 3<br/>ShuffleMapStage<br/>建了，从不提交"]
    R4["Stage 4<br/>ResultStage<br/>4 个 reduce task"]
    S3 -->|"直接读现成的 map 输出"| R4
  end
  S1 -.->|"Stage 1 用完即清理（串行时）<br/>但 map 输出留在 MapOutputTracker"| S3
```

机制分两步走。

**第一步：Stage 对象确实重建了。**

Job 结束时 `cleanupStateForJobAndIndependentStages`（`DAGScheduler.scala:848`）把用完的 Stage 清掉。
关键是这个循环（`:868-869`）：

```scala
for ((k, v) <- shuffleIdToMapStage.find(_._2 == stage)) {
  shuffleIdToMapStage.remove(k)
}
```

`shuffleIdToMapStage` 里那条记录被删掉了。
下一个 Job 的 `getOrCreateShuffleMapStage`（`:461`）查不到，只能 `createShuffleMapStage` 建一个新的——
这就是场景 C 里多出来的 Stage 3。

**第二步：新 Stage 一上来就是「已完成」。**

`submitStage` → `getMissingParentStages` 要判断父 Stage 算没算完，看的是 `isAvailable`
（`ShuffleMapStage.scala:89`）：

```scala
def numAvailableOutputs: Int = mapOutputTrackerMaster.getNumAvailableOutputs(shuffleDep.shuffleId)
def isAvailable: Boolean = numAvailableOutputs == numPartitions
```

注意它查的是 **MapOutputTracker 里 `shuffleId` 的状态**，跟 Stage 对象本身没关系。
map 输出都还在，所以新建的 Stage 3 一上来 `isAvailable = true`——
它连 missing parent 都不算，自然不会被提交。

到这里已经能回答「为什么不用重算」。
再往下一层，还有三个问题值得追。

**输出存哪儿？按 shuffleId 存，跟 Stage 没关系。**

`MapOutputTrackerMaster` 里真正存数据的是这张表（`MapOutputTracker.scala:706`）：

```scala
val shuffleStatuses = new ConcurrentHashMap[Int, ShuffleStatus]().asScala
```

**key 是 `shuffleId`，不是 Stage id。**
`ShuffleStatus` 里每个 map 分区一个 `MapStatus`，
而 `MapStatus` 的 `location: BlockManagerId`（`scheduler/MapStatus.scala:44`）
记着这个分区的输出落在哪个 BlockManager 上。

`getNumAvailableOutputs`（`MapOutputTracker.scala:943`）读的也是这张表：

```scala
def getNumAvailableOutputs(shuffleId: Int): Int = {
  shuffleStatuses.get(shuffleId).map(_.numAvailableMapOutputs).getOrElse(0)
}
```

所以删掉 `shuffleIdToMapStage` 里的条目，对输出**没有任何影响**——
Stage 和输出是两张互不相干的表。这是「Stage 被清理了但 map 端不用重算」的前提。

**输出什么时候会被清？等 RDD 被 GC。**

`ContextCleaner.registerShuffleForCleanup`（`ContextCleaner.scala:161`）把一个
`CleanShuffle(shuffleId)` 挂在 `ShuffleDependency` 上——**等这个依赖被垃圾回收**。

GC 之后 `doCleanupShuffle`（`:234`）才会：

```scala
shuffleDriverComponents.removeShuffle(shuffleId, blocking)
mapOutputTrackerMaster.unregisterShuffle(shuffleId)
```

`unregisterShuffle` 最终执行 `shuffleStatuses.remove(shuffleId)`（`MapOutputTracker.scala:911`）。

demo 里 `b` 这个 RDD 一直被变量引用着，没进 GC 队列，
所以输出从头到尾都在。

**reduce task 是怎么拿到这些输出的？**

`ShuffleBlockFetcherIterator` 持有 `mapOutputTracker`
（`storage/ShuffleBlockFetcherIterator.scala:90`），按 map 分区号去查 `MapStatus`，
拿到 `BlockManagerId`：本地块直接读，远程块走网络拉。

reduce task 需要的输入就是「按 `shuffleId` 索引的这些块」——
它**根本不需要知道 Stage 是什么**。Stage 只是 Driver 侧的组织形式，
Executor 上跑的 Task 只认 `shuffleId + 分区号`。

**边界情况：输出还在，但 Executor 挂了。**

这时输出就不算「还在」了。`removeOutputsOnExecutor`（`MapOutputTracker.scala:935`）
把失效的 `mapStatuses` 置 null（`:291`），`numAvailableMapOutputs` 随之减少，
`isAvailable` 变 false，那个 map 分区就得重算。

所以判据是 **「输出还在而且还活着」**，跟 Stage 对象在不在完全无关。

**task 级的证据**

上面都是读代码。demo 里加了个 `onTaskEnd` 计数器，直接看哪个 Stage 真的跑了 task：

```text
C 期间提交过的 Stage id = 0,1,2,4
C 期间真正跑过 task 的 Stage id = 4
```

**Stage 3 一个 task 都没跑**——map 端确实没重算，reduce task 直接去拉现成的块。

**顺带纠正一个容易想当然的地方**

`getOrCreateShuffleMapStage` 的「复用」分支很容易被读成「跨 Job 复用 Stage」。
最直接的用途是**同一次 Job 内**：`createResultStage` 造完父 Stage 之后，
`submitStage` → `getMissingParentStages` 会**再调一次** `getOrCreateShuffleMapStage`，
这时命中 `shuffleIdToMapStage` 里的记录，返回同一个对象，不会重复创建。

证据是 Stage id：场景 B 里 `ShuffleMapStage` 是 1、`ResultStage` 是 2，两个 id 挨着——
真创建两次的话，父 Stage 的 id 就不会和 ResultStage 相邻。

不过「Stage 私有」这话只对了一半：**并发提交的两个 Job 是可以共用同一个
`ShuffleMapStage` 的**。调度器清理 Stage 时看的是 `stage.jobIds` 对应的 `jobSet`
是否空了，只有最后一个用它的 Job 退出，才把它从 `shuffleIdToMapStage` 里摘掉
（`DAGScheduler.scala:884-887`）。串行跑时上一个 Job 已经摘干净了，所以重建；
两个 Job 并发时还没摘，拿到的就是同一个对象。

所以要分开看两件事：**Stage 对象**跟着 Job 的引用计数走，
**shuffle 输出**活在 `MapOutputTracker` 里（按 `shuffleId` 共享，存活到 RDD 被 GC 为止）。

### 3.8 Task：Stage 的分区级执行单位

Stage 落到 Task 的地方是 `DAGScheduler.submitMissingTasks`（`DAGScheduler.scala:1482`）里的这一段：

```scala
val tasks: Seq[Task[_]] = try {
  stage match {
    case stage: ShuffleMapStage =>
      partitionsToCompute.map { id => new ShuffleMapTask(...) }
    case stage: ResultStage =>
      partitionsToCompute.map { id => new ResultTask(...) }
  }
}
```

（Spark 2.x 里这段是一个独立的 `makeTask` 方法，3.x 之后内联进了 `submitMissingTasks`。）

**一个 Stage 有几个分区，就有几个 Task。** Task 的粒度由分区决定，
不是由 core 数决定——core 数只决定它们能同时跑几个。

Task 本身（`scheduler/Task.scala:60`）记的是「在哪个 Stage 的第几个分区」「第几次尝试」
和一份待反序列化的字节，**里面没有数据**。它在网络上以 `TaskDescription`
（`scheduler/TaskDescription.scala:50`）的形态传输。

## 四、Job 要算的东西：RDD

`submitJob` 的第一个参数是 `rdd: RDD[T]`。Job 算的是 RDD 的分区，那 RDD 是什么？

`rdd/RDD.scala:55` 的类注释写得很直白：

> A Resilient Distributed Dataset (RDD), the basic abstraction in Spark.
> Represents an immutable, partitioned collection of elements that can be operated on in parallel.

三个关键词：**不可变**、**分区化**、**可并行操作**。
不可变是前提——RDD 一旦建好就不再改，算错了可以按血缘重算。

RDD 由什么组成、有什么能力、怎么分类，是下一篇的内容；
算子怎么在 RDD 上动手，是再下一篇。

> **一句话总结**：一个 Action 通常触发一个 Job，Job 按 Shuffle 边界展开成 Stage，
> Stage 按分区展开成 Task；而 Task 要算的东西，是 RDD。

如果只能带走七句话：

1. **Action 最后都走 `SparkContext.runJob`，Job 由 `submitJob` 分配 id 后扔进事件队列。** DAGScheduler 是单线程事件循环。`take(0)` 不提交 Job，`take(n)` 可能提交好几个。
2. **`callSite` 是回溯调用栈得到的，UI 上那句 `sum at X.scala:81` 就是它。** 栈顶最浅的 Spark 方法名，配上第一帧用户代码的文件名和行号。
3. **`clean` 把闭包里没用到的外部引用置空，再替你试序列化一次。** 它发生在变换阶段，`map` 那一行就能抛 `Task not serializable`。
4. **Job 只有两种**：result job（算 Action 结果）和 map-stage job（AQE 先跑 map 端拿统计），靠 `finalStage` 字段区分。
5. **Stage 是递归造出来的。** 遍历血缘时走到 `ShuffleDependency` 就停，每个边界造一个 `ShuffleMapStage`，父 Stage 先造、id 更小；下一个 Job 复用同一个 shuffle 时，Stage 会重建但 map 端不重算（3.7 拆开讲）。
6. **Task 按分区切。** 一个 Stage 几个分区就有几个 Task，core 数只决定并发度。
7. **Task 里没有数据。** 装的是「RDD + 函数」的序列化产物，Executor 反序列化后才拿到数据和算法。

## 参考资料

- [Apache Spark 3.5.10 源码](https://github.com/apache/spark/tree/v3.5.10)——`SparkContext.scala`、`util/Utils.scala`、`util/ClosureCleaner.scala`、`scheduler/DAGScheduler.scala`、`scheduler/ActiveJob.scala`、`scheduler/Task.scala`、`rdd/RDD.scala`
- [spark-demos 实验场](https://github.com/chutian0610/spark-demos)——`d6.StageCreation`（Stage 的产生过程）、`d7.ClosureCleaner`（闭包清理与序列化校验），本文的实测输出都出自这两个 demo
- [Spark 作业生命周期：从 spark-submit 到 Task 执行](/posts/2026/12/71be9370/)——本文的前半段

