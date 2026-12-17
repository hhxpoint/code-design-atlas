## 一句话定位

学 Spring，不是学「怎么配 bean」，而是学一个容器如何在**对象还没造好时就被别人引用**、如何在**不修改业务类的前提下插入横切逻辑**、以及如何把这两件危险的事做成可预测、可诊断的流水线。全篇围绕一个核心矛盾展开：对象图是有环的、增强是后加的，而程序需要确定性。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | Spring Framework（`spring-projects/spring-framework`） |
| Star | 60,360（现场经 `gh api` 核实于 2026-12-17） |
| 语言 / 许可证 | Java / Apache-2.0 |
| 作者与诞生 | Rod Johnson 起步于 2003 年，SpringSource → Pivotal → VMware，主线已演进到 6.x/7.x |
| 解决的痛点 | EJB 时代组件创建、依赖查找、事务/日志等横切逻辑被容器强绑定且难以测试；Spring 用 POJO + 外部化装配取而代之 |
| 为什么值得精读 | 依赖注入容器的事实标准，二十余年生产验证；`BeanDefinition` / `BeanPostProcessor` / 三级缓存 / AOP 代理工厂都是教科书级的架构范式，且每个决策都在源码里留下了明确的取舍注释 |
| 关键模块 | `spring-core`（ASM、注解元数据）、`spring-beans`（BeanFactory 与生命周期）、`spring-context`（ApplicationContext 与扩展点编排）、`spring-aop`（代理与通知链） |

## 它面对的核心难题

Java 对象图不是树，是**有向图，而且有环**。A 持 B、B 持 A 在业务建模里完全正常（订单服务 ↔ 用户服务），但「先造完依赖再造我」的递归构造遇到环就直接栈溢出。更麻烦的是第二层：Spring 的卖点是让你写 POJO，事务、缓存、校验、异步这些能力要**在对象造好之后**由框架贴上去——可一旦 A 在 B 还没贴完事务代理时就拿到了 B 的裸引用，这个引用永远拿不到代理，事务就静默失效了。

第三个约束来自框架自身的定位：Spring 不知道用户会加什么功能。它不能把 `@Autowired`、`@Transactional`、`@Async` 写死在容器里，必须开放扩展；但开放扩展又意味着扩展之间的**顺序**必须可预测（先解析占位符，再注入，再代理），否则同一个配置在不同机器上表现不同。

于是三个难题压在一起：**如何在对象不完整时安全地暴露它、如何在完整后替换/校验它、如何让无数第三方扩展按确定顺序介入**。三级缓存、生命周期钩子和有序后处理链，分别是对这三个问题的回答。

## 整体架构

```
                       ┌──────────────────────────────────────────┐
                       │  配置源  XML / @Configuration / 扫描      │
                       └───────────────────┬──────────────────────┘
                                           │ 解析
                                           ▼
              ┌────────────────────────────────────────────────────┐
              │ BeanDefinitionRegistry（描述层，尚无实例）          │
              │  beanDefinitionMap : Map<String, BeanDefinition>   │
              │  beanDefinitionNames: volatile List<String>        │
              └───────────────────┬────────────────────────────────┘
                                  │ BeanFactoryPostProcessor（可改写蓝图）
                                  ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │                AbstractApplicationContext.refresh()                │
   │  prepareRefresh → obtainFreshBeanFactory                          │
   │    → invokeBeanFactoryPostProcessors（改蓝图）                     │
   │    → registerBeanPostProcessors（装钩子）                          │
   │    → finishBeanFactoryInitialization → preInstantiateSingletons    │
   │    → finishRefresh                                                 │
   └───────────────────┬────────────────────────────────────────────────┘
                       │ getBean(name)
                       ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │ DefaultSingletonBeanRegistry —— 单例缓存三层                       │
   │  singletonObjects        完整成品                                  │
   │  earlySingletonObjects   早期引用（可能已被代理）                   │
   │  singletonFactories      延迟求值的工厂（按需生成早期引用）          │
   └───────────────────┬────────────────────────────────────────────────┘
                       │ AbstractAutowireCapableBeanFactory.doCreateBean
                       ▼
        createBeanInstance → 暴露工厂 → populateBean → initializeBean
                                                       │
                              BeanPostProcessor 链（before / after）
                                                       ▼
                                      DefaultAopProxyFactory
                                       ├─ JdkDynamicAopProxy
                                       └─ ObjenesisCglibAopProxy
```

控制流自上而下是「声明 → 改写 → 实例化 → 增强 → 发布」，数据流在 `doCreateBean` 内部折返：暴露的早期引用可能被环上的另一个 bean 取走，最终成品还要回头和它做一致性比对。

## 架构设计思想

### 1. 元数据与实例分离：先编译蓝图，再运行对象图

**它是什么** Spring 不直接 new 对象，先把每个 bean 解析成 `BeanDefinition` 存进 `DefaultListableBeanFactory.beanDefinitionMap`（`ConcurrentHashMap<>(256)`），并用 `volatile List<String> beanDefinitionNames` 维护注册顺序；真正的实例化推迟到 `AbstractApplicationContext.refresh()` 调用 `finishBeanFactoryInitialization` → `beanFactory.preInstantiateSingletons()`。`AbstractBeanFactory.getMergedLocalBeanDefinition(beanName)` 负责把父子定义合并成最终蓝图。

**为什么这么设计** 「描述」和「构造」拆开后，在对象诞生之前就存在一个可改写窗口：`BeanFactoryPostProcessor` 可以在这里替换占位符、注册额外的 bean 定义，而无需碰任何业务类。这也是同一个蓝图能产出多个 prototype 实例、能被 AOT 提前处理的前提。代价是启动期多了一次遍历和一层间接。

**代码锚点** `DefaultListableBeanFactory.registerBeanDefinition`（约 1253 行，写 `beanDefinitionMap` 与写时复制的 `beanDefinitionNames`）、`preInstantiateSingletons`（约 1103 行）；`AbstractApplicationContext.refresh`（约 571 行，依次调用 `invokeBeanFactoryPostProcessors` 593、`registerBeanPostProcessors` 595、`finishBeanFactoryInitialization` 611、`finishRefresh` 614）。

**可迁移场景** 任何「先收集声明、后统一构建」的系统：插件注册、路由表、依赖注入迷你容器、测试夹具装配。把注册阶段和运行阶段分开，才能让「全局改写」有确定的时间点。

### 2. 三级缓存：把循环依赖变成一次可延迟的形态决策

**它是什么** `DefaultSingletonBeanRegistry` 维护三张表：`singletonObjects`（完整单例）、`earlySingletonObjects`（早期引用）、`singletonFactories`（`ObjectFactory<?>`，按需生成早期引用）。`doCreateBean` 在 `createBeanInstance` 之后、`populateBean` 之前，仅当 `earlySingletonExposure = 单例 && allowCircularReferences && 正在创建中` 时调用 `addSingletonFactory(beanName, () -> getEarlyBeanReference(beanName, mbd, bean))`；环上另一边来取时，`getSingleton(beanName, boolean)` 沿三级表逐级回退，最后才 `singletonFactory.getObject()` 并把结果从第三级升到第二级。

**为什么这么设计** 只暴露裸对象是最简单的，但那样环上的依赖方会永远持有未代理的裸对象（事务、缓存注解静默失效）。只暴露最终对象则环根本解不开。三级缓存的巧妙在于把「暴露时机」和「暴露形态」解耦：工厂是**延迟求值**的，只有在真的被循环引用时才执行 `getEarlyBeanReference`，那里会跑 `SmartInstantiationAwareBeanPostProcessor` 生成早期代理。绝大多数无环 bean 从不触发这层开销。

**代码锚点** `DefaultSingletonBeanRegistry.getSingleton(String, boolean)`（约 197 行，含 `singletonFactories.getObject()` 与 `remove`+`put` 的升级动作）、`addSingletonFactory`（约 172 行）；`AbstractAutowireCapableBeanFactory.doCreateBean`（约 543 行，`earlySingletonExposure` 576、注册工厂 583）与 `getEarlyBeanReference`（约 953 行）。

**可迁移场景** 图结构构建、惰性资源句柄、任何「先给对方一个句柄，实体稍后再定」的场景。关键原则：**不要提前给出最终形态，给出一个能算出最终形态的闭包**。

### 3. 生命周期即扩展流水线：有限的断点，确定的顺序

**它是什么** 容器把 bean 的一生切成若干钉死的断点：`doCreateBean` 依次走 `createBeanInstance` → `applyMergedBeanDefinitionPostProcessors` → 暴露早期工厂 → `populateBean` → `initializeBean`；`initializeBean` 内部又是 `invokeAwareMethods` → `applyBeanPostProcessorsBeforeInitialization` → `invokeInitMethods` → `applyBeanPostProcessorsAfterInitialization`。扩展点接口按阶段分层：`BeanPostProcessor` 管初始化前后，`InstantiationAwareBeanPostProcessor` 能干预实例化与属性填充，`SmartInstantiationAwareBeanPostProcessor` 参与早期引用生成。

**为什么这么设计** 框架无法预知用户要加什么，但可以规定「你只能在断点上介入」。更关键的是顺序被做成契约：`PostProcessorRegistrationDelegate.invokeBeanFactoryPostProcessors` 显式按 `PriorityOrdered` → `Ordered` → 普通处理器三批执行，每批 `sortPostProcessors`。这样「先解析配置、再注入、再代理」就不是巧合而是保证——`@Autowired` 的处理必须早于 AOP 代理，否则注入的是裸对象。

**代码锚点** `AbstractApplicationContext.refresh` 与 `PostProcessorRegistrationDelegate.invokeBeanFactoryPostProcessors`（约 57 行，源码注释明确写 "we must NOT cause processors to be..." 以强调顺序契约）；`AbstractAutowireCapableBeanFactory.initializeBean`（约 1799 行）、`applyMergedBeanDefinitionPostProcessors`（约 1097 行）。

**可迁移场景** 中间件、编译插件、请求处理管线。不要暴露「随时可调」的通用钩子，而要定义**有限且有序**的生命周期断点，把顺序上升为 API 契约。

### 4. 代理作为策略对象：把「怎么增强」收敛到一个决策点

**它是什么** `DefaultAopProxyFactory.createAopProxy(AdvisedSupport config)` 根据 `isOptimize()`、`isProxyTargetClass()`、`hasUserSuppliedInterfaces()` 和目标类是否为接口/已是代理类/lambda，返回 `JdkDynamicAopProxy` 或 `ObjenesisCglibAopProxy`；工厂自身是 `INSTANCE` 单例（`@since 6.0.10`）。调用方只持有 `AopProxy` 接口，不感知实现。

**为什么这么设计** JDK 动态代理要求接口，CGLIB 靠生成子类可以代理类但对 `final` 类/方法无能为力；两种实现的适用面不同且随版本演进。把选择权收进一个工厂，业务侧的 `@Transactional` 不需要知道底层用了哪种字节码技术；切换策略时不波及调用方。代价是两者语义差异（可见性、`equals` 行为）仍会 leaking，框架只能靠特判修补。

**代码锚点** `spring-aop/.../DefaultAopProxyFactory.createAopProxy`（约 47 行）；`JdkDynamicAopProxy implements InvocationHandler`（约 58 行）与其 `getProxyClass`（约 115 行）。

**可迁移场景** 序列化器、HTTP 客户端、存储后端等多实现场景：用「能力判定 + 策略工厂」单点决策，比在调用处散落 `if (xxx) new A() else new B()` 好维护得多。

### 5. 全局锁的让步：用「宽松创建」换并行度，用等待图补一致性

**它是什么** 当前 `main` 已不只是经典单锁：`DefaultSingletonBeanRegistry` 有 `final Lock singletonLock = new ReentrantLock()`，`getSingleton(String, ObjectFactory)` 用 `tryLock()` 抢锁；抢不到且线程处于协调 bootstrap 中时，源码注释明确写着 "Fallback as of 6.2: process given singleton bean outside of singleton lock"，把 bean 放进 `singletonsInLenientCreation` 走锁外创建；并发冲突时靠 `currentCreationThreads`、`lenientWaitingThreads` 和 `lenientCreationFinished.await()` 组成的等待图等待或判定死循环。

**为什么这么设计** 一把全局单例锁意味着任何 bean 工厂里的慢操作（用户自定义初始化、远程调用）都会串行化整个容器启动。6.2 的选择是识别「非协调启动」这类可安全放行的路径，让它们绕过全局锁，再用显式依赖图补偿失去的互斥保证。

**代码锚点** `DefaultSingletonBeanRegistry` 的 `singletonLock`（约 72 行）、`singletonsInLenientCreation` / `lenientWaitingThreads` / `currentCreationThreads`（约 101–108 行）、`getSingleton(String, ObjectFactory)`（约 244 行，6.2 fallback 注释在 258 行、`lenientCreationFinished.await()` 在 317 行）。

**可迁移场景** 当全局串行锁成为瓶颈时，不要急着换更粗粒度的锁实现，先问：哪些路径持有「不会发生冲突」的证明？把它们放行，并为剩余路径建立显式冲突检测。这是乐观并发思路在容器启动场景的落地。

## 代码设计思想

### 1. 无锁快路径 + 锁内二次检查

`getSingleton(beanName, boolean)` 先做一次不加锁的 `singletonObjects.get`，命中直接返回；只有未命中且该 bean 正在创建中才尝试 `tryLock()`，进锁后**再次**检查 `singletonObjects` 和 `earlySingletonObjects`，最后才动用 `singletonFactories`。`getSingleton(beanName, ObjectFactory)` 同样先无锁查一次再决定是否抢锁。大多数调用落在快路径，锁只保护状态迁移的那一小段。迁移：读多写少的缓存一律先无锁读、写时加锁并二次校验，防止等待期间状态已被别的线程改掉。

### 2. 接口 default 空实现做向后兼容

`BeanPostProcessor` 的 `postProcessBeforeInitialization` / `postProcessAfterInitialization` 都是 `default` 方法且原样返回 bean；`InstantiationAwareBeanPostProcessor` 的 `postProcessBeforeInstantiation` 默认返回 `null`、`postProcessAfterInstantiation` 默认 `true`、`postProcessProperties` 默认返回原 `PropertyValues`。新增钩子时老实现者无需改一行。迁移：设计公共 SPI 时，任何新增回调都必须是 default 空实现，把演进成本留在框架侧，否则第三方插件会因升级而集体编译失败。

### 3. 热路径上的零开销快路径与特判

`JdkDynamicAopProxy.invoke` 先特判 `equals` / `hashCode`（依据 `cache.equalsDefined` / `hashCodeDefined`）、`DecoratingProxy` 和 `Advised` 接口查询，避免这些基础设施方法进入通知链；取方法拦截链后，若 `chain.isEmpty()` 就直接 `AopUtils.invokeJoinpointUsingReflection` 返回，**跳过 `MethodInvocation` 对象的创建**；`targetSource.getTarget()` 刻意「as late as possible」以缩短池化目标的占用窗口；`finally` 里释放 target 并恢复 `AopContext`。迁移：拦截器/中间件框架必须有「无匹配即零开销」的直线路径，否则基础设施会吃掉业务方法的性能预算。

### 4. 把隐蔽的不一致变成可诊断异常

`doCreateBean` 末尾（约 599–623 行）检查：如果早期引用存在、`exposedObject != bean`（说明 bean 被后处理包装过）且存在依赖方，就遍历 `getDependentBeans(beanName)`，凡是拿到早期裸引用的，抛 `BeanCurrentlyInCreationException`，异常信息直接列出 bean 名、所有受影响的依赖方，甚至建议关闭 `getBeanNamesForType` 的 `allowEagerInit`。迁移：一致性检查失败时，异常必须回答「谁、被谁、怎么修」；把运行时诡异行为提前到启动时显形。

### 5. 反射元数据缓存 + 显式失效判定

`AutowiredAnnotationBeanPostProcessor` 用 `injectionMetadataCache`（`ConcurrentHashMap<>(256)`）缓存扫描结果，`findAutowiringMetadata` 先查缓存，`InjectionMetadata.needsRefresh(metadata, clazz)` 判定是否需要 `buildAutowiringMetadata` 重建，注入点类型集合 `autowiredAnnotationTypes` 用 `LinkedHashSet<>(4)`。迁移：任何基于注解/反射的框架都要有元数据缓存，但必须提供可判定的失效条件，而不是永久缓存——热重载和动态代理类会打破永久缓存的假设。

### 6. 写时复制给读者不可变快照

`DefaultListableBeanFactory.beanDefinitionNames` 声明为 `volatile List<String>`；`registerBeanDefinition` 在 `synchronized (beanDefinitionMap)` 内新建 `ArrayList`、追加、再整体赋给 volatile 字段。`preInstantiateSingletons` 开头 `List<String> beanNames = new ArrayList<>(this.beanDefinitionNames)` 拿快照后遍历。读者无需加锁也看不到 `ConcurrentModificationException`。迁移：读远多于写的注册表/配置表，用 volatile 不可变快照替代同步容器遍历，比给每次读加锁更划算。

## 精华提炼 / 可迁移清单

1. 把「声明」和「实例化」拆成两个阶段，让对象诞生前存在一个可全局改写的蓝图窗口。
2. 循环依赖不要靠提前暴露裸对象硬解，暴露一个可延迟求值的工厂，让形态在真正被需要时才决定。
3. 任何提前暴露都必须配套一致性校验；发现「被注入的是旧版本」时立刻抛带修复建议的异常。
4. 插件系统不要给无限钩子，要定义有限、有序的生命周期断点，并把顺序上升为 API 契约。
5. 公共 SPI 新增回调一律 `default` 空实现，把兼容成本留在框架侧。
6. 多实现的选择收敛到一个策略工厂，用能力判定决策，调用方不感知具体实现。
7. 横切逻辑热路径必须有「无匹配时零开销」的快路径，否则基础设施会拖垮业务。
8. 全局锁不是唯一解；识别可安全放行的路径，用显式依赖图补偿一致性。
9. 读多写少的注册表用 volatile 不可变快照，写时复制、读时无锁。

## 边界与代价

- **构造器循环无解**：三级缓存发生在 `createBeanInstance` 之后，构造器互相依赖时连对象壳都没有，直接失败。它只覆盖 singleton + 属性/字段注入的环。
- **早期引用语义不完整**：环上拿到的是「未完成对象」，若对方在初始化完成前调用其方法，可能读到尚未填充的字段。容器只能保证引用存在，不能保证语义完整。
- **代理与早期暴露天然冲突**：`allowRawInjectionDespiteWrapping=true` 能关掉一致性检查，但代价就是依赖方永久持有未包装的旧实例——这是一个明确的「用正确性换兼容」开关，不该随手打开。
- **运行期可变注册表**：`BeanDefinition` 可在运行期被改写，使行为难以静态推断；AOT/原生镜像因此需要额外的代码生成与预判，不能照搬 JVM 动态路径。
- **6.2 宽松创建是复杂性税**：源码自己承认锁外创建 "there is just a risk of collisions when triggering creation of other beans as dependencies"，且需要维护等待线程图；这类路径出问题时的排查难度远高于经典单锁。
- **代理策略仍有语义泄漏**：JDK 代理与 CGLIB 在 `final` 方法、包可见方法、`equals`/`hashCode` 上的差异，只能靠 `JdkDynamicAopProxy.invoke` 里的若干特判修补，不是完全透明。

## 关联阅读

- [React · 双缓冲 Fiber 树](../2026-12-14-react/README.md)：两者都在解决「对象尚未完成时也必须被别人看见」。React 用 current/workInProgress 两棵树加两阶段提交，中间态对外部不可见；Spring 用三级缓存让中间态可见但按需求值，因此必须付出 `doCreateBean` 末尾的一致性检查。一个靠**提交隔离**规避中间态，一个靠**按需求值 + 事后校验**容忍中间态——这是 UI 渲染与应用容器对「可见性」要求不同导致的分野。
- [Kubernetes · 期望状态调谐循环](../2026-12-15-kubernetes/README.md)：K8s 的 admission 插件链与 Spring 的 `BeanPostProcessor` 链都是「有序扩展」范式；但 K8s 是持续把现实拉向期望的闭环，Spring 的 `refresh()` 是一次性的开环构建。有序扩展是声明式系统的通用骨架，闭环/开环决定了失败后是重试还是报错。
- [Envoy · 可中断过滤器链](../2026-12-16-envoy/README.md)：Envoy 的 HTTP 过滤器链与 Spring AOP 的通知链同为职责链；Envoy 在数据面用 `FilterHeadersStatus` 状态机显式表达暂停/继续，Spring 在方法调用热路径上用 `chain.isEmpty()` 直接反射兜底。前者追求逐帧确定性，后者追求通用调用的低开销。
- [Tokio · 协作式预算与调度](../2026-12-12-tokio/README.md)：Tokio 用本地队列与 LIFO 槽减少全局锁竞争，Spring 6.2 用 `tryLock` + lenient creation 放行无冲突的启动路径；两者共同说明「全局锁的正确优化不是换更快的锁，而是证明哪些路径可以不加锁」。
