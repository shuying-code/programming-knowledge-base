<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

# 程式設計知識庫（Java / Go / Rust）

> 面向後端開發的個人知識庫，依 **Java / Go / Rust** 三大方向整理。內容以 **Markdown 文件**為主（每份附同名 Word `.docx`），並包含百度腦圖思維導圖與範例專案；書籍 PDF 因體積與版權原因不隨倉庫提供（見 [書籍清單](<00_索引/书籍清单.md>)）。
>
> 整理日期：2027-01-01

## 快速導覽

| 方向 | 筆記 | 面試 | 框架 / 實戰 |
|---|---|---|---|
| **Java** | [知識筆記合集（整理版）](<01_Java/Java知识笔记合集（整理版）.md>) | [面試題（精編版）](<01_Java/Java面试题（精编版）.md>) | [百度腦圖大綱](<01_Java/百度脑图/README.md>) |
| **Go** | [知識筆記合集（整理版）](<02_Go/Go知识笔记合集（整理版）.md>) | [面試題（精編版）](<02_Go/Go面试题（精编版）.md>) | [常用框架與實戰指南](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [知識筆記合集（整理版）](<03_Rust/Rust知识笔记合集（整理版）.md>) | [面試題（精編版）](<03_Rust/Rust面试题（精编版）.md>) | [常用框架與實戰指南](<03_Rust/Rust常用框架与实战指南.md>) · [範例專案](<03_Rust/示例项目/axum-todo-api>) |

## 一、Java（01_Java）

- [Java 知識筆記合集（整理版）](<01_Java/Java知识笔记合集（整理版）.md>) — 14 章：基礎與集合、JVM（含 GC 底層原理與記憶體碎片治理）、並發程式設計、Spring、MySQL、Redis、Netty、電腦網路、Linux、設計模式、資料結構與演算法、分散式微服務。
- [Java 面試題（精編版）](<01_Java/Java面试题（精编版）.md>) — 12 章高頻面試題：Java 基礎、JVM、多執行緒/執行緒池/鎖、MySQL、Redis、Spring、Spring Boot、RabbitMQ、DDD、Netty、微服務與分散式。
- [百度腦圖 · 思維導圖](<01_Java/百度脑图/README.md>) — 21 張腦圖，合併為 3 冊大綱（含 `.docx`）；21 個原始 `.km` 合併為單一 `百度脑图思维导图合集.km`。

## 二、Go（02_Go）

- [Go 知識筆記合集（整理版）](<02_Go/Go知识笔记合集（整理版）.md>) — 17 章：語法、Slice、Map、介面、Context、Channel、GMP 排程、鎖與同步、並發控制、記憶體配置/碎片治理與逃逸分析、GC 底層原理、框架生態與排查。
- [Go 面試題（精編版）](<02_Go/Go面试题（精编版）.md>) — 56 道高頻問答 + 7 道程式題。
- [Go 常用框架與實戰指南](<02_Go/Go常用框架与实战指南.md>) — net/http、Gin、Echo、GORM、go-zero、設定/日誌/DI、測試與 pprof、並發模式、部署。

## 三、Rust（03_Rust）

- [Rust 知識筆記合集（整理版）](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18 章：工具鏈、所有權、借用與生命週期、型別系統、Trait、智慧指標、並發、非同步、模組與 Cargo、Unsafe 與巨集、無 GC 記憶體回收與碎片治理、與 Java/Go 全景對比。
- [Rust 面試題（精編版）](<03_Rust/Rust面试题（精编版）.md>) — 62 道高頻問答 + 7 道程式題。
- [Rust 常用框架與實戰指南](<03_Rust/Rust常用框架与实战指南.md>) — Tokio、Axum 0.8、Actix-web 4、sqlx、serde、tracing、tower-http、分層與部署。
- [axum-todo-api 範例專案](<03_Rust/示例项目/axum-todo-api>) — Axum 0.8 + Tokio 最小 REST API（已通過 `cargo check`）。

## 四、Java vs Go vs Rust 橫向對比

### 4.1 語言特性、並發模型與工程生態對比

| 維度 | Java（JDK 17 / 21+） | Go（Go 1.22+） | Rust（Edition 2021 / 2024） |
|---|---|---|---|
| **核心定位** | 大型複雜業務系統、企業級中介軟體與大數據生態底座 | 雲原生基礎設施、高並發網路微服務與快速交付 | 零成本抽象系統開發、高效能閘道器/儲存引擎與記憶體安全基建 |
| **抽象與多型** | 類別單繼承 + `interface`；泛型基於**型別擦除** | 無繼承，**結構體組合（匿名嵌入）+ 隱式 `interface`**；泛型（1.18+） | 無類別繼承，**`struct` + 代數資料型別 `enum` + `Trait`**；泛型**編譯期單態化（零執行期開銷）** |
| **空值與錯誤處理** | `null`（需防 NPE）+ `try / catch / finally` 例外體系 | `nil` + 顯式多回傳值 `(val, err)` + `panic / recover` | **無 `null`**，編譯期強制窮盡處理 `Option<T>` 與 `Result<T, E>` + `?` 傳播 |
| **並發與非同步** | 核心執行緒 + 執行緒池 + `JUC` 鎖 + **虛擬執行緒（JDK 21+）** | 原生 **GMP 使用者態協程（`goroutine`，2KB 動態連續堆疊）** + `channel`（CSP） | OS 執行緒 + **無堆疊非同步協程（`async/await` + Tokio）**，**`Send / Sync` 編譯期攔截資料競爭** |
| **編譯產物與部署** | JVM 位元組碼（JIT 熱點優化峰值高，映像檔較大；可選 GraalVM Native） | 編譯極快，單一靜態原生二進位檔，毫秒級冷啟動 | LLVM 深度優化原生二進位檔，零執行期依賴、記憶體基線最低（編譯較慢） |
| **主流後端生態** | Spring Boot / Spring Cloud / Netty / MyBatis / Dubbo | Gin / go-zero / Hertz / Kitex / GORM | Tokio / Axum / Actix-web / Tonic / sqlx / Serde |

### 4.2 垃圾回收（記憶體回收）與記憶體碎片治理思路對比

| 核心維度 | Java（分代/分區 + 移動壓縮 GC） | Go（非分代 + 非移動並發 GC） | Rust（編譯期靜態所有權 + 按需原語） |
|---|---|---|---|
| **核心回收範式** | 執行期**分代/Region 追蹤式 GC**（G1 / 分代 ZGC） | 編譯期**逃逸分析堆疊前置** + 執行期**並發三色標記-清掃** | **無執行期追蹤 GC**；編譯期 **OBRA / RAII** 靜態織入 `Drop`；共享/無鎖按需用 `Rc/Arc`、EBR |
| **標記與屏障機制** | `OopMap` 精確識針 + 卡表/RSet；防漏標靠 **CMS 增量更新 / G1 SATB / ZGC 著色指標 + 讀屏障自癒** | 非 GC 期寫屏障關閉；標記期開啟 **Go 1.8+ 混合寫屏障**，消除堆疊重掃 STW | 編譯期 MIR **解構展開（Drop Elaboration）** + 條件移動 **Drop Flag** 即時釋放；**零讀寫屏障、零物件標頭** |
| **STW 停頓與尾延遲** | G1 約 `10~200ms`；**分代 ZGC `< 1ms`**（與堆積大小無關） | STW **`< 0.5ms`**（高配置觸發 **Mark Assist** 會有協程級延遲毛刺） | **`0 ms`（無全域 STW 與背景掃描）**，尾延遲最平穩可預測 |
| **執行期能否移動物件** | **能**（GC 安全搬移存活物件並修正/自癒指標） | **不能**（堆積物件不移動，僅 `goroutine` 堆疊擴容時搬移） | **絕對不能**（存在原生引用 `&T`、裸指標與 `Pin<P>` 位址固定契約） |
| **內部碎片控制** | 64 位元預設 8B 對齊；ZGC 三級動態頁；需注意 G1 `Humongous` 尾塊浪費 | **67 級 Size Class** 控制取整浪費 `≤ 12.5%` + **Tiny Allocator** 微物件拼裝 | **`#[repr(Rust)]` 欄位自動重排**消除 Padding + **Niche 空指標優化** + `Vec<T>` 無標頭連續內聯 |
| **外部碎片治理思路** | **【回收期主動搬移緊縮】**：新生代複製、G1 Region **複製疏散**、ZGC **轉發表 + 讀屏障並發轉移**，支撐 `TLAB + 指標碰撞` | **【配置期 TCMalloc 規格隔離】**：同規格 `mspan` 等大位圖槽重用 + `scan/noscan` 隔離 + 全空頁基數樹**物理頁合併**與 `madvise` 歸還 OS | **【不可移動下的三層防線】**：① 扁平連續值陣列；② 替換 **`jemalloc` / `mimalloc`** 分頁歸還；③ **`Arena/Bump`（`bumpalo`）整塊重置**與 **`Slab/SlotMap` 槽池重用** |

### 4.3 各版本演進關鍵里程碑對比（GC 與記憶體碎片處理方案）

| 演進階段 | Java（JDK 6/7 → JDK 25+） | Go（Go 1.0 → Go 1.25+） | Rust（Rust 1.0 → Edition 2024+） |
|---|---|---|---|
| **早期奠基期** | **JDK 6~7**：預設 Parallel 滑動壓縮；**CMS 空閒串列外部碎片嚴重**；JDK 7 字串常數池入堆積 | **Go 1.0~1.4**：1.3 並發清掃 + **連續堆疊取代分段堆疊**；1.4 **全精確式 GC** 根除整數誤判指標駐留 | **Rust 1.0~1.27**：1.12~1.13 **MIR 將 Drop Flag 移至堆疊幀** + 欄位自動重排；Linux/macOS **預設內建 `jemalloc`** |
| **架構轉折期** | **JDK 8~10**：JDK 8 **Metaspace**（早期易出元空間碎片）；**JDK 9 G1 成預設**；**JDK 10 G1 並行 Full GC** | **Go 1.5~1.11**：1.5 **並發三色標記** + 位圖槽；**1.8 混合寫屏障**進入亞毫秒；**1.11 64MB 稀疏 `heapArena`** 根治虛擬位址碎片 | **Rust 1.28~1.39（Edition 2018）**：**1.32 預設配置器切為 OS `System`（`ptmalloc2`）**，高並發需手動換回 `jemalloc/mimalloc`；**NLL** 減少 `.clone()` 碎片；`Pin` + `async` 單一內聯狀態機 |
| **成熟精細期** | **JDK 11~17**：11 引入 **ZGC 並發轉移去碎片**；12~13 支援歸還實體頁；**14 移除 CMS**；**16/17 ZGC `< 1ms` + 原地壓縮 + JEP 387 夥伴配置器根治元空間碎片** | **Go 1.12~1.19**：**1.14 基數樹頁配置器**加速頁合併 + 訊號非同步搶佔；**1.16 `MADV_DONTNEED`** 即時降 RSS；**1.19 `GOMEMLIMIT`** 防容器 OOM | **Rust 1.40~1.69（Edition 2021）**：`HashMap` 換裝連續 **SwissTable** 消滅桶碎片；閉包欄位級精細捕獲提前 `drop`；`Future` 跨 `.await` 槽位重用 |
| **現代前沿期** | **JDK 21~25+**：**21 分代 ZGC**（23 預設、24 移除單代）；G1 支援 **512MB Region** 與 **22 Region Pinning**；**24/25 緊湊物件標頭（12~16B→8B）**大幅削減內部碎片 | **Go 1.20~1.25+**：1.21 **2MB 透明大頁 THP 對齊**防大頁內部碎片；**1.24 內建 SwissTable `map` 消滅溢出桶碎片** + `weak.Pointer` / `AddCleanup`；1.25+ 頁面局部性掃描 | **Rust 1.70~1.85+（Edition 2024）**：`OnceLock/LazyLock` 內聯；**Edition 2024** 原生 `async` 閉包、`RPIT use<..>` 與緊縮 `if let` `Drop` 作用域；`bumpalo` 局部 `Allocator` 零碎片回收 |

### 4.4 核心工程折衷與選型建議

- **Java**：以空間與執行期屏障換取最高複雜業務生產力與動態緊縮高吞吐，大堆積低延遲推薦 **JDK 21+ 分代 ZGC**（詳見 [Java 知識筆記](<01_Java/Java知识笔记合集（整理版）.md>)）。
- **Go**：以編譯期逃逸堆疊前置 + TCMalloc 分級配置換取極簡並發與亞毫秒非移動 GC，大容量快取建議用 `[]byte` `noscan` 結構配合 `sync.Pool` 與 `GOMEMLIMIT`（詳見 [Go 知識筆記](<02_Go/Go知识笔记合集（整理版）.md>)）。
- **Rust**：以編譯期所有權約束換取零 GC 停頓、極低記憶體基線與極致確定性效能，適合資料面閘道器、儲存核心與延遲敏感熱路徑（詳見 [Rust 知識筆記](<03_Rust/Rust知识笔记合集（整理版）.md>)）。

## 五、索引與書單（00_索引）

- [知識庫索引](<00_索引/知识库索引.md>) — 本倉庫檔案總覽（含 `.docx` 版本）。
- [知識庫清單.csv](<00_索引/知识库清单.csv>) — 逐檔案全量清單。
- [書籍清單](<00_索引/书籍清单.md>) — 44 本經典書籍書單（PDF 不隨倉庫提供）。

## 建議閱讀順序

- **系統複習**：先讀對應方向的「知識筆記合集」→ 再看「面試題」檢驗 → 最後看「框架與實戰指南」落地（Rust 可跑範例專案）。
- **面試衝刺**：直接看「面試題（精編版）」，遇到盲區回到「知識筆記合集」對應章節。
- **腦圖速覽**：Java 方向可先看 [百度腦圖大綱](<01_Java/百度脑图/README.md>) 建立整體框架。

## 目錄結構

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
   └─ 示例项目/axum-todo-api/   原始碼（Cargo 專案）
```

## 命名與格式慣例

- 每個方向統一三類文件：`<方向>知識筆記合集（整理版）`、`<方向>面試題（精編版）`、`<方向>常用框架與實戰指南`（Java 以「百度腦圖大綱」替代框架指南）。
- 所有文件同時提供 `.md`（線上閱讀）與 `.docx`（下載編輯）兩種格式。
- 因 GitHub 單檔預覽上限約 100 KB，過大的合集已按主題拆分（如百度腦圖合集分為「一 / 二 / 三」冊）。
- 已去除重複內容：百度腦圖單張 `.md` 大綱全部合併進 3 冊合集；21 個原始 `.km` 合併為單一 `百度脑图思维导图合集.km`。

## 免責聲明

本倉庫內容僅供個人學習與交流使用，書籍版權歸原作者及出版社所有。整理內容為個人學習筆記，疏漏在所難免，歡迎指正。

---

_最後整理：2027-01-01_
