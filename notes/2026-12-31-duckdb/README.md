## 一句话定位

这篇要学的是「一个不依赖服务端、跑在宿主进程里的分析型数据库，如何把列存压缩、并行调度、MVCC 与向量化执行咬合到同一套尺寸与所有权契约上」。DuckDB 不是把 PostgreSQL 塞进一个库文件：它把 2048 行 `DataChunk` 定为全系统的流通货币，让字典/常量向量把磁盘压缩态一路带进执行算子，再用行组作为并行、zonemap 与事务元数据的共同粒度。这些决策互相约束、互相成就，是一套能整体迁移到任何「单机高吞吐列式计算引擎」的范式。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | DuckDB（`duckdb/duckdb`），进程内嵌入式分析型数据库（OLAP），支持 C/C++/Python/Java 等多语言 API 与扩展体系 |
| Star / 语言 / 许可证 | 44,682 stars（2026-12-31 现场核实 `gh api repos/duckdb/duckdb`）、C++、MIT |
| 起源 / 维护 | 2018 年 6 月由 CWI 数据库组发起（Hannes Mühleisen 与 Mark Raasveldt），DuckDB Foundation 维护，主线 `main` 日更活跃 |
| 解决的痛点 | 在单个进程内对 TB 级列式数据做交互式 SQL 分析，免去独立数据库服务、网络序列化与 ETL 到专用数仓的成本 |
| 核心子系统 | `parser`（PEG 编译语法）、`planner`/`optimizer`、`execution`（推式物理算子）、`parallel`（Pipeline/Event/TaskScheduler）、`storage`（RowGroup/ColumnSegment/BufferPool/WAL）、`transaction`（UndoBuffer/LocalStorage） |
| 一手材料 | `AGENTS.md`、`src/README.md`、`https://duckdb.org/docs/2.0/internals/{overview,vector,storage}`、SIGMOD 2019 Demo 论文（见 `CITATION.cff`） |

## 它面对的核心难题

嵌入式分析型数据库同时被三个互相打架的约束夹住，任何单一维度的最优解都会破坏另两个维度。

1. **没有网络、没有独立服务进程，但必须吃掉多核**。数据就在本地文件甚至内存里，瓶颈迅速从 I/O 落到 CPU 函数调用与缓存未命中；经典 Volcano 逐行 `Next()` 会把每行的虚函数与分支成本放大成主导开销。可并行性又不能只靠「开 N 个线程扫表」实现，因为 Hash Join、聚合、排序的 Sink 与 Source 之间有严格的数据依赖与Finished阶段边界。
2. **列存压缩率与执行速度不能二选一**。分析查询往往只扫几列，列段压缩收益巨大；但如果扫描端必须先通用解压成扁平数组，压缩带来的 I/O 节省就会被 CPU 解压成本吃掉。更麻烦的是算子之间还要传递数据：为 `FLAT / CONSTANT / DICTIONARY / SEQUENCE` 四种物理表示两两组合写特化函数会引发组合爆炸。
3. **OLAP 也开始有真实的事务写入**。纯 append 可以把存储做得极简，但 `UPDATE`、点删、批量 `INSERT ... SELECT` 和长读事务并存时，既要快照隔离，又不能让大批量写入逐行锁主表、把分析型吞吐打回 OLTP 水平；进程内数据库还得与宿主共享地址空间，内存上限不能有失控风险。

由此得到一条贯穿全库的主线：**先固定一个能被编译期校验的数据块尺寸与所有权词汇表，再让执行、存储、事务、调度都在这个共同粒度上交换「带压缩语义的引用」而不是拷贝**。这与 Redis 用单线程事件循环消除锁、Prometheus 用时间块与不可变段消除更新的思路都不同——DuckDB 保留了完整的随机更新能力，代价是必须在 MVCC 与缓冲管理上付出更精细的工程。

## 整体架构

```mermaid
flowchart TB
  SQL[SQL 字符串] --> PEG[Parser: PEG 编译语法 + Packrat/Arena + 扩展接管]
  PEG --> Binder[Planner/Binder: 解析 Catalog 与类型生成 Bound 节点]
  Binder --> Opt[Optimizer: 规则/代价优化 + LogicalPlanVerifier]
  Opt --> CBR[ColumnBindingResolver: ColumnBinding → DataChunk 下标]
  CBR --> PPG[PhysicalPlanGenerator: PhysicalOperator 树]
  PPG --> MP[MetaPipeline / Pipeline / Event 依赖图]
  MP --> TS[TaskScheduler: 每 Producer 独立 MPSC 队列 + 公平轮转]
  TS --> PE[PipelineExecutor: 推式 ExecutePushInternal]
  PE --> OP[Vector / DataChunk: 2048 行, 多表示 + SelectionVector + ValidityMask]
  OP --> SINK[PhysicalSink: HashAgg / HashJoin / ResultCollector]

  subgraph STORAGE[存储与事务]
    RG[RowGroup: 122880 行 = 60 个 Vector]
    CS[ColumnData → ColumnSegment + CompressionFunction + Zonemap]
    LS[LocalStorage: 事务私有 RowGroupCollection + 本地索引]
    UB[UndoBuffer: 旧版本条目 + CommitState]
    BP[BufferPool: 三级淘汰队列 + 惰性死节点]
    WAL[WriteAheadLog + CheckpointManager]
  end

  PE <-->|Scan / Filter 下推 zonemap| RG
  RG --> CS
  CS <-->|Pin / Unload| BP
  SINK -->|Append / Delete / Update| LS
  LS -->|Commit: 整块 Merge 或逐行 Flush| UB
  UB --> WAL
  BP <--> UB
```

控制流与数据流是分开的：`Executor::ScheduleEventsInternal`（`src/parallel/executor.cpp:98`）在编译物理计划时先构建带依赖的 Event/Pipeline 调度图并做环检测（`schedule->HasCycle`，`:107`），运行时 `TaskScheduler` 只负责把 `PipelineTask` 派发给工作线程；真正的数据则以 `DataChunk` 为单位，由 `PipelineExecutor::ExecutePushInternal` 从 Source 取出后**推**过中间算子直到 Sink（`src/parallel/pipeline_executor.cpp:333-440,575`）。

## 架构设计思想

### 1. 推式向量流水线 + 事件依赖图：把并行性在计划期编译出来

**它是什么**：执行层把物理算子树切成若干 `Pipeline`（每段以 Source 起、以 Sink 止），由 `MetaPipeline` 组织父子与数据依赖，编译成带 `INITIALIZE / EXECUTE / PREPARE_FINISH / FINISH / COMPLETE` 阶段的 `Event` 调度图；单个 `PipelineExecutor` 一次从 Source 拉一个 `DataChunk`，穿过所有中间算子推给 Sink，遇到阻塞就把当前 chunk 与算子状态原样保留、返回 `TASK_BLOCKED` 让出线程。

**为什么这么设计**：拉模型（Volcano）每次 `Next()` 只产一行，虚调用与分支成本在列存上被放大；而单纯「多线程并行扫表」无法表达 Hash Join 构建侧必须先完成、聚合 Finalize 必须等所有局部 Sink 结束这类全局屏障。把依赖显式编成 Event 图后，调度器可以把「可并行的扫描切片」与「必须串行的 finalize」区分开，且阻塞不再等于占死线程：`PipelineExecutor::Execute` 用 `ExecutionBudget` 限制单次任务的 chunk 数，返回 `TASK_NOT_FINISHED` 后由 `TaskScheduler::ProcessTask` 直接重新入队（`:176-180`），返回 `TASK_BLOCKED` 则 `Deschedule()`（`:181-183`）。代价是执行器状态机显著复杂——同一份 `source_chunk` 在 `HAVE_MORE_OUTPUT`、`remaining_sink_chunk`、`pending_batch_advance_state` 等状态下必须精确恢复（`src/parallel/pipeline_executor.cpp:338-437`）。

**代码锚点**：`src/include/duckdb/common/vector_size.hpp:16-20`（`STANDARD_VECTOR_SIZE = 2048`）；`src/include/duckdb/common/types/data_chunk.hpp:44`（`DataChunk`）；`src/include/duckdb/execution/physical_operator.hpp:40,66-71`（`PipelineSourceConsumption`、全局/局部状态与 `op.lock`）；`src/parallel/meta_pipeline.cpp:93`（`MetaPipeline::Build`）；`src/parallel/executor.cpp:98-119`（`ScheduleEventsInternal` 与环检测）；`src/parallel/pipeline_executor.cpp:333-440`（`PipelineExecutor::Execute`）；`src/parallel/task_scheduler.cpp:154-186`（`ProcessTask` 的续跑/阻塞分流）。

**可迁移场景**：自研查询引擎、ETL 管线、批处理 DAG 执行器。只要算子间存在「构建/探测」或「局部聚合/全局合并」相位，就不要用裸线程池加隐式屏障，而应把依赖关系在计划期构造成可检测环的显式图，并给每个任务一个可切分的执行预算。

### 2. 压缩态贯穿执行：多表示 Vector 配 UnifiedVectorFormat 统一视图

**它是什么**：`Vector` 不是单纯的连续数组，而是可处于 `FLAT / CONSTANT / DICTIONARY / SEQUENCE` 等多种物理表示的列向量，底层由 `VectorBuffer` 持有数据、由 `SelectionVector` 持有行选择映射、由 `ValidityMask` 持有 NULL 位图；存储层解压字典/常量压缩列段时直接产出 `DICTIONARY`/`CONSTANT` 向量，执行算子可在不解压的情况下继续处理；只有遇到需要类型擦除或通用实现的路径才调用 `ToUnifiedFormat` 生成一次性统一视图。

**为什么这么设计**：如果执行层只认扁平数组，磁盘上的轻量压缩在扫描瞬间就全变成 memcpy + 解压，压缩的 I/O 收益被 CPU 吃掉；反过来，若要求每个标量函数为四种表示的每一种组合写特化版本，函数数量会组合爆炸。官方 `docs/2.0/internals/vector` 把这笔账讲得很直白："writing specialized code for every combination of vector types for every function is unfeasible due to the combinatorial explosion of possibilities"，于是以 `UnifiedVectorFormat` 作为「所有 Vector 都能转换过去的通用视图」兜底。`AGENTS.md:332-334` 进一步划出边界：逐元素标量函数继续走 `UnaryExecutor`/`BinaryExecutor`，只有编译期未知 C++ 类型的哈希表、排序、行布局与存储才用 `ToUnifiedFormat`。`Vector::Flatten()` 的语义也被刻意定义为「只改物理表示、不改逻辑内容」，因此常量向量也能安全 Flatten（`src/include/duckdb/common/types/vector.hpp:112-115`）。

**代码锚点**：`docs/2.0/internals/vector`（Flat/Constant/Dictionary/Sequence 与统一视图的设计说明）；`src/include/duckdb/common/types/vector.hpp:35,82-95,112-120`（`Slice`、`Dictionary`、`Flatten`、`ToUnifiedFormat`）；`src/include/duckdb/common/types/vector_buffer.hpp:32`（`VectorBufferType`）；`src/include/duckdb/common/types/selection_vector.hpp:39,101` 与 `validity_mask.hpp:68`；`src/common/vector/unified_vector_format.cpp:7-31`（移动构造/赋值时对 `owned_sel` 自指的特殊修正）；`src/include/duckdb/storage/table/column_segment.hpp:59-70`（`Scan`/`Select`/`Filter` 直接输出向量）。

**可迁移场景**：列式计算引擎、向量化 OLAP、Arrow-like 内存格式设计。核心可搬走的不是具体枚举，而是「让多种物理表示共享一个逻辑契约 + 一个惰性物化的通用视图」这条解耦手法，可避免为每个新编码重写全部算子。

### 3. 行组 × 列段 × 逐段选择轻量压缩：用统计信息换扫描带宽

**它是什么**：表数据先水平切成行组（`DEFAULT_ROW_GROUP_SIZE = 122880` 行，恰好 60 个 `STANDARD_VECTOR_SIZE`），每个行组内再按列拆成 `ColumnData`，列内由一串 `ColumnSegment` 组成，每段持有一个 `CompressionFunction` 策略对象与 `BaseStatistics`；扫描时先按行组/段的 zonemap 跳过不满足谓词的单位，再按该段选定的 codec 解码。

**为什么这么设计**：并行任务切分、谓词裁剪、事务可见性元数据都需要一个「不太大也不太小」的水平单位——行太大则并行度与裁剪粒度不足，行太小则元数据膨胀。`122880 / 2048 = 60` 让一个行组天然是整数个向量，扫描循环无需跨向量边界处理残块；块大小 `262144 - 8` 字节把 8 字节校验头留在磁盘块外的数据区之外。更关键的是**压缩选择下沉到段粒度**：官方存储文档列出的 Constant、RLE、Bit Packing、FOR、Dictionary、FSST、ALP、Chimp、Patas、Zstd 中，前几种是「轻量压缩」，解码产物可以直接是常量/字典向量或SIMD友好的位运算，而不会像通用 Zstd 那样必须先整块解压；`ColumnSegment` 把 `CompressionFunction &function` 保存在段对象里（`src/include/duckdb/storage/table/column_segment.hpp:38-42`），使同一列的不同段可以因数据分布不同而选不同 codec。官方给出的经验是 100GB 未压缩 CSV 落盘约 25GB，而 100GB Parquet 再入库约 120GB——说明列段重压缩而非原样透传 Parquet 编码是有收益取舍的。

**代码锚点**：`src/include/duckdb/storage/storage_info.hpp:23,30,50-65,194,403-411`（`DEFAULT_ROW_GROUP_SIZE`、`DEFAULT_BLOCK_ALLOC_SIZE`、`DEFAULT_BLOCK_SIZE`、默认存储版本 `V2_0_0`、以及 `#error` 编译期整除/2 的幂校验）；`src/include/duckdb/storage/table/row_group.hpp:164,205-210`（`columns`、`CheckZonemap`、`CheckZonemapSegments`）；`src/include/duckdb/storage/table/column_data.hpp:88-94`（`CheckZonemap` 用 `checked_end` 告知扫描可跳到的行）；`src/include/duckdb/storage/table/column_segment.hpp:35-53,59-70`；`https://duckdb.org/docs/2.0/internals/storage`（压缩算法清单、行组与前向/后向兼容策略）。

**可迁移场景**：任何需要「扫描快 + 存储省 + 可裁剪」的分析存储。把压缩算法接口做成段级策略对象而非表级配置，并给每段附带 min/max zonemap，可以在不改动查询算子的前提下逐步引入新 codec；行组大小应显式约束为执行向量大小的整数倍，并在编译期断言。

### 4. 事务本地列存 + UndoBuffer：批量写整块合并，随机改走旧版本链

**它是什么**：写事务不直接改主表列段，而是在 `LocalStorage` 里维护每表私有的 `LocalTableStorage`（一套本地 `RowGroupCollection` 与本地 append/delete 索引），读时由 `DataTable` 把主表与本地增量合并成统一视图；`UPDATE`/`DELETE` 的旧版本写入 `UndoBuffer`，由 `CommitState::CommitEntry` 在提交时刻按 `UndoFlags` 分类生效；提交时 `LocalStorage::Flush` 对「整行组批量追加且无删除」走直接 `MergeStorage` 快路径，其余情况回滚已落盘的乐观块后逐行 `AppendToTable`。

**为什么这么设计**：分析负载里 `COPY`/`INSERT ... SELECT` 往往一次写入几十万到上亿行，若逐行插入主表并维护全局索引，锁持有时间与写放大都无法接受。私有本地列存让写入在无锁的线程局部结构中完成，提交时如果是 bulk append 就把整个行组集合所有权移交主表（`table.MergeStorage`，`src/storage/local_storage.cpp:806-820`）；若因为随后又删了行而不再符合 bulk 条件，就先 `storage.Rollback()` 把乐观写入的块撤销再逐行合并（`:821-834`）。对读侧，MVCC 不靠锁读，而是用 `UndoBuffer` 保存旧元组版本供早于提交时刻的事务回溯；`FlushBulkAppendBlocksAndSync`（`:861-877`）甚至刻意把 `FileSync()` 提到提交锁之前，避免持锁做磁盘同步。

**代码锚点**：`src/storage/local_storage.cpp:786-877,879-908`（`Flush` 双路径、提交锁外 `FileSync`、`Commit`/`Rollback`）；`src/include/duckdb/transaction/undo_buffer.hpp:35-38,51-66`（旧版本与可恢复清理）；`src/transaction/undo_buffer.cpp:22-39,42-97`；`src/transaction/commit_state.cpp:160-180,311,397-425`（`CommitEntry` 分派、`VerifyTableNotModified`、按 `UndoFlags` 提交）；`src/transaction/transaction_context.cpp:117-170`（共享事务最后离开者决定最终 Commit）。

**可迁移场景**：需要兼顾大批量导入与并发快照读的单机分析引擎、列式数据湖本地缓存。核心是把「事务私有缓冲」与「提交时按形态选择快路径」写进架构，而不是把写入路径一律退化成逐行加锁；同时把 `fsync` 等高延迟动作移出全局提交锁。

### 5. 按淘汰代价分层的缓冲池与惰性死节点回收

**它是什么**：`BufferPool` 把可淘汰缓冲按 `FileBufferType` 映射到三级队列——`BLOCK`/`EXTERNAL_FILE` 最便宜（直接释放）、`MANAGED_BUFFER` 次之（需要写回存储）、`TINY_BUFFER` 最后（最后手段），淘汰时按队列顺序逐级尝试；队列节点只持 `weak_ptr<BlockMemory>` 加一个淘汰序列号，块被重新 pin 时不从链表摘除，而是靠 `IsDeadNode` 惰性判定后由 `Purge()` 清理。

**为什么这么设计**：进程内数据库与宿主共享内存，没有独立守护进程可以无限膨胀，因此必须有硬上限与明确优先级。分级依据不是 LRU 时间而是「回收这个块要付多少代价」，避免为腾出少量空间被迫写回昂贵的小缓冲。更精妙的是惰性死节点：`BufferEvictionNode` 的 `handle_sequence_number` 与块当前 `GetEvictionSequenceNumber()` 不一致即视为失效（`src/storage/buffer/buffer_pool.cpp:49-61`），从而把 pin/unpin 热路径从「持锁双向链表摘除」简化成「无锁队列追加 + 后台 purge」，并在重入淘汰队列时先 `IncrementDeadNodes()` 再推进序列号，规避并发 purge 的计数竞态（`:334-341`）。`EvictBlocksInternal` 先用 `TempBufferPoolReservation r(tag, *this, extra_memory)` 占住即将腾出的额度（`:460`），且当待分配大小恰好等于某个可卸载块大小时直接 `UnloadAndTakeBlock` 复用其内存（`:473-478`），避免先释放再申请的抖动。

**代码锚点**：`src/storage/buffer/buffer_pool.cpp:17-29`（三级代价映射）、`:44-61`（`BufferEvictionNode::IsDeadNode`）、`:319-371`（`AddToEvictionQueue` 与顺序号竞态注释）、`:433-503`（`FlushForAllocation`、`EvictBlocks`、`EvictBlocksInternal`）；`src/include/duckdb/storage/buffer/buffer_pool.hpp`。

**可迁移场景**：嵌入式引擎、本地缓存库、任何需要内存硬上限的 C++/Rust 长驻进程。把淘汰优先级定义成「回收代价」而非单纯访问时间，并用序号 + 弱引用做无锁惰性失效，可以大幅降低缓存热路径的锁竞争。

## 代码设计思想

### 1. 编译期尺寸不变量：用 `#error` 把跨模块假设钉死

`STANDARD_VECTOR_SIZE` 默认 2048 但允许编译期覆盖，紧接着用位运算断言它必须是 2 的幂（`src/include/duckdb/common/vector_size.hpp:16-25`）；`storage_info.hpp:403-411` 再断言 `DEFAULT_ROW_GROUP_SIZE % STANDARD_VECTOR_SIZE == 0`、行组至少容纳一个向量、默认块分配大小是 2 的幂。这些约束跨越执行层与存储层，若只靠注释或运行时 `D_ASSERT`，配置一旦改动就会在深层扫描循环里以难以定位的内存错误暴露。**迁移**：凡是「A 的大小必须是 B 的整数倍」这类跨模块契约，优先写成编译期断言，让错误在构建时、以最近的调用点报出来。

### 2. 用所有权词汇表替代裸指针，用 `NoDestructor<T>` 约束静态生命周期

`AGENTS.md:282-293` 明确规定 `unique_ptr<T>` 表独占、`shared_ptr<T>` 仅在必要时使用、`optional_ptr<T>` 表可空借用、`reference<T>` 表非空借用、禁止裸指针；并用 clang `-Wexit-time-destructors -Wglobal-constructors`（`-DSTATIC_LIFETIME_WARNINGS=1`）在 CI 里强制第一方代码不依赖退出期析构。`optional_ptr<T, SAFE = true>` 在 `operator*`/`operator->` 上调用 `CheckValid()`（`src/include/duckdb/common/optional_ptr.hpp:17-57`），把「可空但不检查」升级为可配置断言；`NoDestructor<T>` 用 `alignas(T) char storage[sizeof(T)]` 加 placement-new 提供内联存储、不分配也不运行析构（`src/include/duckdb/common/no_destructor.hpp:18-31,55-57`），注释直接点明原因：进程退出时其他线程可能还在用这个静态对象。**迁移**：在大型 C++ 项目里，把「谁拥有、谁借用、能否为空」编码进类型并配编译期告警，比在代码评审里反复提醒裸指针有效得多。

### 3. 向量读写的 RAII 契约：一次物化统一视图、析构检查行数

新 Vector API 要求读取用 `vec.Values<T>()`（内部构造 `VectorIterator<T>`，构造时一次性 `ToUnifiedFormat(format)` 并缓存 `data` 指针，`ValueEntry` 预存 `sel_index`，`GetValue()` 带 `D_ASSERT(IsValid())`，`src/include/duckdb/common/vector/vector_iterator.hpp:53-89,596-601`），而不是每轮手写 `ToUnifiedFormat + sel + validity` 下标；写入用 `FlatVector::Writer<T>`，析构函数断言 `Exception::UncaughtException() || current_idx == count`，若确实要少写必须显式 `Truncate()`（`src/include/duckdb/common/vector/vector_writer.hpp:30-77`）。`AGENTS.md:305-418` 直接把旧循环标为 deprecated，并解释迭代器对 `STRUCT`/`LIST`/`VARIANT` 的递归特化如何省去手写 child/offset 算术。**迁移**：批量数据处理 API 应把「行数一致」「有效性先行」做成 RAII 对象的构造/析构不变量，让漏写、越界在调试构建里自动炸出来，而不是留下静默错误数据。

### 4. 并行度协商与公平轮转配额：能力由链路最弱环节决定

`Pipeline::TryGetMaxThreads`（`src/parallel/pipeline.cpp:170-209`）先检查 Source、全部中间算子与 Sink 是否支持并行，再逐层取 `MinValue`：Source 状态上限、每个算子 `op_state->MaxThreads(max_threads)`、调度器活跃线程数、Sink `sink_state->MaxThreads(max_threads)`——任一环节不支持就整段退化为单任务（ScheduleSequentialTask）。队列侧 `TaskQueueTraits` 把 vendored moodycamel 的 `EXPLICIT_CONSUMER_CONSUMPTION_QUOTA_BEFORE_ROTATE` 从默认 256 压到 16（`src/parallel/task_scheduler_queue.cpp:20-24`），让消费者更快轮换到下一个 Producer，避免一条查询或一条 Pipeline 的任务饿死其他 Producer。`TaskScheduler::WorkerTask`（`src/parallel/task_scheduler.cpp:125-139`）把「已取出但可能尚未执行/已被执行」的状态保存在线程栈上，注释写明其目的：即便簿记抛异常也不丢任务、不重复执行，`ProcessTask` 因此可幂等续跑（`:154-186`）。**迁移**：并行度不要拍一个全局线程数，而要沿算子链协商最小可并行度；多租户/多查询共享队列时，显式降低轮转配额换公平性。

### 5. 可恢复的线性 Undo 日志与双向迭代

`UndoBuffer::CreateEntry` 在由 `BufferManager` 管理的块中按对齐长度分配，写入 `[UndoFlags][uint32 payload_len][payload]` 头部，`UNDO_ENTRY_HEADER_SIZE = sizeof(UndoFlags) + sizeof(uint32_t)`（`src/transaction/undo_buffer.cpp:22-39`）；`IterateEntries` 从 tail 向 head 按插入序正向扫，供 Commit 与 WAL 写出使用（`:42-61`）；`ReverseIterateEntries` 从最新已提交条目反向扫，供 `Rollback()` 逆序撤销（`:64-97`）。`UndoBuffer` 还保存 `cleaned_up_entries` 计数（`src/include/duckdb/transaction/undo_buffer.hpp:74-75`），让中途抛异常的清理可以断点续跑；`UndoBuffer::IteratorState` 把当前 `BufferHandle` 与指针位置显式暴露出来，使 `Commit`/`RevertCommit` 能从任意断点继续。**迁移**：凡是需要「正向应用、反向撤销、中途可恢复」的日志式状态机，把条目长度内嵌进条目自身、并把迭代游标做成可传递的状态对象，比依赖隐式全局位置更可靠。

### 6. PEG 编译语法 + Packrat/Arena 解析与扩展接管

`src/parser/parser.cpp:114-160` 的 `Parser::ParseQuery` 先走可选 `parser_override` 扩展，再用编译好的 PEG 语法 `GetGrammar().GetTokenizer()` 分词并逐个剥离 `TopLevelStatement`；`ParseTopLevelStatement`（`:222-251`）在 PEG 匹配失败或转换抛错时回退给 `parse_function` 扩展，且只有当扩展也无法接管时才调用 `PEGSyntaxError::Create` 组合详细报错——注释点明「详细报错要重新解析语句，所以只在错误最终确定后才做」（`:249`）。`Parser::IsComplete`（`:305-331`）使用独立的 `ParseResultAllocator` 与 `ParserPackratCache` Arena，解析失败位置落在 `END_OF_INPUT` 时判定为「输入未完、还需要更多 token」而非语法错。扩展语法的规则本身由 `PEGExpressionParser::ParseChoice()` 等递归下降解析（`src/parser/peg/peg_parser.cpp:12-42`）。**迁移**：做 DSL 或 SQL 方言时，把语法预编译、记忆化缓存和错误细化合成分阶段执行，并把「扩展接管」设计成解析主循环的显式回退点，而不是事后字符串替换。

## 精华提炼

1. 先固定一个能被编译期断言校验的数据块尺寸，再让执行、存储与事务在同一粒度上交换引用，而不是各自切块。
2. 让磁盘压缩态以多种向量表示贯穿执行算子，只用一个惰性物化的统一视图兜住通用路径，避开函数特化的组合爆炸。
3. 把水平行组大小设为执行向量大小的整数倍，垂直列段按数据分布逐段选轻量压缩算法，并给每段配 zonemap 换取扫描跳过。
4. 用「依赖关系在计划期编译成带环检测的 Event 图 + 执行期可切分预算与阻塞让出」替代隐式线程池屏障。
5. 大批量写进事务私有列存、提交时按形态选择整块合并或逐行回退，把 `fsync` 移出提交锁；随机更新走旧版本 Undo 链保快照隔离。
6. 缓冲池淘汰按「回收代价」分层而非只看 LRU，配合弱引用 + 序列号实现热路径无锁的惰性死节点清理。
7. 把所有权与可空性编码进类型词汇表，用编译期告警禁止依赖退出期析构的静态对象。
8. 把「行数写满」「有效性先行」「并行度协商」做成 RAII 与接口层不变量，让错误在调试构建里尽早暴露。

## 边界与代价

- **前向兼容是尽力而为，且 2.0 文件格式与旧版不互通**。官方 `docs/2.0/internals/storage` 明确写：DuckDB 保证新版本读旧版本文件的后向兼容，但前向兼容只是 best effort；2.0 起新文件默认使用 v2.0.0 格式（版本号 69，主头写 999，`src/include/duckdb/storage/storage_info.hpp:194`），2.0 之前版本无法直接打开，需旧版 `EXPORT DATABASE` 再新版 `IMPORT DATABASE` 或 `COPY FROM DATABASE`。把 `.duckdb` 文件交给不同版本客户端时必须显式指定 `STORAGE_VERSION`。
- **内存数据库默认不压缩**。`docs/2.0/internals/storage` 写明压缩默认只作用于持久化数据库，纯 `:memory:` 实例要显式 `ATTACH ... (COMPRESS)` 才启用；因此「DuckDB 列存省内存」在纯内存模式下不成立，段级压缩收益要与 CPU 解码成本一起衡量。
- **进程内意味着与宿主共命运**。数据库与宿主共享地址空间和进程：宿主崩溃、OOM killer 或直接或间接的 `exit()` 都会跳过正常收尾；`AGENTS.md:288-293` 的静态生命周期纪律与 `TaskScheduler::ExecuteForever` 中 `INITIAL_FLUSH_WAIT = 500000`、`MAX_TASK_RETRIES = 1000` 的 OOM 重试逻辑（`src/parallel/task_scheduler.cpp:209-211,231-233`），本质都是在补「嵌入式进程没有独立守护进程兜底」这笔账。
- **强并发写的主表修改仍是串行化点**。`CommitState::VerifyTableNotModified`（`src/transaction/commit_state.cpp:397-424` 多处调用）会在提交时检查是否有其他事务已修改同一张表；`LocalStorage::Flush` 通过 `table.AppendLock` 持锁合并（`:802`），若中途失败还会 `table.db.Invalidate(...)` 作废整个数据库（`:845-850`）。这套乐观并发适合分析型批量写与少量并发事务，不是高并发 OLTP 的替代品。
- **执行器状态机复杂度高，且中断并非处处可达**。`AGENTS.md:59-75` 提醒 `max_execution_time` 只在 `ClientContext::InterruptCheck()`/`FastInterruptCheck()` 检查点生效，规划阶段或一段不可中断的长执行不会被精确截断；`PipelineExecutor::Execute` 里 `pending_batch_advance_state`、`remaining_sink_chunk`、`in_process_operators` 等多状态并存（`:338-437`），扩展新算子时必须严格维持这些恢复不变量。
- **仓库自带文档存在滞后**。`src/README.md:3-4` 仍称解析器使用 PostgreSQL 的 `libpg_query`，但当前 `main` 的 `src/parser/parser.cpp:2,145,226-232` 已切换到 `compiled_grammar` 的 PEG 解析器 + Packrat 缓存，与 `AGENTS.md:144,168-175` 一致；以源码实体为准，不能拿 `src/README.md` 当一手架构结论。

## 关联阅读

- [etcd：MVCC Revision 统一事务边界与 WAL/批量提交](../2026-12-22-etcd/README.md)——同为持久化存储且都提供 MVCC 与 WAL，etcd 用全局单调 `(Main,Sub)` Revision 加内存 B-tree 索引支撑任意键的随机更新与历史读，写事务靠 bbolt 批量提交；DuckDB 放弃按单键任意更新的索引结构，把数据切成列式行组、写操作进事务私有 `LocalStorage` 并在提交时整块合并，随机更新靠 `UndoBuffer` 旧版本链。etcd 的一致性边界由 Raft 与 consistent index 钉死，DuckDB 是单机事务，无需共识层。
- [Prometheus：追加写分块、WAL 检查点与读写隔离](../2026-12-30-prometheus/README.md)——两者都靠「大块顺序写 + zonemap/统计跳过」换扫描吞吐，但 Prometheus 的时间块几乎不可变、用 `StaleNaN` 表达序列消失，从而免掉原地更新；DuckDB 的行组允许 `UPDATE`/`DELETE`，因此必须多付一层 `UndoBuffer` 与 `RowVersionManager`。Prometheus 以 AppendID 水位线隔离读写，DuckDB 以事务本地列存加提交时表级校验。
- [Redis：单线程事件循环与表示编码分离](../2026-12-10-redis/README.md)——Redis 用单线程事件循环消除全部数据竞争，用 SDS/intset/ziplist 做「同一逻辑结构的多种内存表示」以榨干内存；DuckDB 的 `Vector` 多表示与 `DataChunk` 引用语义是同一思想在向量化列式计算中的延伸，但 DuckDB 面向多核并行扫描，因此不得不用 `Pipeline`/`TaskScheduler` 与 `BufferPool` 显式管理并发与内存上限，不能享受单线程免锁的简化。
- [Apache Flink：带内 CheckpointBarrier 与 TaskMailbox](../2026-12-24-flink/README.md)——两者都把「推式数据流 + 显式屏障/阶段」贯彻到执行层，Flink 用 barrier 对齐在分布式算子间做全局一致性快照、用 TaskMailbox 单线程化热路径；DuckDB 的 `Pipeline`/`Event` 图只在单进程内编排依赖，用 `TaskScheduler` 多 worker 并行，持久性靠单机 WAL + CheckpointManager，不承担跨网络对齐与故障恢复。
- [CPython：单一 DSL 生成特化指令与自适应内联缓存](../2026-12-25-cpython/README.md)——CPython 用 `bytecodes.c` 单一 DSL 生成 Tier1/Tier2 元数据与 JIT stencils，以运行时守卫与退避计数做自适应特化；DuckDB 把特化决策前移到数据表示与段级压缩函数上，以 `UnifiedVectorFormat` 为通用回退，两者都在解「通用路径的正确性」与「特化路径的性能」之间的矛盾，只是前者特化操作码、后者特化数据布局。
