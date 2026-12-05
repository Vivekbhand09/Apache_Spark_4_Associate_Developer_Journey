
<div align="center">

![Apache Spark](https://img.shields.io/badge/Apache_Spark-4.x-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-Development-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-Lakehouse-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-ACID-00ADD4?style=for-the-badge&logo=databricks&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Spark SQL](https://img.shields.io/badge/Spark_SQL-Analytics-025E8C?style=for-the-badge&logo=apachespark&logoColor=white)
![Structured Streaming](https://img.shields.io/badge/Structured_Streaming-Real_Time-8A2BE2?style=for-the-badge&logo=apachespark&logoColor=white)
![Spark Connect](https://img.shields.io/badge/Spark_Connect-Client_Server-4B8BBE?style=for-the-badge&logo=apachespark&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas_API-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Apache Arrow](https://img.shields.io/badge/Apache_Arrow-Vectorization-D22128?style=for-the-badge&logo=apache&logoColor=white)
![Parquet](https://img.shields.io/badge/Apache_Parquet-Columnar-50ABF1?style=for-the-badge&logo=apacheparquet&logoColor=white)
![Hadoop](https://img.shields.io/badge/Apache_Hadoop-Distributed_Storage-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black)
![GitHub](https://img.shields.io/badge/GitHub-Version_Control-181717?style=for-the-badge&logo=github&logoColor=white)

# Apache Spark 4 & Databricks
### Hands-on Learning & Engineering Portfolio

**Understanding distributed computing, developing scalable data pipelines, optimizing Spark workloads, and designing modern Lakehouse solutions.**

[Learning Journey](#-learning-journey) •
[Technical Skills](#-technical-skills-developed) •
[Engineering Concepts](#-engineering--architecture-understanding) •
[Hands-on Practice](#-hands-on-implementation) •
[Repository Structure](#-repository-structure)

</div>

---

## About This Repository

This repository documents my hands-on learning journey through the Udemy course **Databricks Certified Associate Developer for Apache Spark 4**, instructed by **Ansh Lamba**.

Rather than focusing only on API syntax, my objective was to understand how Apache Spark works internally, how distributed workloads are executed, how performance bottlenecks develop, and how to design efficient data processing solutions.

Throughout this journey, I studied the underlying concepts, implemented practical examples, explored execution plans, and experimented with different optimization techniques.

### My Engineering Approach

I focused on understanding four important dimensions:

- **Fundamentals:** Understanding distributed computing, Spark architecture, execution engines, and data processing internals.
- **Development:** Implementing data transformations, analytical operations, SQL queries, and streaming applications.
- **Optimization:** Identifying bottlenecks and improving execution through partitioning, join strategies, AQE, caching, and data layout.
- **Architecture:** Understanding design decisions, scalability, reliability, and trade-offs in distributed data systems.

This repository contains my personal notes, practical implementations, and code experiments from the learning process.

---

## Learning Journey

My learning progressed from distributed computing fundamentals to advanced Spark development and Lakehouse optimization.

```mermaid
flowchart TD
    A["01. Distributed Computing Fundamentals"]
    B["02. Apache Spark Architecture & Internals"]
    C["03. PySpark & Spark SQL Development"]
    D["04. Performance Engineering"]
    E["05. Structured Streaming"]
    F["06. Spark Connect & Modern APIs"]
    G["07. Delta Lake & Lakehouse Optimization"]

    A --> B --> C --> D --> E --> F --> G
```

---

## Technical Skills Developed

| Domain | Concepts & Technologies |
|---|---|
| Distributed Computing | Big Data, HDFS, MapReduce, YARN |
| Spark Architecture | Driver, Executors, DAG, Jobs, Stages, Tasks |
| PySpark Development | DataFrames, Transformations, Actions, UDFs |
| Spark SQL | SQL Analytics, CTEs, Window Functions, MERGE |
| Query Optimization | Catalyst Optimizer, Tungsten, Physical Plans |
| Join Optimization | Broadcast Hash, Sort-Merge, Shuffle Hash |
| Performance Engineering | AQE, Partitioning, Salting, Caching |
| Memory Management | Unified Memory, Spill, Garbage Collection |
| Streaming | Structured Streaming, Checkpointing, Watermarks |
| Modern Spark APIs | Spark Connect, Pandas API, Pandas UDFs |
| Lakehouse Engineering | Delta Lake, ACID, OPTIMIZE, VACUUM |
| Data Organization | Partitioning, Z-Ordering, Liquid Clustering |

---

# Learning & Implementation Breakdown

## 01. Big Data, Hadoop & Distributed Computing

**Objective:** Understand why distributed computing is necessary and how large-scale data processing systems operate.

**Concepts Covered**
- Big Data characteristics: Volume, Velocity, Variety, Veracity and Value.
- Structured, semi-structured and unstructured data.
- Vertical scaling vs horizontal scaling.
- Hadoop ecosystem: HDFS, MapReduce, YARN and Hadoop Common.
- NameNode, DataNode, block storage, replication and fault tolerance.
- MapReduce execution: Mapping, Combining, Partitioning, Shuffling, Sorting and Reducing.

**Practical Understanding**

Traced the Word Count implementation through the MapReduce execution lifecycle and compared its processing model with Apache Spark.

**Key Engineering Insight:** Understanding disk-based intermediate processing in MapReduce helps explain why Spark's DAG-based execution and in-memory capabilities are beneficial for iterative workloads.

---

## 02. Apache Spark Architecture & Internals

**Objective:** Understand how Spark applications are submitted, scheduled and executed across distributed resources.

**Concepts Covered**
- Driver, Cluster Manager, Worker Nodes and Executors.
- DAG Scheduler and Task Scheduler.
- SparkContext and SparkSession.
- RDD, DataFrame and Dataset abstractions.
- Catalyst Optimizer and Tungsten execution engine.
- Classic Spark architecture and Spark Connect.

**Practical Understanding**

Studied the lifecycle of a Spark application, from submission and resource allocation to task execution and result collection.

**Key Engineering Insight:** The Driver coordinates application execution, while Executors perform distributed computation and manage task-level processing.

---

## 03. Spark Execution Model & Core Components

**Objective:** Understand how Spark transforms application code into distributed execution plans.

**Concepts Covered**
- Transformations vs Actions.
- Lazy Evaluation and Lineage.
- Narrow vs Wide Dependencies.
- Shuffle operations and stage boundaries.
- Jobs, Stages and Tasks.
- Catalyst Optimizer: Analysis, Logical Optimization and Physical Planning.
- Code Generation and execution plans.

**Hands-on Implementation**
- Examined execution plans using `explain()`.
- Explored predicate pushdown and column pruning.
- Observed job and stage execution through Spark UI.
- Practised `spark-submit` and Spark configurations.
- Compared `repartition()` and `coalesce()`.

**Key Engineering Insight:** Understanding the physical execution plan is essential for identifying unnecessary shuffles, expensive operations and inefficient data processing patterns.

---

## 04. PySpark DataFrame Development

**Objective:** Develop practical skills for building scalable data transformation pipelines.

| Area | Implementation |
|---|---|
| Data Ingestion | CSV, JSON, Parquet, JDBC and explicit schemas |
| Data Quality | Null handling, deduplication and malformed records |
| Transformations | Select, Filter, WithColumn, Cast, Union and Sorting |
| Built-in Functions | String, Date, Array, Map and Conditional Functions |
| Aggregations | GroupBy, Pivot and Aggregate Functions |
| Joins | Inner, Left, Right, Full and other join operations |
| Analytics | Window Functions, Ranking, Lag, Lead and Cumulative Aggregations |
| Advanced Processing | Python UDFs, Pandas UDFs and UDTFs |
| Storage | Save Modes, Parquet and Delta Lake |
| Semi-structured Data | Nested JSON, VARIANT and Explode |
| Incremental Processing | Upserts, MERGE and Auto Loader |

**Key Engineering Insight:** Prefer native Spark functions whenever possible because they provide better opportunities for query optimization than Python UDFs.

---

## 05. Spark SQL & Advanced SQL Processing

**Objective:** Develop SQL-based analytical and data engineering capabilities within Spark.

**Concepts Covered**
- Temporary Views, Global Temporary Views and Permanent Tables.
- Managed vs External Tables.
- DDL and DML operations.
- CTEs and SQL scripting.
- Joins, Aggregations and Window Functions.
- Array, Struct and Map operations.
- GROUPING SETS.
- SQL UDFs and Parameter Markers.
- MERGE INTO and Partitioned Tables.
- JDBC, Cloud Storage and Kafka connectivity.

**Practical Understanding**

Implemented SQL queries and explored how Spark SQL and DataFrame operations use the same underlying optimization engine.

**Key Engineering Insight:** Strong Spark SQL knowledge helps develop readable analytical transformations while leveraging Spark's distributed execution capabilities.

---

## 06. Spark Join Strategies

**Objective:** Understand join execution strategies and select appropriate approaches based on data characteristics.

| Join Strategy | Execution Approach | Suitable Scenario |
|---|---|---|
| Broadcast Hash Join | Broadcasts the smaller dataset to executors | One side is relatively small |
| Sort-Merge Join | Shuffles and sorts both datasets before merging | Large datasets |
| Shuffle Hash Join | Shuffles both datasets and builds a hash table per partition | Smaller side fits in partition-level memory |

**Hands-on Implementation**
- Explored different join strategies.
- Applied broadcast and join hints.
- Examined join execution plans.
- Investigated null handling in join conditions.
- Observed execution behaviour through Spark UI.

**Key Engineering Insight:** Join optimization is not simply about selecting a join type. Dataset size, data distribution, memory availability and shuffle cost all influence the decision.

---

## 07. Spark Memory Management & Deployment

**Objective:** Understand resource utilization and troubleshoot memory-related execution failures.

**Concepts Covered**
- Executor Heap and Memory Overhead.
- Off-Heap and PySpark Memory.
- Unified Memory Management.
- Execution Memory vs Storage Memory.
- Memory Spill and Disk Spill.
- Driver and Executor Out-of-Memory errors.
- Client vs Cluster Deployment Modes.
- Executor sizing and resource allocation.

**Practical Understanding**

Studied executor memory calculations, memory allocation behaviour, spill scenarios and common causes of OOM failures.

**Key Engineering Insight:** Increasing cluster memory is not always the correct solution. Data skew, oversized partitions, unnecessary caching and excessive collection to the Driver must also be investigated.

---

## 08. Adaptive Query Execution (AQE)

**Objective:** Understand runtime query optimization using actual execution statistics.

**Concepts Covered**
- Runtime Statistics and Adaptive Query Plans.
- Shuffle Partition Coalescing.
- Skew Join Optimization.
- Sort-Merge to Broadcast Join Conversion.
- Initial vs Final Physical Plans.

**Hands-on Implementation**

Examined `AdaptiveSparkPlan` and studied how Spark can modify execution strategies using runtime information.

**Key Engineering Insight:** AQE improves execution efficiency by adapting query plans at runtime rather than relying exclusively on estimates made before execution.

---

## 09. Caching & Persistence

**Objective:** Understand how intermediate datasets can be reused efficiently.

**Concepts Covered**
- `cache()`, `persist()` and `unpersist()`.
- Storage Levels.
- Lazy Cache Materialization.
- Execution and Storage Memory Interaction.
- Spark Cache vs Databricks Disk Cache.

**Practical Understanding**

Explored caching behaviour, storage levels and the impact of reusing intermediate DataFrames.

**Key Engineering Insight:** Cache expensive datasets only when repeated operations justify the storage cost. Release cached resources when they are no longer required.

---

## 10. Partitioning & Partition Pruning

**Objective:** Understand how physical data organization reduces unnecessary data scanning.

**Concepts Covered**
- Data Partitioning.
- Static Partition Pruning.
- Dynamic Partition Pruning.
- Partition Metadata.
- MSCK REPAIR TABLE.
- Partition Cardinality and File Organization.

**Practical Understanding**

Created partitioned datasets and examined how filters reduce the number of partitions and files processed during query execution.

**Key Engineering Insight:** Partitioning should be driven by query access patterns and data cardinality. Excessive partitioning can introduce small-file problems and additional metadata overhead.

---

## 11. Data Skew, Salting & Shared Variables

**Objective:** Identify and address uneven workload distribution in distributed processing.

**Concepts Covered**
- Data Skew and Uneven Partition Distribution.
- Salting in Aggregations.
- Salting in Join Operations.
- Broadcast Variables.
- Accumulators.
- SQL Hints.
- DataFrame Observation using `observe()`.

**Practical Implementation**
- Applied two-stage salted aggregations.
- Explored salted join techniques.
- Studied broadcast variable usage.
- Investigated accumulator behaviour during task execution.
- Explored runtime metric collection.

**Key Engineering Insight:** A distributed workload can still perform poorly when a few partitions contain disproportionately large amounts of data. Skew mitigation helps distribute computational work more evenly.

---

## 12. Garbage Collection & Bucketing

**Objective:** Understand JVM memory behaviour and alternative data organization techniques.

**Concepts Covered**
- JVM Memory Generations.
- Garbage Collection Lifecycle.
- G1 Garbage Collector.
- GC Pauses and Performance Impact.
- Bucketed Tables.
- Bucketing for Join Optimization.

**Practical Understanding**

Studied GC-related performance issues and explored how bucketing can improve repeated joins under suitable execution conditions.

**Key Engineering Insight:** Garbage collection overhead and unnecessary object creation can affect executor performance. Bucketing can trade additional write-time organization for potential read-time benefits.

---

## 13. Structured Streaming

**Objective:** Understand continuous and incremental data processing using Spark's streaming engine.

**Concepts Covered**
- Unbounded Table Processing Model.
- Stateless vs Stateful Operations.
- Event Time vs Processing Time.
- Output Modes: Append, Update and Complete.
- Checkpointing and Fault Recovery.
- Streaming Triggers.
- Watermarks and Late-Arriving Data.
- Tumbling, Sliding and Session Windows.
- foreachBatch Processing.

**Hands-on Implementation**
- Configured streaming queries and checkpoints.
- Implemented custom processing using `foreachBatch`.
- Explored different trigger configurations.
- Implemented event-time window aggregations.
- Studied watermark-based late-data handling.
- Explored file-based streaming and source processing.

**Key Engineering Insight:** Reliable streaming requires careful consideration of checkpointing, state management, replayability, delivery guarantees and idempotent sink operations.

---

## 14. Spark Connect & Databricks Connect

**Objective:** Understand the client-server architecture introduced by Spark Connect.

**Concepts Covered**
- Spark Connect Architecture.
- Client-Server Communication.
- gRPC Protocol.
- Unresolved Logical Plans.
- Arrow-Based Result Transfer.
- Remote Spark Sessions.
- Databricks Connect.
- Differences between Classic Spark and Spark Connect.

**Practical Understanding**

Created Spark Connect sessions and explored remote Spark execution, including its integration with Databricks.

**Key Engineering Insight:** Separating the client from the Spark server provides a more flexible development architecture and reduces the need for direct access to Spark internals.

---

## 15. Pandas API on Spark & Pandas UDFs

**Objective:** Understand how pandas-based programming can be applied to distributed datasets.

**Concepts Covered**
- Pandas API on Spark.
- Pandas UDFs.
- Apache Arrow.
- Series-to-Series UDFs.
- Iterator-Based Pandas UDFs.
- Grouped Aggregation.
- `applyInPandas()`.
- `mapInPandas()`.

**Practical Understanding**

Implemented vectorized processing patterns and explored different Pandas UDF execution models.

**Key Engineering Insight:** Apache Arrow enables efficient columnar data transfer between JVM and Python processes. However, grouped operations such as `applyInPandas()` require careful memory management, particularly for large groups.

---

## 16. Delta Lake & Lakehouse Optimization

**Objective:** Understand reliable data storage, transaction management and physical data optimization.

**Concepts Covered**
- Delta Transaction Log.
- ACID Transactions.
- Time Travel.
- MERGE, UPDATE and DELETE.
- OPTIMIZE and File Compaction.
- Optimized Writes and Auto Compaction.
- VACUUM and File Retention.
- Data Skipping.
- Z-Ordering.
- Liquid Clustering.
- Deletion Vectors.
- Bloom Filter Indexes.
- Generated Columns.

**Practical Understanding**

Explored Delta Lake storage behaviour, incremental data modifications, file-level optimization and different data organization techniques.

**Key Engineering Insight:** Efficient Lakehouse design requires balancing ingestion patterns, query access patterns, file sizes, data layout and maintenance operations.

---

# Engineering & Architecture Understanding

Beyond learning individual Spark APIs, I focused on understanding the engineering decisions behind distributed data processing.

### 1. Execution & Performance

I developed an understanding of:
- How DataFrame operations become execution plans.
- How Catalyst optimizes logical and physical plans.
- Why wide transformations introduce shuffles.
- How partition distribution influences parallelism.
- How AQE changes execution decisions at runtime.

### 2. Resource & Workload Management

I studied:
- Executor memory utilization.
- CPU and memory allocation.
- Shuffle and spill behaviour.
- Data skew and task imbalance.
- Garbage collection overhead.
- Caching and resource management.

### 3. Distributed Data Architecture

I explored:
- Distributed storage and processing.
- Fault tolerance and recovery.
- Batch and streaming processing.
- Incremental data ingestion.
- Transactional data storage.
- Scalable data organization.

### 4. Optimization & Engineering Trade-offs

I focused on understanding when and why to use:

| Engineering Decision | Important Consideration |
|---|---|
| Broadcast vs Sort-Merge Join | Dataset size and shuffle overhead |
| Repartition vs Coalesce | Parallelism and data redistribution |
| Built-in Functions vs UDFs | Optimizer visibility and execution overhead |
| Cache vs Recompute | Reuse frequency and memory cost |
| Partitioning vs Liquid Clustering | Query patterns and data layout |
| AQE vs Manual Optimization | Runtime adaptation and workload characteristics |
| Append vs Update Streaming | Output semantics and downstream requirements |

---

# Hands-on Implementation

This repository is intended to be more than a collection of theoretical notes.

I am organizing my practical implementations alongside the corresponding concepts.

### Selected Implementation Patterns

**1. Handling Data Skew Using Salting**

```python
from pyspark.sql import functions as F

N = 16

facts = orders.withColumn(
    "salt",
    (F.rand() * N).cast("int")
)

dims = customers.withColumn(
    "salt",
    F.explode(
        F.sequence(F.lit(0), F.lit(N - 1))
    )
)

result = facts.join(
    dims,
    ["customer_id", "salt"]
).drop("salt")
```

**2. Incremental Processing Using Delta MERGE**

```python
from delta.tables import DeltaTable
from pyspark.sql import functions as F
from pyspark.sql.window import Window

def upsert(batch_df, batch_id):

    window = Window.partitionBy("order_id").orderBy(
        F.col("updated_at").desc()
    )

    latest = (
        batch_df
        .withColumn("rn", F.row_number().over(window))
        .filter("rn = 1")
        .drop("rn")
    )

    (
        DeltaTable.forName(
            batch_df.sparkSession,
            "silver.orders"
        )
        .alias("target")
        .merge(
            latest.alias("source"),
            "target.order_id = source.order_id"
        )
        .whenMatchedUpdateAll(
            condition="source.updated_at > target.updated_at"
        )
        .whenNotMatchedInsertAll()
        .execute()
    )
```

**3. Event-Time Window Processing**

```python
result = (
    events
    .withWatermark("event_time", "10 minutes")
    .groupBy(
        F.window("event_time", "10 minutes", "5 minutes"),
        "user_id"
    )
    .count()
)
```

These examples illustrate selected implementation patterns. Additional exercises and experiments are maintained in their respective section directories.

---

# Performance Troubleshooting & Optimization

An important part of my learning was understanding how to approach performance issues systematically.

| Observed Problem | Investigation & Optimization |
|---|---|
| One task takes significantly longer | Investigate data skew and partition distribution |
| Excessive shuffle volume | Filter early, reduce unnecessary columns and optimize joins |
| Frequent memory spill | Investigate partition sizes and memory pressure |
| Driver Out-of-Memory | Review collect operations and oversized results |
| Slow data scans | Examine partition pruning and data skipping |
| Too many small files | Explore OPTIMIZE and optimized writes |
| High GC overhead | Investigate object creation, caching and executor sizing |
| Inefficient joins | Examine physical plans and join strategies |

**My approach:** Understand the execution plan first, identify the actual bottleneck, evaluate the available optimization techniques, and validate the improvement through execution metrics.

---

# Technology Stack

| Technology | Purpose |
|---|---|
| Apache Spark 4 | Distributed Data Processing |
| PySpark | Data Engineering and Transformations |
| Spark SQL | Analytical Query Processing |
| Databricks | Distributed Data Engineering Platform |
| Delta Lake | Transactional Lakehouse Storage |
| Apache Hadoop | Distributed Storage and Processing Fundamentals |
| Apache Arrow | Columnar Data Interchange |
| Pandas | Data Manipulation and Vectorized Processing |
| Parquet | Columnar Data Storage |
| Python | Programming and Implementation |
| Git & GitHub | Version Control and Code Management |

---

# Learning Outcomes

After completing this learning journey, I have developed practical and conceptual understanding of:

- Distributed computing fundamentals and Hadoop architecture.
- Apache Spark's internal architecture and execution lifecycle.
- PySpark DataFrame development and Spark SQL.
- Logical and physical query execution plans.
- Distributed joins and shuffle optimization.
- Memory management and resource utilization.
- Adaptive Query Execution and performance tuning.
- Data skew handling and partition optimization.
- Structured Streaming and incremental processing.
- Spark Connect and modern Spark APIs.
- Pandas UDFs and Arrow-based processing.
- Delta Lake transactions and Lakehouse optimization.

Most importantly, I have developed an engineering-oriented approach to understanding **how distributed workloads execute, where performance bottlenecks originate, and which optimization techniques are appropriate for different workloads.**


---

<div align="center">

### Built with curiosity. Strengthened through practice. Driven by engineering.

**Vivek Bhand**

[![GitHub](https://img.shields.io/badge/GitHub-Vivekbhand09-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vivekbhand09)

⭐ If you find this repository useful, consider giving it a star.

</div>
