## 一句话定位

CPython 是「动态语言如何在不放弃语义灵活性的前提下，把解释执行逼近静态编译」这一命题最完整的工程答案。值得学的不是某个优化技巧，而是它把**观测、假设、守卫、去优化、再升级**做成了贯穿字节码布局、内存表示、并发控制和代码生成的统一架构，且每一层都有明确的回退路径。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | CPython（`python/cpython`），Python 语言的参考实现 |
| Star | 76,849（2026-12-25 现场核实 `gh api repos/python/cpython`） |
| 语言 | Python 仓库标签为 Python；核心执行器与对象模型由 C 实现，标准库为 Python |
| 作者 / 起源 | Guido van Rossum 1990 年代初于 CWI 创建，现由 Python 核心开发团队与 PSF 维护；GitHub 仓库创建于 2017-02-10（迁移时间） |
| 当前主线 | `main` 分支 `Include/patchlevel.h` 为 3.16.0a0（2026-12-24 提交 `b29e39aaaca9`） |
| 许可证 | PSF License（见仓库根 `LICENSE`：`A. HISTORY OF THE SOFTWARE`） |
| 解决的痛点 | 动态类型 + 对象全堆分配 + 引用计数 + 完整反射与 C 扩展 ABI，同时要让真实程序跑得足够快、可调试、可跨架构移植 |

## 它面对的核心难题

Python 的语义约束几乎与所有经典编译优化正面冲突：变量没有声明类型，函数可以被猴子补丁替换，`globals()` 与 `builtins` 在运行时可变，任何用户类都可能重载 `__add__` 或 `__getattribute__`，`sys.settrace()` 与 `sys._getframe()` 要求栈帧随时可观测，C 扩展可以直接读写 `PyObject` 内存布局。静态编译器可以假定「整数加整数就是机器加法」，CPython 却必须在**每一次执行**时证明这个前提仍然成立。

更棘手的是「优化成本本身」：如果为了提速把解释器改成复杂的多层 JIT，冷代码、短脚本、嵌入式场景就要为编译和内存付出净亏损；如果把内联缓存做得很大，字节码体积膨胀又会拉低 CPU 指令缓存命中率，并让 `.pyc` 序列化受机器字节序绑架。

CPython 的答案是一套渐进式契约：**先以极廉价的泛化指令运行，用内联缓存里的计数器观测热点；计数归零才尝试用一次较贵的特化函数把指令改写成假设型快路径；假设被 `DEOPT_IF` 守卫，一旦失效退回泛化版并加大退避间隔；循环热到一定程度再升级为跨指令的 trace 与机器码，且任何时刻都能安全退回 Tier 1**。这套契约同时必须兼容三条并发路线：经典 GIL 构建、3.13 起引入的 free-threaded 构建，以及正在成型的 JIT 构建。

## 整体架构

```mermaid
flowchart TB
    subgraph Frontend["前端：源码 → 代码对象"]
        SRC[".py 源码"] --> AST["Python/ast.c + Python/codegen.c"]
        AST --> CO["PyCodeObject<br/>co_code_adaptive / co_consts / co_exceptiontable / co_executors"]
    end

    subgraph DSL["单一事实源：Python/bytecodes.c"]
        DSL1["op / inst / macro / family / specializing op / tier2 op / DEOPT_IF"]
        GEN["Tools/cases_generator/ 生成"]
        DSL1 --> GEN
    end

    subgraph Tier1["Tier 1：自适应解释器（默认）"]
        CACHE["16-bit _Py_CODEUNIT 指令流<br/>后接 _Py_BackoffCounter + 版本/索引内联缓存"]
        EV["_PyEval_EvalFrameDefault<br/>Python/ceval.c:1270"]
        SPEC["_Py_Specialize_XXX<br/>Python/specialize.c"]
        GUARD["特化指令：DEOPT_IF 守卫 + 无分支快路径"]
        CACHE --> EV --> SPEC --> GUARD
        GUARD -- "假设失效 / unspecialize 退避" --> CACHE
        GEN -. "生成 generated_cases.c.h 与 opcode_metadata" .-> EV
    end

    subgraph Tier2["Tier 2：追踪与执行体（可选 JIT 构建）"]
        TRACE["_PyJit_TryInitializeTracing<br/>dispatch table 切换进 tracing 模式"]
        UOP["_PyJit_translate_single_bytecode_to_trace<br/>微操作 uop 序列"]
        OPT["_PyOptimizer_Optimize / uop_optimize<br/>产出 _PyExecutorObject"]
        EXEC["ENTER_EXECUTOR → _PyTier2Interpreter<br/>或 jit_code copy-and-patch 机器码"]
        TRACE --> UOP --> OPT --> EXEC
        GEN -. "生成 executor_cases.c.h → jit_stencils.h" .-> EXEC
    end

    CO --> CACHE
    EV -- "JUMP_BACKWARD / RESUME 热点计数触发" --> TRACE
    OPT -- "替换循环头指令 + co_executors 登记" --> CACHE
    EXEC -- "EXIT_IF 侧出口 / DEOPT_IF 去优化" --> EV

    subgraph State["正交状态与内存底座"]
        TS["PyThreadState → PyInterpreterState → PyRuntime<br/>eval_breaker 位图 / datastack_chunk"]
        FRAME["_PyInterpreterFrame 连续栈分配<br/>反射时才物化 PyFrameObject"]
        DICT["PyDictKeysObject<br/>dk_version 全局单调版本 / 0 哨兵失效"]
        MEM["引用计数 + 三代循环 GC + PyGC_Head 标记位 + QSBR"]
        TS --> FRAME
        DICT -. "版本守卫" .-> GUARD
        MEM -. "对象生命周期" .-> TS
    end

    EV --> TS
    EXEC --> TS
```

控制流的主轴是「前端产出静态字节码 → Tier 1 就地改写自身 → 热点升级 Tier 2 → 侧出口/去优化回 Tier 1」；数据流则围绕 `PyCodeObject` 的一块连续指令数组展开，指令、内联缓存、特化版本和 executor 索引全部传址原地更新，没有独立的优化 IR 中间文件。

## 架构设计思想

### 思想一：一份字节码 DSL 派生多层执行体，把语义同步问题变成构建期问题

**它是什么**：`Python/bytecodes.c` 用自研 DSL 声明每条指令的栈效应、缓存布局与 C 实现（`op`、`inst`、`macro`、`family`、`specializing op`、`tier2 op`、`DEOPT_IF`、`replicate(8)`），由 `Tools/cases_generator/` 一次性生成 Tier 1 主体 `Python/generated_cases.c.h`、元数据 `Include/internal/pycore_opcode_metadata.h`、指令号 `Include/opcode_ids.h`、跳转表 `Python/opcode_targets.h` 与 Tier 2 微操作 `Python/executor_cases.c.h`；完整 JIT 再从后者编译出 `jit_stencils.h`。

**为什么这么设计**：`Tools/cases_generator/interpreter_definition.md:5-66` 直说了动机——传统 C 解释器把语义、分派、错误处理、追踪和插桩混在一起，一旦要同时维护 Tier 1 解释器、Tier 2 优化器的抽象解释器与机器码后端，重写全部指令既枯燥又必然产生语义漂移。代码生成器把「调试生成器」与「校验 DSL 输入」解耦；`InternalDocs/jit.md:146-149` 进一步指出，改动字节码实现不需要手写 stencils，全部由 `Python/bytecodes.c` 在构建期派生。代价是新增一条指令要按 `InternalDocs/interpreter.md:291-312` 走 `make regen-cases`、同步 `Lib/opcode.py` 并 bump `Lib/importlib/_bootstrap_external.py` 的 `MAGIC_NUMBER`，构建链比手写 C 更重。

**代码锚点**：`Python/bytecodes.c:2228-2329`（`family(LOAD_GLOBAL, INLINE_CACHE_ENTRIES_LOAD_GLOBAL)` 与 `_SPECIALIZE_LOAD_GLOBAL` / `_LOAD_GLOBAL_MODULE` / `macro(LOAD_GLOBAL_MODULE)`）、`Python/bytecodes.c:290`（`replicate(8) pure inst (LOAD_FAST_BORROW, ...)`）、`Tools/cases_generator/interpreter_definition.md:13-25`、`:45-66`、`InternalDocs/interpreter.md:7-12,291-312`、`InternalDocs/jit.md:123-149`、`Python/ceval.c:1276-1280`（`opcode_targets_table`）。

**可迁移场景**：任何需要「前端解释 + 优化执行 + 反射/调试元数据」三套实现的系统——规则引擎、SQL 执行器、DSL 虚拟机、WASM 解释器——都应该先定义一份带栈效应与副作用的指令语义源，再生成执行体与元数据，而不是维护三份手抄的 switch。

### 思想二：自适应特化——用内联缓存把「运行时假设」原地编译进指令自身

**它是什么**：每条可特化指令后面紧跟固定数量的 2 字节 cache entry，第一个 entry 恒为 `_Py_BackoffCounter`。`_PyCode_Quicken` 初始化这些计数器；计数归零时，指令调用 `_Py_Specialize_XXX` 把自己原地改写成同一 `family` 中的特化 opcode（如 `LOAD_GLOBAL → LOAD_GLOBAL_MODULE`），并把 `dk_version`、索引等常量写进缓存槽；特化指令先跑一串 `DEOPT_IF` 守卫，再执行几乎无分支的快路径，失败则 `unspecialize()` 退回泛化版并加大退避。

**为什么这么设计**：动态语言无法在编译期知道类型，但热点指令的操作数类型高度稳定。`InternalDocs/interpreter.md:405-440` 给出了非常务实的收益模型 `Tbase/Tadaptive`：`Tadaptive = (sum(Ti*Ni) + Tmiss*Nmiss)/(sum(Ni)+Nmiss)`，所以设计目标不是「覆盖率越高越好」，而是**同时**压低 `Ti`（守卫后主路径尽量无分支、少指针追逐）与 `Nmiss`（特化集合覆盖常见值）。文档直言 `LOAD_GLOBAL` 接近理想（`Nmiss/sum(Ni) ≈ 0`），而 `LOAD_ATTR`、`CALL_FUNCTION` 难以两全，需要在特化粒度上做工程权衡。把缓存长度约束为「同一 family 内必须相等」（`InternalDocs/interpreter.md:377-380`）则是为了保证改写 opcode 时后续指令地址不变，不需要重算跳转偏移。

**代码锚点**：`Python/specialize.c:64 _PyCode_Quicken`（`:83-114` 按 opcode 分派初始计数器，分支指令填 `0x5555` 交替位）、`Python/specialize.c:379 unspecialize`（借 `_PyOpcode_Deopt[opcode]` 回退并 `adaptive_counter_backoff`）、`Python/specialize.c:1476 _Py_Specialize_LoadGlobal`（`:1480-1487` free-threaded 下避锁）、`Python/bytecodes.c:2233-2244 _SPECIALIZE_LOAD_GLOBAL`、`:2276-2294 _LOAD_GLOBAL_MODULE`（`DEOPT_IF(keys->dk_version != version)` 后直接 `entries[index].me_value`）、`Include/internal/pycore_code.h:67-81 _PyLoadGlobalCache / _PyBinaryOpCache`、`:61-63` 缓存长度与 `MAGIC_NUMBER` 的同步约束、`InternalDocs/interpreter.md:345-440`。

**可迁移场景**：动态配置求值、ORM 字段读取、模板渲染、序列化器的热路径，都可以做「泛化实现 → 记录操作数形态 → 生成带版本守卫的专用闭包/特化函数 → 失效回退」的闭环；前提是有一个像 `dk_version` 这样廉价的失效信号。

### 思想三：Tier 1 → 追踪 → 微操作 → Copy-and-Patch JIT 的渐进升级与有界侧出口

**它是什么**：自适应解释器只能优化单条指令；当 `JUMP_BACKWARD` 或 `RESUME` 的计数器判定循环为热点，`_PyJit_TryInitializeTracing` 切换 dispatch table 进入 tracing 模式，每条指令经 `TRACE_RECORD` 由 `_PyJit_translate_single_bytecode_to_trace` 翻译成 uop 序列；`_PyOptimizer_Optimize` 内的 `uop_optimize` 优化并构造 `_PyExecutorObject`，把循环头指令替换为 `ENTER_EXECUTOR`，执行体挂在 `co_executors` 上。完整 JIT 构建用 `_PyJIT_Compile` 把静态编译的 stencil 补齐运行时常量，填充 `jit_code` 字段；解释器构建则走 `_PyTier2Interpreter`。

**为什么这么设计**：跨指令优化（常量传播、冗余守卫消除）需要一段确定的热路径，但整函数编译既慢又容易在冷分支上白花成本；trace 只记录实际走到的路径，未走到的分支通过 `EXIT_IF` 侧出口退回 Tier 1，而真正的语义违背走 `DEOPT_IF`（不触发新 trace），避免病态反复编译。`Python/optimizer.c:151-157` 用 `MAX_CHAIN_DEPTH` 强制「链首与第 N 个 executor 必须产生进展」，防止侧出口无限串联；`InternalDocs/jit.md:103-109` 说明 executor 还登记在 `executor_blooms`/`executor_ptrs` 数组中，以便依赖值变化后批量失效。`InternalDocs/jit.md:29-35` 特别强调 trace 解释器与自适应解释器通过 dispatch table 切换交错运行，逻辑上两台解释器、实现上仍像一台。

**代码锚点**：`InternalDocs/jit.md:14-67,69-149`、`Python/optimizer.c:100-113`（`ENTER_EXECUTOR` 写入 `co_executors`）、`:129 _PyOptimizer_Optimize`、`:151-157`（`progress_needed` 与 `MAX_CHAIN_DEPTH`）、`:668 _PyJit_translate_single_bytecode_to_trace`、`:1112 _PyJit_TryInitializeTracing`、`Python/ceval.c:1401-1407`（`_Py_jit_entry` 在 `_PyJIT_Entry` 与 `_PyTier2Interpreter` 间选择）、`:1412 _PyTier2Interpreter`、`Include/internal/pycore_optimizer.h:282 _PyUOpExecutor_Type`、`Python/bytecodes.c:2315 _GUARD_BUILTINS_IS_CANONICAL`。

**可迁移场景**：构建任何带自适应加速的执行引擎时，把「热路径选择」「优化」「回退」三者解耦，并给回退链设置硬上限与进展条件；用 copy-and-patch 而非运行时拼装机器码，可在不引入重量级编译器依赖的前提下获得原生执行速度。

### 思想四：热执行表示与反射表示分离，帧对象按需惰性物化

**它是什么**：`PyThreadState → PyInterpreterState → PyRuntime` 三层状态承担全局/解释器/线程作用域。执行时的调用帧不是完整的 `PyFrameObject`，而是连续分配在每线程 `datastack_chunk` 上的轻量 `_PyInterpreterFrame`；Python→Python 调用被 `CALL` 特判「内联」——压入新帧并直接跳到被调方字节码，不消耗新的 C 栈帧，`RETURN_VALUE` 弹帧返回。只有 `sys._getframe()`、`PyEval_GetFrame()` 或回溯需要对象时，才由 `_PyFrame_MakeAndSetFrameObject` 物化真正的 `PyFrameObject`；生成器/协程则把 `_PyInterpreterFrame` 内嵌在 generator 对象里，脱离 push/pop 模型。

**为什么这么设计**：`InternalDocs/interpreter.md:197-231` 说得很直接：3.10 及以前每层 Python 调用都要经过 `tp_call` 再回调解释器，消耗多个 C 栈帧，递归过深会触发不可恢复的 C 栈溢出；而每次调用堆分配一个 `PyFrameObject` 也代价高昂。将帧连续放栈、把 Python 间调用留在同一个 C 栈帧内，同时把「对象化」推迟到确有反射需求时，就同时买到了内存局部性、递归深度和完整可观测性。生成器另走 `RETURN_GENERATOR` 把当前帧拷入 generator 对象，代价是 `_PyFrame_Traverse` 和 `take_ownership` 必须处理帧所有权迁移。

**代码锚点**：`InternalDocs/interpreter.md:19-43,197-253`、`Python/ceval.c:1263-1270`（`_PyEval_EvalFrameDefault` 必须是独立 C 栈帧供栈回溯器定位）、`Python/frame.c:21 _PyFrame_MakeAndSetFrameObject`、`:55 take_ownership`（`FRAME_OWNED_BY_FRAME_OBJECT` 与 `f->_f_frame_data`）、`:11 _PyFrame_Traverse`、`Python/bytecodes.c:5841`（`FRAME_OWNED_BY_GENERATOR`）、`Include/internal/pycore_frame.h`、`Python/ceval.c:726-762`（`_Py_VectorCall_StackRefSteal`）。

**可迁移场景**：实现解释器、协程调度器或带完整调用栈采样的 VM 时，把「执行帧」与「可反射的帧对象」分成两种表示，热路径只碰前者；跨语言/跨边界才消耗宿主栈帧。

### 思想五：引用计数即时回收 + 分代环回收 + 版本化乐观守卫的内存治理

**它是什么**：对象生命周期以引用计数为主，归零即销毁；只有可能成环的容器对象纳入三代循环 GC，靠 `tp_traverse`/`tp_clear` 做可达性减法。同时，`PyDictKeysObject.dk_version` 提供一个全局单调版本号（0 作失效哨兵）：结构变更时把 `dk_version` 置 0，特化与 JIT 在执行期只需做一次 `dk_version == expected` 的普通整数比较即可确认缓存假设仍成立。

**为什么这么设计**：`InternalDocs/garbage_collector.md:7-47` 明确引用计数不能处理自引用环，所以补一层只扫描容器的环回收。`Python/gc.c:1362-1411 gc_select_generation` 的注释解释了最关键的防退化策略：全代回收成本正比于长寿命对象总量且近乎无界，若按固定分配次数触发就会在「不断积累长寿命对象」的工作负载上退化成平方复杂度；因此只有当 `long_lived_pending >= long_lived_total / 4`（25%）才允许触发 full GC，用「对象越多、全量回收越稀少」换取摊销线性。版本化守卫则是把「全局结构变更」压缩成一次 O(1) 整数比对，让特化指令不必持锁或遍历依赖图。

**代码锚点**：`InternalDocs/garbage_collector.md:7-47,366-458,631-677,732-769`、`Python/gc.c:157-206`（`_gc_prev`/`_gc_next` 低比特标记与不变量）、`:1362-1411 gc_select_generation`、`:1475 gc_collect_main`、`Objects/dictobject.c:8410-8432 _PyDictKeys_GetVersionForCurrentState`（`get_next_dict_keys_version` 单调递增）、`:3029`、`:5206`（变更时置 0）、`Python/bytecodes.c:2270-2272,2279-2281`（`DEOPT_IF` 版本守卫）。

**可迁移场景**：任何带缓存或编译产物的系统，都可以给「被依赖的结构」配一个单调版本号 + 0 失效哨兵，让消费者用一次整数比较完成乐观校验；回收策略上，昂贵操作不要按固定次数触发，而要按「待处理量 / 存量」比例触发以保证摊销上界。

## 代码设计思想

### 代码思想一：16 位计数器打包 13 位倒计时 + 3 位退避档，用质数−1 打散热点相位

**它是什么**：`_Py_BackoffCounter` 是一个 `uint16_t`，低 3 位是 `backoff` 档位（0..6，7 为 `UNREACHABLE_BACKOFF`），高 13 位是倒计数值；`value_and_backoff_next[]` 预计算了每档重置值 `1, 6, 30, 126, 508, 2052, 8190`，均接近 `2^(2b+1)` 的质数减 1。每执行一条自适应指令只做一次减 8（`advance_backoff_counter`），`backoff_counter_triggers` 只需判断 `value_and_backoff < 7`。

**为什么这么设计**：特化失败后如果立刻重试，抖动的操作数会让解释器反复做昂贵探测；指数退避把冷代码永久留在泛化路径上（7 档后休眠），且不额外占缓存槽。`Include/internal/pycore_backoff.h:125-134` 的注释给出了一个极具体的经验证据：初始值必须是质数−1 以增加「采到有代表性的循环迭代」的概率，4095 会让 `nqueens` benchmark 总在循环的耗尽迭代上被追踪从而中止。`JUMP_BACKWARD_INITIAL_VALUE=4000`、`RESUME_INITIAL_VALUE=8190`、`SIDE_EXIT_INITIAL_VALUE=4000` 三者的大小关系也被刻意约束（RESUME 是 JUMP_BACKWARD 的 2–4 倍，保证循环 trace 先形成、函数再与之内联）。

**代码锚点**：`Include/internal/pycore_backoff.h:15-73`（头部设计说明与 `value_and_backoff_next`）、`:78-123`（`restart_backoff_counter` / `advance_backoff_counter` / `backoff_counter_triggers`）、`:125-171`（三个初始常量与理由）、`Python/specialize.c:379-392 unspecialize`。

**可迁移场景**：所有自适应优化、重试与探测逻辑都可以把一个「小倒计时 + 退避等级」打包进一个机器字，用预计算表代替运行期幂运算，并用质数周期避免与业务循环同相。

### 代码思想二：指令族缓存布局一致 + 表驱动跳过，序列化只保存零缓存

**它是什么**：每条指令的 cache 长度由 `_PyOpcode_Caches[opcode]` 给出；`_PyCode_Quicken` 遍历代码数组时按 `i += caches` 跳过缓存区，`_PyLoadGlobalCache` 等结构体全部由 `_Py_CODEUNIT` 大小的字段组成以与机器字长无关。解释器与 JIT 则把 `next_instr` 强转为对应 cache 结构体指针直接读字段。

**为什么这么设计**：`InternalDocs/interpreter.md:130-146` 要求缓存结构跨架构和字长一致，32 位字段必须写成 `_Py_CODEUNIT field[2]`；同族成员共享 cache 长度，保证原地改 opcode 时后续跳转目标不变；`:145-149` 指出序列化（marshal）只需保存全零缓存，非零缓存由语言无关的方式在加载后重建，从而彻底规避 `.pyc` 的字节序问题。初始化分支计数器用 `0x5555` 而非 0，让相邻条件分支的计数交替推进，避免某条分支永远独占特化机会。

**代码锚点**：`InternalDocs/interpreter.md:117-149,364-389`、`Include/internal/pycore_code.h:65-81,102-119`、`Python/specialize.c:83-114 _PyCode_Quicken`、`Include/internal/pycore_opcode_metadata.h`（`_PyOpcode_Caches` 与 `_PyOpcode_Deopt` 表）。

**可迁移场景**：设计变长字节码或紧凑二进制协议时，把「载荷/缓存长度」做成编译期生成的表，并保证同一语义族布局同构，就能获得原地改写与跨架构序列化的双重便利。

### 代码思想三：紧凑有序 dict——索引表与条目表分离、索引字宽自适应、combined/split 双形态

**它是什么**：`PyDictKeysObject` 把 `dk_indices[]`（哈希表，存条目下标或 `DKIX_EMPTY=-1`/`DKIX_DUMMY=-2`）与 `dk_entries[]`（按插入顺序追加的 `PyDictKeyEntry` 或 `PyDictUnicodeEntry`）分成两块；`dk_indices` 元素按表大小选 `int8/int16/int32/int64`；dict 可以是 combined（`ma_values == NULL`，值在条目内）或 split（`ma_values != NULL`，多个实例共享 `PyDictKeysObject`，仅允许字符串键）。探测用 `j = (5*j) + 1 + perturb`、`perturb >>= 5`。

**为什么这么设计**：`Objects/dictobject.c:9-50` 说明分离索引与条目后，插入顺序只需顺序遍历 `dk_entries`，无需额外链表；按 `dk_size` 收缩索引字宽在 `dk_size ≤ 128` 时把索引表压到 1 字节，对海量小字典（尤其 kwargs）省内存。`Objects/dictobject.c:362-428` 详细论证了 `5*j+1`（模 2^i 下生成完整置换）配合 `perturb` 的理由：连续哈希值不会撞上 `5*j+1` 的固定探查序，而线性探测恰恰会在连续键上灾难性聚集；`PERTURB_SHIFT=5` 是 Tim Peters 实验的折中。split 表让同类对象实例共享一份键表，是 `LOAD_ATTR` 版本守卫能成立的物理基础。负载因子上限 `USABLE_FRACTION(n) = 2n/3`、扩容 `GROWTH_RATE(d) = 3*ma_used`、初始 `PyDict_MINSIZE=8` 都是为「小字典占多数」的典型分布调的。

**代码锚点**：`Objects/dictobject.c:9-106`（布局与 combined/split 四态槽、split 顺序用 4-bit 移位位向量故上限 16 键）、`:108-116`（`PyDict_MINSIZE=8` 理由）、`:338,362-430`（`PERTURB_SHIFT` 与探测公式论证）、`:579-637`（`USABLE_FRACTION`、`GROWTH_RATE`、`Py_EMPTY_KEYS`）、`:841-874 new_keys_object`、`:2207 dictresize`、`:911 CACHED_KEYS(tp)`。

**可迁移场景**：实现对象属性表、配置 Map 或列式存储时，把「共享的键/模式」与「每实例的值数组」拆开；哈希索引与紧凑条目数组分离能同时拿到缓存局部性与顺序遍历能力。

### 代码思想四：`_PyStackRef` 标记指针把所有权、借引用与小整数内联编码进一个字

**它是什么**：求值栈元素不是裸 `PyObject*`，而是标记指针 `_PyStackRef`：`Py_TAG_REFCNT=1` 表示不持有对象引用计数（借引用或 immortal 对象），`Py_INT_TAG=3` 表示小整数直接内联在栈槽里，此外 `PyStackRef_NULL/ERROR` 与 `None/True/False` 也有内联常量。所有权转换被显式命名为 `PyStackRef_FromPyObjectNew/Steal/Borrow`、`PyStackRef_AsPyObjectBorrow/New/Steal`、`PyStackRef_MakeHeapSafe`；`LOAD_FAST_BORROW` 直接压借引用，规避一次 INCREF+DECREF。

**为什么这么设计**：`InternalDocs/stackrefs.md:15-17` 指出，在 GIL 构建中标记借用引用可跳过释放时的 decref；在 free-threaded 构建中，还能标记「延迟引用计数」对象，避免方法、类型等高度共享对象上的引用计数缓存行争用，由 GC 扫描各线程局部变量与求值栈维持存活。`InternalDocs/stackrefs.md:50-51,74-79` 还给出可调试性设计：`Py_STACKREF_DEBUG` 构建把内联 tag 换成表备份 ID，记录创建点与借出来源，直接报 double-close、借引用泄漏和 use-after-close。

**代码锚点**：`InternalDocs/stackrefs.md:1-79`、`Include/internal/pycore_stackref.h:53-55`（`Py_INT_TAG=3`, `Py_TAG_REFCNT=1`）、`:209-213 _PyStackRef_FromPyObjectBorrow`、`:339-358 _PyStackRef_MakeHeapSafe`、`:435-449`（tagged int 编码）、`:469-495`（immortal 与 `None/True/False` 常量）、`:527-529`（`PyStackRef_RefcountOnObject` / `PyStackRef_Borrow`）、`Python/bytecodes.c:290-293`（`LOAD_FAST_BORROW`）、`Python/ceval.c:726-762`（`_Py_VectorCall_StackRefSteal` 在 stackref 与 `PyObject*` 间显式转换并清空 GC 可见栈槽）。

**可迁移场景**：解释器的临时值栈、零拷贝数据管道的 buffer 句柄，都可以用低位 tag 区分「拥有/借用/内联」三种形态，并把所有权转换收窄到一组命名清晰的原语，配合 debug 构建的表备份追踪把生命周期错误变成可定位的硬失败。

### 代码思想五：GIL 不是互斥锁，而是 eval_breaker 位图 + 请求释放 + 交接屏障

**它是什么**：`_gil_runtime_state.locked` 只是一个由 `gil->mutex` 保护的布尔量，等待线程在 `gil->cond` 上按 `interval` 做定时等待；若超时且 `switch_number` 未变，就通过 `_Py_set_eval_breaker_bit(holder_tstate, _PY_GIL_DROP_REQUEST_BIT)` 向持有者置位请求。持有者在解释器循环里检查 `eval_breaker` 位图（同一字还合并了信号、pending calls、GC、JIT 失效等条件）并放锁；放锁后若 `FORCE_SWITCHING` 生效，它还必须在 `switch_cond` 上等到 `last_holder` 变成别的线程，才允许继续运行。

**为什么这么设计**：`Python/ceval_gil.c:12-50` 的头部注释交代了全部权衡：`gil_mutex` 只短暂持有因此基本无争用；`interval`（默认 `DEFAULT_INTERVAL=5000` 微秒，`sys.setswitchinterval()` 可调）只是「鼓励」而非强制切换，因为单条 opcode 可以执行任意久；用同一 `eval_breaker` 变量 OR 多种异步条件，避免每条指令查多个 volatile 标志；`FORCE_SWITCHING` 交接屏障专治多核上「刚释放就自己抢回」导致的实际时间片被拉长。这个设计让「协作式调度权移交」不依赖任何锁抢占语义。

**代码锚点**：`Python/ceval_gil.c:12-50`（完整设计注释）、`:147 DEFAULT_INTERVAL 5000`、`:203-270 drop_gil`、`:279-422 take_gil`（`:327-365` 超时判据与置位、`:378-395` `switch_mutex`/`switch_cond` 屏障）、`:424 _PyEval_SetSwitchInterval`、`:1358-1406`（`eval_breaker` 各位的处理）、`Python/bytecodes.c:236-241,3594,6250-6251`（`DEOPT_IF(eval_breaker != version)` 与 `HANDLE_PENDING_AND_DEOPT_IF`）。

**可迁移场景**：单写者缓存、独占连接或协作式事件循环里，用「请求位 + 安全点检查 + 显式交接确认」替代抢占式锁，可获得可控的公平性与较低的热路径开销。

### 代码思想六：QSBR 用全局写序列与每线程静默点报告，让无锁读安全回收内存

**它是什么**：free-threaded 构建中，list 后备数组与 dict 键表允许读线程无锁访问；删除/扩容不立刻释放，而是推进全局 `wr_seq`（`QSBR_INCR=2`，恒为奇数）并把对象以 `qsbr_goal = wr_seq` 挂入延迟释放表。每个线程在 `eval_breaker` 这个天然安全点把自己的局部读序列更新为当前 `wr_seq`（离线线程设 `QSBR_OFFLINE=0`）；轮询时取所有活跃线程读序列的最小值作为 `rd_seq`，凡 `qsbr_goal <= rd_seq` 的条目即可释放。

**为什么这么设计**：`InternalDocs/qsbr.md:24-53` 解释了为何引用计数和周期 GC 都不够：list 后备数组没有独立引用计数，而 free-threaded 的每次 GC 都要停顿所有线程，不能靠多跑 GC 来回收；QSBR 让「旧数组什么时候没人再读」变成可判定的序列比较。文档 `:100-138` 的「延迟推进优化」进一步降低全局计数器争用：不必每次回收都推进 `wr_seq`，可先把 `qsbr_goal` 设为 `wr_seq + 2`，累计超过 `QSBR_FREE_MEM_LIMIT`（1 MiB）、`QSBR_DEFERRED_LIMIT`（127）或 `QSBR_PAGE_MEM_LIMIT`（4096 × 20 字节）时才真正推进并置 `_PY_EVAL_PROCESS_DELAYED_BIT`。回收必须放在 eval breaker 而非 `_PyMem_FreeDelayed` 内，既提高 `rd_seq` 已前进的命中率，也避免释放时执行任意析构代码打断正在进行的 dict/list 修改。

**代码锚点**：`InternalDocs/qsbr.md:1-148`（机制、阈值与局限性）、`Include/internal/pycore_qsbr.h:27 QSBR_OFFLINE=0`、`:29 QSBR_INCR=2`、`:93-96`（`wr_seq`/`rd_seq`）、`:111 _Py_qsbr_shared_current`、`:128-129 QSBR_LEQ(goal, rd_seq)`、`Python/qsbr.c:115 _Py_qsbr_advance`、`:132-157 qsbr_poll_scan`、`:161 _Py_qsbr_poll`、`:175-188 _Py_qsbr_attach / _Py_qsbr_detach`、`Objects/dictobject.c:471 free_keys_object(..., bool use_qsbr)`。

**可迁移场景**：无锁读、低频写的共享索引/表结构（路由表、符号表、缓存目录）可以借用 QSBR 的「静默点 + 序列水位」模型做安全内存回收，但必须保证线程能在有限时间内到达静默点。

## 精华提炼

- 把主语义写成一份声明式源，再生成解释器、元数据与优化后端，别让多层执行体各自手抄一份语义。
- 动态语言的优化单位应是「指令族 + 内联缓存 + 守卫」而非整函数：先观测，再特化，失败必须有退避。
- 任何乐观假设都要配一个 O(1) 可校验的失效信号（如 `dk_version` 单调版本 + 0 哨兵），否则优化正确性无法证明。
- 昂贵回收与昂贵编译都不要按固定次数触发，要按「待处理量 / 存量」比例触发，换取摊销上界。
- 热执行表示与反射表示分离；只在真正需要栈帧对象、调试信息时惰性物化，热路径不为此付费。
- 用低位 tag 在一个机器字里编码「拥有 / 借用 / 内联」所有权，并把转换收窄到命名清晰的原语集。
- 协作式调度权移交要靠「请求位 + 安全点 + 交接确认」，防止持有者刚放锁又立即抢回。
- 保留有界回退链：侧出口和去优化必须能回到完全正确的慢路径，且链长与进展要有硬上限。

## 边界与代价

这份架构的代价是真实且被维护者写进文档的，不是可以一笔带过的套话。

第一，**free-threaded 构建放弃了分代 GC**。`InternalDocs/garbage_collector.md:385-387,754-767` 说明：free-threaded 构建靠 mimalloc 扫描堆找被跟踪对象，无法廉价识别「年轻对象」，因此每次回收都扫全堆，并用两次 stop-the-world 停顿替代 GIL 保护；这与默认构建的三代分代模型是两套代码路径（`Python/gc_free_threading.c` 共 2971 行，与 `Python/gc.c` 并存）。任何照搬「CPython 分代 GC」的论述都必须注明构建变体。

第二，**曾经有效的优化会被实测推翻并删除**。`InternalDocs/garbage_collector.md:705-711` 记录：3.13 及以前对 dict 做惰性跟踪（空字典或只含原子值的字典不跟踪，插入可跟踪值时重跟踪，full GC 用 `_PyDict_MaybeUntrack` 剪枝），3.14 的 GH-127010 把这套机制整个移除，因为每次 `setitem` 检查跟踪不变量的成本超过了 full GC 省下的时间。这说明「减少 GC 扫描量」不总划算，必须算热路径摊销。

第三，**QSBR 的静默点扫描有规模上限**。`InternalDocs/qsbr.md:141-148` 明言求 `rd_seq` 要遍历所有线程状态，在超过 1000 线程的应用里可能成为瓶颈，目前优先保持实现简单，尚未改用树形或增量扫描。

第四，**特化与 JIT 都依赖「热且稳定」的假设**。`InternalDocs/interpreter.md:428-440` 承认 `LOAD_ATTR`、`CALL_FUNCTION` 的 `Ti` 与 `Nmiss` 存在直接冲突，增加特化数量会拉长缓存、增加 `EXTENDED_ARG` 与数据缓存压力；`Python/optimizer.c:151-157` 的 `progress_needed` 与 `MAX_CHAIN_DEPTH` 本质上是对「侧出口风暴」的兜底，而非根治。JIT 本身仍是实验特性，需要 `--enable-experimental-jit` 编译，且 `InternalDocs/jit.md` 提到的 `Python/optimizer_analysis.c` 在当前 `main` 已不存在（微操作优化函数 `uop_optimize` 收敛进 `Python/optimizer.c`），文档相对代码存在滞后。

第五，**单线程程序吃不到 free-threaded 的好处，还可能承担额外内存与元数据成本**；而对 C 扩展作者而言，`PyStackRef`、`dk_version`、immortal 对象与 critical section 让 C API 的正确性门槛显著高于 3.10 时代。

## 关联阅读

- [Julia：具体类型不可继承把分派降为树+哈希](../2026-12-18-julia/README.md)：两者都是动态语言运行时，但路线完全相反——Julia 靠**类型不稳定性的语言级约束**（具体类型不可继承）把方法分派与特化前移到编译期并用 world age 管理失效；CPython 保留完全开放的对象语义，只能靠**运行期内联缓存 + 版本守卫**在热点就地特化。对照看可以理解「用语言约束换性能」与「用运行时观测换性能」的边界。
- [Tokio：工作窃取+LIFO槽调度与协作式预算](../2026-12-12-tokio/README.md)：Tokio 的协作式预算与 CPython 的 `eval_breaker` / GIL drop request 都是「不抢占、靠安全点让出」的调度哲学，对比可见 Rust 无 GC 运行时与 CPython 引用计数运行时在安全点设置上的差异。
- [Redis：单线程事件循环与表示编码分离](../2026-12-10-redis/README.md)：Redis 用 `robj` 的 encoding 字段做静态可枚举的表示特化，CPython 用内联缓存做每指令站点的动态特化，两者都体现了「同一抽象多种物理表示」的思想，但特化触发时机一静态一动态。
- [Git：内容寻址与函数表后端抽象](../2026-12-19-git/README.md)：Git 的 `ref_storage_be` 与 CPython 的 `bytecodes.c` DSL 生成都追求「一份核心语义、多个可替换后端」，可对照函数表多态与代码生成多态的工程代价。
- [Apache Flink：带内 Barrier 与 mailbox 单线程热路径](../2026-12-24-flink/README.md)：Flink 把控制事件嵌入数据流以实现精确快照，CPython 把优化状态嵌入字节码缓存以消除额外元数据查询，二者都体现了「把控制信息内联进主路径」的设计取舍。
