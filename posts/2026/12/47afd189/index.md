# Spark 源码调试环境：从跑通到打断点


<!--more-->

想读 Spark 源码，卡住你的往往不是源码本身，而是环境。

`sbt` 拉依赖拉到怀疑人生；IDEA 里打开文件，一片「无法解析符号」，连 `java.net.InetSocketAddress` 都标红；好不容易编译过了，点运行直接 `IllegalAccessError`；等你想下断点看内部执行，发现断点是**灰的**——挂不上去。

这些坑有一个共同点：**它们都在打断你观察 Spark 的能力**。所以搭调试环境这件事，就是读源码的第一课。

这篇讲怎么搭出这样一个实验场。核心是三件事：

- **能跑** —— 一个依赖精简、版本严格对齐的 sbt 工程；
- **能看** —— 用 `SparkListener` 拿到 Stage 事件，而不是在日志里 grep；
- **能断** —— 搞清楚断点命中的原理，把 IDEA 的断点真正挂到 Spark 源码上。

| 层次 | 回答的问题 | 关键手段 | 本文对应章节 |
|---|---|---|---|
| **能跑** | 为什么我的代码跑不起来？ | 版本对齐、`--add-opens`、jetty 依赖 | 第二章 |
| **能看** | Executor 和 Task 到底跑在哪？ | Executor 角色 + `SparkListener` 事件 | 第三章 |
| **能断** | 断点为什么挂不上？ | 行号表 + 源码索引 | 第四章 |

> **代码仓库**：[github.com/chutian0610/spark-demos](https://github.com/chutian0610/spark-demos) —— 本文所有命令都在这个仓库里跑，`git clone` 下来即可对照操作。

## 一、先想清楚：调试 Spark 需要三层能力

在动手装任何东西之前，先把目标拆开。「在本地调试 Spark」听起来是一件事，其实是三层，每层都会以不同的方式失败：

| 层 | 能力 | 典型失败表现 |
|---|---|---|
| 能跑 | 代码能在本地 `local` 模式执行完 | 编译报错、启动即崩、UI 打不开 |
| 能看 | 能知道运行到哪一步、为什么这么切分 | 只能翻日志，看不懂 Stage 从哪来 |
| 能断 | 能在 Spark 内部下断点、看变量 | 断点灰色、挂不上、行号错位 |

大多数人的挫败感来自把它们混成一件事：环境没配好就去读源码，读不动又以为是源码的问题。

下面按这个顺序来。

## 二、搭工程：版本对齐是硬约束

### 2.1 为什么用 sbt 而不是 Maven

不是偏好问题。Spark 自己的构建就是 sbt，而**你要读的那份源码就是 sbt 构建的**——用同一个构建系统，才能做到「改一行源码就立刻看到效果」。

一个够用的 `build.sbt`：

```scala
name := "spark-demos"
scalaVersion := "2.12.18"
libraryDependencies += "org.apache.spark" %% "spark-core" % "3.5.10"
```

三行。三件事：Scala 版本要跟 Spark 编译时一致（2.12.18），Spark 版本要跟你读的源码 tag 一致（3.5.10），依赖只要 `spark-core` 这一个 core 模块。

Maven 当然也能用，但你得自己处理传递依赖的 scope 差异（下面 2.3 会踩到）。

### 2.2 版本必须严格一致

这不是「差不多就行」的事。断点能不能命中，取决于 **class 文件里的行号表** 与 **IDE 索引里的源码行号** 是否对得上（第四章会展开）。版本差一个 patch，`RDD.scala` 里可能就多了一行，你的断点会静默地落到隔壁。

所以规则很简单：**`build.sbt` 里的 Spark 版本 = 你 clone 的源码 tag = sources jar 的版本**，三者必须严格相等。

```bash
git clone --depth 1 --branch v3.5.10 https://github.com/apache/spark.git
cd spark && git describe --tags    # 确认输出 v3.5.10
```

### 2.3 两个会「静默失败」的坑

这两个的共同点是：**报错信息要么延迟很久才出现，要么根本不出现**。

**坑一：Spark UI 起不来，而且日志里一条报错都没有。**

`spark-core` 的 Maven pom 里，jetty 是 `<scope>provided</scope>`——Maven 不传递 provided 依赖。用 sbt 直接依赖 `spark-core` 时，jetty 根本不在 classpath 里。

而 jetty 缺失抛的是 `NoClassDefFoundError`，那是 `Error` 不是 `Exception`，Spark 里包 UI 创建的那段 `catch (e: Exception)` 抓不住它，于是异常被更外层的逻辑吞掉。表现就是：**4040 端口打不开，日志干净得像什么都没发生**。

解法是显式补上：

```scala
val jettyVersion = "9.4.58.v20250814"   // 取自 Spark 的 spark-parent
libraryDependencies ++= Seq(
  "org.eclipse.jetty" % "jetty-util"   % jettyVersion,
  "org.eclipse.jetty" % "jetty-server" % jettyVersion,
  // ... 共 7 个 artifact
)
```

**坑二：JDK 17 下的模块封装。**

JDK 9+ 的模块系统（JPMS）默认不把 `sun.nio.ch` 导出给 unnamed module，而 Spark 的 `StorageUtils` 直接访问 `sun.nio.ch.DirectBuffer`。JDK 17 上不加参数就会：

```
java.lang.IllegalAccessError: class org.apache.spark.storage.StorageUtils$
  cannot access class sun.nio.ch.DirectBuffer (in module java.base)
  because module java.base does not export sun.nio.ch to unnamed module
```

这组 `--add-opens` 参数在 Spark 自己的构建脚本里就有（`JavaModuleOptions`），抄过来即可，一共 15 个。

> **这里有个容易忽略的差异**：`build.sbt` 里的 `javaOptions` **只对 `sbt runMain` 生效**。IDEA 的 Run Configuration 是另一套机制，完全不读 `build.sbt`。所以在 IDE 里点运行，你得自己把这些参数再填一遍——4.3 节会具体说。

## 三、让运行过程可观察：别翻日志

跑起来之后，下一个问题是「我怎么知道它刚才干了什么」。

但在看之前，得先认清两个角色——**Executor 和 Task 分别跑在哪**。搞错这一层，后面看 UI 会一头雾水。

### 3.1 先认清一个角色：Executor 是什么

打开 Spark UI 的 Executors 页，local 模式下你会看到**一个** Executor，它的 ID 是字符串 `driver`：

| UI 列名 | API 字段 | 值 | 含义 |
|---|---|---|---|
| Executor ID | `id` | driver | 不是 0 / 1 / 2 这种编号 |
| Address | `hostPort` | 30.122.x.x:53419 | Driver 自己的地址 |
| Status | `isActive` | Active | 还在跑 |
| Cores | `totalCores` | 2 | 并发上限 |

![Spark UI 的 Executors 页：local 模式下只有一个 Executor，ID 是 driver，Cores 是 2](fig-executors.webp)

有个细节：**UI 上并没有 `maxTasks` 这一列**。「同时最多跑几个 Task」这个数只在 REST API 里返回：

```
GET /api/v1/applications/<appId>/executors
{"id":"driver","isActive":true,"totalCores":2,"maxTasks":2,"completedTasks":20}
```

UI 的列名和 API 的字段名不是一回事——排查问题时两边都要看。

可 `ps` 里**找不到独立的 Executor 进程**——因为 local 模式下它不是进程，是 Driver 进程里的工作线程。

Spark 源码的类注释写得很直白：

> Used when running a local version of Spark where **the executor, backend, and master all run in the same JVM**.

链路是：`local[N]` → `SparkContext` 解析出 `threadCount` → `new LocalSchedulerBackend(..., threadCount)` → 内部 `new Executor(..., isLocal = true)` 直接建在 Driver 进程里。

| 模式 | Executor 的物理形态 | 进程数 |
|---|---|---|
| `local[N]` | Driver 进程内的工作线程 | 1 |
| standalone / YARN / K8s | 独立 JVM 进程 | 1 + N |

**Executor 是逻辑角色（资源承载单元），不是进程。** 这是 local 模式最容易被误解的地方。

想让程序自己把这几行事实打出来，用配置项比用 listener 可靠：

```
[d1] executor id        = driver   // local 模式: Driver 自己, 非独立进程
[d1] defaultParallelism = 2   // 并发度: local[2] -> 2
[d1] 分区数(任务量)      = 4      // 4 个 Task, 挤在 2 个 core 上分两波跑
```

```scala
sc.getConf.get("spark.executor.id")   // "driver"
```

Spark 在构造 `SparkContext` 时就把 `spark.executor.id` 设成了 `DRIVER_IDENTIFIER`，
这是 public API，拿到的值 100% 可靠。

这里有个坑：**别用 `addSparkListener` 去监听 `onExecutorAdded`**。那个事件在
`SparkContext` 构造**期间**就 post 了，而 listener 是构造**之后**才注册的——异步
dispatcher 早把事件处理完了，所以那行输出永远不出现。`LiveListenerBus` 只把 listener
追加到队列队尾，**不重放队列里已有的事件**。

真要观察 executor，可靠的路径是问 UI 要：`GET /api/v1/applications/<appId>/executors`。

### 3.2 一个数字，四个出口

`local[2]` 里的 2 解析成 `threadCount` 之后，在 `LocalSchedulerBackend` 里派生出四样东西：

| 出口 | 值 | 含义 |
|---|---|---|
| `ExecutorInfo.totalCores` | 2 | UI 上 Cores 列显示的那个 |
| `maxNumConcurrentTasks` | 2 / `spark.task.cpus` | 同时最多跑几个 Task |
| `defaultParallelism` | 2 | 不显式指定时的默认分区数 |
| `freeCores` 初值 | 2 | 模拟资源分配的基准 |

**最容易混的一处：并发度 ≠ 任务量。**

```
local[2]                     →  totalCores = 2   →  并发度：同时跑几个 Task
sc.parallelize(1 to 100, 4)  →  分区数 = 4       →  任务量：一共跑几个 Task
```

4 个 Task 挤在 2 个 core 上，分两波跑完——日志里能直接看到：

```
Running task 0.0 in stage 0.0 (TID 0)     ┐ 第 1 波
Running task 1.0 in stage 0.0 (TID 1)     ┘
Finished task 1.0 ... (1/4)
Finished task 0.0 ... (2/4)
Running task 2.0 in stage 0.0 (TID 2)     ┐ 第 2 波
Running task 3.0 in stage 0.0 (TID 3)     ┘
```

**`totalCores` 决定并发度**，分区数决定任务量。把分区数改成 2，两个 Task 就会齐头并进。

顺带两个细节：`local[*]` 取 `Runtime.getRuntime.availableProcessors()`，`local[N]` 严格用 N 个线程；而 `local[N, M]` 表示 N 个线程 + 最多 M 次失败重试（`local[2, 3]`）。

上面这些派生值里，只有真正存在的配置项能在 UI 的 Environment 页上查到实际生效的版本——`spark.executor.id` 显示为 `driver`，`spark.master` 是 `local[2]`。`defaultParallelism` 反而查不到：它是运行时算出来的默认值，不是配置项。

![Spark UI 的 Environment 页的 Spark Properties 区域：spark.executor.id 是 driver，spark.master 是 local[2]](fig-environment.webp)

### 3.3 用 SparkListener 拿 Stage 事件

认清了角色，接下来看运行过程。最直接的办法是看日志，但 Spark 的 INFO 日志里混着大量无关信息。想看清「Stage 是怎么切出来的」，更精确的办法是挂一个 `SparkListener`——这是 Spark 的公开 API，能直接拿到 Stage 提交与完成的结构化事件：

```scala
sc.addSparkListener(new SparkListener {
  override def onStageSubmitted(e: SparkListenerStageSubmitted): Unit = {
    val i = e.stageInfo
    println(s"[demo] >> Stage ${i.stageId} 提交 | ${i.name} | " +
      s"taskNum=${i.numTasks} | parents=${i.parentIds.mkString(",")}")
  }
})
```

这段代码能自证一件事：**Stage 的边界就是 Shuffle 的边界**。

跑三种算子链，对比输出：

| 算子链 | Stage 数 | 结构 |
|---|---|---|
| `map / filter / sum` | 1 | `Stage 0`，`parents` 为空 |
| `map / reduceByKey` | 2 | `Stage 1 (map)` → `Stage 2 (sum)`，`parents=1` |
| `map / groupByKey / mapValues` | 2 | `Stage 3 (map)` → `Stage 4 (sum)`，`parents=3` |

把这三次观测放到同一张图里，Stage 边界和全局 Stage 编号就是这样对应起来的：

```mermaid
flowchart LR
    subgraph A["map / filter / sum"]
        direction LR
        S0["Stage 0<br/>ResultStage<br/>4 tasks"]
    end

    subgraph B["map / reduceByKey / sum"]
        direction LR
        S1["Stage 1<br/>ShuffleMapStage<br/>map-side reduceByKey"] -->|"Shuffle"| S2["Stage 2<br/>ResultStage<br/>reduce-side + sum"]
    end

    subgraph C["map / groupByKey / mapValues / sum"]
        direction LR
        S3["Stage 3<br/>ShuffleMapStage<br/>map"] -->|"Shuffle"| S4["Stage 4<br/>ResultStage<br/>groupByKey + mapValues + sum"]
    end
```

`parents=1` 这个字段，直接给出了「ShuffleMapStage 是 ResultStage 的父 Stage」这个结论——不用猜，不用翻源码。

顺带注意第三行：`mapValues` 挂在 `groupByKey` 之上，是窄依赖，所以它**没有额外切 Stage**，被合并进了 Stage 4。宽窄依赖的差别在 Stage 数量上是能直接看出来的。

### 3.4 顺带一提：让 UI 常驻

demo 默认跑完就退，Spark UI 也跟着关了——`SparkContext` 一停，UI 就没了。

想留着 UI 看，最简单的办法是**在 `sc.stop()` 之前把主线程挂住**。这里可以起一个只有两个端点的本地 HTTP 服务：

```scala
val latch = new CountDownLatch(1)
val server = HttpServer.create(new InetSocketAddress("localhost", 4041), 0)
server.createContext("/health", ex => respond(ex, 200, "ok"))
server.createContext("/shutdown", ex => { respond(ex, 200, "shutting down"); latch.countDown() })
server.start()
latch.await()   // 主线程在这里挂住，UI 一直活着
```

`/health` 用来探活，`/shutdown` 用来优雅关闭——调它，主线程解除阻塞，demo 正常收尾退出。

有个细节：**HTTP 线程池必须用 daemon 线程**。默认的 `Executors.newSingleThreadExecutor()` 建的是非 daemon 线程，会一直撑着 JVM 不退出——表现是「`/shutdown` 调了、UI 关了，但进程赖着不走」。

### 3.5 用 Spark UI 读一次真实运行

前面都是拿 API 拿数据。真正排查问题时 UI 更快——它把一次运行的全部细节摊在一张图上。

`spark-demos` 里有个 `d4/UiTour` 专门做这件事：跑一步，就告诉你现在去看哪个页、看什么。

```bash
./scripts/run.sh demos.d4.UiTour --keep-alive
open http://localhost:4040
```

它的输出本身就是一份导览词：

```
[d4] ① 触发第一个 Action
[d4]    UI -> Jobs 页: 会多出第一条 Job 记录
[d4]    看: Description 认得出是哪个 Action; Duration 是这次 Action 的耗时
[d4]    sum1 = 100010000
[d4] ② 触发一次 Shuffle
[d4]    UI -> Stages 页: 多出一个 Stage, 点进去看 DAG 图
[d4]    看: 上游 Stage 标着 Shuffle Write, 下游标着 Shuffle Read;
[d4]        两者的字节数必须相等 —— 这是 Shuffle 数据流的起点与终点
[d4]     Stage  1  shuffle写=  70459 B  shuffle读=      0 B
[d4]     Stage  2  shuffle写=      0 B  shuffle读=  70459 B
```

最后两行是 demo 用 `SparkListener` 拿到的 **Stage 级聚合值**。UI 上看到的是同样的数字，只是拆到了每个 Task 行里：

| Stage | shuffle 写 | shuffle 读 |
|---|---|---|
| Stage 1 | 70459 B | 0 |
| Stage 2 | 0 | 70459 B |

**写和读的字节数相等**——这就是 Shuffle 数据流的起点和终点：数据从上游 Stage 落到磁盘，再被下游 Stage 拉回来，字节数当然对得上。UI 上这两个数如果对不上，中间就出了问题。

Stages 页把每个 Stage 摊成一行，Shuffle 写在上游、Shuffle 读在下游，两行的字节数一减就知道数据有没有对上：

![Spark UI 的 Stages 页：Stage 1 是 map（写 Shuffle），Stage 2 是 sum（读 Shuffle），两者字节数相等](fig-stages.webp)

UI 各页面能回答的问题：

| 页面 | 能回答的问题 |
|---|---|
| Jobs | 哪个 Action 慢？一次提交产生了几条 Job？ |
| Stages | Stage 怎么切出来的？每个 Stage 几个 Task？Shuffle 读写多少字节？ |
| Storage | 哪些 RDD 被缓存了？占多少内存？有没有溢写到磁盘？ |
| Executors | GC 压力大吗？Shuffle 总量多少？ |
| Environment | 这个参数的实际生效值是多少？ |

同一个运行的 UI 上，Jobs 页能看到 4 条 Job，其中带 Shuffle 的那条 `stageIds` 有两个、Task 数翻倍——「有 Shuffle 就多切一个 Stage」在这里是看得见的：

![Spark UI 的 Jobs 页：4 条 Job 记录，Job 1 的 Stages 是 2/2、Tasks 是 8/8，其余三条都是 1/1 和 4/4](fig-jobs.webp)

Storage 页回答「缓存了什么」：这次运行里 `MapPartitionsRDD` 的 4 个分区全在内存里，标着 `Memory Deserialized 1x Replicated`：

![Spark UI 的 Storage 页：MapPartitionsRDD 的 4 个分区都被缓存在内存中](fig-storage.webp)

## 四、断点：原理与实操

### 4.1 断点凭什么能命中

class 文件里存的不是源码，是**行号表**（`LineNumberTable`）——每一行字节码对应源码的第几行。调试器 attach 到 JVM 之后做的事是：

```mermaid
flowchart LR
    A["class 里的行号 417"] --> B["在 IDE 的源码索引里<br/>找第 417 行"]
    B --> C["在这一行下断点"]
    C --> D["命中"]
```

所以断点命中的**唯一前提**：IDE 手里必须有**同一份源码**，而且行号对得上。

这个前提直接推出两条实践：

- 版本必须严格一致（2.2 节）；
- 只要 IDE 能索引到那份源码，**不一定非要把整个 Spark 仓库 clone 下来**。

### 4.2 两种把源码喂给 IDE 的方式

**方式 A：挂 sources jar**（轻量，5 分钟）

```bash
curl -LO https://repo1.maven.org/maven2/org/apache/spark/spark-core_2.12/3.5.10/spark-core_2.12-3.5.10-sources.jar
```

然后在 IDEA 里对 `spark-core` 这个依赖点 `Download Sources`。

这个 jar 里的源码和 GitHub 上的 `v3.5.10` tag **逐字节一致**——我比对过 `RDD.scala` 的 md5，两边完全相同，`def map` 都在第 417 行。所以断点会精确落在正确的行上。

需要调 `sql`、`streaming` 等其它模块时，每个 artifact 各有自己的 sources jar，一起挂上就行。

**方式 B：把 Spark 源码作为额外模块导入**（完整）

```bash
git clone --depth 1 --branch v3.5.10 https://github.com/apache/spark.git
```

在 IDEA 里 `Project Structure → Modules → + → Module` 里加这个目录。好处是能索引全部模块（`sql/`、`streaming/`、`mllib/`），而且**改一行源码编译完就能直接看到效果**。

两种方式可以并存：先挂 sources jar 快速验证断点能挂上，再决定要不要上完整源码。

### 4.3 IDEA 里跑 demo：VM options 要自己带

回到 2.3 提到的那个坑。在 IDEA 里点运行，JVM 参数是空的，`IllegalAccessError` 就会复现。

在 `Run / Debug Configuration` 里，`Modify options` 勾上 `Add VM options`，把那 15 个 `--add-opens` 整行贴进去即可。参数清单放在 `scripts/jvm-options.txt`，`build.sbt` 也读同一份文件，改一处两边生效。

> 另一个更省事的办法：用 IDEA 右侧的 sbt 面板跑 `runMain`。`build.sbt` 的 `javaOptions` 会被 sbt fork 时继承，不会有这个问题——代价是没有断点能力。

### 4.4 第一个断点下在哪

如果只下一个断点，选 `RDD.scala` 里的 `map` 方法——它是 RDD 抽象的入口，一行代码就把「Transformation 怎么造出新的 RDD」讲清楚了：

```scala
def map[U: ClassTag](f: T => U): RDD[U] = withScope {
  val cleanF = sc.clean(f)
  new MapPartitionsRDD[U, T](this, (_, _, iter) => iter.map(cleanF))
}
```

在这行断住，能同时看到三件事：调用方的闭包是什么、`cleanF` 做了什么、以及新的 `MapPartitionsRDD` 怎么把父 RDD 串进血缘。

### 4.5 用 d3 真下一次断点

知道原理和真的断住是两件事。仓库里的 `d3.DebugTarget` 就是专门留的靶子——它闭包上方有一行注释，专门标记「断点会停在闭包内」：

```bash
./scripts/debug.sh demos.d3.DebugTarget
```

`debug.sh` 会把 JVM 的 5005 端口打开，在 IDEA 里用 `Run / Debug Configuration → Remote JVM Debug` 连 `localhost:5005`。跑起来是这个样子：

```text
[d3] ==== Driver 侧：准备构造 RDD ====
[d3] ==== 下面这行是闭包，断点会停在闭包内 ====
[d3] ==== Driver 侧：触发 Action ====
[d3] partition=0 thread=Executor task launch worker for task 0.0 in stage 0.0 (TID 0)
[d3] partition=1 thread=Executor task launch worker for task 1.0 in stage 0.0 (TID 1)
[d3] sum = 310.0
```

**盯着线程名看**：`Executor task launch worker for task 0.0 in stage 0.0`。local 模式下 Driver 和 Executor 挤在同一个 JVM 里，但 Task 跑在**另一个线程**上——断点下在闭包里，你会看到线程名是 `Executor task launch worker ...` 而不是 `main`。搞清这件事，才知道断点该往哪下：Driver 侧的代码和 Task 侧的代码，线程是不同的。

d3 里预置的落点，按由浅入深排：

| 断点位置 | 能看到什么 |
|---|---|
| d3 的闭包内 | 分区号 `idx`、执行线程名、该分区的实际数据 |
| d3 的 Action 处 | Driver 侧的 Task 调度现场 |
| `rdd/RDD.scala` 的 `map` | 怎么造出 `MapPartitionsRDD` |
| `executor/Executor.scala` 的 `class TaskRunner` | Task 的真正入口 |
| `scheduler/DAGScheduler.scala` 的 `handleJobSubmitted` | Stage 划分入口 |
| `scheduler/DAGScheduler.scala` 的 `getOrCreateParentStages` | 递归切 Stage 的地方 |

> 完整的 attach 步骤（IDEA 两种接入方式、`suspend=n` 的含义）见 [断点调试指南](https://github.com/chutian0610/spark-demos/blob/main/docs/02-%E6%96%AD%E7%82%B9%E8%B0%83%E8%AF%95%E6%8C%87%E5%8D%97.md)；d3 的完整输出与解读见 [d3-DebugTarget](https://github.com/chutian0610/spark-demos/blob/main/docs/demos/d3-DebugTarget.md)。

### 4.6 不想装 IDE：JDWP + jdb

「挂断点」这件事本身不依赖 IDE，依赖的只是 JDWP——JDK 自带的调试协议。
命令行下的 `jdb` 就能当调试器用，适合只想快速看一眼调用栈的场景。

三步：

```bash
# 1. 拿到运行时 classpath（Spark 依赖多，手拼容易漏）
sbt -batch "export Runtime/fullClasspath"

# 2. 用 JDWP 起 JVM，suspend=y 让它先停住等调试器
java <build.sbt 里 javaOptions 的那些参数> \
  -agentlib:jdwp=transport=dt_socket,suspend=y,server=y,address=localhost:5005 \
  -cp "$CP" demos.d3.DebugTarget

# 3. attach、设断点、继续
jdb -attach localhost:5005
```

`jdb` 里只需要三条命令：

```text
stop in org.apache.spark.rdd.RDD.map
stop in org.apache.spark.rdd.MapPartitionsRDD.compute
run
```

之后 `where` 看调用栈、`cont` 继续到下一个断点。

有两个细节值得单独说：

- **`suspend=y` 是关键**。用 `suspend=n` 的话，JVM 会一路跑到底，等你 attach 时 Action 早就结束了，断点全白设。`suspend=y` 让 JVM 启动后原地等调试器，什么时候 attach 都不晚。
- **`stop in` 对还没加载的类也能设**。`RDD` 类此时根本没被加载，jdb 会提示「延迟断点，将在类加载后设置」，于是断点可以提前挂好，完全不用和 `SparkContext` 初始化的耗时赛跑。

这套方法抓到过两个很有说服力的栈：Driver 侧停在 `RDD.map`（只造对象，不碰数据），
Executor 侧停在 `MapPartitionsRDD.compute`（数据在这里才真正流动）。

## 五、几个会浪费你时间的坑

按「症状」查，详细版见 [spark-demos 的排错手册](https://github.com/chutian0610/spark-demos/blob/main/docs/04-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98.md)。

| 症状 | 根因 | 解决 |
|---|---|---|
| 所有 import 都报「无法解析符号」，连 `java.net.X` 也报 | 项目被导入了两次，IDE 里存在两套同名 module | 删掉 `.idea` 与索引缓存，重新导入**一次**；加挂源码用附加 module 而非再开一个项目 |
| IDEA 点运行抛 `IllegalAccessError` | Run Configuration 不读 `build.sbt` 的 `javaOptions` | 手动填 VM options，或用 sbt 面板跑 |
| Spark UI 打不开，日志无报错 | jetty 是 provided scope，Maven 不传递 | `build.sbt` 显式声明 jetty 依赖 |
| 断点是灰的 | IDE 没索引到源码 | 挂 sources jar 或附加源码 module |
| 断点行号错位 | 依赖版本与源码版本不一致 | 核对 `build.sbt` 的版本与源码 tag |
| `zsh` 下参数被当成一整串 | zsh 默认不做词分割（bash 才做） | 脚本用 `#!/usr/bin/env bash`，或 zsh 里写 `${=VAR}` |

第一条最费时间：**「连 `java.net.X` 都解析不了」几乎不可能是 SDK 没配好**，因为那说明整个文件的 classpath 被解析成了空。真正的原因是 IDE 内部的 module 归属乱了——通常是同一个项目被 `Open` 了两次。

## 六、把环境变成可复用的实验场

环境搭好只是开始。真正省时间的是让它**可重复**：每次实验都从同一个入口进，输出格式一致，出了问题能立刻定位。

一个实验场目录大概长这样：

```
spark-demos/
├── build.sbt
├── scripts/
│   ├── run.sh              # 跑一个 demo
│   ├── debug.sh            # 带 JDWP 端口跑
│   ├── run-local.sh        # 用本地编译的 Spark 源码跑
│   └── jvm-options.txt     # JVM 参数的唯一来源
└── src/main/scala/demos/
    ├── d0/ClassSource.scala      # 诊断工具
    ├── d1/HelloSpark.scala       # 最小可运行
    ├── d2/StageSplitDemo.scala   # Stage 切分观察
    ├── d3/DebugTarget.scala      # 断点靶子
    ├── d4/UiTour.scala           # Spark UI 导览
    ├── d5/SubmitLifecycle.scala  # 作业生命周期
    ├── d6/StageCreation.scala    # Stage 怎么被造出来
    ├── d7/ClosureCleaner.scala   # 闭包清洗与序列化校验
    └── d8/StageCutRules.scala    # Stage 切分的判定规则
```

`d0` 这个诊断工具能打印关键类的**实际加载来源**。

```scala
val where = (c: Class[_]) => c.getProtectionDomain.getCodeSource.getLocation.toString
println(s"[where] RDD -> ${where(classOf[RDD[_]])}")
```

排查「为什么断点挂不上」「为什么改了源码没效果」这类问题时，先跑它确认 class 到底来自 jar 还是本地编译产物，比盲猜快得多。

把 `run.sh` 做成薄薄一层包装也有价值——它负责检查环境、拼参数、透传参数，让每个 demo 都能用同一条命令跑：

```bash
./scripts/run.sh demos.d2.StageSplitDemo
```

到这里，环境就从「一次性配置」变成了「可复用的实验场」。后面读源码时，遇到问题就写一个 demo 把它跑出来，而不是靠猜。

> **一句话总结**：调试 Spark 的门槛不在源码难度，而在「能跑、能看、能断」这三层能力——每一层都有自己的经典坑，绕过去，后面读源码就顺了。

如果只能带走三句话：

1. **版本必须严格对齐**：依赖版本、源码 tag、sources jar 三者相等，否则断点静默落错行。
2. **观察 Stage 别翻日志**：挂 `SparkListener` 拿 `stageId` / `numTasks` / `parentIds`，Stage 怎么切的一目了然。
3. **IDEA 不读 `build.sbt`**：这是「脚本能跑、IDE 崩」的唯一原因，VM options 得自己带一遍。

## 参考资料

- [Apache Spark 3.5.10 源码](https://github.com/apache/spark/tree/v3.5.10)
- [Spark 官方文档 3.5.10](https://spark.apache.org/docs/3.5.10/)
- [spark-demos：本文配套的可运行实验场](https://github.com/chutian0610/spark-demos)

