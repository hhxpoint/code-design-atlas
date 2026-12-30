## 一句话定位

这篇要学的是「一个写远远多于读、且写入永不更新的数据系统，如何把存储、索引、恢复与并发隔离全部围绕时间轴重新设计一遍」。Prometheus TSDB 不是通用数据库加一层时间列：它把时间直接切成不可变块，把时间线 ID 编码成索引文件偏移，把「 series 消失」编码成一个特殊 NaN 数据点，甚至把查询一致性做成 AppendID 水位线而不是读写锁。这些决策彼此咬合，是一套可以整体搬走的 append-only 存储范式。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | Prometheus（`prometheus/prometheus`），含可独立复用的 `tsdb` 库 |
| Star / 语言 / 许可证 | 68,533 stars（2026-12-30 现场核实）、Go、Apache-2.0 |
| 起源 / 维护 | 2012 年 SoundCloud 发起，现为 CNCF 毕业项目，主线持续活跃 |
| 解决的痛点 | 高基数多维标签时序数据的高频写入、按标签选择器的范围查询、单机长期留存与崩溃恢复 |
| 核心子系统 | `scrape`（拉模型抓取）、`tsdb`（Head/WAL/块/索引/压缩）、`promql`（查询求值）、`rules`（规则与告警） |
| 生态位 | `tsdb` 作为库被 Cortex、Thanos、Grafana Mimir 复用（`tsdb/docs/usage.md:3`） |

## 它面对的核心难题

监控数据的写入形态和 OLTP 完全相反：每秒几十万到上千万个 `(labels, timestamp, value)` 样本持续涌入，几乎不会原地修改，也不会随机删除单条记录；序列的标签集一旦创建就稳定，但序列总量（cardinality）会因容器重启、标签变化而剧烈膨胀；读侧则几乎总是「给我这个标签选择器在这段时间窗口里的所有点」，并且要能和另一个选择器在同一时刻做向量运算。

三个约束把设计逼到特定方向：

1. **写侧不能有任何随机 I/O 与全局串行点**。一款监控程序不能因为磁盘慢而丢采样；多个 target 的抓取是并发的，每次抓取都要把成百上千条样本一次性提交，写入路径的锁粒度直接决定吞吐上限。
2. **单样本存储成本必须压到 1~2 字节**。`docs/storage.md:110` 给出这个经验值，并给出容量公式 `retention_time_seconds * ingested_samples_per_second * bytes_per_sample`；若沿用通用行存或 B+ 树逐条写，元数据就会吃掉全部预算。
3. **时间对齐比绝对精度更重要**。PromQL 的 `rate()`、`sum by` 依赖不同序列落在同一组时间戳上，而 Go 定时器天然有抖动；若时间戳各飘各的，向量匹配与连接都会退化。

由此得到一条贯穿全局的主线：**把「时间」提升为物理布局的第一维度，其余一切（索引、压缩、恢复、保留期、并发隔离）都从时间轴上切下来**。与 etcd 那种「全局单调 Revision + 多版本 B-tree」的通用 KV 路线不同，Prometheus 放弃单键随机更新能力，换来了顺序写、块级 mmap 只读查询和「删目录即过期」的极简保留期管理。

## 整体架构

```mermaid
flowchart LR
  subgraph 采集层
    SD[服务发现 targetgroup] --> MGR[scrape/manager.go<br/>scrapePool.Sync]
    MGR --> LOOP[scrapeLoop.run<br/>网格对齐 ticker]
    LOOP --> CACHE[scrapeCache<br/>hash→ref + 陈旧性 diff]
  end

  subgraph 写入热路径
    APP[headAppender.Append<br/>按 label hash 找 memSeries] --> LOG[headAppenderBase.log<br/>WAL 先行编码]
    LOG --> WAL[wlog.WL<br/>128MB segment / 32KB page / CRC32C]
    LOG --> COMMIT[commitFloats / commitHistograms<br/>写入 chunk 与 postings]
    COMMIT --> HASH[stripeSeries<br/>1<<14 分片锁 + 双索引]
    HASH --> MMAP[ChunkDiskMapper<br/>chunks_head 的 mmap]
  end

  subgraph 查询与规则
    Q[promql.Engine.exec<br/>queryBudget + 并发槽] --> QRY[db.Querier mint/maxt]
    QRY --> ISO[isolationState<br/>AppendID 水位线]
    QRY --> HEADQ[RangeHead]
    QRY --> BLKQ[持久化块 Querier]
    HEADQ & BLKQ --> MERGE[storage.NewMergeQuerier]
    RULES[rules.Group.run<br/>对齐求值时间戳] --> Q
  end

  subgraph 后台生命周期
    WAL --> CP[wlog.Checkpoint<br/>按 mint 与 keep 压缩]
    CP --> TRUNC[Head.truncateWAL]
    COMMIT --> COMPACT[DB.run / LeveledCompactor<br/>Head→2h 块→指数级合并]
    MMAP --> COMPACT
    COMPACT --> BLK[不可变块目录<br/>chunks/ + index + tombstones + meta.json]
    BLK --> DEL[BeyondTimeRetention / BeyondSizeRetention]
  end

  LOOP --> APP
  CACHE -->|消失的序列写 StaleNaN| APP
  MERGE --> Q
```

数据流分两条：**写入流**从 `scrapeLoop` 到 `headAppender`，先落 WAL 再进内存 `memSeries` 与 `stripeSeries`，后台再把已封口的 chunk mmap 到 `chunks_head/` 并周期性地把 Head 切成 2 小时不可变块；**查询流**从 `promql.Engine` 到 `db.Querier`，按 `[mint, maxt]` 选出相交的块与 `RangeHead`，各自开 `Querier` 后由 `storage.NewMergeQuerier` 归并。控制流则包括 `DB.run` 的后台调谐循环（`tsdb/db.go:1304`）、`wlog.Checkpoint` 的 WAL 压缩与截断，以及 `rules.Group.run` 的定步长求值。

## 架构设计思想

### 思想一：以两小时不可变块为存储原子，把时间范围、压缩与保留期统一到目录边界

**它是什么**：`DefaultBlockDuration = 2 * time.Hour / time.Millisecond`（`tsdb/db.go:57`）。当前正在写入的窗口留在内存 `Head` 里，由 WAL 兜底；一旦窗口封口，就由 `DB.compactHead`（`tsdb/db.go:1798`）产出一个以 ULID 命名的块目录，内含 `chunks/`（每文件最大 512MiB）、`index`、`tombstones`、`meta.json`（`docs/storage.md:14-29`、`tsdb/docs/format/chunks.md:1-7`）。块不再被修改，删除样本只追加 tombstone 记录；后台 `LeveledCompactor` 用 `ExponentialBlockRanges`（`tsdb/compact.go:41-51`）把 2 小时块逐级合并，最大跨度取保留期的 10% 或 31 天中的较小值（`docs/storage.md:84-87`）。块的创建与删除靠目录后缀 `.tmp-for-creation` / `.tmp-for-deletion` 实现原子性（`tsdb/db.go:67-75`）。

**为什么这么设计**：监控写入几乎完全按时间单调追加，把它切成时间窗口后，**保留期从「逐行 GC」降级为「整目录删除」**（`BeyondTimeRetention` / `BeyondSizeRetention`，`tsdb/db.go:2305,2329`），**查询从「全库扫描」降级为「按 `OverlapsClosedInterval` 挑块」**（`tsdb/db.go:2647-2651`），**压缩也从「原地改页」降级为「读若干只读块、写一个新块」**。目录后缀而不是「最后写 `meta.json`」的选择有明确理由：`tsdb/db.go:68-69` 注释写明，出错时仍能从块内容反推恢复 `meta.json`。代价是合并期源块与新块必须共存，磁盘峰值会短暂超过 `retention.size`，官方因此建议只把保留大小设成磁盘的 80~85%（`docs/storage.md:149-153`）；时间跨度越大的块，过期时只能整块淘汰，粒度损失也越大（`docs/storage.md:271-278`）。

**代码锚点**：
- `tsdb/db.go:55-76`（`DefaultBlockDuration`、`DefaultCompactionDelayMaxPercent=10`、`.tmp-for-creation`/`.tmp-for-deletion` 的原因注释）、`:1304-1381`（`DB.run` 每分钟 `reloadBlocks` + 触发 compaction + `db.head.mmapHeadChunks()` + 过期陈旧序列提前压缩）。
- `tsdb/db.go:2641-2720`（`DB.Querier` 按时间相交挑块、`NewRangeHead` 包住 Head、`IsQuerierCollidingWithTruncation` 二次校验、`storage.NewMergeQuerier` 归并）、`:2305-2374`（时间/大小两种保留策略）、`:2263-2304`（`deletableBlocks` 用可删除集合保证不删重叠块）。
- `tsdb/compact.go:41-51,52-79`（`ExponentialBlockRanges` 与 `Compactor` 三段接口 `Plan`/`Write`/`Compact`）、`docs/storage.md:12-29,80-88,141-153`。

**可迁移场景**：日志、事件流、审计记录、指标与任何「按时间追加、按窗口查询、按 retention 过期」的系统。把时间窗口做成不可变目录 + 后台分级合并，可以一次性解决并发写、范围读、压缩与过期四件事；注意为合并期预留磁盘余量，并让「块是否可删」由重叠关系计算而非由时间戳猜。

### 思想二：WAL 先行提交 + Checkpoint 有界回放，让内存索引拥有磁盘级崩溃安全

**它是什么**：`headAppenderBase.Commit()` 的第一件事是 `a.log()`（`tsdb/head_append.go:2023`），把编码后的 `Series`/`Samples`/`HistogramSamples`/`Exemplars` 记录先写进 `wlog.WL`，成功后才调 `commitFloats`/`commitHistograms` 修改内存 chunk 与 postings；任何 WAL 写错立即 `Rollback()`。WAL 由 128MB segment（`tsdb/wlog/wlog.go:41`）组成，内部按 32KB page 切分、每条 fragment 带 7 字节头（type/len/CRC32C，`tsdb/wlog/wlog.go:42-43`、`tsdb/docs/format/wal.md:18-40`）。随着 Head 被截断，`wlog.Checkpoint`（`tsdb/wlog/checkpoint.go:142-160`）把 `[from, to]` 段按 `keep(ref)` 与 `mint` 过滤后重写成同格式的 `checkpoint.N` 目录，再删除旧 segment；启动 `Head.Init`（`tsdb/head.go:872`）从最近 checkpoint 与后续 WAL 回放重建内存状态。

**为什么这么设计**：Head 持有全部活跃序列的 `memSeries`、倒排 `MemPostings` 与未封口 chunk，这是写入吞吐的前提，但纯内存态一崩就全丢。同步 WAL 把「 durable 的顺序追加」与「内存里的随机索引」分开：写盘只做批量顺序写（`WL.Log(recs ...[]byte)` 允许一次多条减少系统调用，`tsdb/wlog/wlog.go:655-669`），内存则享受 O(1) 的 hash 查找。若只写 WAL 不做检查点，重启回放时间会随运行时长线性增长；Checkpoint 把回放上界钉在「最近一次截断之后的窗口」。这里还藏着一个正确性细节：`Checkpoint` 的 `keep` 是逐记录求值的，因此它必须与所有会删除序列的路径（GC 与截断）通过 `chunkSnapshotMtx` 串行化（`tsdb/wlog/checkpoint.go:148-152`），否则可能出现「series 记录保留、tombstone 被丢」的不一致；`pendingTombstones`（`tsdb/head.go:193-206`）则反过来保证被驱逐序列的 tombstone 一定排在同标签新序列的 WAL series 记录之前，避免回放时把旧 tombstone 误贴到新序列上。代价是 WAL 存的是未压缩原始记录，比块大得多，需要长期监控 `prometheus_tsdb_wal_storage_size_bytes`（`docs/storage.md:155-170`）。

**代码锚点**：
- `tsdb/head_append.go:2005-2030`（`Commit` 先 `a.log()` 再 `writeNotified.Notify()` 再内存提交）、`:1330-1416`（`log()` 的字节缓冲复用与严格记录顺序）。
- `tsdb/wlog/wlog.go:40-44,52-60,655-729`（128MB/32KB/7B 常量、`page` 与 `Log`/`log` 的分页切分、压缩无收益回退）、`tsdb/wlog/checkpoint.go:142-160,70-95`（`Checkpoint` 契约与 `ReadMinValidTime`）。
- `tsdb/head.go:193-206`（`pendingTombstones` 的 WAL 顺序论证）、`:872-930`（`Head.Init` 回放与 `postings.EnsureOrder(WALReplayConcurrency)`）、`:1825-1904`（`truncateWAL`）、`tsdb/docs/usage.md:43-55`（`minValidTime` 的双重下界及其「块不重叠 / 避开压缩窗口」两条理由）。

**可迁移场景**：任何用内存哈希索引加速写入、又不能丢数据的组件（消息 broker、写前日志型存储、增量索引构建器）。可照搬的组合是「WAL 先行 + 顺序批量刷盘 + 周期性按水位线重写检查点 + 元数据变更的严格 WAL 顺序」；特别要记住检查点期间「存活判定函数必须稳定」这一条，否则压缩本身会制造数据不一致。

### 思想三：拉模型把时间与存活性收归采集端，用网格对齐与 StaleNaN 代替删除

**它是什么**：每个 target 一个 `scrapeLoop.run`（`scrape/scrape.go:2164`），用 `time.NewTicker(sl.interval)` 驱动；`AlignScrapeTimestamps` 开启时，若当前时间与网格锚点之差在 `min(interval/100, 2ms)` 容差内就把时间戳吸附回 `alignedScrapeTime`（`scrape/scrape.go:2213-2225`）。每次抓取的解析结果通过与上一轮 `seriesCur`/`seriesPrev` 的哈希差集找出「不再暴露」的序列，由 `updateStaleMarkers` 追加一个特殊 NaN 值 `value.StaleNaN`（`scrape/scrape.go:2523-2538`、`model/value/value.go:24-34`：`0x7ff0000000000002`，一个 signaling NaN，与 `NormalNaN` 的 `0x7ff8000000000001` 区分）；规则组 `rules.Group.run`（`rules/group.go:216-305`）同样先对齐到 `EvalTimestamp` 网格再启动 ticker，跳拍时用 `(missed+1)*interval` 推进逻辑时间戳而不是取当前墙上时钟。

**为什么这么设计**：拉模型下 Prometheus 自己是心跳的观察者，不需要 target 上报「我还活着」，但也就必须自己回答「某个标签集不再出现时，图和 PromQL 该怎么表现」。直接删时间序列会破坏 append-only 块与倒排索引的不可变性，还会让 `rate()`/`increase()` 在序列消失时难以区分「没数据」和「值为 0」；写入一个可识别的 stale 标记则把「消失」变成普通数据点，查询引擎在遇到 `StaleNaN` 时自然终止外推，且完全不需要修改存储结构。时间戳吸附到固定网格则直接服务于 PromQL 的向量匹配：同一间隔的抓取落点一致，join 与聚合无需容差匹配；`scrape.go:2207-2210` 的注释还诚实说明了这是针对 Go 定时器抖动导致 TSDB 磁盘膨胀（issue #7846）的临时缓解。规则组跳拍时的逻辑时间戳推进保证即使进程卡顿，输出序列的时间戳仍落在严格等距网格上，且告警状态的恢复/持续时间计算不被时钟漂移扭曲。

**代码锚点**：
- `scrape/scrape.go:74-77`（`ScrapeTimestampTolerance=2ms`、`AlignScrapeTimestamps=true`）、`:2164-2235`（`run` 的初始偏移、对齐锚点、容差吸附与 ticker）、`:2523-2538`（`updateStaleMarkers` 与 `aOptionRejectEarlyOOO`）、`:2432-2501`（`endOfRunStaleness` 在 target 消失时补发陈旧标记）。
- `model/value/value.go:20-34`（`NormalNaN` / `StaleNaN` / `IsStaleNaN` 的位模式与「预留前导 0」的设计理由）、`scrape/scrape.go:1053-1097`（`scrapeCache` 用 `seriesCur`/`seriesPrev` 做两轮差集）。
- `rules/group.go:216-305`（`EvalTimestamp` 对齐、`missed` 迭代计数与 `(missed+1)*interval` 推进）、`:240-261`（规则改名时延迟 2 个 interval 再清理陈旧序列）。

**可迁移场景**：采集/心跳型系统、流式特征平台、缓存条目失效通知。两个可直接搬走的技巧：(1) **把「删除」编码成数据流里的一个特殊值**（选一个在正常值域之外、且带校验位模式的值），可以保住下游 append-only 与不可变索引的全部好处；(2) 周期性任务用「逻辑时间网格 + 有界吸附」而不是裸 `time.Now()`，能把抖动隔离在采样边界，让下游对齐与聚合变得确定。

### 思想四：用 AppendID 水位线做读写隔离，让截断与并发查询互不持有全局锁

**它是什么**：`isolation`（`tsdb/isolation.go:54-74`）给每个 appender 分配单调递增的 `appendID`，用有序双向链表 `appendsOpenList` 记录所有进行中的写入；每个读 querier 创建一个 `isolationState`（`:21-33`），快照 `maxAppendID` 与 `incompleteAppends`，并挂进活动读链表 `readsOpen`。读侧只认「`maxAppendID` 以下且已完成的追加」，未完成批次被忽略。截断侧不是靠一把大锁挡住读，而是 `WaitForPendingReadersInTimeRange` / `WaitForAppendersOverlapping` 先等待与之碰撞的活跃查询和写入，再推进 `minValidTime`；`DB.Querier` 在创建 `RangeHead` 之后还要调一次 `IsQuerierCollidingWithTruncation`（`tsdb/db.go:2679-2698`），若发现刚创建就与截断碰撞，就关掉旧 querier、抬高 `inoMint` 重建一个，从而把「注册」与「截断」之间的竞态封死。

**为什么这么设计**：Head 的某一部分在后台会被截断并送入持久化块，而此时前台仍在高频追加、查询也在扫 Head。若用读写锁包住整个时间范围，长查询会阻塞抓取，抓取也会拉长查询尾延迟。AppendID 水位线把「快照可见性」变成一次 O(1) 的整数比较加一个小集合检查，让读与写在多数时间完全并行；只有真正要回收某段时间范围的截断才会等待与之重叠的读者。锁顺序被显式写进注释（`tsdb/head.go:127-129`：先 `walSeriesMtx` 再 WAL 锁，且绝不能在持有 series 锁时取它；`tsdb/isolation.go:67-69`：同时取 `appendMtx` 与 `readMtx` 时先取前者），用纪律代替运行时死锁检测。代价是状态维护复杂：多条双向链表、可复用 `isolationAppender` 池、以及一个 `disabled` 开关（`defaultIsolationDisabled=false`，`tsdb/head.go:66`）用于性能权衡；截断也可能被慢查询拖住。

**代码锚点**：
- `tsdb/isolation.go:21-99`（`isolationState` 的 `maxAppendID`/`incompleteAppends`/`lowWatermark` 与 `isolation` 的 `appendsOpenList`/`readsOpen`、锁顺序注释）、`:35-41`（`Close` 从双向链表摘除）。
- `tsdb/head.go:145-147,171-190`（`iso`/`oooIso`、`evictingSeries` 与读端跳过被驱逐系列）、`:1670-1750`（`WaitForPendingReadersInTimeRange`、`WaitForAppendersOverlapping`、`IsQuerierCollidingWithTruncation`）、`:1384-1400`（`Truncate` 入口）。
- `tsdb/db.go:2666-2705`（`db.Querier` 的二次碰撞校验与 OOO 包装）、`tsdb/docs/usage.md:62-66`（querier 只看到创建时已提交的数据，因此生命周期有界）。

**可迁移场景**：内存态热数据 + 后台定期落盘/淘汰的存储或缓存系统。当「读者要一致快照、写者不能被长读阻塞、后台还要回收旧版本」三者同时出现时，用单调事务 ID + 活跃事务集合构造水位线，比全局读写锁可扩展得多；务必把「注册读者」与「开始回收」之间的竞态用一次二次校验补上，否则看似无锁的设计仍会漏掉边界条件。

### 思想五：倒排 postings 与 series 身份共用同一套 16 字节对齐偏移，块索引退化为一个只读字节数组

**它是什么**：持久化块的 `index` 文件是单文件只读布局：符号表（字典序去重字符串）→ 按标签集字典序排列的 Series 段 → 各标签的 Label Index → 各 `(name,value)` 的 Postings 列表 → Label/Postings Offset Table → 末尾固定长度 TOC（`tsdb/docs/format/index.md:1-30`）。每个 Series 按 16 字节对齐，其 **series ID 直接定义为 `offset/16`**（`tsdb/docs/format/index.md:66-75`、`tsdb/index/index.go:561-575` 的 `seriesRefForOffset` 与 `alignSeriesOffset`）；因为 Series 按标签集字典序排列，ID 升序天然等价于标签集字典序，postings 列表里存的就是有序的 uint32 ID。chunks 文件同理，用 64 位引用打包「高 4 字节文件序号 + 低 4 字节文件内偏移」（`tsdb/docs/format/chunks.md:5-7`、`tsdb/chunks/head_chunks.go:79-82`）。所有区段带 len + CRC32C，TOC 用 `NewTOCFromByteSlice` 直接取尾部定长字段并验校验和（`tsdb/index/index.go:190-225`）。

**为什么这么设计**：标签选择器的本质是「多个 `(name,value)` 倒排列表的交并差」，而结果要按时间线取 chunk。若 series ID 是独立自增整数，就要再维护一张 `ID → chunk 位置` 的映射表；把 ID 直接做成对齐偏移后，**ID 本身就是寻址地址**，省掉一次间接跳转与整张映射表，同时字典序排列让 postings 有序、交集可以做归并、去重天然成立。单文件 + 尾部 TOC + 只读 mmap 让打开一个块几乎零成本（读尾部几十字节即可拿到所有段的入口），并且格式可跨进程、跨语言作为生态契约（Cortex/Thanos/Mimir 直接消费 TSDB 块）。`ErrIndexExceeds64GiB`（`tsdb/index/index.go:114`）也诚实标出了这套编码的上界：16 字节对齐 × uint32 最多寻址 64GiB 的 Series 段。

**代码锚点**：
- `tsdb/docs/format/index.md:1-30,33-55,66-80`、`tsdb/docs/format/chunks.md:1-45`、`tsdb/docs/format/wal.md:1-42`；`:257-280` 补充 Version 4：保留 16 字节对齐、postings 编码与六偏移 TOC，但去掉旧 label indices 及其偏移表，写入需显式 opt-in。
- `tsdb/index/index.go:39-60`（`seriesByteAlign=16`、`FormatV2`/`FormatV4`）、`:114-117`（`ErrIndexExceeds64GiB`、`ErrSymbolTableTooLarge`）、`:190-225`（`TOC` 结构体与 `NewTOCFromByteSlice` 尾部读 + CRC 校验）、`:232-250`（`WriterOptions.FormatVersion`：0 默认 V2 以向后兼容）、`:561-575`（`alignSeriesOffset` / `seriesRefForOffset` 与 64GiB 上限）、`:867`（`indexTOCLen = 6*8 + crc32.Size`）。
- `tsdb/index/index.go:773-884`（`writePostingsOffsetTable` / `writeTOC` 的写入顺序）、`tsdb/chunks/head_chunks.go:76-91`（`ChunkDiskMapperRef` 的位打包）。

**可迁移场景**：自研只读分析型索引、倒排检索、列存元数据。核心可迁移原则是「**让逻辑 ID 携带物理位置，并让物理排序与业务排序一致**」：一次编码同时解决寻址、有序归并和去重；配合尾部 TOC 与分段 CRC，还能得到 O(1) 打开与按段校验的能力。前提是要接受 ID 与物理布局绑定，重排数据时必须整体重写块。

## 代码设计思想

### 代码思想一：stripeSeries 分片锁 + 缓存行填充，且双索引「按 ref 优先」

**它是什么**：`stripeSeries`（`tsdb/head.go:2645-2663`）按 `DefaultStripeSize = 1 << 14` 分成 16384 个分片，每片同时维护 `series []map[HeadSeriesRef]*memSeries`（按 ID 查）和 `hashes []seriesHashmap`（按标签哈希查，内含 `unique` 快路径与惰性初始化的 `conflicts` 冲突槽，`tsdb/head.go:2575-2638`）；锁数组 `locks []stripeLock` 每个元素内嵌 `_ [40]byte` 填充，按 ref 或 label hash 取模分片，把全局锁竞争打散到 16384 把锁上。另有 `mmapReady []paddedAtomicInt32`（`_ [60]byte` 填充到 64 字节）按片统计有多少序列已有 ≥2 个 head chunk 可卸载。

**为什么这么设计**：抓取并发提交时，绝大多数操作是「按已有 ref 追加样本」，只有新序列首次出现才需要按标签 hash 查/建。因此代码注释明确写「ID-based lookups via `getByID()` are preferred over `getByHash()`」（`tsdb/head.go:2646`），把高频路径做成一次数组索引 + 一次 map 查找。分片锁之间若无填充会落在同一 64 字节缓存行，多核写不同锁时发生 false sharing；注释还记录了一次实测反直觉结论：**把填充空间拿来塞 map 反而更慢，因为多了指针解引用**（`tsdb/head.go:2648-2650`）。`seriesHashmap` 把绝大多数无哈希冲突的情况收敛到 `unique` 单槽，`conflicts` 只在真冲突时分配，避免为每个 hash 桶付一个切片的内存。

**代码锚点**：`tsdb/head.go:2640-2698`（`DefaultStripeSize`、`stripeSeries`、`stripeLock` 40 字节填充、`paddedAtomicInt32` 60 字节填充、`newStripeSeries` 的惰性 conflicts 初始化）、`:2575-2638`（`seriesHashmap.get/set/del` 的三分支冲突处理）、`:2410-2483`（`getOrCreate` / `getOrCreateWithOptionalID` 的插入路径）、`:2700-2744`（`stripeSeries.gc` 在分片锁内逐序列回收并维护 `mmapReady`）。

**可迁移场景**：高并发内存索引、连接池、会话表。分片数取 2 的幂便于位与取模；锁与高频原子计数器按缓存行填充；当同一实体有多个查找键时，把「热路径键」单独建索引，冷路径键才走带冲突处理的辅助表，并用惰性分配压低常态内存占用。

### 代码思想二：Gorilla 异或位流 + 只读 mmap 解码，把压缩与零拷贝绑在一起

**它是什么**：`XORChunk`（`tsdb/chunkenc/xor.go:54-63`）只有 2 字节 sample 计数头加一个 `bstream` 位流；时间戳用 delta-of-delta 的可变长位编码，浮点值用 IEEE-754 位异或后的 leading/trailing 零压缩（`tsdb/docs/format/chunks.md:48-60`、`tsdb/docs/bstream.md:7-62`）。关键工程细节写在文件头注释（`tsdb/chunkenc/xor.go:14-18`）：这段代码源自 `dgryski/go-tsz`，但被改成**从只读字节切片读取时不修改底层字节**，否则对只读 mmap 的切片会 panic。因此 `xorIterator` 持 `bstreamReader` 按位读取，`XORChunk.Appender()`（`:102-110`）在已非空时先跑一遍迭代器重建 `t`/`leading`/`trailing` 状态，而不是存一份额外可变状态；`Compact()`（`:91-97`）只有在剩余容量超过 `chunkCompactCapacityThreshold=32` 字节时才缩容。

**为什么这么设计**：指标值在相邻采样间通常变化很小或不变，时间戳近乎等距，异或后高位/低位大量为 0，Gorilla 编码可把每样本压到 1~2 字节。压缩格式要同时服务「写入端追加」与「查询端随机 Seek 后顺序读」：把 chunk 做成自包含的字节切片，查询命中后直接 mmap 映射、以 `Reset(b)` 绑定只读切片即可迭代，无需先把整块解码进堆。为了让同一份编码实现既可被追加又可从 mmap 读，作者宁可在 `Appender()` 时多扫一遍已有样本换状态，也不在 chunk 结构里维护可变游标——可变状态会破坏只读切片的共享安全。

**代码锚点**：`tsdb/chunkenc/xor.go:14-18,54-58,60-97,102-114,153-232,241-308,426-509`（`XORChunk`、`xorAppender.Append`、`xorAppender.writeVDelta`、`xorIterator.Seek/Next`、`xorWrite/xorRead`）、`tsdb/chunkenc/bstream.go`、`tsdb/docs/bstream.md:7-62`、`tsdb/docs/format/chunks.md:48-63`。

**可迁移场景**：任何需要「高压缩率 + 只读共享 + 随机定位」的二进制格式（时序、日志列、轨迹采样）。设计压缩格式时就把解码器写成「纯只读游标 + 从字节切片重建状态」，不要预设数据一定在可写堆内存里；自包含 chunk + 尾部 CRC 比整文件单一压缩流更利于按时间范围局部读取。

### 代码思想三：Head chunk 的三层读取路径与 64 位复合引用，把「卸载到磁盘」做成后台非阻塞动作

**它是什么**：`ChunkDiskMapper`（`tsdb/chunks/head_chunks.go:192-233`）把已封口的 Head chunk 批量写进 `chunks_head/` 下的 128MiB 文件（写缓冲默认 4MiB，异步写队列默认关闭 `DefaultWriteQueueSize=0`），每个 chunk 的位置由 `ChunkDiskMapperRef uint64` 表示：`seq << 32 | offset`（`:76-91`）。读路径 `Chunk(ref)`（`:720-753`）按三层依次查：异步写队列 `writeQueue` → 当前打开文件内的 `chunkBuffer` → 已映射的 `mmappedChunkFiles`。卸载动作 `Head.mmapHeadChunks()`（`tsdb/head.go:2499-2560`）由后台 `DB.run` 每分钟触发，只处理 `headChunkCount >= 2` 的序列（即至少有一个已封口 chunk），通过 `mmapReady` 原子计数快速跳过无需处理的分片，且先收集候选再在锁外逐序列 mmap；注释明确写「在 append 路径持锁 mmap 会拖慢下一次抓取或引发查询超时」。

**为什么这么设计**：Head 不能无限涨内存，但每次样本追加时同步写盘又会毁掉写入吞吐。把「封口 → 批量刷盘 → mmap 映射 → 释放堆内存」做成后台相位，写入路径只负责往当前 chunk 追加；`headChunkCount >= 2` 这道门槛保证不会去映射还在被追加的活跃 chunk。三层读取路径覆盖了一个 chunk 从「刚封口还在 buffer」「正在异步落盘」到「已 mmap」的全部生命周期，调用方只持有一个不变的 `ChunkDiskMapperRef`，不感知物理位置迁移。`Chunk()` 用 `readPathMtx.RLock()` 罩住整个返回过程，因为一旦并发 `Close()` 把 mmap 卸掉，返回的字节切片会被破坏（`:721-725`）。

**代码锚点**：`tsdb/head.go:2484-2574`（`onChunkCreated`、`mmapHeadChunks`、`mmapHeadChunksInStripe` 的锁外收集与扩容避锁、`mmapSeriesChunks`）、`:2656` 与 `:2724-2727`（`mmapReady` 计数维护）、`tsdb/chunks/head_chunks.go:51-91,192-245,474-516,619-665,718-753`、`tsdb/chunks/chunk_write_queue.go:24-31,44-72`（`isRunningMtx` 同时保护队列容量上界，`chunkRefMap` 不超队列大小 + 1）。

**可迁移场景**：内存缓存到磁盘的渐进卸载、堆外缓冲池、LSM 的 memtable flush。可借用「复合引用 + 三层读取 + 后台相位迁移」三件套：调用方永远持有逻辑句柄，物理介质变更对上层透明；卸载必须挑「已封口不可变」的对象，并把重活移出写临界区。

### 代码思想四：WAL 记录的严格业务顺序与「压缩无收益即回退」

**它是什么**：`headAppenderBase.log()`（`tsdb/head_append.go:1330-1416`）在写 WAL 时对记录顺序有硬约束：同一 batch 内先 metadata、再 float samples、再 histogram、最后 exemplars；`:1358-1359` 注释写明 float 必须在 histogram 之前以保证回放顺序，`:1402-1405` 说明 exemplar 必须排在 sample 之后，否则 remote write 可能先发出 exemplar 而因 series 尚未由 sample 创建被拒。新 series 的 `Series` 记录通过 `logSeriesRecords` 插在对应首条数据记录之前（`:1341-1348`）。`wlog.WL.log()`（`tsdb/wlog/wlog.go:684-702`）在开启压缩时先编码，若 `savedBytes <= 0` 就把编码结果丢掉、标记 `compression.None` 并直接写原文，避免小记录被 snappy 撑大；单条记录过大时先切新 segment，保证记录不跨 segment 边界（`:704-714`）。

**为什么这么设计**：WAL 不只是「把字节存下来」，它是重启后重建内存状态的程序输入，因此记录之间的因果顺序就是程序的正确性条件。把顺序纪律集中在 `log()` 一处（而不是散落在各个调用方），并用注释把「为什么 float 先于 histogram」「为什么 exemplar 后于 sample」这类跨子系统约束固定下来，能让后来者改编码格式时不至于悄悄破坏 remote write 或回放。压缩回退则是一个小而实在的工程判断：压缩是优化不是语义，允许按记录自适应跳过，就不会在开启全局压缩后把小记录写得更胖。

**代码锚点**：`tsdb/head_append.go:1330-1416`（`log()` 的顺序与注释）、`:1279-1329`（`logSeriesRecords` 把 `Series` 记录与首条数据记录绑定）、`tsdb/record/record.go:38-60`（`Series=1` 到 `CustomBucketsFloatHistogramSamples=10` 的记录类型枚举）、`tsdb/wlog/wlog.go:655-729`（`Log`/`log` 分页、压缩回退、不跨 segment）、`tsdb/docs/format/wal.md:18-42`（type 字节位布局与 5 种 fragment 类型）。

**可迁移场景**：自定义 WAL / 事件日志 / CDC 日志。把「日志顺序即重放语义」显式编码到写入器并逐条注释跨子系统依赖；对每条记录做「压缩后不变小就不压缩」的局部决策，比在配置层做全局开关更稳。

### 代码思想五：缓冲池 + 按值存储缓存项 + 字符串驻留，把 GC 压力挡在高频路径外

**它是什么**：`Head` 用 `zeropool.Pool` 为 `[]seriesRecordCandidate`、`[]record.RefSample`、`[]record.RefHistogramSample`、`map[HeadSeriesRef]sampleType`、`[]byte` 等十余种临时结构提供借用/归还池（`tsdb/head.go:99-118`、`tsdb/head_append.go:232-358`），`appendBatch.close()`（`tsdb/head_append.go:396-416`）在提交末尾统一归还；`headAppenderBase` 还在批次开始时把 `headMaxt`、`oooTimeWindow`、`minValidTime` 快照到结构体字段（`:423-427`），避免每个样本都读一次原子变量。抓取侧 `scrapeCache`（`scrape/scrape.go:1053-1123`）以 `xxhash.Sum64` 的 uint64 为键、**按值存储 `cacheEntry`**，注释写明这样不必为每个活跃序列保留堆分配的指标字符串和 `*cacheEntry` 指针；`seriesCur`/`seriesPrev` 也是无指针（noscan）的 `[]uint64`；metadata 用 `unique.Handle[string]` 与 `unique.Handle[metadata.Metadata]` 驻留，`pendingEntry` 把连续 `setType`/`setHelp`/`setUnit` 合并成一次 `unique.Make`（`:1111-1116`）。

**为什么这么设计**：每秒数十万样本下，临时切片的分配速率与堆存活对象数比单次 CPU 指令更决定尾延迟。池化把「每批分配」降为「复用固定容量缓冲」；把原子变量提到批次边界、把缓存项按值存进 map、把两轮差集做成纯 uint64 切片，则分别削减了原子读、指针追踪与 GC 扫描成本。这些优化都带有清晰的边界：`appendBatch.close` 必须覆盖全部切片字段，否则归还遗漏会退化成泄漏；`scrapeCache` 的 `seriesCurSet`、`shadowedCur`、`movedRefs` 都是**惰性分配**，只在中途删除/替换序列的罕见路径付内存，把常态内存压到最低（`:1074-1097`）。

**代码锚点**：`tsdb/head.go:99-118`、`tsdb/head_append.go:232-358,384-445,2005-2021`、`scrape/scrape.go:1053-1123,1166-1243,1458-1479`（`refBloom [128]uint64`）、`tsdb/chunks/chunk_write_queue.go:24-31`。

**可迁移场景**：高频采集、日志解析、网络包处理。三条可复用的成本控制手法：按批次借用/归还临时缓冲；用「批次开始快照一次」替代「循环内反复读原子」；把热缓存的键与值尽量压成无指针值类型、对罕见路径的辅助结构做惰性分配。

### 代码思想六：以 panic 作为表达式求值的非局部错误通道，配共享查询预算与并发槽

**它是什么**：`promql.Engine.exec`（`promql/engine.go:1091-1183`）先用 `queueActive` 抢一个并发槽，再调 `execEvalStmt`；后者通过 `FindMinMaxTime(s)` 预计算查询下推给 `querier(mint, maxt)`，并创建 `queryBudget{maxSeries, maxSamplesRead}`（`:1257-1269`）。求值器 `evaluator`（`:1745-1762`）持有这个共享预算，`consumeSeries`/`consumeSamples`（`:1683-1716`）在超限时调 `ev.error(...)`，而 `ev.error` 直接 `panic(err)`（`:1769-1772`）；`expandSeriesSet` 在展开时逐项检查 `ctx.Done()` 和预算（`:1718-1734`）。统一在 `evaluator.Eval` 入口 `defer ev.recover(...)`（`:1775-1807`）把 panic 转回错误：普通 `error` 转为返回值，`errWithWarnings` 顺带合并警告，`runtime.Error` 打印 64KiB 栈后包装成 `unexpected error` 而不让进程崩。

**为什么这么设计**：PromQL 表达式是一棵递归求值的 AST，向量运算、函数、子查询散落在数十个 `eval*` 函数里；如果每一层都返回 `(value, warnings, error)`，所有二元运算都要写三份错误传播样板。用 panic 做「中止信号」让叶子节点（预算耗尽、样本数超限、类型错误）直接跳出整棵递归树，在唯一顶层 `recover` 收敛成统一的错误与告警，代码量大幅缩减且不漏检。代价是必须区分业务 panic 与真正的 `runtime.Error`（越界、nil 解引用等），后者要留栈供排障；同时把 `budget` 与 `maxSamples` 做成可空指针/共享对象，保证关闭 query-cost 特性时零开销，子求值器共享同一个预算避免子查询绕过限额。

**代码锚点**：`promql/engine.go:65`（`defaultLookbackDelta=5m`）、`:1091-1183`（`exec` 的并发槽、日志、统计与超时上下文）、`:1257-1398`（`execEvalStmt` 的时间范围推导、预算创建、instant 作为单步 range 统一求值）、`:1683-1734`（`queryBudget` 与 `expandSeriesSet`）、`:1745-1807`（`evaluator`、`ev.error` panic 与 `ev.recover` 分类处理）。

**可迁移场景**：解释器、表达式求值器、规则引擎、编译器优化遍历。当递归层级深且「任一节点失败即整体中止」时，用受控 panic + 顶层 `recover` 分类可以显著简化错误传播；但必须像这里一样把 `runtime.Error` 单独捞出并打栈，且把预算/取消检查放在迭代节点上，避免深递归期间无法及时响应取消。

## 精华提炼

1. **让时间成为物理布局第一维度**：按固定窗口切不可变块，保留期就退化成删目录，范围查询退化成选块，压缩退化成读旧块写新块。
2. **WAL 先行提交，检查点才有界**：内存中建索引、磁盘上顺序追加；用水位线周期性重写 WAL，把崩溃恢复时间钉死在常数级窗口内。
3. **让逻辑 ID 携带物理位置，并让物理排序等于业务排序**：Prometheus 用 `offset/16` 当 series ID，一次编码同时买下 O(1) 寻址、postings 有序与免额外映射表。
4. **把「删除」写成数据流里的特殊值**：`StaleNaN` 让序列消失不破坏 append-only 与不可变索引，也让 PromQL 能干净终止外推。
5. **用单调事务水位线替代读写锁**：AppendID + 未完成写集合 + 活跃读链表，让快照读与高频写并行，只在对冲截断时精准等待。
6. **周期性任务对齐逻辑时间网格**：抓取与规则求值都吸附到等距时间戳，跳拍按 `(missed+1)*interval` 推进，换取下游可确定的向量运算与告警时序。
7. **给缓存行填填充字节，别把填充空间塞满数据**：`stripeLock` 的 40 字节与 `paddedAtomicInt32` 的 60 字节是实测结论，反直觉的「顺便放 map」反而更慢。
8. **把卸载做成后台相位、三层读路径与不变复合引用**：调用方只持一个 uint64 句柄，不感知 chunk 在写队列、缓冲还是 mmap 里。
9. **日志顺序就是重放语义**：把跨子系统的记录因果顺序集中在唯一写入器并注释理由，压缩则逐条「无收益即回退」。

## 边界与代价

- **本地存储不集群、不复制**。`docs/storage.md:59-63` 明确写明本地 TSDB 不是集群或复制存储，节点或磁盘故障时不能当成高可用数据库；备份推荐用快照，直接拷目录有丢掉最近约 3 小时（WAL + chunks_head）样本的风险（`:65-71`）。水平扩展靠 Remote Write/Read 与 Cortex/Thanos/Mimir 生态，但**远程读只拉原始序列、PromQL 仍在本机求值**，官方明言「暂时认为完全分布式 PromQL 求值不可行」（`:202-207`）。
- **合并期磁盘翻倍与保留粒度损失**。源块与新块共存使磁盘峰值可超 `retention.size`，官方建议保留上限不超过磁盘 80~85%（`docs/storage.md:84-87,149-153`）；大块一旦有一个样本未过期就得整块保留，反之超限时整块删除（`:271-278`）。
- **不支持非 POSIX 文件系统**。`docs/storage.md:129-133` 点名 NFS / EFS 可能造成不可恢复损坏，推荐使用本地文件系统——这直接源于大量 mmap、文件锁与原子目录重命名假设。
- **WAL 原始体积与检查点失败会撑爆磁盘**。WAL 存未压缩记录，必须盯 `prometheus_tsdb_wal_storage_size_bytes` 以及 `compactions_failed_total`、`checkpoint_creations_failed_total`、`wal_truncations_failed_total`（`docs/storage.md:155-170`）；`WBL` 的 OOO 日志写入在 `head_append.go:2100-2108` 甚至是 best-effort，失败仅记日志，因为样本已经进了内存。
- **索引有 64GiB 硬上限**。`tsdb/index/index.go:114` 的 `ErrIndexExceeds64GiB` 与 `seriesRefForOffset`（`:569-575`）说明 `offset/16` 编码把 Series 段钉在 `16 * MaxUint32`；符号表也受 `uint32` 长度限制（`:117`）。这是「ID 即偏移」这条优雅设计的直接价码。
- **时间戳吸附只是缓解，不是根治**。`scrape/scrape.go:2207-2210` 自己称其为 issue #7846 的临时 workaround；`ScrapeTimestampTolerance` 被夹在 `interval/100` 以内，过短的 scrape interval 下容差会进一步收窄。

## 关联阅读

- [etcd：MVCC Revision 统一事务边界与 WAL/批量提交](../2026-12-22-etcd/README.md)——同为 Go 写的持久化存储，etcd 用全局单调 `(Main,Sub)` Revision 支持任意键的随机更新与历史读，WAL + bbolt 批量提交；Prometheus 放弃单样本随机更新，把时间切块后以 16 字节对齐偏移当 series ID，换取 1~2 字节/样本的压缩率与整目录过期。两者的 WAL 都承担「内存索引崩溃恢复」，但 etcd 的 checkpoint 语义是 Raft 快照与 consistent index，Prometheus 是 `keep(ref)+mint` 的 Head 窗口截断。
- [Kubernetes：期望状态调谐循环与共享 Informer 缓存](../2026-12-15-kubernetes/README.md)——同属「基础设施与配置」分类，K8s 用调谐循环把期望状态收敛到集群，Prometheus 的 `DB.run`（`tsdb/db.go:1304`）则是本地存储的后台调谐循环：周期 reload、触发 compaction、mmap Head chunks、按陈旧序列占比提前压缩，二者都把「后台周期性维护」显式做成状态机而非散落定时器。
- [Apache Flink：带内 CheckpointBarrier 与对齐/非对齐快照](../2026-12-24-flink/README.md)——Flink 的 checkpoint 是分布式流算子的全局一致性快照，靠 barrier 在算子间对齐；Prometheus 的 WAL Checkpoint 是单机内存索引的周期性日志压实，靠 `chunkSnapshotMtx` 串行化存活判定。两者都在回答「如何为长跑内存状态做有界恢复点」，但一个跨网络对齐、一个在单进程内按时间水位线裁剪。
- [Redis：单线程事件循环与 AOF/RDB 持久化](../2026-12-10-redis/README.md)——Redis 用单线程避开锁、AOF 追加写 + RDB 全量快照做恢复；Prometheus 用分片锁支持多抓取并发、WAL 追加写 + 检查点压实 + 不可变块做恢复，可对照「单线程简化并发」与「分片锁 + 水位线隔离」两条路线。
- [ripgrep：并行遍历、mmap 启发式与缓冲滚动](../2026-12-20-ripgrep/README.md)——两者都依赖 mmap 与只读字节切片，但 ripgrep 把 mmap 当作「输入≤10 且全为文件」才启用的可选加速，Prometheus 把 mmap 作为块索引与已封口 Head chunk 的常规读取路径，并因此把 `xor.go` 的解码器改造成不改底层字节（对照 `tsdb/chunkenc/xor.go:14-18`）。
