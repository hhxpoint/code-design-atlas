## 一句话定位

这篇精读 Linux 内核的 RCU（Read-Copy-Update）子系统，学的是**如何在读多写少的共享数据结构上，把读者的同步开销压到近乎零，却仍能让写者安全地回收内存**。它不是锁的替代品，而是一套把「互斥」偷换成「时间边界」的契约：读者不排斥写者，写者只等旧读者退场。这套契约的实现把合并树、单调序号、每 CPU 分片、编译期类型注解和调度器钩子缝在一起，是工程史上最值得逐行拆解的无锁回收状态机之一。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | Linux Kernel（`torvalds/linux`） |
| Star / 主分支 | 257,871（现场核实）；`master`，当前 HEAD `a79543c10b20` |
| 语言 / 许可证 | C（辅以汇编、Rust）；GPL-2.0 |
| 起始与作者 | 1991 年 Linus Torvalds 发起；RCU 由 Paul E. McKenney 与 Jack Slingwine 于 1990 年代初在 DYNIX/ptx 提出，2002 年进入 Linux 2.5 |
| 解决的痛点 | SMP 机器上读多写少的内核数据结构（目录项缓存、路由表、VFS 等）若用读写锁，读者之间的缓存行乒乓和原子操作本身就比业务逻辑更贵 |
| 一手材料 | `Documentation/RCU/whatisRCU.rst`、`Documentation/RCU/Design/Requirements/Requirements.rst`、`Documentation/RCU/Design/Data-Structures/Data-Structures.rst`、`Documentation/RCU/Design/Memory-Ordering/Tree-RCU-Memory-Ordering.rst`、`kernel/rcu/*` |

## 它面对的核心难题

传统读写锁把「读者安全」建立在**读者排斥写者**上：只要读者持有锁，写者就不能原地修改或释放对象，于是每个读者都必须执行一次原子加/减，并在共享锁字上制造 cache line  bouncing。Linux 内核里路径查找（`fs/dcache.c`）、网络转发、调度统计这类场景读占比极高，锁字争用会直接吃掉多核扩展性。

RCU 的破局点来自一个反直觉的观察：**问题不在于读者可能看到旧版本，而在于写者可能在读者还看着的时候把旧版本 freed**。因此不需要让读者挡住写者，只需要把一次更新切分成两个阶段——`Documentation/RCU/whatisRCU.rst:78-115` 原文定义得很清楚：先「移除」（removal，摘除指针，读者此后只能拿到新版本或仍持有旧版本），再「回收」（reclamation，必须等所有在移除阶段之前就已经活跃的读者退出）。硬件对单个对齐指针的原子读写保证了读者绝不会看到一个撕裂的引用，所以移除阶段可以与读者完全并发。

由此逼出三个彼此拉扯的约束：

1. **读侧要极轻**：生产配置 `CONFIG_PREEMPTION=n` 下 `rcu_read_lock()` 必须零开销（`Requirements.rst:78-81`），连原子指令都不能有；这意味着读者几乎不向系统上报自己「正在读」。
2. **写侧却必须精确知道「旧读者都走了」**：读者不上报，宽限期（grace period, GP）检测器只能从调度器、中断、idle 等**间接信号**推断静止状态（quiescent state, QS），而且要在几千核的机器上扩展得起来。
3. **等待本身不能拖垮写者**：`synchronize_rcu()` 会阻塞，回调密集时不能让写者睡眠，于是还需要 `call_rcu()` 异步回调与软中断/内核线程上的批量执行。

这三条约束共同决定了 RCU 的形态：一个极薄的读侧契约，配上一台极厚、完全位于热路径之外的宽限期状态机。

## 整体架构

```mermaid
flowchart TB
    subgraph Readers["读侧热路径（几乎零同步）"]
        R1["rcu_read_lock() / rcu_read_unlock()"]
        R2["rcu_dereference() + list_for_each_rcu()"]
        R3["调度器钩子：rcu_note_context_switch()"]
        R1 --> R2 --> R3
    end

    subgraph Updaters["写侧：两阶段更新"]
        U1["1. 摘除引用 rcu_assign_pointer() / list_del_rcu()"]
        U2["2a. 阻塞等待 synchronize_rcu()"]
        U3["2b. 异步回收 call_rcu(head, func) / kfree_rcu()"]
        U1 --> U2 --> U4["宽限期结束才释放 kfree() / __d_free()"]
        U1 --> U3 --> U4
    end

    subgraph Core["RCU 核心状态机（kernel/rcu/）"]
        RD["struct rcu_data（每 CPU）\ngp_seq / cpu_no_qs / cblist 四段回调"]
        RN["struct rcu_node 合并树\nqsmask 位图 / gp_seq / blkd_tasks"]
        RS["struct rcu_state\n全局 gp_seq / gp_flags / gp_kthread"]
        GP["rcu_gp_kthread 状态机\nrcu_gp_init → rcu_gp_fqs_loop → rcu_gp_cleanup"]
        RD -->|"最后一人上报才上移一层"| RN -->|"根 qsmask 归零"| RS
        RS --> GP -->|"广播新 gp_seq 下行"| RN --> RD
    end

    subgraph Consumers["内核子系统实例"]
        VFS["fs/dcache.c\nhlist_bl_for_each_entry_rcu / call_rcu"]
        SCHED["kernel/sched/core.c\n上下文切换即 QS 来源"]
    end

    R3 -->|"QS 事件"| RD
    U2 -->|"登记 GP 请求"| RS
    U3 -->|"本 CPU 入队"| RD
    RD -->|"回调就绪后批量 invoke"| U4
    VFS --> R1
    VFS --> U3
    SCHED --> R3
```

数据流与控制流是分离的：**控制流**由 GP kthread 从根向叶广播 `gp_seq` 推进，再由每 CPU 的 `rcu_data` 在调度时钟中断里脏读比对；**数据流**则是叶到根的 `qsmask` 位图归约，只有某一层最后一个 CPU 报告静止状态，才会把消息向父节点上移一层（`Documentation/RCU/Design/Data-Structures/Data-Structures.rst:90-115`）。读侧与写侧之间不直接通信，唯一的隐式信道就是宽限期。

## 架构设计思想

### 思想一：把「互斥」改写成「时间边界」，让读侧只承诺不跨宽限期

**它是什么**：RCU 不提供 `rcu_write_lock()`，也不让读侧阻塞写者。`rcu_read_lock()` 只圈定一个时间区间，承诺该区间内持有的引用会在宽限期结束前释放；写者把更新拆成「摘除指针」和「等待宽限期后再回收」两部分。`Documentation/RCU/whatisRCU.rst:78-115` 与 `include/linux/rcupdate.h:798-853` 给出了这个契约，`fs/dcache.c:453-470` 的 `dentry_free()` 是它在内核里的真实落点：目录项从哈希桶摘除后，不直接 `__d_free()`，而是 `call_rcu(&dentry->d_rcu, __d_free)`，只有 `DCACHE_NORCU` 标记的对象才允许立即释放。

**为什么这么设计**：读写锁让读侧的代价随写者活跃度波动，而 RCU 让读侧代价与写者完全解耦——`Requirements.rst:750-785` 明确写道「`rcu_read_lock()` 和 `rcu_read_unlock()` 都不排斥更新，它们只阻止宽限期结束」。代价是写者必须承受延迟回收：对象的物理释放在时间上被推后，内存占用出现滞后峰值，且写者不能原地修改读者正在看的字段。这个交换只在「读远多于写、且对象允许延后释放」时划算。

**代码锚点**：`Documentation/RCU/whatisRCU.rst:78-115`；`include/linux/rcupdate.h:844-853`（`rcu_read_lock`）；`kernel/rcu/tree.c:3398-3401`（`call_rcu`）；`fs/dcache.c:453-470`（`dentry_free`）。

**可迁移场景**：路由表、服务发现快照、配置热更新、只读索引的并发切换。做法是先原子替换指向新快照的指针，再把旧快照丢进 epoch 回收队列，而不是给每次查询加读写锁。

### 思想二：合并树把「等所有 CPU」压成「每层最后一人上报」

**它是什么**：全局宽限期天然要求所有 CPU 都经过一次静止状态，如果每个 CPU 都去抢同一把根锁，锁争用会随核数线性恶化。RCU 用 `struct rcu_node` 组成一棵 `rcu_state.node[NUM_RCU_NODES]` 的合并树（`kernel/rcu/tree.h:339-345`）：每个叶子节点覆盖一组 CPU，用 `qsmask` 位图记录谁还没报 QS；某 CPU 报 QS 时清掉自己的位，**只有当 `qsmask` 归零、自己是本层最后一个时**，才以 `rnp->grpmask` 的身份向父节点继续上报（`kernel/rcu/tree.c:2373-2430` 的 `rcu_report_qs_rnp`）。

**为什么这么设计**：`Data-Structures.rst:101-119` 算过这笔账——叶扇出 16、根扇出 64 时，16 次叶上报才 1 次上移，64 次上移才 1 次到根，所以「无论系统有多少 CPU，每个宽限期最多 64 次访问走到根」，根锁争用有硬上界，合并树像一个减震器。叶扇出刻意比上层小，是因为叶子要处理 QS、dyntick-idle、热插拔、阻塞任务等多类事件，锁竞争更激烈；`kernel/rcu/Kconfig:185-217` 把 `RCU_FANOUT` 默认设为 64（64 位）、`RCU_FANOUT_LEAF` 默认设为 16，并说明 NUMA 机器可调以对齐硬件边界。代价是状态不是全局原子一致的：GP 开始/结束的消息沿树缓慢传播，各 CPU 对「现在第几个 GP」的认知允许短暂不一致（`Data-Structures.rst:145-150`）。

**代码锚点**：`kernel/rcu/tree.h:35-125`（`struct rcu_node` 的 `qsmask`/`grpmask`/`level`/`parent`）；`kernel/rcu/tree.h:339-345`（`struct rcu_state` 的 `node[]`/`level[]`）；`kernel/rcu/tree.c:2373-2430`（`rcu_report_qs_rnp`）；`kernel/rcu/Kconfig:185-217`。

**可迁移场景**：任何需要「全局收敛点」的并行系统——分布式 barrier、多分片 GC 的 STW 同步、大规模批处理的完成检测。用分层的「最后完成者向上归约」替代全员抢同一把锁或同一个计数器。

### 思想三：单调 `gp_seq` 状态字把「宽限期是否结束」降为整数比较

**它是什么**：RCU 把宽限期编号与进行中状态打进同一个 `unsigned long`：`kernel/rcu/rcu.h:20-27` 说明低 2 位存控制标志、高位存 GP 计数，`rcu_seq_start()`（`:102-108`）、`rcu_seq_end()`（`:117-121`）、`rcu_seq_snap()`（`:134-143`）、`rcu_seq_done_exact()`（`:174-180`）构成一套单调序号原语。这份序号被复制到 `rcu_state.gp_seq`、`rcu_node.gp_seq`、`rcu_data.gp_seq` 三层（`tree.h:45,191,372`）；每 CPU 在 `note_gp_changes` / `__note_gp_changes`（`tree.c:1270-1338`）里先用无锁读比对 `rdp->gp_seq == rnp->gp_seq`，只有不同才去抢叶节点锁做同步。polled API（`get_state_synchronize_rcu_full` / `poll_state_synchronize_rcu_full`）甚至完全不需要回调或阻塞，只拿一个 cookie 轮询序号。

**为什么这么设计**：读侧和中断路径禁止取全局锁，但「第 N 个宽限期结束了没有」是一个必须到处判断的问题。把答案编码成单调递增的整数，就能让每个核心持有一份宽松同步的本地副本，用一次 `ULONG_CMP_GE` 完成判断，把「全局事件感知」变成纯本地读。代价是回绕处理极其讲究：`rcu_seq_done_exact` 的注释解释了 `rcu_state.gp_seq` 领先根 `rnp->gp_seq` 最多两个 GP 时必须留 `(ULONG_MAX/2)` 保护带，`struct rcu_data` 还要维护 `gpwrap` / `gpwrap_count` 字段（`tree.h:196-197`，`tree.c:804`）应对绕回。

**代码锚点**：`kernel/rcu/rcu.h:20-27,102-180`；`kernel/rcu/tree.h:38,168,348`；`kernel/rcu/tree.c:1270-1338`（`__note_gp_changes` / `note_gp_changes`）；`kernel/rcu/tree.c:1870-1881`（`rcu_gp_init` 中 `rcu_seq_start` 与热插拔扫描的严格顺序）。

**可迁移场景**：epoch-based reclamation、无锁快照的「何时可安全释放」判断、跨线程版本可见性协议。与 Julia 的 world age（`../2026-12-18-julia/README.md`）和 etcd 的 `(Main,Sub)` Revision（`../2026-12-22-etcd/README.md`）同属「用单调版本轴替代全局锁」这一族，但 RCU 的序号还要兼顾低 2 位状态机与轮询 API 的假阳性防护。

### 思想四：编译期配置分叉 + 协调线程外置，把复杂状态机彻底移出热路径

**它是什么**：`CONFIG_PREEMPT_RCU` 决定 `rcu_read_lock()` 走哪条实现：抢占式内核调用 `tree_plugin.h:410-419` 的 `__rcu_read_lock()`（自增 `current->rcu_read_lock_nesting`），非抢占式内核走 `include/linux/rcupdate.h:110-113` 的 `preempt_disable()`，而在 `!CONFIG_PREEMPT_COUNT` 下它只是 `include/linux/preempt.h:323` 的一条 `barrier()`。与此同时，所有重活——初始化 GP、强制静止状态、清理回调、热插拔扫描——都收拢进单线程状态机 `rcu_gp_kthread()`（`tree.c:2305-2336`），按 `RCU_GP_WAIT_GPS → RCU_GP_INIT → RCU_GP_WAIT_FQS → RCU_GP_CLEANUP` 的顺序循环（`tree.h:456-464` 定义九个 `gp_state`）。

**为什么这么设计**：把「读者零开销」当作硬指标，就不可能让读侧参与任何分布式状态收敛；于是把正确性必须付出的锁、内存屏障、遍历全部挪到后台内核线程与调度时钟中断里。代价是宽限期完成时间不再是确定性的：它依赖 kthread 被唤醒、依赖调度器 tick、依赖 FQS（force quiescent state）超时兜底，`rcu_gp_fqs_loop`（`tree.c:2092-2178`）就是在等不到自然 QS 时周期性地催促 stubborn CPU，甚至设置 `set_need_resched_current()`（`tree.c:2741-2745`）。这也是为什么 RCU 比「读者完全无感」的 Ideal 实现复杂数千行。

**代码锚点**：`include/linux/rcupdate.h:89-113`；`include/linux/preempt.h:323`；`kernel/rcu/tree_plugin.h:410-440`；`kernel/rcu/tree.c:2305-2336`；`kernel/rcu/tree.c:2092-2178`；`kernel/rcu/tree.h:456-464`。

**可迁移场景**：设计高性能服务时，把「正确性协调」从请求热路径剥离到单线程 controller/event loop（如 etcd 的 Leader 协调、Flink 的 CheckpointCoordinator），热路径只留最轻的标记与入队；但要配套设计超时强制与 stall 检测，否则协调线程一旦卡住，整个回收链停摆。

### 思想五：用编译期地址空间注解 + 运行期 lockdep 夹住 C 语言的契约漏洞

**它是什么**：C 没有所有权类型，RCU 用三道防线把「忘记加 `rcu_read_lock()` / 直接用普通指针解引用」尽量前移：一是把 `__rcu` 定义成 sparse 的 `noderef, address_space(__rcu)` 注解（`include/linux/compiler_types.h:50`；Clang 构建下退化为 `BTF_TYPE_TAG(rcu)`，`:76`），并让 `rcu_check_sparse()`（rcupdate.h:480-485）与 `rcu_assign_pointer()` / `__rcu_dereference_check()`（`:508-516,:567-573`）校验指针是否被正确标注；二是 `RCU_LOCKDEP_WARN` 在 `rcu_dereference_check()` 里检查调用者是否真的处于读侧临界区或持有指定锁；三是 `CONFIG_PROVE_RCU_LIST` 让 `__list_check_rcu()`（`include/linux/rculist.h:78-85`）在遍历 RCU 链表时断言 reader 身份。

**为什么这么设计**：RCU 的正确性依赖「API 必须成对、按语义使用」这种无法由类型系统自然表达的约束，而一旦用错，后果是静默的 use-after-free，不是编译错误也不是立刻崩溃。`rcu_assign_pointer()` 的注释（`rcupdate.h:536-565`）甚至专门警告 `RCU_INIT_POINTER()` 省掉了屏障，「用错会产生无法诊断的内存破坏」。把契约同时编码进 sparse 注解、lockdep 图和命名约定，是在 C 的能力边界内把误用成本降到最低的现实方案。

**代码锚点**：`include/linux/compiler_types.h:50,76`；`include/linux/rcupdate.h:480-485,508-516,536-573,660-662`；`include/linux/rculist.h:78-85`。

**可迁移场景**：在 C/C++/Rust unsafe 边界上写无锁结构时，为「受保护指针」建立专门的标注类型与访问宏，并配套 debug 模式断言（锁持有、epoch 活跃、线程归属），不要指望 code review 能长期拦住所有误用。

## 代码设计思想

### 1. 发布与读取的屏障不对称：只在写侧付 `smp_store_release`

`rcu_assign_pointer()`（`include/linux/rcupdate.h:567-573`）把值先转成 `uintptr_t`，若编译期可判定为 NULL 常量就只用 `WRITE_ONCE()`，否则调用 `smp_store_release(&p, RCU_INITIALIZER(...))`；对应的 `__rcu_dereference_check()`（`:508-516`）只做 `READ_ONCE(p)`、lockdep 检查和 sparse 校验，在多数架构上靠地址依赖顺序即可，不插读侧屏障。这个不对称是刻意的：读次数比写高几个数量级，屏障成本应该压在写者身上。同文件注释还把「只执行一次参数求值」列为宏的硬性要求（`rcupdate.h:555-564`），避免带副作用的表达式被 `typeof()` 之外的展开重复计算。

### 2. 四段回调链表：入队时保守估计，后续再「加速」与「推进」

`struct rcu_segcblist` 把本 CPU 的回调按就绪程度分成 `RCU_DONE_TAIL` / `RCU_WAIT_TAIL` / `RCU_NEXT_READY_TAIL` / `RCU_NEXT_TAIL` 四段，配一个 `gp_seq[]` 数组记录每段对应的完成 GP（`include/linux/rcu_segcblist.h:25-58`）。`rcu_accelerate_cbs()`（`kernel/rcu/tree.c:1140-1170`）的注释点破了设计动机：入队时想拿到精确的全局 GP 号需要抢全局锁，为了扩展性只能保守估计，等拿得到更准确的 `get_state_synchronize_rcu_full()` 时再用 `rcu_segcblist_accelerate()`（`kernel/rcu/rcu_segcblist.c:544-600`）把后面的段向前合并、提前唤醒；`rcu_advance_cbs()`（`tree.c:1216`）则把已完成 GP 的段推进到 DONE。迁移价值：任何「入队路径要极快、但精确调度信息获取很贵」的延迟队列，都可以用分段+保守估计+事后修正来避免热路径抢锁。

### 3. `rcu_head` 嵌入对象内部，并且「重复提交」主动泄漏而非破坏内存

回调节点不是调用 `call_rcu()` 时另分配的，而是嵌在受保护对象里——`fs/dcache.c:453-470` 的 `dentry->d_rcu` 就是例子，这也解释了 `Data-Structures.rst:182-184` 为什么说 `rcu_head` 是「唯一由 RCU 用户分配和管理的结构」。`__call_rcu_common()`（`kernel/rcu/tree.c:3282-3297`）先校验对齐与 `func` 非空，再用 `debug_rcu_head_queue()` 检测同一个 `rcu_head` 被重复提交：一旦命中，不是尝试修复或释放，而是把 `head->func` 改写成 `rcu_leak_callback` 并打印栈——**宁可泄漏一个对象，也绝不让同一节点两次进入回调链表造成链表自环与二次释放**。这个取舍和 Git 的 `freshen_file` 刷 mtime 一样，属于「正确性优先于资源完美回收」的工程判断。

### 4. 每 CPU 分片 + 按写者角色对齐缓存行，消除 false sharing

`kernel/rcu/tree.c:81` 用 `DEFINE_PER_CPU_SHARED_ALIGNED(struct rcu_data, rcu_data)` 为每个 CPU 分配独立且缓存行对齐的 `rcu_data`。更进一步，`struct rcu_data` 内部按**谁会写它**再切缓存行：`kernel/rcu/tree.h:251,258,275` 把 `nocb_bypass_lock`（`call_rcu` 调用者写）、`nocb_gp_lock`（GP kthread 写）、`nocb_gp_rdp`（CB kthread 写）分别用 `____cacheline_internodealigned_in_smp` 隔开；`tree.h:128` 的 `fqslock` 同样独占缓存行。这不是为了省内存，而是因为同一结构里的不同字段被不同 CPU 高频改写，逻辑上不共享、物理上若共处一行就会互相 invalidate。

### 5. 抢占式读端的「延迟记账」与阻塞任务老化链表

`__rcu_read_lock()`（`kernel/rcu/tree_plugin.h:410-419`）只做 `current->rcu_read_lock_nesting + 1` 加一条 `barrier()`；只有当 readers 在临界区内被抢占或阻塞时，`rcu_read_unlock_special()`（`:749`）才把任务登记到所属叶 `rcu_node` 的 `blkd_tasks` 链表。`tree.h:88-113` 注释说明任务从链表头部插入、向尾部「老化」，`gp_tasks` 指向阻塞当前 GP 的第一个任务，`boost_tasks` 配合 `rt_mutex boost_mtx` 做优先级提升以防低优先级读者拖慢宽限期。用任务本地字段承载常见路径、把全局登记推迟到罕见路径，是「fast path specialization」的典型写法；代价是 `rcu_read_unlock_special` 的慢路径极难测全，需要 `rcutorture.c` 专门做压力验证。

### 6. 复用调度器事件作为静止状态来源，冷热路径双向挂钩

`kernel/sched/core.c:7351` 在 `__schedule()` 里直接调用 `rcu_note_context_switch(preempt)`；`kernel/rcu/tree.c:2730-2750` 的 `rcu_sched_clock_irq()` 在调度时钟中断里读 `rcu_data.rcu_urgent_qs`、`raw_cpu_inc(rcu_data.ticks_this_gp)`，必要时置 `set_need_resched_current()` 催出一次上下文切换。读者不需要主动报告 QS——抢占发生、上下文切换、进入 idle、进入用户态，都被 `rcu_is_cpu_rrupt_from_idle()` 和 dynticks 快照（`tree.c:295-333` 的 `rcu_watching_snap_in_eqs`）识别为静止状态。迁移时注意这种设计的另一面：它把 RCU 与调度器深度耦合，任何新增的 CPU 空闲态或中断返回路径都必须同步审查 RCU 的推断是否仍成立。

## 精华提炼 / 可迁移清单

1. 把「不能同时访问」改写成「旧引用何时可以安全销毁」，读者的同步成本就能与写者解耦。
2. 全局屏障用分层位图归约：只有每层的最后一个参与者上移，根锁争用才有与规模无关的上界。
3. 用单调序号（低几位做状态、高位做计数）广播全局阶段，让每个工作单元持本地副本做无锁比较。
4. 热路径只留标记与入队，把协调、遍历、强制超时全部外置到专用线程或后台循环。
5. 延迟队列入队时允许保守估计，后续再用精确信息做合并与加速，不要为了精确而让热路径抢全局锁。
6. 回收节点嵌入被管理对象内部；检测到重复提交时主动泄漏并报警，绝不冒险修复成破坏性状态。
7. 按「哪个执行体会写这块内存」划分缓存行，而不是只按数据结构边界划分。
8. 在 C/unsafe 边界上，用标注类型、编译期检查和调试期断言三道防线兜住无法靠类型系统表达的并发契约。

## 边界与代价

- **「零开销读侧」是有配置前提的**：只有 `CONFIG_PREEMPTION=n` 时 `rcu_read_lock()` 才退化为 `barrier()`（`include/linux/preempt.h:323`）；`CONFIG_PREEMPT_RCU` 下每次进入/退出都要读写 `current->rcu_read_lock_nesting`，还要在最外层检查 `rcu_read_unlock_special`（`tree_plugin.h:410-440`）。`Requirements.rst:78-81` 说的「exactly zero overhead」明确限定在生产型非抢占内核。
- **RCU 不提供读写互斥，也不保证「返回后没有读者」**：`Requirements.rst:750-830` 反复强调 `rcu_read_lock()` 不排斥写者，`synchronize_rcu()` 只等旧读者、不等新读者；一个宽限期也不划分读侧临界区的先后顺序。若读者需要把引用带出临界区继续使用，必须自己叠加引用计数或 kref，不能指望 RCU 兜底。
- **写者延迟与回调积压是真实成本**：`CONFIG_RCU_LAZY` 下 `call_rcu()` 默认可能拖数秒才启动 GP 以省电，延迟敏感代码得改用 `call_rcu_hurry()`（`kernel/rcu/tree.c:3312-3332,3387-3401`）；`whatisRCU.rst:235-250` 还明确提醒 `call_rcu()` 不像 `synchronize_rcu()` 那样自带更新速率节流，调用方必须自行限流，否则慢 GP 期间回调会无限堆积，`rcu_state.cbovld` 和 NOCB 卸载机制（`tree.c:2098-2104`）就是为此打的补丁。
- **内存序证明与热插拔顺序极其脆弱**：`Tree-RCU-Memory-Ordering.rst:49-90` 说明整棵锁链必须靠 `smp_mb__after_unlock_lock()` 在 PowerPC 等弱序架构上补齐，否则连轮询 API 的正确性都保不住；`Requirements.rst:1960-2005` 与 `tree.c:1870-1881` 用一整张竞态时序图说明 `rcu_seq_start()` 必须严格早于 CPU hotplug 扫描，否则新上线 CPU 会被当前 GP 漏掉，直接导致 use-after-free。这类「顺序本身就是正确性」的细节，是复制该模式时最容易踩坑的地方。
- **适用边界**：读多写少、对象释放可延迟、读者临界区短且不显式阻塞（RT 内核下仅允许带优先级继承的 spinlock，`rcupdate.h:830-838`）。写密集、要求释放立即生效、或读者必须长时间持有引用的场景，应改用引用计数、事务或带版本 GC，而不是硬套 RCU。
- **验证成本不可低估**：源码树里 `kernel/rcu/rcutorture.c`、`rcuscale.c`、`refscale.c` 与 `CONFIG_PROVE_RCU` 构成了庞大的验证设施，说明这类机制的正确性不能靠单元测试保证，需要长期随机化压力测试与形式化意图文档（Requirements.rst 2891 行）配套。

## 关联阅读

- [Tokio](../2026-12-12-tokio/README.md)：同样追求低开销调度，但 Tokio 用协作式预算与显式 yield 让任务主动让出执行权；RCU 反过来从调度器与中断事件**被动推断**静止状态，读者不主动协作。
- [etcd](../2026-12-22-etcd/README.md)：`Revision{Main,Sub}` 与 `gp_seq` 都是单调版本轴，但 etcd 的 Revision 用于事务边界与历史读，必须持久化进 WAL；`gp_seq` 只存在于内存，低 2 位还兼做 GP 状态机，并用 `ULONG_CMP_*` 处理回绕。
- [Julia](../2026-12-18-julia/README.md)：world age 用单调版本轴实现无锁快照与 backedge 递归截断，和 RCU 的「读者看到一致的旧世界」思想同源；差异在于 Julia 由编译器在方法查找时校验 world age，RCU 则由内核调度器在运行时推断宽限期。
- [CPython](../2026-12-25-cpython/README.md)：free-threaded 构建的 QSBR（Quiescent State Based Reclamation）是 RCU 在用户态运行时里的近亲，同样靠静止状态追踪回收；CPython 额外叠加了栈值标记指针与引用计数，而 RCU 完全依赖内核对执行状态的全局可见性。
- [gRPC](../2026-12-23-gRPC/README.md)：Combiner 用 MPSC 执行权移交替代锁阻塞，与 RCU 合并树「最后一人上移」都是把高并发争用收敛成串行化点的策略；前者收敛的是执行权，后者收敛的是全局进度信息。
- [Git](../2026-12-19-git/README.md)：`racy-git` 用读写双向防御处理 mtime 精度不足，与 RCU 的 publish/subscribe 内存序一样，都是把硬件/文件系统的时序不确定性显式纳入正确性证明。
