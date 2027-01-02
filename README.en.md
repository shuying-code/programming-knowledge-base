<a id="readme-top"></a>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img alt="Programming Knowledge Base" src="assets/banner-dark.svg" width="100%" />
  </picture>
</div>
<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

# Programming Knowledge Base (Java / Go / Rust)

> A personal, backend-oriented knowledge base organized around three tracks: **Java / Go / Rust**. The content is mainly **Markdown documents** (each with a matching Word `.docx`), plus Baidu mind maps and sample projects. Book PDFs are not included in the repository for size and copyright reasons (see the [Book List](<00_索引/书籍清单.md>)).
>
> Compiled on: 2027-01-01

## Quick Navigation

| Track | Notes | Interview | Framework / Practice |
|---|---|---|---|
| **Java** | [Knowledge Notes (curated)](<01_Java/Java知识笔记合集（整理版）.md>) | [Interview Questions (curated)](<01_Java/Java面试题（精编版）.md>) | [Baidu mind-map outline](<01_Java/百度脑图/README.md>) |
| **Go** | [Knowledge Notes (curated)](<02_Go/Go知识笔记合集（整理版）.md>) | [Interview Questions (curated)](<02_Go/Go面试题（精编版）.md>) | [Common Frameworks & Practice Guide](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [Knowledge Notes (curated)](<03_Rust/Rust知识笔记合集（整理版）.md>) | [Interview Questions (curated)](<03_Rust/Rust面试题（精编版）.md>) | [Common Frameworks & Practice Guide](<03_Rust/Rust常用框架与实战指南.md>) · [Sample project](<03_Rust/示例项目/axum-todo-api>) |

## 1. Java (01_Java)

- [Java Knowledge Notes (curated)](<01_Java/Java知识笔记合集（整理版）.md>) — 14 chapters: basics & collections, JVM (incl. deep GC internals & memory fragmentation), concurrency, Spring, MySQL, Redis, Netty, computer networks, Linux, design patterns, data structures & algorithms, distributed microservices.
- [Java Interview Questions (curated)](<01_Java/Java面试题（精编版）.md>) — 12 chapters of high-frequency questions: Java basics, JVM, multithreading/thread pools/locks, MySQL, Redis, Spring, Spring Boot, RabbitMQ, DDD, Netty, microservices & distributed systems.
- [Baidu Mind Maps](<01_Java/百度脑图/README.md>) — 21 mind maps merged into 3 volumes of outlines (with `.docx`); 21 raw `.km` files merged into a single `百度脑图思维导图合集.km`.

## 2. Go (02_Go)

- [Go Knowledge Notes (curated)](<02_Go/Go知识笔记合集（整理版）.md>) — 17 chapters: syntax, Slice, Map, interface, Context, Channel, GMP scheduling, locks & synchronization, concurrency control, memory allocator/fragmentation & escape analysis, GC internals, framework ecosystem & troubleshooting.
- [Go Interview Questions (curated)](<02_Go/Go面试题（精编版）.md>) — 56 high-frequency Q&A + 7 coding problems.
- [Go Common Frameworks & Practice Guide](<02_Go/Go常用框架与实战指南.md>) — net/http, Gin, Echo, GORM, go-zero, config/logging/DI, testing & pprof, concurrency patterns, deployment.

## 3. Rust (03_Rust)

- [Rust Knowledge Notes (curated)](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18 chapters: toolchain, ownership, borrowing & lifetimes, type system, Trait, smart pointers, concurrency, async, modules & Cargo, Unsafe & macros, GC-free memory reclamation & fragmentation mitigation, Java/Go/Rust comparison.
- [Rust Interview Questions (curated)](<03_Rust/Rust面试题（精编版）.md>) — 62 high-frequency Q&A + 7 coding problems.
- [Rust Common Frameworks & Practice Guide](<03_Rust/Rust常用框架与实战指南.md>) — Tokio, Axum 0.8, Actix-web 4, sqlx, serde, tracing, tower-http, layering & deployment.
- [axum-todo-api sample project](<03_Rust/示例项目/axum-todo-api>) — a minimal Axum 0.8 + Tokio REST API (passes `cargo check`).

## 4. Java vs Go vs Rust Comparison

### 4.1 Language Features, Concurrency & Ecosystem

| Dimension | Java (JDK 17 / 21+) | Go (Go 1.22+) | Rust (Edition 2021 / 2024) |
|---|---|---|---|
| **Primary Sweet Spot** | Complex enterprise business domains, distributed middleware & big-data platforms | Cloud-native infrastructure, high-concurrency network microservices & fast delivery | Zero-cost systems programming, high-performance gateways/storage engines & safety-critical infra |
| **Abstraction & Polymorphism** | Class inheritance + `interface`; generics via **type erasure** | Composition (struct embedding) + implicit `interface` (duck typing); generics (1.18+) | `struct` + algebraic `enum` + `Trait`; **compile-time monomorphized generics (zero runtime cost)** |
| **Nulls & Error Handling** | `null` (NPE risk) + `try / catch / finally` exceptions | `nil` + explicit `(val, err)` returns + `panic / recover` | **No `null`**; compile-time exhaustive `Option<T>` & `Result<T, E>` + `?` propagation |
| **Concurrency Model** | OS threads + thread pools + `JUC` locks + **Virtual Threads (JDK 21+)** | **GMP user-space goroutines (2KB growable stacks)** + `channel` (CSP) | OS threads + **stackless `async/await` (Tokio)**; **`Send / Sync` prevent data races at compile time** |
| **Build Artifact & Startup** | JVM bytecode (high peak JIT throughput, larger footprint; optional GraalVM Native) | Fast builds, single static native binary, millisecond startup | LLVM-optimized native binary, zero runtime, minimal memory baseline (slower compile times) |
| **Backend Ecosystem** | Spring Boot / Spring Cloud / Netty / MyBatis | Gin / go-zero / Hertz / Kitex / GORM | Tokio / Axum / Actix-web / Tonic / sqlx / Serde |

### 4.2 Garbage Collection (Memory Reclamation) & Memory Fragmentation Principles

| Core Dimension | Java (Generational/Region Moving GC) | Go (Non-Generational, Non-Moving Concurrent GC) | Rust (Compile-Time Ownership + Opt-In Primitives) |
|---|---|---|---|
| **Reclamation Paradigm** | Runtime **generational/region tracing GC** (G1 / Generational ZGC) | Compile-time **escape analysis to stack** + runtime **concurrent tri-color mark-sweep** | **No runtime tracing GC**; compile-time **OBRA / RAII** statically weaves `Drop` (`Rc/Arc` & EBR opt-in) |
| **Barriers & Accuracy** | `OopMap` exact roots + Card Table/RSet; **CMS Incremental Update / G1 SATB / ZGC Colored Pointers + Load Barrier self-healing** | Write barrier off outside GC; **Go 1.8+ Hybrid Write Barrier** eliminates stack re-scan STW | MIR **Drop Elaboration** + stack **Drop Flags** for conditional moves; **zero read/write barriers, zero object headers** |
| **STW & Tail Latency** | G1 `~10–200ms`; **Generational ZGC `< 1ms`** (heap-size independent) | STW **`< 0.5ms`** (high allocation rate triggers **Mark Assist** backpressure spikes) | **`0 ms` (no global STW or background sweeps)**; most deterministic P999 latency |
| **Can Runtime Move Heap Objects?** | **Yes** (GC safely relocates live objects and updates/self-heals references) | **No** (heap objects stay pinned in place; only goroutine stacks copy on growth) | **Never** (native references `&T`, raw pointers & `Pin<P>` require stable addresses) |
| **Internal Fragmentation Control** | 8-byte object alignment; ZGC multi-size pages; watch G1 `Humongous` tail waste | **67 Size Classes** cap rounding waste at `≤ 12.5%` + **Tiny Allocator** (`< 16B` `noscan` packing) | **`#[repr(Rust)]` automatic field reordering** eliminates padding + **Niche optimization** + headerless inline `Vec<T>` |
| **External Fragmentation Strategy** | **[GC-Time Compaction]**: Young copying, G1 region **Evacuation**, and ZGC **Forwarding Table + Load Barrier Concurrent Relocation** preserve `TLAB` bump allocation | **[Allocation-Time Size Isolation]**: TCMalloc-style `mcache → mcentral → mheap` equal-slot `mspan` bitmaps + `scan/noscan` split + radix-tree **page coalescing** & `madvise` | **[3-Layer Non-Moving Defense]**: ① Flat contiguous value arrays; ② **`jemalloc` / `mimalloc`** paged size-classes, sharded free-lists & `madvise`; ③ **`Arena/Bump` (`bumpalo`) bulk reset** & **`Slab/SlotMap` pools** |
| **Residual Pitfalls** | G1 contiguous `Humongous` region exhaustion causing Full GC; unremoved `ThreadLocal` | **Page retention fragmentation** (`HeapInuse >> HeapAlloc`) when few long-lived objects pin many `mspan`s | Linux `glibc ptmalloc2` holding RSS under Tokio cross-thread drops (solved via `jemalloc`/`mimalloc`); `Rc/Arc` cycles (`Weak`/`SlotMap`) |

### 4.3 Version-by-Version Evolution of GC & Fragmentation Handling

| Era | Java (JDK 6/7 → JDK 25+) | Go (Go 1.0 → Go 1.25+) | Rust (Rust 1.0 → Edition 2024+) |
|---|---|---|---|
| **Foundational Era** | **JDK 6–7**: Default Parallel (STW dense-prefix compaction); **CMS suffered severe free-list external fragmentation**; JDK 7 moved String Pool to heap | **Go 1.0–1.4**: STW mark-sweep → 1.3 concurrent sweep + **contiguous stacks replacing segmented stacks**; 1.4 **100% Exact GC** eliminated false-pointer page retention | **Rust 1.0–1.27**: Lexical lifetimes; 1.12–1.13 **MIR moved Drop Flags out of structs onto the stack** + `#[repr(Rust)]` field reordering; **bundled `jemalloc` by default** on Linux/macOS |
| **Architectural Pivot** | **JDK 8–10**: JDK 8 **Metaspace** (prone to chunk fragmentation under dynamic classloaders); **JDK 9 G1 default** (Region evacuation); **JDK 10 G1 Parallel Full GC (JEP 307)** | **Go 1.5–1.11**: 1.5 **concurrent tri-color GC** + bitmap `mspan`s; **1.8 Hybrid Write Barrier** (`< 1ms` STW); **1.11 sparse 64MB `heapArena`s** fixed virtual-address fragmentation | **Rust 1.28–1.39 (Edition 2018)**: 1.28 stabilized `#[global_allocator]`; **1.32 switched default allocator from `jemalloc` to OS `System` (`ptmalloc2`)**, making explicit `jemalloc/mimalloc` standard for servers; **NLL** cut defensive `.clone()` churn; `Pin` + `async` inline state machines |
| **Maturity & Precision** | **JDK 11–17**: 11 introduced **ZGC concurrent relocation**; 12–13 G1/ZGC memory uncommit to OS; **14 removed CMS**; **16/17 ZGC `< 1ms` + in-place compaction** & **JEP 387 Elastic Metaspace Buddy Allocator** curing Metaspace fragmentation | **Go 1.12–1.19**: **1.14 Radix-Tree Page Allocator** (lock-free `pageCache` + fast page coalescing) & signal preemption; **1.16 Linux `MADV_DONTNEED`**; **1.19 `GOMEMLIMIT`** + proactive Scavenger | **Rust 1.40–1.69 (Edition 2021)**: `HashMap` adopted flat **SwissTable (`hashbrown`)**; **disjoint closure capture** drops unused large fields earlier; `Future` cross-`.await` slot reuse & deep Niche optimizations |
| **Modern Frontier** | **JDK 21–25+**: **21 Generational ZGC** (default in 23, single-gen removed in 24); G1 **up to 512MB Regions** & **22 Region Pinning (JEP 423)**; **24/25 Compact Object Headers (JEP 450/519: 12–16B → 8B)** slashing internal fragmentation | **Go 1.20–1.25+**: 1.21 **2MB THP hugepage-aligned scavenging**; **1.24 built-in SwissTable `map` eliminating overflow-bucket fragmentation** + `weak.Pointer` & `runtime.AddCleanup`; 1.25+ page-aware small-object scanning | **Rust 1.70–1.85+ (Edition 2024)**: `OnceLock/LazyLock` inline storage; **Edition 2024** native `async` closures, `RPIT use<..>` & tighter `if let` `Drop` scopes; local `Allocator` API (`bumpalo` arena-backed containers) |

### 4.4 Core Engineering Trade-offs

- **Java**: Trades memory headroom and runtime barriers for maximum complex-domain productivity and high throughput via moving compaction — enable **Generational ZGC (JDK 21+)** for ultra-low latency (see [Java Notes](<01_Java/Java知识笔记合集（整理版）.md>)).
- **Go**: Trades moving compaction for stack-first escape analysis + TCMalloc size-class allocation and sub-millisecond concurrent GC — use pointer-free `[]byte` (`noscan`) caches, `sync.Pool`, and `GOMEMLIMIT` in production (see [Go Notes](<02_Go/Go知识笔记合集（整理版）.md>)).
- **Rust**: Trades compile-time ownership/lifetime discipline for zero GC pauses, minimal memory footprint, and predictable performance — ideal for data-plane proxies, storage engines, and latency-critical hot paths (see [Rust Notes](<03_Rust/Rust知识笔记合集（整理版）.md>)).

## 5. Index & Book List (00_索引)

- [User Manual](<00_索引/用户操作手册.md>) — how to browse the repo, read the three formats, follow a learning path, import Baidu mind maps, run the sample project, and FAQ.
- [Knowledge Base Index](<00_索引/知识库索引.md>) — full overview of repository files (including `.docx` versions).
- [Knowledge Base Inventory.csv](<00_索引/知识库清单.csv>) — a per-file complete inventory.
- [Book List](<00_索引/书籍清单.md>) — a reading list of 44 classic books (PDFs not included).

## Recommended Reading Order

- **Systematic review**: read the corresponding track's "Knowledge Notes" first → then "Interview Questions" to check yourself → finally the "Frameworks & Practice Guide" to put it into practice (Rust users can run the sample project).
- **Interview sprint**: go straight to "Interview Questions (curated)"; when you hit a gap, return to the matching chapter in "Knowledge Notes".
- **Mind-map overview**: for Java, start with the [Baidu mind-map outline](<01_Java/百度脑图/README.md>) to build the big picture.

## Repository Structure

```text
programming-knowledge-base/
├─ README.md
├─ 00_索引/            knowledgebase index.md/.docx · inventory.csv · book list.md
├─ 01_Java/
│  ├─ README.md
│  ├─ Java知识笔记合集（整理版）.md/.docx
│  ├─ Java面试题（精编版）.md/.docx
│  └─ 百度脑图/          volumes (1/2/3).md/.docx + collection.km + README.md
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
   └─ 示例项目/axum-todo-api/   source (Cargo project)
```

## Naming & Format Conventions

- Each track follows three document types: `<track> Knowledge Notes (curated)`, `<track> Interview Questions (curated)`, `<track> Common Frameworks & Practice Guide` (Java uses a "Baidu mind-map outline" instead of a framework guide).
- Every document is provided in both `.md` (online reading) and `.docx` (download & edit).
- Because GitHub's single-file preview limit is about 100 KB, oversized collections are split by topic (e.g., the Baidu mind-map collection is split into volumes 1/2/3).
- Duplicate content has been removed: all individual Baidu mind-map `.md` outlines were merged into the 3 volumes; the 21 raw `.km` files were merged into a single `百度脑图思维导图合集.km`.

## Disclaimer

This repository is for personal study and exchange only; book copyrights belong to the original authors and publishers. The curated content is personal study notes and inevitably has omissions — corrections are welcome.

---

_Last updated: 2027-01-01_

---

<div align="center">
  <p>
    <a href="#readme-top">⬆️ Back to Top</a> ·
    <a href="https://github.com/shuying-code/programming-knowledge-base/releases">Releases</a> ·
    <a href="https://github.com/shuying-code/programming-knowledge-base/issues">Issues</a> ·
    <a href="https://github.com/shuying-code">More by @shuying-code</a>
  </p>
</div>
