## 一句话定位

Git 值得学的不是命令行用法，而是它如何用「内容寻址对象 + 函数表后端 + 文件系统事务」把一个分布式版本控制系统做成一台**无服务器、可并发、可验证的对象数据库**——这套思想今天仍然适用于任何需要「内容即身份」的存储系统。本文所有论断均锚定到 git/git master 分支的真实文件与函数，经 gh api 逐一拉原文核实。

## 项目名片

| 维度 | 事实 |
| --- | --- |
| 项目 | Git（`git/git`，官方 publish-only 镜像：真实开发走邮件列表 + GitGitGadget 补丁流程，不接受普通 PR） |
| Star | 64,838（2026-12-19 gh api 现场核实） |
| 语言 | C（GNU make + Meson 双构建，另带 Cargo.toml 支持 Rust 组件实验） |
| 作者 | Linus Torvalds（2005 年 4 月为替代 BitKeeper 写下初版） |
| 诞生 | 2005-04；GitHub 镜像建于 2008-07 |
| 许可证 | GPLv2（xdiff 子库为 LGPL-2.1） |
| 痛点 | 无中央服务器协调下，管理大规模文本树的逐字节历史，且多进程并发写同一 `.git` 目录 |

## 它面对的核心难题

2005 年的 Linus 要同时满足三件彼此冲突的事，Git 的每个核心设计都是这三条约束的直接产物：

1. **不可变且可验证**：历史写下后绝不允许被篡改，两个拿到同一 hash 的人必须得到逐字节相同的内容。当时唯一可靠的路线是把内容做进地址——hash 本身就是名字。
2. **离线优先、零协调**：所有操作本地完成，两个人在两台机器上同时 commit 不能产生任何不一致。这意味着不能用「中心锁服务」这种偷懒答案，并发控制必须下沉到文件系统原语。
3. **弱文件系统假设**：同一 `.git` 目录会被多个进程同时读写，而 POSIX 没有跨进程事务，`rename(2)` 是唯一可靠的原子原语，`flock` 与 `utime` 是仅有的辅助工具。

于是 Git 的答案分三层：**内容寻址换掉中心协调**（同一内容只有一种写法，写入天然幂等）；**不可变对象换掉线性历史锁**（对象图只增不改，分支只是指向某个对象的引用）；**文件锁 + 两阶段事务换掉数据库**（引用更新 = 临时文件 + rename，多引用批量更新走 prepare/finish/abort 三段式）。下面逐条看这些思想如何在代码里落地。

## 整体架构

```mermaid
graph TB
    subgraph porcelain 层
        B1[builtin/*.c<br>commit / branch / merge 等用户命令]
    end
    subgraph plumbing 库层
        R1[refs.c<br>通用引用 API 与后端分发]
        O1[object.c / object-file.c<br>对象解析 / ODB 读写]
        C1[read-cache.c<br>index 读写与 racy 检测]
    end
    subgraph 存储后端层
        R2[refs/files-backend.c<br>每引用一个文件]
        R3[refs/packed-backend.c<br>packed-refs mmap 快照]
        R4[refs/reftable-backend.c<br>二进制日志结构表]
    end
    subgraph 对象存储层
        S1[loose 对象<br>zlib + 两级目录]
        S2[packfile<br>delta 链 + idx 索引]
    end
    B1 --> R1
    B1 --> O1
    B1 --> C1
    R1 -->|ref_storage_be 函数表| R2 & R3 & R4
    O1 --> S1 & S2
    R2 --> S3[lock_file + rename 原子写]
```

读路径：porcelain → `refs` API 解析引用 → `object.c` 解析 commit/tree 链 → 从 loose 或 pack 取内容。写路径：index 写出 tree → `object-file.c` 写对象 → `refs` 事务更新引用。并发路径：所有引用写经 `files_transaction_prepare()` 排队，靠 `lock_file` 串行化；上层永远只面向 `struct ref_storage_be` 函数表编程，这是三条路径共同的分发枢纽。

## 架构设计思想

### 1. 内容寻址 + 类型前缀进 hash：一个 oid 同时承载身份、完整性、类型

**它是什么**：blob/tree/commit/tag 四种对象共享同一个基类 `struct object`（object.h），hash 的输入不是裸内容，而是 `"<type> <size>\0" + 内容` 整体。类型信息不靠文件名、不靠扩展名、不靠元数据表，全靠 hash 前的对象头编码。

**为什么这么设计**：把类型和长度一起 hash，hash 就同时编码了三重信息——身份（同一内容同一名字）、完整性（篡改任何字节即换名）、类型（commit 字节永远不可能被误当 tree 解析）。代价是 oid 完全无语义，人类不可读，所以 `object-name.c` 另建「前缀缩写 + 消歧」机制兜底。`peel_object_ext()`（object.c）沿 tag→tagged 链迭代剥层时，每一步都用 `odb_read_object_info()` 复核类型再经 `object_as_type()` 验证，类型安全在运行时闭环。

**代码锚点**：`format_object_header()`（object-file.c，拼 `"blob 12\0"` 式前缀）；`peel_object_ext()`（object.c，tag 链迭代 + 类型复核）；`struct object` 基类与 `struct parsed_object_pool`（object.h）；object.h 顶部的 **flag 位分配地图**——32 个 flag 位按「文件名：位段」登记成表（revision.h 占 0-10、fetch-pack.c 占 0,1,6,7……），谁用哪个 bit 可查表。

**可迁移场景**：任何「内容即身份」的系统——配置快照、prompt 模板库、ML 数据集版本、模型 artifact 存储——都应把「类型 + 长度 + payload」整体做 hash，让一个字符串同时完成寻址、校验与类型判别，省掉独立的元数据表。

### 2. 引用存储做成函数表后端：reftable 迁移零调用侧改动

**它是什么**：引用存储被抽象为函数指针表 `struct ref_storage_be`（refs/refs-internal.h:567 起，含 `init/release/create_on_disk/transaction_prepare/transaction_finish/transaction_abort/optimize/iterator_begin/read_raw_ref/read_symbolic_ref/reflog 七件套/fsck` 等约 20 个函数指针）。files、packed、reftable 三个后端各自填一张表；`refs_backends[]`（refs.c:36-39）按 `REF_STORAGE_FORMAT_FILES` / `REF_STORAGE_FORMAT_REFTABLE` 枚举索引直达，`find_ref_storage_backend()`（refs.c:41）做慢路径按名查找。上层的 `refs_update_ref()`、`refs_delete_ref()`、`refs_for_each_ref()`、`refs_optimize()` 等入口全部只面向 `struct ref_store`（其第一个字段就是 `const struct ref_storage_be *be`，refs/refs-internal.h:612-618）编程。

**为什么这么设计**：Git 社区 2020-2025 年间完成了从「files 单后端」到「files + reftable 双后端」的架构级迁移，却没动上层任何调用代码——因为新增后端只是多填一张函数表（`refs/reftable-backend.c`），`refs.c` 的分发逻辑一行不改。用函数表而不是 C++ 虚函数的原因是成本：`refs->be->read_raw_ref(...)` 是一次指针解引用，没有 vtable 查找与 RTTI。代价是每个后端必须完整实现整表函数，新增后端工作量固定且大，换来的是后端之间完全隔离、可同仓共存。

**代码锚点**：`struct ref_storage_be`（refs/refs-internal.h:567-601）；`extern struct ref_storage_be refs_be_files/refs_be_reftable/refs_be_packed`（同文件 :603-605）；`refs_backends[]`（refs.c:36-39）；`base_ref_store_init()` 与 `maybe_debug_wrap_ref_store()`（GIT_TRACE_REFS 用装饰器包装后端，refs/refs-internal.h:639 附近声明）。

**可迁移场景**：同一份数据要在多种物理布局间切换时（日志：逐文件 vs 打包段；缓存：哈希表 vs 排序数组），把「布局」抽成函数表，调用侧只写一遍；新布局上线不重构调用方，装饰器函数还能顺手做 trace 与调试。

### 3. 引用更新 = 文件系统上的两阶段事务：prepare / finish / abort + 多级锁序

**它是什么**：`struct ref_storage_be` 明确要求后端实现 `transaction_prepare / transaction_finish / transaction_abort` 三个阶段函数。files 后端的 `files_transaction_prepare()`（refs/files-backend.c:2970）为每个待更新引用获取 `lock_file`（`:79`，`repo_hold_lock_file_for_update_timeout()` 在 `:855` 创建 `*.lock` 临时文件），把全部新内容写进临时文件但**不提交**；`finish` 阶段才逐一 `commit_lock_file()`（`:1910`，内部 rename 原子生效）；任何一步失败走 `abort` 回滚。更关键的是嵌套：更新 loose 引用的事务里若涉及 packed 引用，会先 `packed_refs_lock()`（`:3108`，记入 `backend_data->packed_refs_locked`）再对 packed 事务调 `ref_transaction_prepare(packed_transaction, err)`（`:3116`）——**两阶段事务在层间递归复用同一协议**。

**为什么这么设计**：POSIX 没有跨文件事务，但 `rename(2)` 单文件原子。于是「多文件原子更新」被降级为「先全部锁好写好，最后一刻逐个 rename」：prepare 阶段把所有可能的失败提前暴露（锁冲突、内容冲突、磁盘满），让 finish 阶段理论上只做不可失败的操作。代价是锁序必须严格——loose 锁与 packed-refs 锁的获取顺序一旦颠倒就死锁，这是该设计最脆弱的部分，也是 git 二十年 bug 修补的重点区。

**代码锚点**：`files_transaction_prepare()`（refs/files-backend.c:2970）、`struct lock_file lk`（:79）、`repo_hold_lock_file_for_update_timeout()`（:855）、`commit_lock_file()`（:1910）、packed 嵌套事务（:3108-:3116）。

**可迁移场景**：在「只有单文件原子原语、没有事务引擎」的任何存储上（配置目录、静态站点发布、移动端本地库），复制这套三段式：锁全部 → 全部写临时 → 逐个原子换名，并把嵌套存储的锁序写死成规范。

### 4. packed-refs 读缓存 = mmap 快照 + stat 失效检查，持锁时跳过校验

**它是什么**：packed 后端把整个 `packed-refs` 文件 mmap 成 `struct snapshot`（引用计数管理，`acquire_snapshot()`/`release_snapshot()`），读引用变成内存内二分查找，零 IO。失效判断靠 `validate_snapshot()`（refs/packed-backend.c:806）：`stat_validity_check()` 对比文件 stat（mtime + size + inode 语义），不一致即 `clear_snapshot()` 重拍。`get_snapshot()`（:818 起）有个精妙的快路径注释——**当前进程已持有 packed-refs 锁时，直接跳过 stat 校验**，因为「文件不可能在我们眼皮底下被改」。

**为什么这么设计**：读取是极高频操作，每次读都 stat 一次的开销不可接受；但完全不校验又会读到陈旧数据。stat 校验是「读侧廉价新鲜度检查」的折中：常规读付一次 stat（微秒级），换掉重复 mmap + 解析。持锁跳过校验是利用事务协议给的确定性——锁内并发被排除，校验变成纯冗余。`mmap_strategy`（同文件 :22-48）分 MMAP_NONE / MMAP_TEMPORARY / MMAP_OK 三档，Windows 因「mmap 阻止删除文件」（MMAP_PREVENTS_DELETE）退化为 MMAP_TEMPORARY 立即拷贝——同一逻辑在不同 OS 语义下选不同实现档位。

**代码锚点**：`validate_snapshot()`（refs/packed-backend.c:806）、`get_snapshot()`（:822，:813-821 的注释原文写明「持锁则跳过 stat_validity_check() 额外 stat 调用」）、`enum mmap_strategy`（:22-48）、`packed_read_raw_ref()`（:833 起，读路径直走快照）。

**可迁移场景**：高频读、低频写的只读缓存（字典表、权限表、路由表）都可套用：mmap/缓存全量 + stat 版本号校验 + 「我持有写锁则免校验」的快路径。Windows mmap 阻删语义是跨平台缓存设计必背的坑。

### 5. 内容寻址天然去重：已存在则 freshen（utime 刷 mtime）而非重写

**它是什么**：写对象前先 `check_and_freshen_file()`（object-file.c:92）：文件已存在就调 `freshen_file()`（:72）用 `utime(2)` 把 mtime 刷新到现在，**跳过整个压缩写盘流程**。函数注释特别警告：返回 0 时「不可假设可以跳过写入」——可能是文件不存在，也可能是 mtime 太旧即将被 prune，此时必须老老实实重写。

**为什么这么设计**：内容寻址下重复内容必然同名，重写同一 oid 是纯浪费；但松散对象有 GC prune（默认过期松散对象可被清理），单纯「存在即跳过」会让老对象被 GC 误删。freshen 用 utime 把 mtime 推到现在，等于给对象「续命」——GC 的过期判定基于 mtime，刷新即免死。这是内容寻址与 GC 协同时的经典手法：**用刷时间戳代替写数据来表达「我还在用」**。代价是 freshen 与写入之间存在竞态窗口，注释明确承认这一点并要求调用方在 freshen 失败时回退到完整写入。

**代码锚点**：`freshen_file()`（object-file.c:72，utime 实现）、`check_and_freshen_file()`（:92，含竞态警告注释）、`odb_loose_path()`（同文件，两级目录寻址）。

**可迁移场景**：任何内容寻址存储 + 后台 GC 的组合（图片去重存储、构建缓存、 artifact 仓库）都用得上：命中即刷时间戳免写免 GC，miss 才真写；并把「freshen 失败必须回退真写」写进接口契约。

## 代码设计思想

### 1. slab 内存池：BLOCKING 1024 整块分配，绕开 malloc 的对齐浪费

**它是什么**：`alloc_node()`（alloc.c:60）按类型各自维护 `struct alloc_state`，每次 `xmalloc(BLOCKING * node_size)`（`#define BLOCKING 1024`，alloc.c:20）切出 1024 个节点的 slab，之后 1023 次分配只是指针推进 + memset 清零，零 malloc 调用。释放只 `free` 各 slab 指针（`alloc_state_free_and_null()`），不逐个释放。

**为什么这么设计**：alloc.c 顶部注释开门见山——「标准 malloc/free 浪费太多空间：既维护分配基础设施，又因不知道对象对齐要求而按最大对齐分配」。blob 这类小对象（基类仅 oid+type+flags）逐个 malloc 的元数据开销可能超过数据本身。slab 池把开销摊薄到 1/1024，且进程退出即整池回收，连 free 都省。`union any_object`（alloc.c:15-21）还保证任意类型节点共用同一池布局。代价是**对象永不单独归还**——池内碎片要等整个池销毁，这依赖 Git「解析池生命周期 = 单命令执行期」的使用模式。

**代码锚点**：`#define BLOCKING 1024`（alloc.c:20）、`union any_object`（:22）、`alloc_node()`（:60-66）、`alloc_blob_node()`/`alloc_tree_node()`/`alloc_tag_node()`（:79/:86/:93，分配时顺手预置 `object.type`）、顶部浪费说明注释（alloc.c:1-6，版权行 2006 Linus Torvalds）。

**可迁移场景**：生命周期与「一次请求/一次解析/一局游戏」绑定的海量小对象（AST 节点、解析 token、ECS 组件），用 slab 池 + 生命周期末整池释放，可同时拿性能与内存紧凑。

### 2. 开放寻址哈希 + 探查起点回移：把热点条目推向 O(1)

**它是什么**：`parsed_object_pool.obj_hash` 是按 oid 开放寻址的哈希表。`lookup_object()`（object.c:95-118）线性探测命中后有个独特动作：把条目 `SWAP` 到**本次探查的起点**槽位（`first`），注释原文是「Move object to where we started to look for it so that we do not need to walk the hash table the next time we look for it」。扩容在 `create_object()`（:148）触发：`obj_hash_size - 1 <= nr_objs * 2` 即负载逼近 50% 时 `grow_object_hash()`（:125）翻倍，起步容量 32。

**为什么这么设计**：探测序列越长的条目，每次访问成本越高，而且它的存在会拉长后续落入同簇条目的探测。把热点条目物理搬到簇头，相当于对哈希簇做了一次零成本的「访问频率排序」——最常访问的对象下次必在第一跳命中。这个微操作没有任何额外内存，只借一次 swap。50% 负载上限则是开放寻址的经典选择：留一半空槽把平均探测长度压在常数级。

**代码锚点**：`lookup_object()` 的 SWAP 回移（object.c:92-118，:110-116 为 swap 段，含动机注释）、`insert_obj_hash()` 环形回绕（:76-87）、`create_object()` 的 `size-1 <= nr*2` 扩容条件（:148-157）、`grow_object_hash()` 起步 32 翻倍（:125-132）。

**可迁移场景**：任何手写开放寻址表（配置键查找、符号表、连接表）都可以白拿这一招：命中时 swap 到探查起点，让访问频率自然塑造物理布局，一行代码换常数级提速。

### 3. racy-git 双向防御：读侧可疑区间强制回源，写侧主动污染缓存

**它是什么**：index 用 lstat 缓存（mtime/size/inode）判断文件是否改动。但「修改后写入 index，又在同一时钟粒度内再次原地修改」会让缓存误判 clean（racy-git.adoc 原文称 "racily clean"）。防御分两侧：读侧 `is_racy_stat()`（read-cache.c:492）判「条目 mtime ≥ index 文件自身 mtime」为可疑（纳秒分支在 :496-498，`useNanosec` 开启时 `sec` 相等还要比 `nsec <=`），可疑条目强制内容比对；写侧把 racily clean 条目的 `sd_size` 截断为 0 落盘——`ce_match_stat_basic()`（:448）末尾看到「size=0 但 oid 不是空 blob」即报 DATA_CHANGED（:483-489）。

**为什么这么设计**：单靠读侧时间戳比对有个漏洞——后续写 index 会刷新 index 文件自身 mtime，把可疑窗口关掉，之前漏网的 false-clean 从此永远漏下去（racy-git.adoc 明确推演了这个序列）。写侧 smudge 是釜底抽薪：把缓存值主动改成「永不匹配」的值（size=0），后续任何 stat 比对必然失配，逼出内容回源。**读侧拦截短期窗口，写侧销毁长期隐患**，两层共同把一个时钟精度问题彻底关死。代价是可疑区间内的文件都会多付一次内容 hash——窗口极短，均摊可忽略。

**代码锚点**：`is_racy_stat()`（read-cache.c:492-502，含纳秒分支）、`ce_match_stat_basic()` 的 "Racily smudged entry?" 段（:483-489）、`is_racy_timestamp()`/`match_stat_data_racy()`（:504-518）、racy-git.adoc 的两步防御原文与漏洞推演。

**可迁移场景**：一切「用 stat/时间戳做缓存失效判断」的系统（构建缓存、模板编译缓存、rsync 类增量工具）都面临同款竞态：读侧对「缓存时间 ≥ 基准时间」的可疑区间强制回源，写侧把可疑条目主动改成必失配值，双保险缺一不可。

### 4. 磁盘结构防御式读取：不 cast 结构体，逐字段 get_be32

**它是什么**：index v2/v3/v4 的磁盘格式有对齐差异，`create_from_disk()`（read-cache.c:1807）的注释明确禁止把磁盘缓冲 cast 成 `struct ondisk_cache_entry *`——「index v4 中缓冲可能不对齐到 4 字节边界，必须逐字段从非对齐内存读取」。实现全部走 `get_be32(ondisk + offsetof(...))` 逐字段解出，路径名长度用 `ondisk_ce_size()` 按实际 flags 计算（:1719）。

**为什么这么设计**：磁盘格式是**持久契约**（要兼容十几年前的二进制文件），内存结构是**实现细节**（可以随意演进）。两者之间任何强耦合 cast 都会把「内存布局改变」升级成「读坏历史文件」。逐字段读取虽然慢，但 index 读取只在命令启动时发生一次，用一次性开销换跨版本稳定。这也让 v4 的路径前缀压缩（尾随 name 长度可变）可以无痛共存于同一解析函数。

**代码锚点**：`create_from_disk()` 注释与实现（read-cache.c:1797-1890）、`struct ondisk_cache_entry`（:1693）、`ondisk_ce_size()`（:1719）；磁盘布局契约见 gitformat-index.adoc（ctime/mtime/uid/gid/size/OID/flags：1-bit assume-valid、2-bit stage、12-bit name length；v3 扩展 flags 含 skip-worktree 与 intent-to-add）。

**可迁移场景**：任何要持久化二进制格式的模块（WAL、快照文件、序列化缓存）都该立这条规矩：磁盘结构体只做格式文档，读取一律逐字段解码；格式演进靠 flags/版本字段分支，绝不复用旧字段。

### 5. delta 双编码：pack 内用 ofs-delta 省空间且抗 GC，跨 pack 用 ref-delta

**它是什么**：packfile 的 delta 对象有两种编码（gitformat-pack.adoc:119-124）：OBJ_REF_DELTA（类型 7）直接编码 base 对象的完整 oid；OBJ_OFS_DELTA（类型 6）编码 base 在**同一 pack 内**的负相对偏移。

**为什么这么设计**：ref-delta 的 base 可能不在本 pack（跨 pack 引用），通用但留下「base 被 repack 而引用残留」的悬挂风险，需要额外补齐逻辑；ofs-delta 把 base 钉死在本 pack 内部——省掉 20 字节 oid，更重要的是 pack 自包含性成立：**repack/删除旧 pack 永远不会拆散 delta 链**。这是用「约束 base 的存在范围」换「存储组织的自由度」：越层的对象 GC 可以整 pack 一起重写，不必担心把 delta 基座删掉。

**代码锚点**：OBJ_OFS_DELTA(6)/OBJ_REF_DELTA(7) 类型定义与 ofs/ref 语义对比（Documentation/gitformat-pack.adoc:82-83 与 :119-124）、delta 链条数限制说明（同文件 :651 附近）。

**可迁移场景**：增量备份、容器 layer 存储、去重块存储等「差异压缩 + 定期重组」系统，优先选「组内相对偏移」而非「全局引用」表达依赖，让重组单元自包含，GC 与迁移粒度直接对齐。

## 精华提炼 / 可迁移清单

1. 把「类型 + 长度」编进 hash 输入，一个 oid 同时完成身份、完整性、类型三件事——内容寻址系统不需要独立元数据表。
2. 多后端存储用 C 函数指针表 + 枚举索引分发，新布局只填新表，调用侧零改动；调试包装（装饰器函数）顺手挂在分发处。
3. 文件系统上做事务的三段式：锁全部 → 全部写临时文件 → prepare 暴露一切失败 → 最后一刻逐个 rename；嵌套存储严格执行固定锁序。
4. 高频读缓存做成「可失效快照」：mmap 全量 + stat 版本校验 + 持锁路径免校验；Windows 上 mmap 阻止删除文件，必须留拷贝退路。
5. 内容寻址 + GC 共存时，命中即 utime 刷新 mtime「续命」代替重写；freshen 失败必须回退完整写入，竞态窗口写进接口注释。
6. 生命周期绑定的海量小对象用 slab 池（1024 节点/块），分配摊薄到 1/1024，销毁整池 free，不逐个归还。
7. 开放寻址表命中时把条目 swap 到探查起点：访问频率自动塑造物理布局，一行代码白拿常数级提速。
8. 时间戳缓存的竞态要双向防御：读侧对可疑区间强制内容回源，写侧把可疑条目主动改成必失配值——单侧防御必有漏洞推演。
9. 二进制持久格式的铁律：磁盘布局只做契约文档，读取逐字段解码不 cast 结构体；内存结构可以随便演进，历史文件永远可读。
10. 增量/去重存储优先「组内相对偏移」表达依赖而非全局引用，让重组单元自包含，GC 粒度与迁移粒度天然对齐。

## 边界与代价

- **类型安全靠运行时纪律**：C 没有继承，四种对象子类型互转依赖 `object_as_type()` 的运行时校验与开发者自觉，flag 位靠 object.h 的注释地图人工防冲突——这套纪律在二十年间被证明可维持，但移植到新团队未必。
- **files 后端的物理极限**：每引用一个文件（外加一个 reflog 文件）在小 IO 设备与网络盘上代价高昂，这正是 reftable 文档（Documentation/technical/reftable.adoc）开头写明的动机；但双后端并存期，同一仓库迁移格式仍是一次性重写操作，非平滑热切换。
- **SHA-1 过渡负担**：hash-function-transition（Documentation/technical/hash-function-transition.adoc）仍在进行，SHA-256 仓库与 SHA-1 互操作要转换层（object-file-convert.c 存在即为此事），双 hash 抽象（`the_hash_algo`）渗透全部对象代码。
- **racy 防御依赖时钟假设**：读侧时间戳比对假设 index 文件 mtime 不会早于任何条目 mtime，极端 clock skew（跨文件系统挂载、快照回滚）下仍可能误判，文档承认最终兜底是内容比对——时间戳缓存永远只是加速器，不是真相源。
- **git/git 只是镜像**：publish-only，真实开发在邮件列表；引用 GitHub star、PR、issue 数据讨论「Git 社区」都会失真。

## 关联阅读

- [Redis：单线程事件循环与数据结构特化的极致](../2026-12-10-redis/README.md)（C / 存储与数据库）：同为「数据表示极致优化」的 C 工程。对照点：Redis 把类型编码做进对象头（robj 的 type/encoding 字段 + 按需转换编码），Git 把类型编码进 hash 输入；Redis 面向「活数据」的在线变换，Git 面向「死数据」的不可变寻址——两类对象模型放在一起读，能看清「类型信息放哪」这个根本问题的两种答案。
- [Julia：四层渐进类型分派漏斗](../2026-12-18-julia/README.md)（Julia / 编译器与语言）：Julia 用 world age 把「不可变快照 + 并发读」做成无锁；Git 用内容寻址把「不可变历史 + 并发写」做成无协调。两者共同点是**用不可变性消除锁**，但一个靠版本轴、一个靠地址即内容，互为镜像。
