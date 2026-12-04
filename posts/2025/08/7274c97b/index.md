# Spark 简介


当数据量超过单机内存和 CPU 的处理能力时，很多熟悉的批处理程序会遇到同一个问题：逻辑不难，但很难高效地拆到多台机器上运行。Spark 要解决的正是这件事。它把分布式存储上的数据抽象成可并行操作的数据集，把用户代码转换成可以在集群中调度的任务，同时提供 SQL、流处理、机器学习等统一 API。

<!--more-->

## Spark 是什么

Apache Spark 是一个分布式计算引擎，而不是数据库或资源管理系统。它通常从 HDFS、对象存储、Hive、Kafka、JDBC 等外部系统读取数据，完成计算后再把结果写回这些系统。集群资源则由 YARN、Kubernetes 或 Spark Standalone 等系统管理。

Spark 的几个核心特征如下：

- **统一 API**：可以用 Scala、Java、Python、R 或 SQL 表达计算，上层组件包括 Spark SQL、Structured Streaming、MLlib 和 GraphX。
- **基于内存的计算**：中间结果可以保存在 Executor 的内存或本地磁盘中，减少反复读写 HDFS 的开销。
- **惰性求值**：`filter`、`select`、`map` 这类 Transformation 只会生成逻辑计划，遇到 `count`、`collect`、`write` 这类 Action 才会触发真正执行。
- **分区并行**：数据被划分成多个 Partition，一个 Partition 通常对应一个 Task，由不同 Executor 并行处理。

下面这个 PySpark 示例体现了“Transformation 惰性、Action 触发执行”的特点：

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("word-count").getOrCreate()

text = spark.read.text("hdfs:///data/logs/app.log")
words = text.selectExpr("explode(split(value, ' ')) as word")
counts = words.groupBy("word").count()

# 前面的 select、groupBy 都没有真正执行，
# show() 这个 Action 才会生成 Job 并调度到集群。
counts.show()
```

可以把 Spark 理解成一条编译和调度流水线：用户声明“想要什么结果”，Spark 分析依赖关系，生成分布式执行计划，再把计算拆成许多 Task 放到集群里运行。

## 分层架构

从软件栈的角度看，Spark 从上到下分成四层：API 层负责表达计算，Catalyst 负责把声明式代码编译成执行计划，执行引擎负责把计划拆成 Task 调度执行，最底层的集群管理器负责提供运行资源。这张分层视图回答的是“代码怎么变成集群上的任务”；下一节的内部集群架构回答的是“这些组件跑在哪些进程里”。

<style>
.spark-stack { margin: 1rem auto; border: 1px solid color-mix(in srgb, var(--global-font-color) 22%, transparent); border-radius: 10px; overflow: hidden; font-size: 0.95rem; }
.spark-layer { display: flex; align-items: center; gap: 1rem; padding: 0.7rem 1rem; }
.spark-layer + .spark-layer { border-top: 1px solid color-mix(in srgb, var(--global-font-color) 12%, transparent); }
.spark-layer-name { flex: 0 0 7.5em; font-weight: 600; font-size: 0.88em; line-height: 1.35; color: var(--global-font-secondary-color); }
.spark-layer-name small { display: block; font-weight: 400; opacity: 0.85; }
.spark-items { display: flex; flex-wrap: wrap; align-items: center; gap: 0.45rem 0.5rem; flex: 1; min-width: 0; }
.spark-chip { display: inline-block; padding: 0.18rem 0.7rem; border: 1px solid color-mix(in srgb, var(--global-font-color) 20%, transparent); border-radius: 6px; background: var(--bgColor-neutral-muted); font-size: 0.88em; white-space: nowrap; }
.spark-arrow { color: var(--global-font-secondary-color); padding: 0 0.15rem; }
@media (max-width: 560px) { .spark-layer { flex-direction: column; align-items: flex-start; gap: 0.5rem; } }
</style>

<div class="spark-stack">
  <div class="spark-layer">
    <div class="spark-layer-name">API 层</div>
    <div class="spark-items">
      <span class="spark-chip">RDD</span>
      <span class="spark-chip">DataFrame / SQL</span>
      <span class="spark-chip">MLlib</span>
      <span class="spark-chip">GraphX</span>
      <span class="spark-chip">Structured Streaming</span>
    </div>
  </div>
  <div class="spark-layer">
    <div class="spark-layer-name">优化执行层<small>Catalyst</small></div>
    <div class="spark-items">
      <span class="spark-chip">SQL 解析</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">逻辑计划</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">优化器</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">物理计划</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">Codegen</span>
    </div>
  </div>
  <div class="spark-layer">
    <div class="spark-layer-name">执行引擎</div>
    <div class="spark-items">
      <span class="spark-chip">DAGScheduler</span>
      <span class="spark-chip">TaskScheduler</span>
      <span class="spark-chip">BlockManager</span>
      <span class="spark-chip">Shuffle</span>
    </div>
  </div>
  <div class="spark-layer">
    <div class="spark-layer-name">集群管理器</div>
    <div class="spark-items">
      <span class="spark-chip">Standalone</span>
      <span class="spark-chip">YARN</span>
      <span class="spark-chip">Kubernetes</span>
      <span class="spark-chip">Mesos（已废弃）</span>
    </div>
  </div>
</div>

分层图看的是静态结构，真正容易误解的是执行路径。很多人以为 DataFrame 就是“带 Schema 的 RDD”，实际上 RDD 和 DataFrame 是**两条不同的编译路径**：

- **RDD 路线**：Transformation 构建 lineage 血缘图，Action 触发后由 DAGScheduler 直接按 Shuffle 边界切分 Stage；
- **DataFrame / SQL 路线**：先进入 Catalyst，经过解析、逻辑计划优化、物理计划和 Codegen，产出 SparkPlan，再交给同一个 DAGScheduler。

两条路只是前端不同，后端的 DAG 调度是共用的。这个差异直接决定了优化空间：Catalyst 能看到完整的表达式树，可以做谓词下推、列裁剪这类优化；而 RDD 的 `map`、`filter` 对优化器来说是黑盒函数，无从下手。API 层内部也有同样的分界——GraphX 建立在 RDD 之上，Structured Streaming 和 MLlib 的主力 API 建立在 DataFrame 之上。

## 内部集群架构

一个 Spark 应用由 Driver、Executor 和 Cluster Manager 协作完成。三者的职责不同，但共同目标只有一个：把用户代码转换成可并行执行的任务。

```mermaid
flowchart TB
    subgraph app["Spark Application"]
        direction TB
        driver["Driver
SparkSession / DAG Scheduler / Task Scheduler"]
        manager["Cluster Manager
Standalone / YARN / Kubernetes"]
        executors["Executors
Executor 1 / Executor 2 / Executor N
Task / Cache / Shuffle"]

        driver -->|"请求资源、下发 Task、接收状态"| manager
        manager -->|"启动并监控 Executor"| executors
    end
```

### Driver

Driver 是 Spark 应用的控制中心。用户程序中的 `main` 函数通常运行在 Driver 进程里，`SparkSession` 也在这里创建。

Driver 的主要工作包括：

- 解析用户代码，构建 RDD 或 DataFrame 的依赖关系图；
- 遇到 Action 时生成 Job，并根据 Shuffle 边界划分 Stage；
- 把 Stage 拆成 TaskSet，调度到不同 Executor；
- 跟踪 Task 状态，处理失败重试和推测执行；
- 协调结果返回、缓存清理和作业关闭。

需要注意的是，Driver 并不负责执行大部分数据计算。它的核心价值是维护全局执行计划、任务状态和数据依赖。

### Executor

Executor 是运行在工作节点上的进程，通常以 JVM 进程形式存在。它持有 CPU 和内存资源，是真正执行 Task 的地方。

Executor 的职责主要有三类：

- 执行 Driver 分配的 Task；
- 缓存 RDD、DataFrame 的 Partition，供后续 Stage 或 Action 复用；
- 管理 Shuffle 数据，为其他 Executor 提供读取服务。

一个 Executor 内部可以运行多个 Task，数量通常由分配给它的 CPU core 数决定。例如一个 Executor 拿到 4 个 core，就通常可以同时执行 4 个 Task。

### Cluster Manager

Cluster Manager 负责资源分配，不理解具体的业务计算逻辑。Spark 应用提交后，Driver 或集群服务会向它申请启动 Executor 的资源。

常见选择包括：

| Cluster Manager | 特点 |
| :--- | :--- |
| Local | 进程内模拟并行，适合开发、调试和小数据验证 |
| Standalone | Spark 自带的简单集群管理器，部署轻量 |
| YARN | Hadoop 生态中常见，能够和其他大数据组件共享资源 |
| Kubernetes | 使用 Pod 运行 Driver 和 Executor，适合云原生环境 |

Cluster Manager 只决定“资源在哪里、由谁启动”。Spark 作业的 DAG、Stage、Task 仍然由 Driver 和 Spark 框架负责。

## 应用如何运行

Spark 应用从提交到结束，大致经历六个阶段。

1. **提交应用**：用户通过 `spark-submit` 指定主类或脚本、master 地址、deploy mode、资源大小和依赖包。
2. **启动 Driver**：Driver 创建 `SparkSession`，初始化调度器和通信模块。
3. **申请资源**：Cluster Manager 根据配置启动 Executor，Executor 反向注册到 Driver。
4. **生成执行计划**：Catalyst 会分析、优化 SQL / DataFrame 计划，RDD 则根据转换关系构建 DAG。
5. **划分 Stage**：Driver 根据 Shuffle 依赖切分 Job。宽依赖处形成 Stage 边界，窄依赖则尽量合并到同一个 Stage。
6. **调度 Task**：Task 被发送到 Executor，按 Partition 并行执行。Shuffle Map Stage 写出中间数据，Result Stage 生成最终结果。

```mermaid
sequenceDiagram
    autonumber
    participant U as spark-submit
    participant D as Driver
    participant M as Cluster Manager
    participant E as Executors

    U->>D: 提交应用并启动 Driver
    D->>M: 申请 Executor 资源
    M->>E: 启动 Executor 进程
    E-->>D: 注册并汇报可用资源
    D->>D: 生成 DAG、划分 Stage、构建 TaskSet
    D->>E: 下发 Task
    E->>E: 执行 Task、读写 Cache 和 Shuffle
    E-->>D: 返回 Task 状态和结果
    D-->>U: 汇总结果并关闭应用
```

以一个典型的 DataFrame Word Count 为例，用户代码先形成一条惰性转换链路：

```mermaid
flowchart TD
    read["读取文本"] --> split["split / explode"]
    split --> group["groupBy"]
    group --> count["count"]
    count --> show["show()"]
```

当 `show()` 触发 Action 后，Driver 才会把它转换成真正的分布式执行过程：

```mermaid
flowchart TD
    show --> trigger["触发 Job"]
    trigger --> stage0["Stage 0
读取和 FlatMap"]
    stage0 -->|"Shuffle Write"| shuffle["Shuffle 数据"]
    shuffle -->|"Shuffle Read"| stage1["Stage 1
聚合和计数"]
    stage1 --> result["汇总结果返回 Driver"]
```

这里的关键概念是**宽依赖**。如果多个 Partition 的结果需要重新组织才能得到下游 Partition，例如 `groupBy`、`reduceByKey`、`join`，Spark 通常需要 Shuffle。Shuffle 会带来磁盘写入、网络传输和序列化成本，所以它经常是 Spark 调优时最需要关注的区域。

一个简单的 `spark-submit` 命令如下：

```bash
spark-submit \
  --master yarn \
  --deploy-mode cluster \
  --class com.example.WordCount \
  --num-executors 10 \
  --executor-memory 4g \
  --executor-cores 2 \
  word-count.jar
```

这条命令向 YARN 申请 10 个 Executor，每个 Executor 使用 4 GB 内存和 2 个 CPU core。

## 应用运行模式

Spark 的 **deploy mode** 决定 Driver 进程运行在哪里。它不改变程序逻辑，但会影响资源占用、日志查看方式和提交进程的生命周期。

### Client 模式

在 client 模式下，Driver 运行在提交命令的进程中。`spark-submit` 启动后，本机进程就是 Driver。

```mermaid
flowchart TB
    subgraph local["提交节点"]
        submit["spark-submit"]
        driver["Driver Program
SparkSession"]
    end

    subgraph cluster["集群"]
        e1["Executor 1"]
        e2["Executor 2"]
        e3["Executor 3"]
    end

    submit --- driver
    driver <--> e1
    driver <--> e2
    driver <--> e3
```

这种方式适合开发调试和交互式场景：

- 代码和日志离开发者更近，排障方便；
- 可以方便地接入 `spark-shell`、PySpark REPL 或 Notebook；
- Driver 使用的是提交节点资源，不占用集群分配的 Driver 容器。

但它也有明显限制：提交进程不能退出，否则应用结束；提交节点和 Executor 之间要频繁交换调度信息和数据，网络距离过远时效率会下降。

### Cluster 模式

在 cluster 模式下，Driver 由 Cluster Manager 启动在集群内部。YARN 中通常运行在 Application Master 进程里，Kubernetes 中则运行在 Driver Pod 中。

```mermaid
flowchart TB
    subgraph cluster["Cluster"]
        manager["Application Master / Driver Pod
SparkSession -> DAG Scheduler -> Task Scheduler"]
        e1["Executor Pod 1
Task / Shuffle"]
        e2["Executor Pod 2
Task / Shuffle"]
        e3["Executor Pod N
Task / Shuffle"]

        manager --> e1
        manager --> e2
        manager --> e3
    end
```

这种方式更适合生产作业：

- Driver 和 Executor 位于同一套集群资源体系内，调度通信更均衡；
- `spark-submit` 提交完成后可以退出，长任务继续由集群管理；
- Driver 的资源、日志和生命周期由 YARN 或 Kubernetes 统一治理。

代价是调试不如 client 模式直接。开发者通常需要查看 YARN Application 日志、Kubernetes Pod 日志或 Spark History Server。

### 模式选择

常见选择可以概括为：

| 场景 | 推荐模式 |
| :--- | :--- |
| 本地开发 | `--master local[*]` |
| Notebook、REPL、临时调试 | client 模式 |
| 定时批处理、生产长任务 | cluster 模式 |
| Hadoop 平台 | YARN + cluster 模式 |
| 云原生平台 | Kubernetes + cluster 模式 |

## 小结

Spark 的价值在于把分布式计算拆成了几个清晰的层次：用户用 DataFrame、SQL 或 RDD 描述计算；Driver 负责生成 DAG 和调度任务；Cluster Manager 提供资源；Executor 并行执行 Task 并管理缓存与 Shuffle。

理解一个 Spark 应用时，可以沿这条链路思考: 程序以什么模式提交，Driver 在哪里，Cluster Manager 是谁，Action 触发后生成了哪些 Stage，哪些地方发生了 Shuffle，Task 是否有足够分区和资源。很多性能问题，本质上都藏在这条链路里。

## 参考

- [Apache Spark Overview](https://spark.apache.org/docs/latest/cluster-overview.html)
- [Spark SQL, DataFrames and Datasets Guide](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- [Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html)

