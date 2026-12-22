## 一句话定位

etcd 值得学的不是「一个能存 KV 的分布式数据库」，而是它如何把**共识日志、MVCC 存储、Watch 事件流、租约过期**四件原本可以各自为政的事，统一挂到一根全局单调的 `Revision` 时间轴上。它回答了一个极难的工程问题：在必须线性一致、必须容忍慢消费者、必须支持历史版本读的前提下，怎样让写路径既原子又可批量化？答案是「内存索引解析时间坐标 + 磁盘按时间坐标追加写 + 读缓冲副本隔离 + 一致索引钉死崩溃边界」。这篇要学的正是这套用**单一逻辑时钟缝合多子系统**的范式。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | etcd（CNCF 毕业项目，etcd-io 组织；CoreOS 发起） |
| 仓库 | `etcd-io/etcd`（`server/`、`client/`、`api/` 等多 module 结构） |
| Star | 52,805（现场经 `gh api repos/etcd-io/etcd` 核实，2026-12-22） |
| 语言 | Go（Raft 算法实现已拆出独立 module `go.etcd.io/raft/v3 v3.7.0`，见 `server/go.mod`） |
| 诞生 | 2013 年 7 月（仓库创建时间），2014 年与 Kubernetes 同期进入生产视野 |
| 解决痛点 | 为分布式系统保存「唯一真相」：跨节点强一致、故障自动选主、支持历史版本与增量订阅 |
| 许可证 | Apache-2.0 |
| 默认分支 | main |

## 它面对的核心难题

etcd 的约束不是「做个能用的 KV」，而是四条同时成立的硬指标：**线性一致**（所有节点对外呈现同一个写顺序，读不能看到旧值）、**高可用**（少数节点宕机仍继续服务，不能依赖共享磁盘）、**历史可回溯**（客户端要能按 `Revision` 读任意过去时刻，Watch 要能从断点补事件）、**高吞吐**（Kubernetes 把所有对象的创建/更新/心跳都压在它身上，不能每次写都做一次全量 fsync + 全量落盘）。

这四条互相拉扯。线性一致通常意味着「每一笔写要走完共识再落盘再返回」，吞吐上不去；批量落盘能提吞吐，却会让「已提交」和「已持久化」出现时间差，崩溃恢复时难以判断某条日志到底有没有生效；MVCC 要保留历史版本，若把 key 和 version 一起塞进 B+ 树，读一个 key 的历史要沿着版本链翻页，范围查询的读放大不可控；Watch 要实时推送，若用阻塞发送，一个卡死的客户端就能把 Raft apply 线程钉住，进而拖垮整个集群。

于是作者被迫做一组耦合设计：用 Raft 提交顺序生成全局 `(Main, Sub)` Revision，让「事务边界」和「事件顺序」变成同一个东西；把「键→历史版本坐标」放进内存 B-tree，把「版本坐标→值」放进按大端序排列的 bbolt，让两边都只需一次有序遍历；用读缓冲副本让批量提交期间的读依旧看到最新写入；用 synced/unsynced/victim 三态把慢 Watch 从实时路径上摘出去；最后用落盘在数据库里的 `consistent index` 把 WAL 与数据库状态的崩溃边界钉死。下面九段逐层拆解。

## 整体架构

etcd 从外到内是四层：gRPC API 与 `EtcdServer` 请求入口 → Raft 共识层（`raftNode` 驱动 Ready 管道、WAL 与快照）→ 串行 apply 状态机（`applyAll` / `applyEntryNormal`）→ `mvcc.WatchableKV` 存储层（内存 `treeIndex` + `backend` 批量事务 + bbolt + `txReadBuffer`），旁边挂 `lease.Lessor` 租约子系统与 `watchableStore` 的 Watch 分发/补偿循环。

```mermaid
flowchart TD
    C[gRPC Client] -->|Range / Put / Txn / Watch| S["EtcdServer<br/>v3_server.go"]
    S -->|线性一致读: LinearizableReadNotify| R
    S -->|写: processInternalRaftRequestOnce → Propose| R["raftNode.start<br/>Ready 管道 · etcdserver/raft.go"]
    R -->|SaveSnap / Save · 64MB 分段| WAL["WAL · filePipeline 预分配"]
    R -->|toApply + notifyc 屏障| A["applyAll / applyEntries<br/>server.go"]
    A -->|applyEntryNormal → apply.Apply| KV["WatchableKV · mvcc"]
    A -->|VerifyBackendConsistency + CI| CI["consistent index<br/>schema/cindex.go"]
    KV --> IDX["treeIndex (内存 B-tree)<br/>key → keyIndex → generation → []Revision"]
    KV --> BT["batchTxBuffered<br/>+ txReadBuffer 回写"]
    BT -->|batchLimit=10000 / 100ms| BOLT["bbolt<br/>key=大端 Revision → protobuf 值"]
    BT --> CR["ConcurrentReadTx<br/>版本化缓冲副本"]
    KV -->|notify / rangeEvents| WS["watchableStore<br/>synced / unsynced / victims"]
    WS --> WCH["watcher.send 非阻塞 channel"]
    L["lessor<br/>仅 Leader 判过期 · 限速撤销"] -->|Revocation 经 Raft 提案| S
```

控制流的关键在于**所有状态变更都只有一条入口**：客户端写 → `s.w.Register(id)` 注册等待通道 → `s.r.Propose` 提案 → Raft Ready → WAL 落盘 → `applyAll` 串行应用 → `s.w.Trigger(id, ar)` 唤醒等待者（`server/etcdserver/v3_server.go:1060-1135`）。读则分两路：默认线性一致读先等 `s.read.LinearizableReadNotify(ctx)`（`v3_server.go:139-145`），`Serializable` 读才允许直接读本地。

## 架构设计思想

### 1. 全局单调 Revision 作为唯一时间轴

**它是什么**：每一笔成功的事务获得一个全局唯一的 `Revision{Main, Sub}`。`Main` 是整个事务的提交序号，`Sub` 是该事务内第几个变更（`server/storage/mvcc/revision.go:35-42`）；写事务里 `idxRev := Revision{Main: modRev, Sub: int64(len(tw.changes))}`（`server/storage/mvcc/kvstore_txn.go:240`），删除用 `newBucketKey(tw.beginRev+1, int64(len(tw.changes)), true)`（`kvstore_txn.go:309`）。落盘编码为固定 17 字节：`8 字节大端 Main + '_' + 8 字节大端 Sub`，墓碑再追加 1 字节 `'t'`（`revision.go:22-33, 83-96`）。

**为什么这么设计**：分布式系统里物理时钟不可信，但 Raft 给出的提交顺序是全局可比的逻辑时间。把同一事务内的所有写绑定到同一个 `Main`，等于让「事务原子性」对观察者免费可见——Watch 消费者看到相同 `Main` 的一组事件就知道它们同属一次原子变更，不必另设事务边界标记。更关键的是大端编码：bbolt 按字节序排列 key，`Revision` 编码顺序就是时间顺序，历史范围扫描 `[minRev, maxRev)` 退化成一次顺序 cursor 迭代，不需要secondary index。代价是 `Revision` 严格依赖串行 apply，任何并行写都必须先收敛到一个全局序号。

**代码锚点**：`server/storage/mvcc/revision.go:35-52`（`Revision.GreaterThan`）、`:83-96`（`BucketKeyToBytes`）；`server/storage/mvcc/kvstore_txn.go:227-241, 307-323`。

**可迁移场景**：事件溯源、CDC 增量同步、跨库对账、审计日志这类「需要一个全局因果序」的系统，都可以用「事务号 + 事务内序号」替代全局自增锁或时间戳，并把序号编码成可字典序扫描的二进制 key。

### 2. 内存键索引与磁盘版本值分离的两级存储

**它是什么**：内存里的 `treeIndex` 是一棵以 `keyIndex` 为节点的 B-tree（`btree.New(32, ...)`，`server/storage/mvcc/index.go:38-51`），每个 `keyIndex` 保存该 key 的若干 `generation`，每个 generation 保存 `created`、`ver` 与按时间递增的 `[]Revision`（`server/storage/mvcc/key_index.go:27-77, 326-349`）。bbolt 的 `schema.Key` bucket 则以 `Revision` 字节为 key、以 `mvccpb.KeyValue` protobuf 为 value。一次 `Range` 先在内存索引里解析出目标 `Revision` 列表，再逐个 `RevToBytes` 去 bbolt 取值（`kvstore_txn.go:73-152`）；`CountOnly` 和 `FastKeysOnly` 甚至完全不碰磁盘，直接由索引回答（`:84-106`）。

**为什么这么设计**：值可以很大、历史版本可以很多，如果把「key + version + value」整体放进一棵磁盘树，按 key 查历史要跨大量不连续的页，范围读放大严重；反过来如果把所有值都塞内存，内存直接爆掉。拆开之后，内存 B-tree 只存「键 → 版本坐标」这一层薄元数据，磁盘只做「按时间坐标追加写 + 顺序扫描」，两边各自保持最优访问模式。删除也不物理擦除，而是追加一个墓碑版本并开启新 generation（`key_index.go:131-145`），`findGeneration` 在「两代之间的空洞」返回 `ErrRevisionNotFound`（`:291-312`），历史读与当前读由此共用同一套结构。代价很明确：内存占用随 key 数量和未压缩版本数增长，必须配 Compact。

**代码锚点**：`server/storage/mvcc/index.go:53-65, 161-189`；`server/storage/mvcc/key_index.go:73-77, 149-167, 291-312`；`server/storage/mvcc/kvstore_txn.go:108-151`。

**可迁移场景**：需要「按实体查 + 按时间回放」双模式的存储（配置中心、状态机快照库、版本化文档库），都可以把「实体索引」放内存、「时间有序的不可变记录」放磁盘，把随机读转成两次有序查找。

### 3. Synced / Unsynced / Victim 三态 Watch 把慢消费者移出实时路径

**它是什么**：`watchableStore` 把 watcher 分成 `synced`（与当前 Revision 同步）和 `unsynced`（需要按历史补事件）两组，再加一个 `victims` 列表存放「发送失败但事件已算好」的批次（`server/storage/mvcc/watchable_store.go:56-76`）。每次写入后 `notify` 遍历 `synced` 组，调用 `watcher.send`，后者用非阻塞 `select { case w.ch <- wr: return true; default: return false }`（`:577-622`，`chanBufLen = 128`）；一旦发送失败，watcher 被标 `victim`、移出 `synced`，事件批进入 `victims`，由独立的 `syncVictimsLoop` 每 10ms 重试（`:259-340`）。新加入或落后的 watcher 进 `unsynced`，由 `syncWatchersLoop` 每 100ms 取一批（最多 `maxWatchersPerSync = 512`），算出最小 `minRev`，用 `rangeEvents` 从历史 Revision 回放补齐（`:224-255, 347-416`）。

**为什么这么设计**：实时分发和历史补偿走的是同一根 `Revision` 轴，这使「推送失败」不再是一个可靠性事故，而只是一次**状态降级**：实时路径永不阻塞 Raft apply，补偿路径按 `Revision` 顺序补发即可保证不丢事件。相比「给每个慢客户端开 goroutine 排队」的做法，三态模型把内存占用封顶（victim 保存的是已计算好的事件批，不无限积压），还能在 Compaction 时明确判定哪些 watcher 已落后到不可恢复（`syncWatchers` 中 `w.minRev < compactionRev` 的分支，`:371-375`）。代价是推送延迟不再是硬实时，且 `chanBufLen=128` 的短缓冲要求客户端尽快消费。

**代码锚点**：`server/storage/mvcc/watchable_store.go:34-45, 84-90, 259-340, 347-416, 470-505, 577-622`；`server/storage/mvcc/watcher_group.go:28, 226`。

**可迁移场景**：任何「事件推送 + 断点续传」的系统（消息网关、数据库 CDC、K8s controller 的事件源），都可以照搬「同步推送失败即降级为按单调序号历史回放」的模式，把背压隔离在消费侧。

### 4. Ready 管道同步屏障与原子一致索引钉死崩溃边界

**它是什么**：`raftNode.start` 的 Ready 循环里，先发 `toApply` 给 apply goroutine，leader 并行向 follower 发送消息与向本地 WAL 落盘（源码注释直接引用 Raft 论文 10.2.1，`server/etcdserver/raft.go:237-243`），并且**必须先保存快照再保存后续条目**（`:245-258`）。`toApply` 携带 `notifyc` 通道，apply 侧在 `applyAll` 末尾等 `<-apply.notifyc` 才允许触发快照（`server/etcdserver/server.go:985-998`）。同时，数据库 `meta` bucket 里持久化 `consistent index`（CI），标记「DB 状态对应到 WAL 的哪一条」；CI 通过 `backend.hooks.OnPreCommitUnsafe` 在事务提交前与业务写入同一事务落下（`server/storage/backend/batch_tx.go:381-386`，`server/storage/schema/cindex.go:69-95`），`applyEntryNormal` 还用 `defer` 兜底保证单调推进（`server.go:1947-1957`）。

**为什么这么设计**：崩溃恢复时，WAL 与 DB 是两份独立持久化状态，如果没有一个原子锚点刻画两者的对应关系，进程在任意指令处被 `SIGKILL` 都可能造成「DB 超前（跳过日志）」或「DB 落后（重复应用）」。多副本下，这直接变成静默数据分叉。把 CI 与业务写入放进同一个 bbolt 事务，使「应用日志」与「记录应用进度」原子完成；`notifyc` 则保证先落 WAL 再拍快照，不会出现快照指向未持久化日志的窗口。当前 `applyAll` 在每轮 apply 后调用 `backend.VerifyBackendConsistency`（`server.go:988`），正是从事故中补上的运行期校验。

**代码锚点**：`server/etcdserver/raft.go:70-79, 174-341`；`server/etcdserver/server.go:985-1006, 1187-1211, 1947-1957`；`server/storage/schema/cindex.go:36-95`；`server/storage/backend/batch_tx.go:381-386`。

**可迁移场景**：凡是用「WAL/日志 + 物化状态」双写的系统（自建存储、复制状态机、本地缓存持久化），都需要一个与状态变更**同事务**提交的 `applied_index`；绝不要用「先写状态、再异步更新进度」的钩子去维护它。

### 5. 租约过期权收敛到 Leader，并对撤销做速率整形

**它是什么**：`lessor` 维护 `leaseMap`、过期最小堆 `leaseExpiredNotifier`、checkpoint 堆 `leaseCheckpointHeap` 与 `itemMap` 四个结构（`server/lease/lessor.go:145-192`）。只有 leader 上的 lessor 是 primary：选主成功后 `Promote(extend)` 刷新所有租约到期时间，并对集中到同一秒的租约按 `targetExpiresPerSecond = (3 * leaseRevokeRate) / 4` 做错峰延展（`:480-532`）；失去 leader 身份时 `Demote()` 把所有租约设为永不过期并清空通知堆（`:534-550`）。`runLoop` 每 500ms 只挑 `leaseRevokeRate / 2` 条过期租约，用非阻塞 channel 送给 `expiredC`（`:620-663`），真正的删除再经 Raft 提案走正常状态机；剩余 TTL 则通过 `checkpointScheduledLeases` 周期性持久化到共识日志（`:667-687`）。

**为什么这么设计**：如果每个 follower 各自按本地时钟判定租约过期并删 key，时钟漂移和网络分区会在几秒内制造状态分叉，直接破坏线性一致。把「谁有权判定时间」收敛为唯一 leader，过期就退化成一条普通的 Raft 提案，天然获得全网一致。选主瞬间积攒的大量租约会同时到期，若不加整形会引发撤销风暴，所以 `Promote` 主动延展并打散到期时刻；`Demote` 的「永不过期」则避免旧 leader 在分区期间误删仍然有效的键。

**代码锚点**：`server/lease/lessor.go:145-192, 480-550, 620-687`。

**可迁移场景**：分布式会话、TTL 缓存、服务注册中心的心跳失效判定，都应遵循「时间判定单点化 + 过期动作走共识/权威路径 + 批量到期做速率整形」三条。

## 代码设计思想

### 1. `Unsafe*` 命名契约叠调用栈校验，把锁协议变成运行时硬约束

`backend` 把写接口命名为 `UnsafePut` / `UnsafeSeqPut` / `UnsafeRange`，并在注释里统一声明「调用者必须持锁」（`server/storage/backend/batch_tx.go:68-91, 159-167`）。这还不够：`LockInsideApply` 会调用 `ValidateCalledInsideApply`，`LockOutsideApply` 调 `ValidateCalledOutSideApply`，实现靠 runtime caller 栈检查是否位于 apply 调用链（`batch_tx.go:111-127`，`server/storage/backend/verify.go:31-70`）。读侧也有同类断言：`baseReadTx.UnsafeRange` 遇到 `limit > 1 && !bucketType.IsSafeRangeBucket()` 直接 panic，防止在可能被原地覆盖的 bucket 上做范围读拿到重复键（`read_tx.go:78-88`）。

**为什么与迁移**：Go 没有编译期线性类型来表达「必须持某把锁、必须处于某条调用栈」，etcd 用「命名约定 + 运行时栈校验 + panic 而非静默错误」把并发协议变成不可绕过的纪律。在自己写底层存储或事务层时，与其写「调用前请加锁」的注释，不如把 `Unsafe` 前缀、栈校验和 `verify.Verify` 断言一起做成默认值。

### 2. 批量提交配读缓冲回写，让读看到尚未 fsync 的写

`batchTxBuffered.Unlock()` 在释放锁前先把 `t.buf` 回写到 `readTx.buf`（`t.backend.readTx.Lock()` 保护，`batch_tx.go:328-334`），`baseReadTx.UnsafeRange` 则先查 `buf`、再查 bbolt、合并返回（`read_tx.go:78-122`）。因此写事务不必立刻提交，直到 `pending >= defaultBatchLimit(10000)` 或有删除操作才立即 `commit(false)`（`batch_tx.go:335-359`）；否则由 `backend.run()` 每 `defaultBatchInterval = 100ms` 定时提交（`backend.go:467-483`）。源码注释讲清了一个极易踩的坑：**put 可以靠读缓冲保持线性一致，delete 不行**，因为删除没有对应的读缓冲条目，延迟提交会让下一次读从 bbolt 读到旧数据（`batch_tx.go:339-355`，引用的 PR #17119）。顺序追加写还把 `bucket.FillPercent` 提到 `0.9` 以推迟页分裂（`batch_tx.go:178-182`）。

**为什么与迁移**：这是「用内存写缓冲换取批量 fsync」的经典实现，但真正值得学的是它诚实标出了优化的一致性边界——追加/覆盖可缓冲，删除必须直通。迁移到自己的批量写层时，必须先逐类操作核对「读路径能否看到未提交的change」，不能一律缓冲。

### 3. 版本化缓存的 `ConcurrentReadTx` 替代共享读锁

`backend.ConcurrentReadTx()` 用 `txReadBufferCache{buf, bufVersion}` 判断是否需要 `unsafeCopy()`：缓存为空或版本过期才复制，命中则直接共用一份读缓冲快照（`server/storage/backend/backend.go:96-100, 305-380`）。`concurrentReadTx` 的 `RLock` 是空实现，`RUnlock` 只做 `txWg.Done()`（`read_tx.go:140-151`）；`unsafeCommit` 关闭旧 bbolt 读事务时，起一个 goroutine 等 `txWg.Wait()` 后再异步 `Rollback()`（`batch_tx.go:388-398`）。

**为什么与迁移**：如果每个读事务都持有共享 `readTx` 的读锁，写回缓冲就会被阻塞。这里把「数据快照」与「底层 bbolt 读事务的生命周期」拆开：读方拿不可变快照、零锁并发，旧 bolt tx 用 WaitGroup 延迟回收。这是「不可变快照发布 + 延迟回收」在数据库读路径上的标准做法，和代理侧的 TLS slot 快照发布是同构的。

### 4. `End()` 用锁序封住半提交可见窗口

`storeTxnWrite.End()` 仅在 `len(tw.changes) != 0` 时取得 `revMu.Lock()` 并递增 `currentRev`，然后先 `tw.tx.Unlock()`（触发读缓冲回写与可能的批量提交），最后才 `revMu.Unlock()` 和 `mu.RUnlock()`（`server/storage/mvcc/kvstore_txn.go:212-224`）。`store.Read` 则以 `mu.RLock()` → `revMu.RLock()` 的顺序进入，在 `revMu` 保护下读取 `compactMainRev, currentRev`（`:46-64`）。注释明确写着：`revMu` 用来「阻止新读事务打开直到写回完成」。

**为什么与迁移**：锁的**获取与释放顺序**本身就是一致性协议——写方让 `currentRev` 的推进跨越整个写回，读方把「取快照版本」和「取读事务」包在同一把短锁里，于是任何读都不可能拿到「新版本号 + 旧数据」的组合。这类「锁序即原子性」的写法比在业务代码里到处加检查可靠得多。

### 5. Compact 的 `available` 集合把内存索引与磁盘回收做成可对账协议

`treeIndex.Compact` 先 `tree.Clone()` 拿到一棵快照树，再在逐 key 处理时短暂持锁调 `keyi.compact`，并收集所有应保留的 `Revision` 到 `available` map，空 `keyIndex` 从主树删除（`index.go:204-226`）；`keyIndex.doCompact` 保证每个 generation 保留 `<= atRev` 的最大版本（`:258-282`）。`keyIndex` 头部注释用 `put(1.0); put(2.0); tombstone(3.0); put(4.0); tombstone(5.0)` 完整演算了 generation 的分裂与 compact 收敛到空的过程（`key_index.go:27-72`）。`treeIndex.Keep` 用同一套 `doCompact` 计算「不删除时应该保留哪些版本」，服务于哈希校验（`index.go:229-238`）。

**为什么与迁移**：GC 最怕「索引说删了、磁盘还在」或反过来。让 compact 算法直接产出 `available` 集合作为回收依据，再用哈希校验交叉验证，就把内存与磁盘两套状态的一致性变成了可计算、可断言的关系。任何带过期版本清理的缓存/存储都可以借鉴「先算保留集，再执行删除」的双向对账。

### 6. WAL 分段预分配流水线与跨段 CRC 链

`filePipeline` 起一个后台 goroutine 持续 `Preallocate` 下一个 64MB 段（`SegmentSizeBytes = 64 * 1000 * 1000`，`server/storage/wal/wal.go:55`），并用 `fp.count % 2` 在 `0.tmp` / `1.tmp` 两个临时文件间交替，避免与刚发布的段撞名（`server/storage/wal/file_pipeline.go:75-106`）。`WAL.cut()` 先截断并 sync 旧尾，再从 `w.encoder.crc.Sum32()` 继承 `prevCrc`，写入新段开头（`wal.go:790-836`）；记录格式是 8 字节对齐的长度字段 + 带 CRC 的 protobuf，且 CRC 覆盖此前所有记录形成链式校验（`server/storage/wal/doc.go:39-44`）。

**为什么与迁移**：把磁盘空间分配与扩展移出写关键路径，避免 fsync 延迟抖动；跨段 CRC 链使「丢一个段」「段被截断」在恢复时必然被检出，而不是静默产出半条日志。写自己的追加型日志时，预分配 + 链式校验是两个成本极低、收益极高的基础件。

## 精华提炼

- 给分布式状态机选一个全局单调的逻辑时钟（如 `Revision{Main, Sub}`），让事务边界、历史读、事件订阅共用同一套坐标，比给每个子系统各造序号可靠得多。
- 把「键→版本坐标」的薄索引留在内存，把「版本坐标→值」的不可变记录按大端序追加到磁盘，让随机读和范围回放都退化成两次有序遍历。
- 实时推送失败不要阻塞写路径，降级为「按单调序号从历史回放」，用同一根时间轴保证不丢不重。
- WAL 与物化状态之间必须有一个与业务写入**同事务**提交的 `applied_index`，绝不能用异步钩子维护进度。
- 批量提交能用内存写缓冲维持读可见性，但删除等「无缓冲对应物」的操作必须立即提交，否则线性一致会在优化里破掉。
- 读多写少场景用「版本化只读缓冲快照 + WaitGroup 延迟回收共享底层对象」替代全局读锁。
- 分布式 TTL 的时间判定权收敛到唯一 leader，到期动作走共识，选主后的集中到期按速率整形打散。
- 用命名约定 + 运行时栈校验 + `panic` 把锁协议写成硬约束，比只靠注释更不容易被后来者破坏。

## 边界与代价

这套设计换来的强一致并不免费。**内存索引随 key 数与未压缩历史版本数线性增长**，因此必须周期 Compaction，而 `treeIndex.Compact` 需要 `Clone()` 整棵树并逐 key 加锁（`index.go:204-226`），`store` 还专门用 `compactBarrier` 与 `fifoSched` 处理 context 取消时的死锁风险（`kvstore.go:137-154`）；Compaction 之后过旧 Revision 的读与 Watch 会直接返回 `ErrCompacted`，历史并非无限可回溯。

**批量提交引入最多 100ms 的「已提交但未 fsync」窗口**（`defaultBatchInterval = 100ms`），读靠 `txReadBuffer` 维持线性一致，但崩溃安全性完全押在 consistent index 的正确性上。这个代价不是理论推测：官方事故复盘 `Documentation/postmortems/v3.5-data-inconsistency.md` 记录了 v3.5.0 引入 backend hook 自动写 CI 后，因内存中 CI 被并发事务提前更新，出现「CI 已推进、对应 WAL 条目尚未应用」的窗口；在高负载 + 随机 `SIGKILL` 下可造成单个成员静默丢失已提交事务，且单节点集群无法检测，只能靠多节点 `HashKV` 对账发现。复盘承认当时腐蚀检测仍是实验特性、apply 代码复杂到修复耗时近两周，并直接催生了当前的 `VerifyBackendConsistency` 与故障注入测试。这是「把一致性锚点从显式事务里抽出来做自动化」的反面教材——抽象越自动，崩溃边界越容易失控。

此外，Raft 算法本体已拆到独立仓库 `go.etcd.io/raft/v3`，本仓主要是集成与状态机层；etcd 也不提供 SQL 式二级索引或跨 key 条件查询，`Range` 只支持字典序区间。把它当通用数据库用，会撞上这层刻意保留的简洁性边界。

## 关联阅读

- [Redis：单线程事件循环与数据结构特化的极致](../2026-12-10-redis/README.md)：同属存储与数据库，但 Redis 用单线程事件循环 + 表示编码分离把吞吐做到极致，不提供全局历史版本与跨节点强一致；etcd 则把 Raft 复制、MVCC 历史版本与内存/磁盘两级索引叠在一起，换取线性一致与 Watch 回放，代价是写路径更长、必须 Compaction 且要维护 consistent index。两者是「单机极简」与「分布式可回放」的两种极端取舍。
- [Kubernetes：期望状态调谐循环与共享 Informer](../2026-12-15-kubernetes/README.md)：Kubernetes 的 API Server 把 etcd 的持久化与 `resourceVersion` 直接当作对象版本与乐观并发依据，controller 靠 Watch 的单调 Revision 驱动调谐循环——本篇的 `watchableStore` 正是那条事件流的源头。
- [Envoy：连接线程亲和无锁数据面](../2026-12-16-envoy/README.md)：Envoy 的 `InstanceImpl::allocateSlot` / `SlotImpl::set` 用 `shared_ptr` 删除器做 TLS 槽位的快照发布与延迟回收；etcd 的 `ConcurrentReadTx` 用版本化缓冲副本 + `txWg.Wait()` 延迟回滚旧 bbolt 读事务。两者是同一「发布不可变快照、延迟回收旧对象」思想在代理配置与数据库读事务上的不同落地。
- [Git：内容寻址与开放寻址对象库](../2026-12-19-git/README.md)：Git 用内容 hash 编码身份与完整性，etcd 用单调 Revision 编码因果与时序；前者是不可变内容寻址，后者是逻辑时钟 + 可变状态机，但两者都把「一维可比标识符」作为整个系统的组织主轴。
