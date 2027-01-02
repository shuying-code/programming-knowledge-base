<a id="readme-top"></a>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img alt="Programming Knowledge Base" src="assets/banner-dark.svg" width="100%" />
  </picture>
</div>
# 编程知识库（Java / Go / Rust）

<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

<p align="center">
  <a href="https://github.com/shuying-code/programming-knowledge-base/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/shuying-code/programming-knowledge-base/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="Release Build" src="https://github.com/shuying-code/programming-knowledge-base/actions/workflows/release.yml/badge.svg">
  <img alt="Stack" src="https://img.shields.io/badge/stack-Java%20%7C%20Go%20%7C%20Rust-2f6fed">
  <img alt="Format" src="https://img.shields.io/badge/format-Markdown%20%7C%20docx%20%7C%20km-5a3fc0">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-green"></a>
  <a href="https://github.com/shuying-code/programming-knowledge-base/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/shuying-code/programming-knowledge-base?display_name=tag"></a>
</p>

> 面向后端开发的个人知识库，按 **Java / Go / Rust** 三大方向整理。内容以 **Markdown 文档**为主（每份附同名 Word `.docx`），并包含百度脑图思维导图与示例项目；书籍 PDF 因体积与版权原因不随仓库提供（见 [书籍清单](<00_索引/书籍清单.md>)）。
>
> 整理日期：2027-01-01

## 快速导航

| 方向 | 笔记 | 面试 | 框架 / 实战 |
|---|---|---|---|
| **Java** | [知识笔记合集（整理版）](<01_Java/Java知识笔记合集（整理版）.md>) | [面试题（精编版）](<01_Java/Java面试题（精编版）.md>) | [百度脑图大纲](<01_Java/百度脑图/README.md>) |
| **Go** | [知识笔记合集（整理版）](<02_Go/Go知识笔记合集（整理版）.md>) | [面试题（精编版）](<02_Go/Go面试题（精编版）.md>) | [常用框架与实战指南](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [知识笔记合集（整理版）](<03_Rust/Rust知识笔记合集（整理版）.md>) | [面试题（精编版）](<03_Rust/Rust面试题（精编版）.md>) | [常用框架与实战指南](<03_Rust/Rust常用框架与实战指南.md>) · [示例项目](<03_Rust/示例项目/axum-todo-api>) |

### 知识体系与横向对比脉络

```mermaid
flowchart LR
    Idx["00_索引 (手册 · 清单 · 书籍)"] --> Java["01_Java (JVM · 并发 · Spring · 脑图)"]
    Idx --> Go["02_Go (GMP · GC · 内存分配 · 框架)"]
    Idx --> Rust["03_Rust (所有权 · Async · 无GC治理 · Axum)"]
    Java --> Cmp["三语言横向对比 (JDK 6→25+ / Go 1.0→1.25+ / Rust 1.0→2024)"]
    Go --> Cmp
    Rust --> Cmp
```

## 一、Java（01_Java）

- [Java 知识笔记合集（整理版）](<01_Java/Java知识笔记合集（整理版）.md>) — 14 章：基础与集合、JVM（含 GC 底层原理与内存碎片治理）、并发编程、Spring、MySQL、Redis、Netty、计算机网络、Linux、设计模式、数据结构与算法、分布式微服务。
- [Java 面试题（精编版）](<01_Java/Java面试题（精编版）.md>) — 12 章高频面试题：Java 基础、JVM、多线程/线程池/锁、MySQL、Redis、Spring、Spring Boot、RabbitMQ、DDD、Netty、微服务与分布式。
- [百度脑图 · 思维导图](<01_Java/百度脑图/README.md>) — 21 张脑图，合并为 3 册大纲（含 `.docx`）；21 个原始 `.km` 合并为单个 `百度脑图思维导图合集.km`。

## 二、Go（02_Go）

- [Go 知识笔记合集（整理版）](<02_Go/Go知识笔记合集（整理版）.md>) — 17 章：语法、Slice、Map、接口、Context、Channel、GMP 调度、锁与同步、并发控制、内存分配/碎片治理与逃逸分析、GC 底层原理、框架生态与排查。
- [Go 面试题（精编版）](<02_Go/Go面试题（精编版）.md>) — 56 道高频问答 + 7 道代码题。
- [Go 常用框架与实战指南](<02_Go/Go常用框架与实战指南.md>) — net/http、Gin、Echo、GORM、go-zero、配置/日志/DI、测试与 pprof、并发模式、部署。

## 三、Rust（03_Rust）

- [Rust 知识笔记合集（整理版）](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18 章：工具链、所有权、借用与生命周期、类型系统、Trait、智能指针、并发、异步、模块与 Cargo、Unsafe 与宏、无 GC 内存回收与内存碎片治理、与 Java/Go 全景对比。
- [Rust 面试题（精编版）](<03_Rust/Rust面试题（精编版）.md>) — 62 道高频问答 + 7 道代码题。
- [Rust 常用框架与实战指南](<03_Rust/Rust常用框架与实战指南.md>) — Tokio、Axum 0.8、Actix-web 4、sqlx、serde、tracing、tower-http、分层与部署。
- [axum-todo-api 示例项目](<03_Rust/示例项目/axum-todo-api>) — Axum 0.8 + Tokio 最小 REST API（已通过 `cargo check`）。

## 四、Java vs Go vs Rust 横向对比

### 4.1 语言特性、并发模型与工程生态对比

| 维度 | Java（JDK 17 / 21+） | Go（Go 1.22+） | Rust（Edition 2021 / 2024） |
|---|---|---|---|
| **核心定位** | 大型复杂业务系统、企业级中间件与大数据生态底座 | 云原生基础设施、高并发网络微服务与工程快速交付 | 零成本抽象系统编程、高性能网关/数据库内核与内存安全基建 |
| **抽象与多态** | 类单继承 + `interface`；泛型基于**类型擦除** | 无继承，**结构体组合（匿名嵌入）+ 隐式 `interface`**；泛型（1.18+） | 无类继承，**`struct` + 代数数据类型 `enum` + `Trait`**；泛型**编译期单态化（零运行时开销）** |
| **空值与错误处理** | `null`（需防 NPE）+ `try / catch / finally` 异常体系 | `nil` + 显式多返回值 `(val, err)` + `panic / recover` | **无 `null`**，编译期强制穷尽处理 `Option<T>` 与 `Result<T, E>` + `?` 传播 |
| **并发与异步模型** | 内核线程 + 线程池 + `JUC` 锁/原子类 + **虚拟线程（JDK 21+）** | 原生 **GMP 用户态协程（`goroutine`，2KB 动态连续栈）** + `channel`（CSP） | OS 线程 + **无栈异步协程（`async/await` + Tokio）**，**`Send / Sync` 编译期拦截数据竞争** |
| **编译产物与部署** | JVM 字节码（JIT 运行期热点优化峰值高，镜像偏大；可选 GraalVM Native） | 编译极快，单一静态原生二进制，毫秒级冷启动、容器极轻量 | LLVM 深度优化原生二进制，零运行时依赖、内存基线最低（编译耗时较长） |
| **主流后端生态** | Spring Boot / Spring Cloud / Netty / MyBatis / Dubbo | Gin / go-zero / Hertz / Kitex / GORM | Tokio / Axum / Actix-web / Tonic / sqlx / Serde |
| **学习曲线** | 中等（语法稳健，深水区在 JVM 调优、并发锁与庞大框架机制） | 平缓（关键字极少、心智负担低，需留心切片共享与协程泄漏） | 陡峭（前期需攻克所有权、借用检查、生命周期与 `Pin` 异步模型） |

### 4.2 垃圾回收（内存回收）与内存碎片治理思路对比

| 核心维度 | Java（分代/分区 + 移动压缩 GC） | Go（非分代 + 非移动并发 GC） | Rust（编译期静态所有权 + 按需原语） |
|---|---|---|---|
| **核心回收范式** | 运行期**分代/Region 追踪式 GC**（G1 / 分代 ZGC），周期性从 GC Roots 可达性扫描 | 编译期**逃逸分析栈前置**（短命对象在协程栈自销毁）+ 运行期**并发三色标记-清扫** | **无运行时追踪 GC**；编译期 **OBRA / RAII** 静态证明存活期并自动织入 `Drop`；共享/无锁按需用 `Rc/Arc`、EBR |
| **并发标记与屏障机制** | `OopMap` 准确式识针 + 卡表/RSet（常驻写屏障）；防漏标靠 **CMS 增量更新 / G1 SATB 写前屏障 / ZGC 着色指针 + 读屏障自愈** | 非 GC 期写屏障关闭（零常驻税）；标记期开启 **Go 1.8+ 混合写屏障**（栈置黑 + 堆删/插双置灰），消除栈重扫 STW | 编译期 MIR **析构展开（Drop Elaboration）** + 条件移动栈上 **Drop Flag** 即时确定性释放；**零读写屏障、零对象头** |
| **STW 停顿与尾延迟** | G1 约 `10~200ms` 可预测停顿；**分代 ZGC `< 1ms`**（与堆大小无关） | STW **`< 0.5ms`**；但分配过快触发 **Mark Assist（辅助标记背压）** 时会产生协程级延迟毛刺 | **`0 ms`（无全局 STW、无后台扫描抢占 CPU）**，P999 尾延迟最平稳可预测 |
| **运行时能否移动堆对象** | **能**（JVM 托管引用，GC 可安全搬移对象并修正/自愈指针） | **不能**（堆对象不移动，仅 `goroutine` 栈扩容时整体拷贝栈帧） | **绝对不能**（允许持有原生引用 `&T`/`&mut T`、裸指针及 `Pin<P>` 地址固定契约） |
| **内部碎片控制手段** | 64 位默认 8B 对象对齐；ZGC 大中小三级动态页；需注意 G1 `Humongous` 大对象尾块浪费 | **67 级精细 Size Class** 控制向上取整浪费 `≤ 12.5%` + **Tiny Allocator**（`< 16B` 无指针微对象拼装） | **`#[repr(Rust)]` 字段自动重排**消除对齐 Padding + **Niche 空指针优化** + `Vec<T>` 无对象头连续内联 |
| **外部碎片治理核心思路** | **【回收期主动搬移紧缩】**：新生代复制、G1 Region 间**复制疏散（Evacuation）**、ZGC **转发表 + 读屏障并发转移**合并连续空闲区，支撑 `TLAB + 指针碰撞` | **【分配期 TCMalloc 规格隔离】**：`mcache → mcentral → mheap` 同规格 `mspan` 等大位图槽复用（零夹缝碎片）+ `scan/noscan` 隔离 + 整块清空后基数树**物理页合并**与 `madvise` 归还 OS | **【不可移动下的三层防线】**：① 扁平连续值数组减少离散小堆块；② 替换 **`jemalloc` / `mimalloc`**（分页规格隔离、每页分片空闲链与按页 `madvise` 归还）；③ **`Arena/Bump`（`bumpalo`）请求级整块重置**与 **`Slab/SlotMap` 槽池复用** |
| **典型碎片/内存死角** | G1 连续 `Humongous Region`（`≥ 0.5 Region`）外部碎片触发 Full GC；`ThreadLocal` 未清理泄漏 | 突发流量混入少量长寿小对象钉死 `mspan` 造成**页级驻留碎片（`HeapInuse >> HeapAlloc`）** | Linux 默认 `ptmalloc2` 在 Tokio 跨线程释放下非堆顶空洞锁死 RSS（换 `jemalloc`/`mimalloc` 即解）；`Rc/Arc` 循环引用（用 `Weak` 或 `SlotMap`） |

### 4.3 各版本演进关键里程碑对比（GC 与内存碎片处理方案演进）

| 演进阶段 | Java（JDK 6/7 → JDK 25+） | Go（Go 1.0 → Go 1.25+） | Rust（Rust 1.0 → Edition 2024+） |
|---|---|---|---|
| **早期奠基期** | **JDK 6~7**：默认 Parallel（STW 稠密前缀滑动压缩）；低延迟用 **CMS（Mark-Sweep 空闲列表外部碎片严重）**；JDK 7 字符串常量池入堆减轻永久代碎片 | **Go 1.0~1.4**：全程 STW → 1.3 并发清扫 + **连续栈取代分段栈**消除栈碎片；1.4 实现 **100% 精确式 GC** 根除整数误判指针钉死内存页 | **Rust 1.0~1.27**：词法生命周期 RAII；1.12~1.13 引入 **MIR 将 Drop Flag 从结构体内剥离至栈帧** + `#[repr(Rust)]` 字段自动对齐重排；Linux/macOS **默认内置 `jemalloc`** |
| **架构转折期** | **JDK 8~10**：JDK 8 **Metaspace** 替代永久代（早期块分配器易出元空间碎片）；**JDK 9 G1 成默认**（Region 局部复制疏散）；**JDK 10 补齐 G1 并行 Full GC** 兜底大对象碎片 | **Go 1.5~1.11**：1.5 **并发三色标记** + `allocBits` 位图取代空闲链；**1.8 混合写屏障**免栈重扫进入亚毫秒；**1.11 64MB 稀疏 `heapArena`** 根治虚拟地址外部碎片 | **Rust 1.28~1.39（Edition 2018）**：1.28 开放 `#[global_allocator]`；**1.32 默认分配器从 `jemalloc` 切换为 OS `System`（Linux `ptmalloc2`）**，催生高并发服务手动换回 `jemalloc/mimalloc` 规范；**NLL** 减少冗余 `.clone()` 碎片；`Pin` + `async` 确立单一内联状态机与不可移动堆模型 |
| **成熟精细期** | **JDK 11~17**：11 实验引入 **ZGC 并发转移去碎片**；12~13 G1/ZGC 支持主动向 OS 归还空闲物理页；**14 彻底移除 CMS**；**16/17 ZGC `< 1ms` + 原地压缩**，且 **JEP 387 弹性元空间引入伙伴分配器（Buddy Allocator）**根治元空间碎片 | **Go 1.12~1.19**：**1.14 基数树页分配器**（P 本地 `pageCache` + 极速相邻页合并）与信号异步抢占；**1.16 Linux 默认 `MADV_DONTNEED`** 即时回落容器 RSS；1.18 平滑切片扩容；**1.19 `GOMEMLIMIT`** 联动 Scavenger 防容器 OOM | **Rust 1.40~1.69（Edition 2021）**：标准库 `HashMap` 换装连续紧凑 **SwissTable（`hashbrown`）** 消灭链式桶碎片；闭包**字段级精细捕获**使未用大字段提前 `drop`；编译器实现 `Future` 状态机跨 `.await` 槽位复用与深度 Niche 优化 |
| **现代前沿期** | **JDK 21~25+**：**JDK 21 引入分代 ZGC**（23 默认、24 移除单代）大幅降低内存冗余并保持零碎片；G1 支持 **512MB 超大 Region** 缓解 `Humongous` 碎片及 **22 Region Pinning**；**24/25 紧凑对象头（JEP 450/519，12~16B→8B）**从根源削减内部碎片 | **Go 1.20~1.25+**：1.21 **Linux 2MB 透明大页（THP）边界对齐**防大页内部膨胀碎片；**1.24 内置 SwissTable `map` 彻底消灭 `overflow bucket` 溢出桶碎片**，并新增 `weak.Pointer` 与 `runtime.AddCleanup`；1.25+ 推进页面感知小对象批量扫描 | **Rust 1.70~1.85+（Edition 2024）**：`OnceLock/LazyLock` 静态内联省去 `Box`；**Edition 2024** 原生 `async` 闭包、`RPIT use<..>` 与紧缩 `if let` `Drop` 作用域消除被迫堆包装与驻留；`bumpalo` 等局部 `Allocator` API 支持容器级请求 Arena 零外部碎片回收 |

### 4.4 核心工程折中与选型建议

- **Java（以空间与运行时屏障换取复杂业务生产力与动态紧缩吞吐）**：适合复杂领域建模（DDD）、强事务与大规模企业业务系统；大内存低延迟场景推荐直接启用 **JDK 21+ 分代 ZGC**（深入原理见 [Java 知识笔记 · 2.4~2.5 节](<01_Java/Java知识笔记合集（整理版）.md>)）。
- **Go（以编译期逃逸栈前置 + TCMalloc 分级分配换取极简并发与亚毫秒非移动 GC）**：适合云原生基础设施、API 网关与高并发 I/O 微服务；海量本地缓存建议采用 `[]byte` 无指针（`noscan`）结构配合 `sync.Pool` 与 `GOMEMLIMIT` 规避驻留碎片与辅助标记毛刺（深入原理见 [Go 知识笔记 · 第 12~13 章](<02_Go/Go知识笔记合集（整理版）.md>)）。
- **Rust（以编译期所有权约束换取零 GC 停顿、极低内存基线与极致确定性）**：适合高性能数据面代理、存储/数据库引擎、音视频与 AI 推理底座、WASM 及对尾延迟/容器成本极度敏感的核心热路径（深入原理见 [Rust 知识笔记 · 第 16~17 章](<03_Rust/Rust知识笔记合集（整理版）.md>)）。

## 五、索引与书单（00_索引）

- [用户操作手册](<00_索引/用户操作手册.md>) — 如何浏览仓库、阅读三种格式、按路径学习、导入百度脑图、运行示例项目与 FAQ。
- [知识库索引](<00_索引/知识库索引.md>) — 本仓库文件总览（含 `.docx` 版本）。
- [知识库清单.csv](<00_索引/知识库清单.csv>) — 逐文件全量清单。
- [书籍清单](<00_索引/书籍清单.md>) — 44 本经典书籍书单（PDF 不随仓库提供）。

## 推荐阅读顺序

- **系统复习**：先读对应方向的「知识笔记合集」→ 再看「面试题」检验 → 最后看「框架与实战指南」落地（Rust 可跑示例项目）。
- **面试突击**：直接看「面试题（精编版）」，遇到盲区回到「知识笔记合集」对应章节。
- **脑图速览**：Java 方向可先看 [百度脑图大纲](<01_Java/百度脑图/README.md>) 建立整体框架。

## 目录结构

```text
programming-knowledge-base/
├─ README.md
├─ 00_索引/            知识库索引.md/.docx · 知识库清单.csv · 书籍清单.md
├─ 01_Java/
│  ├─ README.md
│  ├─ Java知识笔记合集（整理版）.md/.docx
│  ├─ Java面试题（精编版）.md/.docx
│  └─ 百度脑图/          合集（一/二/三）.md/.docx + 合集.km + README.md
├─ 02_Go/
│  ├─ README.md
│  ├─ Go知识笔记合集（整理版）.md/.docx
│  ├─ Go面试题（精编版）.md/.docx
│  └─ Go常用框架与实战指南.md/.docx
└─ 03_Rust/
   ├─ README.md
   ├─ Rust知识笔记合集（整理版）.md/.docx
   ├─ Rust面试题（精编版）.md/.docx
   ├─ Rust常用框架与实战指南.md/.docx
   └─ 示例项目/axum-todo-api/   源码（Cargo 项目）
```

## 命名与格式约定

- 每个方向统一三类文档：`<方向>知识笔记合集（整理版）`、`<方向>面试题（精编版）`、`<方向>常用框架与实战指南`（Java 以「百度脑图大纲」替代框架指南）。
- 所有文档同时提供 `.md`（在线阅读）与 `.docx`（下载编辑）两种格式。
- 因 GitHub 单文件预览上限约 100 KB，过大的合集已按主题拆分（如百度脑图合集分为「一 / 二 / 三」册）。
- 已去除重复内容：百度脑图单张 `.md` 大纲全部合并进 3 册合集；21 个原始 `.km` 合并为单个 `百度脑图思维导图合集.km`。

## 免责声明

本仓库内容仅供个人学习与交流使用，书籍版权归原作者及出版社所有。整理内容为个人学习笔记，疏漏在所难免，欢迎指正。

---

_最后整理：2027-01-01_

---

<div align="center">
  <p>
    <a href="#readme-top">⬆️ 返回顶部</a> ·
    <a href="https://github.com/shuying-code/programming-knowledge-base/releases">Releases</a> ·
    <a href="https://github.com/shuying-code/programming-knowledge-base/issues">Issues</a> ·
    <a href="https://github.com/shuying-code">更多开源项目 (@shuying-code)</a>
  </p>
</div>
