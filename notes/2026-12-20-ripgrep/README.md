## 一句话定位

ripgrep 值得精读的不是「它搜得快」，而是它把「快」拆成了几层可以独立替换的决策：并行放在目录遍历器上、正确性放在 trait 默认实现上、性能放在可选覆盖方法上、I/O 策略放在输入规模启发式上。这是一个把「同一份逻辑有多种实现路径」这件事处理得最干净的命令行工具之一——每一层都明确知道自己能假设什么、不能假设什么。它证明了一件事：极致性能不来自某个银弹算法，而来自把每个组件的正确性边界和性能边界分别钉死。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | ripgrep（`rg`），作者 Andrew Gallant（BurntSushi） |
| Star | 71,153（2026-12-20 现场核实 `gh api repos/BurntSushi/ripgrep`） |
| 语言 | Rust（仓库 `language` 字段现场核实为 Rust） |
| 诞生 | 2016-03-11，持续维护中，仓库未归档 |
| 许可 | Unlicense / MIT 双许可（`UNLICENSE`、`LICENSE-MIT`） |
| 痛点 | 在大型代码库里递归搜索既要快，又要天然遵守 `.gitignore`/`.ignore`/`.rgignore`，还要能处理二进制、压缩、超长行、跨平台的字符集 |
| 定位 | 构建与工具链——开发者日常搜索基础设施，而非业务逻辑库 |
| 一手材料 | 仓库 `README.md` 的 "Is it really faster than everything else?" 章节、各 crate 源码内文档注释、`crates/ignore/src/dir.rs` 头部设计说明 |

## 它面对的核心难题

**正则引擎的通用性与速度是矛盾的。** 一个能处理任意模式的自动机，在搜 `\w+foo\s+` 时必须一路跟踪字符类和重复，而这些工作对「这行到底有没有 `foo`」这个问题是浪费。ripgrep 的出路不是换更快的正则引擎，而是在正则前面加一层便宜得多的判定。

**遍历、过滤、搜索、输出是四个会互相拖累的阶段。** 遍历要并行才有吞吐；过滤要理解 `.gitignore` 的父子覆盖和取反语义，天然是层级状态；搜索要独占大块缓冲和匹配器状态；输出必须是连续的字节流，多线程各写各的会把行撕碎。任何一个阶段图省事共享可变状态，整个链条就会被锁串起来。

**I/O 策略没有普适最优解。** mmap 对单个大文件省一次拷贝，对成千上万个小文件却可能因为建立映射和缺页反而更慢；文件一旦被并发截断，mmap 读取会直接 `SIGBUS`。滚动缓冲能处理任意大小的输入，但跨缓冲区边界的行必须被正确拼接。

**「快」不能牺牲语义。** 预过滤可以多报候选行，但绝不能漏掉任何真正匹配的行；用户显式给出的文件即使长得像二进制也要搜，隐式发现的文件则默认跳过。这些语义差异必须被编码进系统，而不是靠调用方记住。

## 整体架构

```mermaid
flowchart TB
    CLI["命令行参数<br/>crates/core/flags"] -->|HiArgs| MODE{"Mode"}
    MODE -->|Search| PAR["search_parallel<br/>main.rs:164"]
    MODE -->|Files| FP["files_parallel<br/>main.rs:283"]

    PAR --> WALK["WalkBuilder::build_parallel<br/>ignore/walk.rs"]
    WALK -->|每线程一个 worker| SW["SearchWorker (Clone)<br/>core/search.rs:230"]
    FP -->|mpsc| PT["单一打印线程<br/>main.rs:301"]

    WALK -.->|忽略规则层级继承| IG["Ignore 持久化树<br/>ignore/dir.rs"]
    IG -.->|Arc/Weak 共享| IG

    WALK -->|DirEntry| HS["Haystack<br/>core/haystack.rs"]
    HS --> SW

    SW --> DISP{"stdin / 预处理 /<br/>解压 / magic / 路径"}
    DISP --> M["Matcher<br/>regex/matcher.rs"]
    DISP --> S["Searcher<br/>searcher/mod.rs"]
    M -->|Candidate / Confirmed| S
    S -->|逐行切片| SK["Sink (printer)"]
    SK --> BW["BufferWriter 串行刷写<br/>main.rs:212"]
    BW --> OUT["stdout"]

    WALK <-->|WalkState<br/>Continue/Skip/Quit| PAR
```

**数据流**：参数 → `HiArgs` → 并行遍历器产出 `DirEntry` → `Haystack` 过滤 → `SearchWorker` 按来源分派 → `Searcher` 与 `Matcher` 两阶段配合定位行 → `Sink` 交给 printer → `BufferWriter` 串行写出。

**控制流**：`WalkState` 从 worker 反向流回遍历器（`Continue` 继续、`Skip` 跳过目录、`Quit` 全停）；`AtomicBool` 汇总「是否匹配过」，`Mutex<Stats>` 汇总统计。共享状态被压缩到这三个极小量上。

## 架构设计思想

### 并行性属于遍历器，不属于搜索器

**它是什么**：`search_parallel` 不做线程池管理，也不给单个文件内部并行。它只做一件事——把 `build_parallel().run(...)` 交进来的闭包里 `clone()` 一份 `SearchWorker`，然后对每个 `Haystack` 执行搜索。并行完全由递归目录遍历器提供。

**为什么这么设计**：目录树是天然的工作队列，任务粒度（一个文件）恰好落在「够粗，调度开销可忽略」的区间。若把并行塞进搜索器内部，每个文件还要再拆任务、同步缓冲区和匹配位置，锁与调度成本会吃掉收益。代价也随之明确：搜索器必须可 `Clone` 且状态独立，排序需求（`--sort path`）无法在并行流中保证顺序，于是源码注释直接写明「请求排序会自动禁用并行」——用功能退化换吞吐，而不是硬做归并。

**代码锚点**：`crates/core/main.rs:164` `fn search_parallel`；`:159` 注释 "The parallelism is itself achieved by the recursive directory traversal"；`:179` `args.walk_builder()?.build_parallel().run(|| {...})`；`:185` `let mut searcher = searcher.clone()`；`:162-163` 排序禁用并行的注释；`:171-172` `AtomicBool::new(false)` 汇总标志。

**可迁移场景**：写批处理、爬虫、索引器、批量转码时，先问「输入本身是不是一个天然任务源」。是的话把并行放在枚举/遍历层，让计算核心保持单线程语义，比给计算核心加锁简单一个数量级。

### 持久化 ignore 树让规则继承无需加锁

**它是什么**：`Ignore` 被设计成 persistent（持久化/不可变）数据结构。每个目录对应一个 `IgnoreInner`，它持有 `parent: Option<Arc<IgnoreInner>>` 指向父目录的规则快照；进入子目录时 `add_child` 从父快照派生新的不可变快照，并用 `Weak` 缓存复用。

**为什么这么设计**：`.gitignore` 语义是层级化的——子目录规则覆盖父目录，取反规则要按优先级回溯，同一条规则对不同深度的路径含义不同。若用一个全局可变栈维护当前规则，并行遍历的多个线程会互相踩踏。持久化快照让每个 worker 只看到自己那份不可变链，读操作零锁。源码头部注释把动机写得很直白：「这个设计被专门选中，是为了让这个数据结构能用在并行目录迭代器里」。代价是匹配时要沿父链逐级回溯，且数据结构复杂度高到作者自己都说不适合公开成 API。

**代码锚点**：`crates/ignore/src/dir.rs:1-11` 模块头部设计说明（"persistent data structure"、"specifically chosen to make it possible to use this data structure in a parallel directory iterator"）；`:103` `struct Ignore { inner: Arc<IgnoreInner> }`；`:131` `compiled: Arc<RwLock<HashMap<OsString, Weak<IgnoreInner>>>>`；`:142` `parent: Option<Arc<IgnoreInner>>`；`:284` `add_child`；`:542` `matched` 实现优先级（override 最高，其次 gitignore，再 types，最后 hidden）；`crates/ignore/src/walk.rs:8` `crossbeam_deque::{Stealer, Worker as Deque}` 工作窃取。

**可迁移场景**：权限、feature flag、配置覆盖、租户策略这类「子作用域继承父作用域」的数据，在并发场景下用 `Arc` 不可变快照链传递，比全局锁或 thread-local 副本都干净。

### 输入规模决定 I/O 策略

**它是什么**：`--mmap` 的 `Auto` 模式不是看文件大小，而是看**路径数量和类型**——只有 `paths.paths.len() <= 10 && 全部是文件` 时才启用 mmap，其余情况一律用滚动缓冲。macOS 更是无条件禁用 mmap。

**为什么这么设计**：README 官方归因写明「mmap 更适合单文件，增量缓冲更适合大目录，ripgrep 自动选」。少量显式文件意味着映射建立成本能摊到大量顺序读上；递归遍历成千上万个小文件时，每次映射/解除映射和缺页反而成为瓶颈。macOS 的禁用有真实 issue（#36、#3246）佐证，属于「实验证明反直觉但正确」。代价是安全契约：底层文件在读取期间被截断会触发 `SIGBUS`，源码注释自己承认这套推理 "should be treated as suspect"，因此把 mmap 做成 `unsafe fn auto()` 且默认关闭。

**代码锚点**：`crates/core/flags/hiargs.rs:251-262` `MmapMode::Auto` 的 `paths.len() <= 10 && all(is_file())` 判定；`:241-250` SAFETY 注释与 SIGBUS 分析；`crates/searcher/src/searcher/mmap.rs:49` `pub unsafe fn auto()`；`:73-79` macOS 直接 `return None` 并附 issue 链接；`:84-100` `Mmap::map` 后 `Advice::Sequential` 提示内核顺序读；`crates/searcher/src/searcher/mod.rs:704` `search_file_maybe_path` 的三层回退（mmap → 多行整读堆 → 通用 reader）。

**可迁移场景**：不要全局固定 I/O 策略。按输入规模、平台、文件类型做启发式选择，并把「这个选择依赖什么外部假设」写进类型签名和注释——假设无法被类型保证时，用 `unsafe` 或显式 option 把责任交出去。

### 三段式解耦：Matcher / Searcher / Printer，预处理插在编排层

**它是什么**：`SearchWorker` 持有三个角色——`Matcher`（用哪个正则引擎）、`Searcher`（怎么读数据并匹配）、`Printer`（怎么输出）。`search()` 按来源分派成五条路径：stdin → 预处理器 → 按扩展名解压 → 按 magic bytes 解压 → 直接搜索路径。

**为什么这么设计**：正则引擎、读取策略、输出格式是三个独立变化的维度，若用继承展开会形成笛卡尔积。组合成三个角色后，新增一种输出格式无需碰搜索逻辑。预处理和解压本质是「改变被搜索的字节流来源」，属于横切关注点，放在 worker 编排层最自然——`Searcher` 和 `Printer` 都不需要知道自己读的是文件还是某个命令的 stdout。代价是分派链上有若干分支，且 `search_reader` 路径放弃了 mmap 快路径（源码注释明确说明这点）。

**代码锚点**：`crates/core/search.rs:76-85` `SearchWorker { config, command_builder, decomp_builder, matcher, searcher, printer }`；`:245-269` `search()` 的五路分派；`:393-395` 注释「search_reader 只在别无选择时用，search_path 有更多优化机会」；`:193` `PatternMatcher::{RustRegex, PCRE2}` 枚举；`:203` `Printer::{Standard, Summary, JSON}` 枚举；`:414` `search_path`、`:450` `search_reader`。

**可迁移场景**：当你的系统有 2-3 个正交变化维度时，把它们拆成可组合的角色对象，用枚举封住实现集合（编译期分发、无虚调用），比 inheritance 或泛型嵌套都更容易维护。

### 用遍历深度编码「显式 vs 隐式」上下文

**它是什么**：`Haystack::is_explicit()` 判定条件是 `is_stdin() || (dent.depth() == 0 && !is_dir())`——深度为 0 意味着这个路径是用户直接交给遍历器的。上层据此在 `binary_explicit` 和 `binary_implicit` 两套二进制检测策略间切换。

**为什么这么设计**：用户手工指定的文件哪怕看起来像二进制，也应当被搜索；遍历器隐式发现的文件则默认按二进制规则跳过。同一个文件内容因「来源」不同应有不同策略。这个来源信息已经隐含在遍历器的 `depth()` 里，直接复用比新增布尔参数更不容易在调用链中传错。代价是语义有灰色地带：shell 把 `./dir/*` 展开后每个文件都成了 depth 0，源码注释自己承认会被当成显式 haystack。

**代码锚点**：`crates/core/haystack.rs` `Haystack::is_explicit()` 及其注释（"depth of 0, that means it was explicitly provided"、shell glob 的说明）；`crates/core/search.rs:249-253` `let bin = if haystack.is_explicit() { binary_explicit } else { binary_implicit }`；`:139-161` `binary_detection_implicit` / `binary_detection_explicit` 两个 setter，注释明确「显式提供的文件永远不要自动过滤」。

**可迁移场景**：与其在函数间层层传 `is_explicit: bool` 这类标志，不如把来源语义编码进已经在传递的对象元数据里（深度、来源标签、创建上下文），让策略选择发生在对象被消费的单一位置。

## 代码设计思想

### trait 默认实现兜底正确性，可选 override 提升性能

**它是什么**：`Matcher` trait 虽然方法很多，但只有 `find_at` 和 `new_captures` 是必需实现；其余方法都有默认实现，实现者按需覆盖更快版本。`find_candidate_line` 的默认实现只调用 `shortest_match` 并返回 `LineMatchKind::Confirmed`，也就是「不做优化也完全正确」。

**为什么这么设计**：这把接入成本压到最低——第三方 matcher 只要满足两个方法的正确性契约就能接入整个搜索栈，不会被「必须先实现十几个方法」挡在门外。性能是提高项而非准入项。更关键的是契约写得极清楚：`find_candidate_line` 可以报假阳性，但**绝不能报假阴性**（"it can never skip over lines that contain a match"）。这条不变量是上层所有优化的安全地基。

**代码锚点**：`crates/matcher/src/lib.rs:546` `pub trait Matcher`；`:541-543` 注释「只有两个必需方法」；`:1098-1139` `find_candidate_line` 默认实现与 `# Design rationale` 段落（用 `\w+foo\s+` 与 `memmem` 作例子）；`:1128` 「may report false positives, but must never report false negatives」；`crates/regex/src/matcher.rs:409` `impl Matcher for RegexMatcher` 只覆盖需要加速的方法。

**可迁移场景**：设计库接口时先定义「正确性最小集」，其余能力全部给默认实现，并在文档里写死哪些方法允许宽松、哪些必须严格。这样生态扩展不会以牺牲不变量为代价。

### 字面量预过滤：从 HIR 抽必要字面量，交给向量化子串搜索

**它是什么**：`InnerLiterals` 在正则的 HIR（高层中间表示）上做递归提取：连接用 cross product、选择用 union、重复按上下界处理，抽出一组「原正则必然包含」的字面量；`one_regex()` 把它们组装成一个便宜的 alternation 正则 `fast_line_regex`，在真正搜索前先跑它找候选行。

**为什么这么设计**：复杂正则要跑自动机，而一个具体字面量可以用 SIMD 风格的子串搜索routine 极快扫过。先找候选行、再对候选行跑原正则，把大部分字节留在快路径里。正确性的关键在「抽出的字面量是原语言的必要条件」——候选集合是真实匹配集合的超集，所以只会多报不会漏报。`is_poisonous` 把单字节且高频（rank ≥ 250，如空格）的字面量判为「毒药」，因为它筛不掉多少内容。源码注释坦承：ripgrep ≤13 时这层优化更重要，如今 Rust 正则引擎自身也内建了部分 inner literal 优化，所以它只在引擎没加速或存在 Unicode 词边界时才介入。

**代码锚点**：`crates/regex/src/literal.rs:11-37` `InnerLiterals` 头部文档（明确说明「逐行搜索是这项技术成立的前提」、`\s+(Sherlock|...)\s+` 例子）；`:54-90` `InnerLiterals::new` 的三重让位判断（无行终止符 / 引擎已加速 / 纯字面量选择）；`:106-120` `one_regex` 构造 alternation；`:151-152` `extract_untagged`；`:196-244` `extract_concat` / `extract_alternation`；`:552-565` `is_good`（`min<=1 → len<=3`，`min>=2 && len<=64`）；`:635-638` `is_poisonous`（`rank >= 250`）；`crates/regex/src/matcher.rs:78` 注入 `fast_line_regex`；`:84` 存入 `RegexMatcher`。

**可迁移场景**：任何「慢速精确判定 + 快速粗略判定」的组合都可以照此办理——先构造一个保证超集的便宜前置过滤器，再精确验证。务必把「超集」作为不变量写进测试，否则优化会变成漏报 bug。

### Candidate / Confirmed 把「确定度」编码进类型

**它是什么**：`LineMatchKind` 是一个两变体枚举——`Confirmed(usize)` 表示这个位置所在的行确定有匹配，`Candidate(usize)` 表示可能有、必须验证。消费端 `find_by_line_fast` 对两者走完全不同的分支。

**为什么这么设计**：如果只返回一个 `Option<usize>`，调用方无从知道这个位置是「已经确认」还是「只是候选」，要么每次都重复跑一遍正则（浪费），要么冒险直接收下（错误）。把确定度提升为类型，编译器强迫调用方处理两种情况。`Confirmed` 分支只做 `lines::locate` 定位整行，`Candidate` 分支额外调用 `is_match` 验证，失败则跳到下一行。

**代码锚点**：`crates/matcher/src/lib.rs:519-530` `enum LineMatchKind` 及两个变体的语义注释；`crates/regex/src/matcher.rs:491-506` `find_candidate_line`——有 `fast_line_regex` 时返回 `Candidate`，否则返回 `Confirmed`；`crates/searcher/src/searcher/core.rs:463-506` `find_by_line_fast`，`:478` 处理 `Confirmed`、`:492` 处理 `Candidate`、`:498` 调用 `self.is_match(&buf[line])` 验证。

**可迁移场景**：缓存命中、权限预检、去重布隆过滤器等场景都有「可能命中但需复核」的中间态。不要把它塞进 bool 或 Option，用枚举让调用方无法忽略验证义务。

### 64KB 滚动缓冲区 + 容量翻倍

**它是什么**：默认行缓冲容量是 64KB。每次填充前 `roll()` 把未消费的尾部 `copy_within` 到缓冲区前端，`pos` 归零；只有缓冲区完全没有空闲空间时 `ensure_capacity()` 才扩容，扩容策略是 `len * 2`。

**为什么这么设计**：固定内存即可处理任意大小的文件，且跨缓冲区边界的行因为尾部被保留而不会被截断。`roll()` 注释强调它是幂等的，重复调用不会破坏状态。扩容只在真正遇到超长行时发生，短行场景永远只用那一块 64KB。代价是超长行场景下 `Eager` 策略无上限，可能吃掉大量内存——源码提供 `BufferAllocation::Error(limit)` 作为有界替代。

**代码锚点**：`crates/searcher/src/line_buffer.rs:6` `DEFAULT_BUFFER_CAPACITY: usize = 64 * (1 << 10)`；`:480-497` `roll()` 的 `copy_within(self.pos..self.end, 0)`；`:499-523` `ensure_capacity()` 的 `Eager => len * 2`；`:403-425` `fill()` 先 roll 再 read；`:14-30` `BufferAllocation::{Eager, Error}`。

**可迁移场景**：流式解析日志、CSV、网络帧时，用「保留尾部 + 幂等 roll + 按需翻倍」取代「每次读一行就分配」，内存曲线可预测，且天然处理跨块记录。

### unsafe 作为风险契约的显式标记

**它是什么**：`MmapChoice::auto()` 是 `unsafe fn`，默认实现是 `Never`。开启 mmap 的责任由调用者承担，并配有长篇 SAFETY 注释解释「底层文件不得被修改」这一无法用类型系统表达的契约。

**为什么这么设计**：mmap 的别名安全和文件截断安全在所有平台上无法被类型系统封装，同时封装又会抵消 mmap 的性能收益。与其假装安全，不如用 `unsafe` 把假设暴露出来，并在调用点（`hiargs.rs`）再写一遍具体风险：`SIGBUS` 会导致进程 abort。这种「类型标风险 + 注释记推理 + 默认关闭」的三件套，比一个 `enable_mmap: bool` 诚实得多。

**代码锚点**：`crates/searcher/src/searcher/mmap.rs:37-51` `unsafe fn auto()` 的 `# Safety` 文档；`:21-25` `Default` 返回 `MmapChoiceImpl::Never`；`crates/core/flags/hiargs.rs:241-250` 调用点的 SAFETY 注释与 "This reasoning should be treated as suspect"。

**可迁移场景**：当你的优化依赖外部世界的不变量（文件不变、指针有效、时钟单调），不要让它在配置里悄悄开启。用类型/可见性标记把它隔离，把最坏后果写进注释，默认给安全路径。

### 控制流与输出都走显式串行化通道

**它是什么**：worker 不直接写 stdout，而是写自己私有的 buffer，搜索完由 `bufwtr.print(...)` 串行刷出；`files_parallel` 更进一步用 `mpsc` 把所有路径送到一个专职打印线程。`WalkState::{Continue, Skip, Quit}` 则是反向控制流——worker 的返回值直接决定遍历器是继续、跳过子目录还是整体退出。

**为什么这么设计**：多线程抢 stdout 会把行撕碎，用 mutex 锁 stdout 又会让每个 worker 在 I/O 上串行等待。私有 buffer + 单点刷写让「搜索」和「写出」重叠，同时保证输出连续。`WalkState` 用返回值而非全局 cancel flag 表达提前终止，响应更及时且没有竞态。源码对 mpsc 的选择很诚实：「推测比 mutex 快，但从未认真论证过」——这种承认直觉未经验证的注释，比伪装成定论更有价值。

**代码锚点**：`crates/core/main.rs:169` `args.buffer_writer()`；`:193` `searcher.printer().get_mut().clear()` 复用 buffer；`:212` `bufwtr.print(...)`；`:297-301` 单打印线程 + mpsc 及其「never been seriously litigated」注释；`crates/ignore/src/walk.rs:1365-1389` `WalkState` 三变体；`crates/core/main.rs:224-228` `quit_after_match` 转成 `WalkState::Quit`。

**可迁移场景**：并行任务要产出有序输出时，给每个任务私有缓冲、末尾单点归并；需要提前终止时，让 worker 返回控制枚举而不是共享 atomic cancel。

## 精华提炼

1. 先找输入本身的天然任务源再决定并行边界，别把并行塞进计算核心。
2. 并发场景下的层级配置用 `Arc` 不可变快照链继承，别用全局可变栈。
3. 接口先定义正确性最小集，其余能力给默认实现，性能覆盖是增量项。
4. 预过滤器只保证不漏、允许多报，并把「确定度」编码进类型让调用方无法忽略。
5. I/O 策略按输入规模和平台做启发式，把无法保证的外部假设写进类型签名。
6. 用对象已有的元数据承载上下文，别在函数间层层堆布尔标志。
7. 变化维度拆成可组合角色，用枚举封住实现集合，避免继承笛卡尔积。
8. 流式处理用幂等 roll + 按需翻倍替代逐条分配，并给超长记录设上限选项。
9. 并行输出用私有缓冲 + 单点刷写，控制流用返回枚举而非共享 cancel flag。

## 边界与代价

**字面量预过滤的前提很窄**。它依赖「逐行搜索」语义，一旦启用 `-U/--multiline` 就失效；源码注释还承认 Rust 正则引擎自身已内建同类优化，这层实现如今只在引擎未加速或存在 Unicode 词边界时才介入——也就是说，这是一层会随上游演进而逐渐退场的优化，不是永久护城河。

**mmap 是明确的风险交易**。默认关闭；`Auto` 只对不超过 10 个显式文件生效；macOS 完全禁用；文件在读取期间被截断会 `SIGBUS` 崩溃。作者自己在注释里写「这套推理应当被视作可疑」，没有任何重试或恢复机制。

**内存并非处处有界**。行缓冲默认 `Eager` 扩容且无上限，遇到超长行（如压缩过的单行 JSON）会持续翻倍直到 OOM；只有显式切到 `BufferAllocation::Error(limit)` 才会报错终止。

**排序与并行互斥**。`--sort path` 会自动关掉并行，用户必须在「有序」和「快」之间选一个，没有并行归并排序的折中方案。

**显式路径语义有灰色地带**。shell 展开的 glob 会让每个文件都成为 depth 0 的「显式」haystack，从而绕过隐式文件的二进制过滤。源码注释坦承这一点，把它当作已知限制而非 bug。

**部分性能选择未经论证**。`files_parallel` 用 mpsc 而非 mutex 的理由被注释标为「推测更快，但从未认真论证」。这不否定结果，但提醒读者：源码里的每条「为什么」都有证据等级差异，读的时候要分清实测结论和工程直觉。

## 关联阅读

- [Tokio](../2026-12-12-tokio/README.md)：同为 Rust，但并行边界完全相反——Tokio 由调度器主导任务，ripgrep 由遍历器主导任务。对照可见「并行应该放在哪一层」取决于输入是否自带工作队列。
- [Git](../2026-12-19-git/README.md)：Git 用 `ref_storage_be` 函数表做存储后端替换（运行时多态），ripgrep 用 `Matcher`/`Printer` 枚举封住实现集合（编译期分发）。同为接口解耦，取舍点在于实现集合是否封闭。
- [Envoy](../2026-12-16-envoy/README.md)：Envoy 用 TLS 槽位 post 快照发布配置，ripgrep 用 `Arc` 快照链继承 ignore 规则。两者都是「共享不可变快照换无锁读」，但一个解决配置的跨线程更新，一个解决规则的跨目录继承。
- [Julia](../2026-12-18-julia/README.md)：Julia 的 world age 单调版本轴与 ignore 持久化树都采用了「不可变快照 + 版本/层级引用」的思路，可对照看快照粒度如何影响并发成本。
