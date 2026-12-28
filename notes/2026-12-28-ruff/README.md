## 一句话定位

这篇要学的不是「Ruff 为什么快」，而是它如何把 800 多条诊断规则、一个需要模拟解释器求值序的语义模型、一套与 Black 保持兼容的排版求解器，收进同一个可增量、可并行、可收敛的工具链。它示范了静态分析器最难的三种工程约束——**多粒度输入、动态语言作用域、自动修复正确性**——如何靠数据结构与编译期计算而不是靠堆机器解决。

## 项目名片

| 维度 | 事实 |
| --- | --- |
| 项目 | Ruff（`astral-sh/ruff`），52,261 star（2026-12-28 现场经 `gh api` 核实） |
| 语言 / 许可证 | Rust / MIT，默认分支 `main`，创建于 2022-08-09，持续活跃 |
| 作者 / 组织 | Astral（Charlie Marsh 发起），同生态另有 `uv`、类型检查器 `ty` |
| 解决的痛点 | Python 生态里 Flake8 + isort + Black + 数十个 flake8 插件各自启动解释器、各自解析源码，且串行执行；Ruff 用单一 Rust 二进制统一解析、诊断、自动修复与格式化 |
| 架构规模 | 50+ crate，核心为 `ruff_python_parser`、`ruff_python_semantic`、`ruff_linter`、`ruff_formatter`、`ruff_python_formatter`、`ruff_cache`、`ruff_workspace`，类型检查器 `ty*` 另成体系 |
| 一手材料 | 各 crate 的模块级 `//!` 文档、`docs/linter.md`、`docs/formatter.md`、`docs/formatter/black.md`、`docs/faq.md`，以及 `crates/ruff_dev` 代码生成器 |

## 它面对的核心难题

Python 是动态语言，静态分析天生比静态语言更贵也更容易出错，而 Ruff 要在编辑器每次保存的毫秒级预算内给出结果，这逼出了三组互相拉扯的约束。

第一，**规则的输入粒度不一致**。E501 行长只看物理行，E2xx 看 token 间距，F401 未使用导入必须知道作用域与绑定，`# noqa` 抑制又依赖注释和续行位置。早期 Flake8 生态的做法是每个插件自己读文件、自己 tokenize，解析成本随插件数量线性膨胀。Ruff 的选择是一次 `parse_unchecked` 同时产出 AST 与无损 token 流，再按输入粒度分派规则通道，并且只运行启用了规则的通道。

第二，**作用域与名字解析必须逼近运行时求值序**。Python 允许函数体引用模块后面才定义的名字、允许前向注解、允许 `global`/`nonlocal`、允许类作用域在函数体内不可见。若按源码树顺序无脑单遍遍历，就会把合法代码误报为未定义；若对每个作用域反复多遍遍历，又会把成本乘回去。Ruff 的办法是把「语义构建」与「规则分析」编排成带延迟队列的单遍求值序遍历。

第三，**自动修复必须收敛且不能破坏语法**。多条规则可能同时改同一段文本，修完一条会触发另一条（删掉未使用导入后，原先被使用的名字可能变成未使用），甚至两条规则互相触发形成死循环。Ruff 用修复排序、隔离组、重叠检测与有界迭代把这件事变成可验证的不动点计算，并把「改坏了」的修复降级为回退。

第四，**格式化器要兼容 Black 才能被采纳**。`docs/formatter.md:25-38` 明写初始目标不是发明风格而是把性能与统一工具链带进来，对 Django、Zulip 这类 Black 格式化过的项目 >99.9% 行输出一致。这个兼容约束反过来决定了格式化 IR 必须足够 expressive，能表达 Black 的分组、缩进、行尾注释等排版行为。

## 整体架构

```mermaid
flowchart TB
  subgraph Entry["入口与工程配置层"]
    CLI["crates/ruff：clap 参数 / rayon par_iter 并行"]
    WS["ruff_workspace::resolver：pyproject.toml 分层解析、per-file-ignores"]
    CACHE["ruff_cache + crates/ruff/src/cache.rs：包级键 / 文件级键 / rkyv 原子写"]
  end

  subgraph Frontend["共享解析前端（每文件一次）"]
    LEX["ruff_python_parser::lexer → Vec&lt;Token&gt;（kind + TextRange + flags）"]
    PARSE["parser::Parser → Parsed&lt;ModModule&gt; = ParsedSyntax + Tokens"]
    IDX["Indexer / Stylist / Directives / Suppressions"]
  end

  subgraph Lint["诊断与修复流水线"]
    DISPATCH["check_path：按 LintSource 通道短路分派"]
    TOK["Tokens / PhysicalLines / LogicalLines / Filesystem 通道"]
    AST["check_ast：单遍求值序 Checker + SemanticModel + deferred 队列"]
    NOQA["check_noqa：NoqaMapping / Suppressions 过滤"]
    FIX["lint_fix：apply_fixes 排序隔离 + MAX_ITERATIONS 收敛循环"]
  end

  subgraph Format["格式化流水线"]
    RULES["ruff_python_formatter：AST → FormatElement IR"]
    PRINTER["ruff_formatter::printer：fits / group / best_fitting / fill 求解"]
  end

  META["ruff_macros + ruff_dev：规则元数据 → codes.rs / 配置文档 / JSON Schema"]

  CLI --> WS --> CACHE
  CACHE -->|命中且无诊断| CLI
  CACHE -->|未命中| LEX --> PARSE --> IDX --> DISPATCH
  DISPATCH --> TOK --> NOQA
  DISPATCH --> AST --> NOQA
  NOQA --> FIX
  PARSE --> RULES --> PRINTER
  META -.->|编译期生成| DISPATCH
  META -.->|CI 校验| WS
```

数据流是「文件路径 → 配置解析 → 缓存判定 → 一次词法+语法分析 → 多通道诊断 → 抑制过滤 → 修复不动点 / IR 排版」；控制流是 `crates/ruff/src/commands/check.rs:82` 的 `paths.par_iter()` 把文件级独立单元分发给 rayon 工作线程，每个线程持自己的 `Parsed`、`SemanticModel`、`LintContext`，只在末尾 `fold/reduce` 汇总诊断并按 `rendering_sort_key` 排序（`check.rs:169-186`），因此**没有跨文件共享的可变状态**。

## 架构设计思想

### 1. 按输入粒度切分规则通道，编译期生成通道位集实现零成本短路

**它是什么**：`registry.rs:235` 定义 `enum LintSource { Ast, Io, PhysicalLines, LogicalLines, Tokens, Imports, Noqa, Filesystem, Toml }`，每条规则经 `Rule::lint_source()`（`registry.rs:270-373`）静态归入一个通道；`LintSource::rule_set()`（`registry.rs:249-262`）用 `const fn` 在编译期遍历 `Rule::VARIANTS` 构造 `static RULES: [RuleSet; LintSource::COUNT]`。`check_path`（`linter.rs:119-360`）据此按顺序调用 `check_tokens`、`check_file_path`、`check_logical_lines`、`check_ast`、`check_imports`、`check_physical_lines`、`check_noqa`，每步都由 `context.has_rules_for(LintSource::...)`（`checkers/ast/mod.rs:3693`）守卫；`check_ast` 还额外要求 `parsed.has_valid_syntax()`。

**为什么这么设计**：800+ 规则里绝大多数在多数项目中并未启用，逐条判断是否启用会把热路径变成查找负担；更重要的是不同规则的输入需求互斥——AST 规则碰不了注释，行长规则碰不了节点，语法错误时 AST 不可信但 token 和物理行仍可信。把「输入粒度」提升为类型级枚举，让通道调度与错误恢复策略天然对齐，源码注释 `registry.rs:249-251` 直白写着「The sets are built at compile time so the linter can skip a pass when its set has no overlap with the enabled rules」。代价是新增规则必须显式归类，一旦图省事落进 `_ => LintSource::Ast`（`registry.rs:373`），就会被迫进入最重的 AST 通道并失去语法错误容错。

**代码锚点**：`crates/ruff_linter/src/registry.rs:235-262,270-373`；`crates/ruff_linter/src/linter.rs:119-360`；`crates/ruff_linter/src/checkers/ast/mod.rs:3693`；`crates/ruff_linter/src/settings/rule_table.rs:10-58`。

**可迁移场景**：任何带大量可选检查的静态分析器、lint 工具、编译器诊断框架；当检查项依赖不同输入表示（词法/语法/符号/文件元数据）时，用「输入粒度枚举 + 编译期位集索引」替代运行时规则列表遍历。

### 2. 单遍「求值序」AST 遍历 + 延迟队列对齐 Python 运行时语义

**它是什么**：`checkers/ast/mod.rs:1-16` 的模块文档定义了核心契约——`Checker` 是**单次 AST 遍历，但按 Python 解释器求值顺序推进**，例如函数体推迟到父级作用域遍历完成后再访问。每个 `Visitor` 实现遵循四步协议：Binding（绑定当前节点引入的名字）→ Traversal（递归子节点）→ Clean-up（退出作用域）→ Analysis（运行规则）。延迟项分成两类容器（`checkers/ast/deferred.rs:1-39`）：`deferred::Visit` 存待访问的函数体、lambda、字符串前向注解、类型参数、stub 中的类基类；`deferred::Analyze` 存待分析的作用域、`for` 循环、推导式、`with` 语句。`check_ast`（`checkers/ast/mod.rs:3478-3560`）先 `visit_module` + `visit_body`，再 `visit_deferred()`、`visit_exports()`，最后跑 `analyze::definitions`、`analyze::bindings`、`analyze::unresolved_references` 等延迟分析。

**为什么这么设计**：Python 的名字可见性由执行时序决定，模块级 `def` 的函数体在执行到 `def` 那一行时并不立即执行，所以函数体里引用后面定义的全局名是合法的；类型注解和前向引用又要求延迟解析。多遍遍历虽然直觉上简单，但会让「绑定何时发生、引用何时解析」散落在多个 pass 中，而且要把每个 pass 都跑满全树。单遍求值序把语义构建与规则分析放在同一时间轴上，`Checker::visit_stmt` / `visit_expr` 在恰当的时机直接查询 `SemanticModel`；代价是正确性强依赖延迟顺序——`checkers/ast/mod.rs:3539-3541` 特别注释「访问延迟函数可能新增延迟 lambda，反之不成立」，顺序错了就会漏访或上下文错乱，这类隐式不变量只能靠注释和大量快照测试守住。

**代码锚点**：`crates/ruff_linter/src/checkers/ast/mod.rs:1-16,196-246,3478-3560`；`crates/ruff_linter/src/checkers/ast/deferred.rs:1-39`。

**可迁移场景**：为动态语言、模板引擎、声明式配置写语义分析器时，先问「求值序是什么」，再设计遍历与延迟队列，而不是默认按语法树顺序单遍或多遍扫完。

### 3. 追加式 arena 语义模型 + 五字段轻量快照支撑分支语义分叉

**它是什么**：`SemanticModel`（`ruff_python_semantic/src/model.rs:59-110`）把 nodes、branches、scopes、definitions、bindings、resolved/unresolved references 全放在只追加的 arena 中，并用 `ScopeId`/`BindingId`/`NodeId` 这类 newtype 索引互指；`snapshot()`（`:2083-2092`）只返回五个 Copy 字段 `scope_id / node_id / branch_id / definition_id / flags`，`restore()`（`:2094-2108`）只恢复这五个游标。延迟节点因此能以 `(node, Snapshot)` 形式入队（`deferred.rs:8-12`），在 `visit_deferred_class_bases`（`checkers/ast/mod.rs:3023-3052`）等处 `restore(snapshot)` 回到当时的语义上下文再访问。

**为什么这么设计**：条件分支、前向注解、延迟函数体都需要「站在进入该语法点那一刻」的绑定视图，而完整克隆作用域/绑定表在每条语句上都不可行。追加式 arena 让历史状态天然不可变，快照退化为游标集合，恢复成本是常数级；代价是语义状态不能原地改写旧绑定——`SemanticModel::resolve_load`（`model.rs:485-560`）遇到 `global`/`nonlocal` 或重绑定时要走额外的 `rebinding_scopes`、`unbound` 标记等机制，而不是直接修改旧记录，且 `restore` 不回滚 arena 增长，分析者必须清楚「恢复的是视图，不是状态」。

**代码锚点**：`crates/ruff_python_semantic/src/model.rs:59-110,485-560,2083-2108`；`crates/ruff_linter/src/checkers/ast/deferred.rs:8-12`；`crates/ruff_linter/src/checkers/ast/mod.rs:3023-3052,3244-3275`。

**可迁移场景**：需要分支回溯的解析器、增量构建依赖图、带事务语义的配置求值器；把「不可变追加存储 + 轻量游标快照」作为默认套路，替代深拷贝全局状态。

### 4. 解析器输出 AST 与无损 token 流双表示，一次词法分析喂给多粒度消费者

**它是什么**：`Parsed<T>`（`ruff_python_parser/src/lib.rs:435-441`）不是单个 AST，而是 `ParsedSyntax<T> { syntax, errors, unsupported_syntax_errors }` 加 `tokens: Tokens`。`Token`（`ruff_python_ast/src/token.rs:18-30`）只有 `kind: TokenKind`、`range: TextRange`、`flags: TokenFlags` 三个字段，不拥有文本；空白与注释作为 trivia 由 `TextRange` 间隙和 `Indexer` 表达，`Tokens`（`ruff_python_ast/src/token/tokens.rs:8-12`）只是 `Vec<Token>`，可按字节偏移二分查找切片。`parse_unchecked_source`（`linter.rs:755-770`）在语法有错时也产出 `Parsed`，让 `check_path` 的 token/物理行通道照常工作，同时跳过 AST 并 `diagnostic.remove_fix()`（`linter.rs:300-308`）。`ParseError` 与 `UnsupportedSyntaxError` 分离（`lib.rs:393-424`），目标 Python 版本不支持的语法不阻断 AST 规则。

**为什么这么设计**：Linter、formatter、notebook 单元格合并、注释抑制都要求保留源码中每一个字节的位置信息，纯 AST 会丢掉空白和注释；但重复词法分析的代价太高。双表示让「结构查询」走 AST、「格式/注释/行长查询」走 token 与 `Locator`，且共享同一套 `TextSize` 字节坐标系，Edit 才能精确叠加。代价是 AST 与 token 双份内存常驻，以及 `Tokens::in_range`（`tokens.rs:30-80`）必须约定切片边界落在 token 边界或间隙，落在 token 中间会 panic——这是用零拷贝换来的接口纪律。

**代码锚点**：`crates/ruff_python_parser/src/lib.rs:393-441,497-515`；`crates/ruff_python_ast/src/token.rs:18-30`；`crates/ruff_python_ast/src/token/tokens.rs:8-80`；`crates/ruff_linter/src/linter.rs:119-215,300-308`。

**可迁移场景**：同时需要语法结构分析与源码保真改写（格式化、codemod、IDE 重构）的工具；设计前端时先统一字节偏移坐标与无损 token 流，再让上层各取所需。

### 5. 语言无关格式化 IR + Black 兼容作为硬约束

**它是什么**：`ruff_formatter/src/lib.rs:1-6` 明确 `FormatElement` 是 language agnostic IR，语言层 `ruff_python_formatter` 只负责把 Python AST 翻译成元素序列，由 `ruff_formatter::printer` 负责宽度求解。`FormatElement`（`format_element.rs:18-65`）包含 `Space`、`Line(LineMode)`、`ExpandParent`、`SourcePosition`、`Token`、`SourceCodeSlice`、`Interned`、`BestFitting` 与 `Tag`；`tag.rs:10-100` 定义成对的 `StartGroup/EndGroup`、`StartIndent`、`StartFill`、`StartLineSuffix { reserved_width }`、`StartBestFitParenthesize` 等。Printer 的 `flat_group_print_mode`（`printer/mod.rs:410-442`）用 `FitsMeasurer::fits` 判断分组能否平铺，并用 `state.measured_group_fits` 缓存已验证结果；`print_best_fitting`（`:558-600`）逐个尝试变体，`print_fill_entries`（`:630-649`）按「item + separator」尽可能填满一行。

**为什么这么设计**：把换行决策集中在 IR 求解器里，每个 Python 语法规则只描述「这里有一个可断行的逻辑组」，才能在不写数百套手写换行逻辑的前提下逼近 Black 的输出，并保证修改一处排版算法不会让各语法规则各自漂移。Black 兼容是采纳门槛（`docs/formatter.md:25-38`），而为了不破坏 `# noqa` 语义，Ruff 又**主动**偏离 Black：含行尾注释时展开语句而非折叠，计算行宽时忽略 pragma 注释（`docs/formatter/black.md` 前两节）。这说明 IR 的设计目标不是「和 Black 一模一样」，而是「在保住注释语义的前提下最大化兼容」。代价是 IR 标签种类多、Printer 状态机复杂，且任何 IR 层的改动都可能影响全语言输出，需要海量格式快照测试护航。

**代码锚点**：`crates/ruff_formatter/src/lib.rs:1-38`；`crates/ruff_formatter/src/format_element.rs:15-65`；`crates/ruff_formatter/src/format_element/tag.rs:10-100`；`crates/ruff_formatter/src/printer/mod.rs:404-442,558-600,630-649`；`docs/formatter.md:25-38`；`docs/formatter/black.md:10-70`。

**可迁移场景**：多语言代码生成器、需要稳定输出的模板/配置渲染器；把「业务语义 → 布局 IR → 宽度求解器」分三层，比让每个生成器自己拼空格和换行可靠得多。

## 代码设计思想

### 1. 修复排序的全序约束、隔离组与重叠检测

`fix/mod.rs:49-119` 的 `apply_fixes` 把可应用的修复按 `cmp_fix` 排序后逐条叠加：`cmp_fix`（`:122-168`）先强制 `RedefinedWhileUnused` 排在 `UnusedImport` 前，再按 `fix.min_start()`，最后对少数竞争规则组合（如 `D400` 先于 `D209`）打破平局；代码注释明确要求比较器满足传递性，否则 `sort` 行为未定义，并引用 issue #12469。应用时维护 `BTreeSet<&Edit>` 去重、`last_pos` 单调推进以跳过重叠修复，遇到 `IsolationLevel::Group(id)`（`ruff_diagnostics/src/fix.rs:37-45`）则用 `FxHashSet<u32>` 保证同一组每轮只落一个修复；每块 patch 用 `SourceMap::push_start_marker/push_end_marker` 记录映射，供 notebook 等增量写回。

**为什么**：多条规则在同一文件上同时产出 edit 是常态，无序或重叠应用会生成语法错误甚至丢失代码；隔离组表达了「同一语义簇的修复互斥」这类比文本重叠更高层的约束。代价是少数规则对必须硬编码优先级，新增规则时要审慎维护全序。**可迁移场景**：任何多来源补丁合并、LSP code action 批量应用、AST codemod 引擎。

### 2. 有界不动点迭代 + 语法破坏回退

`lint_fix`（`linter.rs:525-645`）每轮重新 `parse → build index → check_path → fix_file`，直到没有可应用的修复；`MAX_ITERATIONS = 100`（`:361`）作为死循环逃生舱，收敛失败时 `report_failed_to_converge_error` 明确提示「This indicates a bug in Ruff」。它记录首轮的 `has_valid_syntax` 与 `has_no_syntax_errors`，从第 2 轮起如果「首轮干净、本轮出现解析错误」，立即 `report_fix_syntax_error` 并返回 `Err(anyhow!("Fix introduced a syntax error"))`（`:583-598`）；调用方 `crates/ruff/src/diagnostics.rs:328-376` 在 `lint_fix` 失败时回退到 `lint_only` 处理原始源码。安全等级 `Applicability::{DisplayOnly, Unsafe, Safe}`（`ruff_diagnostics/src/fix.rs:14-31`）决定哪些修复默认可写。

**为什么**：自动修复的连锁效应无法在单轮预测，但「无限修复」和「改坏源码」比「少修几处」危险得多。用不动点循环换覆盖率、用首轮基线 + 100 次上限 + 回退换安全性。**可迁移场景**：迭代式代码重写、自动迁移脚本、配置自动修复，都要把「基线合法性」与「迭代上限」写进控制流。

### 3. `[u64; 16]` 位集与正交的启用/修复双表

`registry/rule_set.rs:9-48` 的 `RuleSet([u64; RULESET_SIZE])`，`RULESET_SIZE = 16`，即 1024 位；`from_rule` 是 `const fn`，以 `rule as u16` 除以 64 得数组下标、取模得位偏移，并配 `debug_assert!` 在规则数超限时报「Increase the size of the bitset array」。`RuleTable`（`settings/rule_table.rs:9-16`）用 `enabled: RuleSet` 与 `should_fix: RuleSet` 两张位集表达「是否检查」与「是否修复」两个正交维度，`enable(rule, should_fix)` 一次更新，`without(&RuleSet)` 支持 per-file-ignores 整体裁剪（`checkers/ast/mod.rs:3578-3580`）。

**为什么**：规则数增长到数百后，用 `HashSet<Rule>` 做每次 `is_rule_enabled` 会有哈希与缓存局部性成本；位集让 `contains`/`union`/`intersects` 退化为少量整数运算，且 `const fn` 支撑前述编译期通道索引。**可迁移场景**：特性开关矩阵、权限/能力位图、诊断级别过滤。

### 4. 确定性 `CacheKey` trait 与「只缓存干净文件」

`ruff_cache/src/cache_key.rs:17-72` 刻意不复用 `std::hash::Hash`，而是定义 `CacheKey`：`Hash` 追求快、不要求确定性或可移植（指针可实现 `Hash`），而 cache key 要求确定性、可移植、可组合（因此 `HashSet` 可实现 `CacheKey`），底层用 `SeaHasher`（`cache_key.rs:404-411`）。缓存分两级：包级键 `cache_key(package_root, settings, crate_version)`（`crates/ruff/src/cache.rs:406-414`）让配置或版本变动全局失效；文件级 `FileCacheKey { file_last_modified, file_permissions_mode, script_mode }`（`:71-106`）用轻量元数据判变动。`Cache::persist`（`:200-245`）先 `rkyv::to_bytes` 序列化到内存缓冲再写临时文件并 `persist` 原子改名，注释说明这是为避免进程被杀或多进程竞争导致缓存损坏，并引用了 hyperfine 基准；`save()`（`:245-293`）按 `MAX_LAST_SEEN = 720h` 淘汰陈旧条目。`lint_path`（`crates/ruff/src/diagnostics.rs:388-401`）只在 `diagnostics.is_empty() && use_fixes` 时写入 `linted=true`，且 `FixMode::Apply/Diff` 下若本轮有修复则不缓存。

**为什么**：读全文件内容做哈希会吃掉增量缓存省下的时间，mtime+权限足够便宜；但必须把「哪些输入会改变结果」严格分层，否则配置改了缓存不失效。而带诊断或带写盘副作用的结果不入缓存，直接消灭了「缓存了旧错误」和「二次运行不写文件」两类幽灵 bug。**可迁移场景**：构建系统、CLI 工具、测试运行器的增量缓存设计。

### 5. 规则元数据单一事实源 + CI 校验生成物

规则的 code、category、status、fix 安全性等声明在规则结构体上，由 `ruff_macros/src/violation_metadata.rs:7-35` 派生 `ViolationMetadata`（缺少 `status` 或 `category` 直接编译报错），由 `ruff_macros/src/map_codes.rs:1-60` 解析大 `match` 生成 `Rule` 枚举与 code 映射，落到 `crates/ruff_linter/src/codes.rs:1-8`；`ruff_dev/src/generate_all.rs:14-49` 统一生成 JSON Schema、CLI help、配置文档与规则表，并提供 `Mode::Check` 在 CI 中检查生成物是否落后于源码。

**为什么**：数百条规则的编号、文档、配置键、CLI 帮助若手工同步必然漂移，而 `--select` 的拼写错误或文档错配会直接损害用户信任。让宏与生成器从同一份声明派生所有产物、再用 CI 锁死一致性，是把「文档债」转成编译错误。**可迁移场景**：错误码体系、配置系统、OpenAPI/JSON Schema 与文档的单一事实源治理。

### 6. 抑制注释的双向映射与逆序删除

`noqa.rs:1326-1345` 的 `NoqaMapping` 用一组 `TextRange` + 二分查找，把多行语句内部诊断偏移重映射到 `# noqa` 实际所在的物理行；`suppression.rs:225-280` 的 `Suppressions::from_tokens` 从 token 流解析范围抑制注释并区分合法抑制、无效抑制与解析错误。`check_path`（`linter.rs:279-296`）调用 `check_noqa` 拿到被忽略诊断的下标集合后，用 `ignored.iter().rev()` 配合 `swap_remove` 删除，避免下标失效；`noqa.rs:37` 的 `generate_suppression_edits` 还能反向为诊断生成抑制注释（对应 `linter.rs:364` 的 `add_suppressions_to_path`）。

**为什么**：Python 的续行、括号跨行会让诊断行与抑制注释行不同，纯按行号比对必然漏抑制；逆序删除是处理「按原下标批量移除」的经典不变量。双向能力则让 `--add-noqa` 与 `# noqa` 规则共享同一套映射逻辑。**可迁移场景**：带行内/范围抑制的静态分析器、需要自动生成 suppression 的代码质量平台。

## 精华提炼

- 把「输入粒度」提升为类型级枚举，再用编译期位集把每个 pass 的启用条件算成常数，别在热路径逐条遍历规则。
- 面对动态语言，先确定求值序，再设计单遍遍历与延迟队列；不要默认按语法树顺序扫一遍就当作语义正确。
- 用「只追加 arena + 少量游标字段的 Snapshot」实现分支语义分叉，避免深拷贝全局状态。
- 解析前端同时产出 AST 与无损 token 流并统一字节坐标，让结构分析与保真改写共享一次词法分析。
- 把排版决策交给语言无关 IR 求解器，业务规则只描述布局意图，不要在每个语法分支里手写换行。
- 自动修复必须建模为有界不动点迭代：排序保证全序、隔离组防同簇冲突、重叠检测防文本撕裂、首轮基线校验防改坏语法。
- 增量缓存键分层：全局配置/版本键 + 文件轻量元数据键，且只缓存无诊断、无写盘副作用的干净结果。
- 规则/错误码/配置文档从一份元数据声明生成，并用 CI 的 `--check` 模式锁住一致性。

## 边界与代价

- **不支持第三方插件**：`docs/faq.md:106,261` 明确当前不支持自定义或第三方规则（插件系统在范围内，见 issue #283）。这意味着它靠内置 800+ 规则覆盖生态，而不是靠扩展点；需要私有业务规则的团队无法直接挂载。
- **与 Black 存在有意的风格偏差**：`docs/formatter/black.md` 列出含行尾注释时展开、pragma 注释不计入行宽、Unicode 宽度口径差异等；`docs/formatter.md:87-92` 明确不建议与 Black 交替使用。追求「与现有 Black 格式化过的仓库零 diff」的迁移场景要预先评估这些边缘差异。
- **linter 与 formatter 仍需避让**：`docs/formatter.md:407-440` 列出会与格式化冲突的规则类别（如 `Q` 引号、E501 行长的部分行为），推荐关闭或调整；把两者「统一在一个二进制里」并不等于语义上完全正交。
- **单遍求值序的隐式不变量脆弱**：延迟队列顺序（如 `check_ast` 中 `visit_deferred` 的固定次序）靠注释和测试维护，新增延迟语法类别时放错位置会静默漏检；`SemanticModel::restore` 只恢复游标不回滚 arena，写自定义规则时容易误以为恢复了完整历史状态。
- **修复迭代与排序含显式特例**：`MAX_ITERATIONS = 100` 意味着极端情况下会报「Failed to converge」并保留未收敛结果；`cmp_fix` 中硬编码的规则优先级特例是维护负担，规则集扩张时排序契约需要持续审查。
- **缓存依赖 mtime/权限而非内容哈希**：`FileCacheKey` 不读文件内容，若文件系统 mtime 粒度粗或外部工具回写了相同时间戳，可能漏判变更；同时缓存键 `cache_key.rs:59-65` 的文档承认跨平台可移植性「尚非硬性要求」。
- **静态分析不是类型检查**：`docs/faq.md:149` 把更细粒度的类型检查交给专门的类型检查器（当前仓库内 `ty*` 体系仍在独立演进），Ruff 的语义模型服务于 lint 规则而非完整类型推导。

## 关联阅读

- [ripgrep（2026-12-20，Rust / 构建与工具链）](../2026-12-20-ripgrep/README.md)：同为 Rust 工具链标杆、同样靠「避免重复工作」取胜，但路线不同——ripgrep 的并发边界在**文件系统遍历与 worker 独立 clone**，单文件内部是相对简单的逐行匹配；Ruff 的并发是文件级 `par_iter`，难点反而落在**单文件内部的语义依赖与修复收敛**，无法像 ripgrep 那样把每个单元做成无状态。
- [CPython（2026-12-25，Python / 编译器与语言）](../2026-12-25-cpython/README.md)：Ruff 的被分析对象与 `ruff_python_ast/src/token.rs:5-10` 的 token 定义都锚定 CPython 语法；CPython 用 `bytecodes.c` DSL 与内联缓存做运行时特化，Ruff 则不执行代码，用求值序单遍遍历 + arena 语义模型在编译前逼近运行时名字可见性，二者是「动态语言在运行时 vs 静态分析期」处理同一语义难题的对照。
- [Julia（2026-12-18，Julia / 编译器与语言）](../2026-12-18-julia/README.md)：Julia 用 world age 单调版本轴给方法表提供无锁快照，Ruff 用只追加 arena + 五字段 Snapshot 给分支语义提供廉价视图——两者都以「不可变历史 + 游标/版本号」替代状态深拷贝，但 Julia 面向多线程并发可见性，Ruff 面向单线程内的分支回溯。
- [Git（2026-12-19，C / 数据结构与算法工程）](../2026-12-19-git/README.md)：Git 的 `is_racy_stat` 与 mtime 刷新用时间戳换避免重写，Ruff 的 `FileCacheKey` 同样拿 mtime+权限换免读文件内容；差异在于 Git 把「读写双向 racy 防御」做进对象写入路径，Ruff 则通过「只缓存干净文件」回避陈旧诊断。
- [Spring Framework（2026-12-17，Java / 框架与抽象）](../2026-12-17-spring-framework/README.md)：Spring 用 `BeanDefinition` 蓝图与元数据后置处理把框架装配延迟到实例化前，Ruff 用 `#[violation]` 元数据 + `ruff_dev generate-all` 把规则文档/配置/Schema 延迟到编译与 CI 生成；共享「单一事实源 + 派生产物」思想，但一个解决运行时装配顺序，一个解决工程资产漂移。
