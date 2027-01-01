<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

# Programmier-Wissensdatenbank (Java / Go / Rust)

> Eine persönliche, backend-orientierte Wissensdatenbank, gegliedert in drei Bereiche: **Java / Go / Rust**. Der Inhalt besteht überwiegend aus **Markdown-Dokumenten** (jeweils mit gleichnamigem Word `.docx`), dazu Baidu-Mindmaps und Beispielprojekte. Buch-PDFs werden aus Größen- und Urheberrechtsgründen nicht im Repository bereitgestellt (siehe [Bücherliste](<00_索引/书籍清单.md>)).
>
> Zusammenstellung: 2027-01-01

## Schnellnavigation

| Bereich | Notizen | Interview | Framework / Praxis |
|---|---|---|---|
| **Java** | [Wissensnotizen (überarbeitet)](<01_Java/Java知识笔记合集（整理版）.md>) | [Interviewfragen (Auswahl)](<01_Java/Java面试题（精编版）.md>) | [Baidu-Mindmap-Gliederung](<01_Java/百度脑图/README.md>) |
| **Go** | [Wissensnotizen (überarbeitet)](<02_Go/Go知识笔记合集（整理版）.md>) | [Interviewfragen (Auswahl)](<02_Go/Go面试题（精编版）.md>) | [Gängige Frameworks & Praxisleitfaden](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [Wissensnotizen (überarbeitet)](<03_Rust/Rust知识笔记合集（整理版）.md>) | [Interviewfragen (Auswahl)](<03_Rust/Rust面试题（精编版）.md>) | [Gängige Frameworks & Praxisleitfaden](<03_Rust/Rust常用框架与实战指南.md>) · [Beispielprojekt](<03_Rust/示例项目/axum-todo-api>) |

## 1. Java (01_Java)

- [Java-Wissensnotizen (überarbeitet)](<01_Java/Java知识笔记合集（整理版）.md>) — 14 Kapitel: Grundlagen & Collections, JVM, Nebenläufigkeit, Spring, MySQL, Redis, Netty, Computernetze, Linux, Design Patterns, Datenstrukturen & Algorithmen, verteilte Microservices.
- [Java-Interviewfragen (Auswahl)](<01_Java/Java面试题（精编版）.md>) — 12 Kapitel häufiger Fragen: Java-Grundlagen, JVM, Multithreading/Thread-Pools/Locks, MySQL, Redis, Spring, Spring Boot, RabbitMQ, DDD, Netty, Microservices & verteilte Systeme.
- [Baidu-Mindmaps](<01_Java/百度脑图/README.md>) — 21 Mindmaps zu 3 Gliederungsbänden zusammengeführt (mit `.docx`); 21 ursprüngliche `.km`-Dateien zu einer einzigen `百度脑图思维导图合集.km` zusammengeführt.

## 2. Go (02_Go)

- [Go-Wissensnotizen (überarbeitet)](<02_Go/Go知识笔记合集（整理版）.md>) — 17 Kapitel: Syntax, Slice, Map, Interfaces, Context, Channel, GMP-Scheduling, Locks & Synchronisation, Nebenläufigkeitskontrolle, Memory-Escape, GC, Framework-Ökosystem & Fehlersuche.
- [Go-Interviewfragen (Auswahl)](<02_Go/Go面试题（精编版）.md>) — 56 häufige Fragen & Antworten + 7 Codeaufgaben.
- [Gängige Go-Frameworks & Praxisleitfaden](<02_Go/Go常用框架与实战指南.md>) — net/http, Gin, Echo, GORM, go-zero, Konfiguration/Logging/DI, Tests & pprof, Nebenläufigkeitsmuster, Deployment.

## 3. Rust (03_Rust)

- [Rust-Wissensnotizen (überarbeitet)](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18 Kapitel: Toolchain, Ownership, Borrowing & Lifetimes, Typsystem, Trait, Smart Pointer, Nebenläufigkeit, Async, Module & Cargo, Unsafe & Makros.
- [Rust-Interviewfragen (Auswahl)](<03_Rust/Rust面试题（精编版）.md>) — 62 häufige Fragen & Antworten + 7 Codeaufgaben.
- [Gängige Rust-Frameworks & Praxisleitfaden](<03_Rust/Rust常用框架与实战指南.md>) — Tokio, Axum 0.8, Actix-web 4, sqlx, serde, tracing, tower-http, Schichtenarchitektur & Deployment.
- [Beispielprojekt axum-todo-api](<03_Rust/示例项目/axum-todo-api>) — minimale REST-API mit Axum 0.8 + Tokio (besteht `cargo check`).

## 4. Vergleich: Java vs Go vs Rust

### 4.1 Sprachmerkmale, Nebenläufigkeit & Ökosystem

| Dimension | Java (JDK 17 / 21+) | Go (Go 1.22+) | Rust (Edition 2021 / 2024) |
|---|---|---|---|
| **Einsatzgebiet** | Komplexe Unternehmenssysteme, verteilte Middleware & Big Data | Cloud-native Infrastruktur, hochparallele Microservices | Zero-Cost-Systemprogrammierung, Hochleistungs-Gateways & Storage-Engines |
| **Abstraktion & Typen** | Klassenvererbung + `interface`, Generics per **Type Erasure** | Komposition (Struct-Embedding) + implizite `interface`, Generics (1.18+) | `struct` + algebraische `enum` + `Trait`, **Monomorphisierung ohne Laufzeitkosten** |
| **Null & Fehlerbehandlung** | `null` + `try / catch / finally` Exceptions | `nil` + explizite `(val, err)`-Rückgaben + `panic / recover` | **Kein `null`**; `Option<T>` & `Result<T, E>` + `?` zur Compile-Zeit erzwungen |
| **Nebenläufigkeit** | OS-Threads + Pools + `JUC` + **Virtual Threads (JDK 21+)** | **GMP-Goroutinen (2KB dynamischer Stack)** + `channel` (CSP) | OS-Threads + **stackloses `async/await` (Tokio)**; **`Send / Sync` verhindert Data Races statisch** |

### 4.2 Garbage Collection & Strategien gegen Speicherfragmentierung

| Dimension | Java (Generational/Region Moving GC) | Go (Nicht-generationaler, nicht-kompaktierender GC) | Rust (Compile-Time Ownership + Opt-in-Primitive) |
|---|---|---|---|
| **Speicherfreigabe** | **Generationaler/Region Tracing-GC** (G1 / Generational ZGC) | **Escape-Analyse auf den Stack** + **nebenläufiger Tri-Color Mark-Sweep** | **Kein Tracing-GC**; **OBRA / RAII** webt `Drop` statisch im MIR ein (`Rc/Arc` & EBR bei Bedarf) |
| **Barrieren & STW** | `OopMap` + Card Table; **CMS Incremental / G1 SATB / ZGC Colored Pointers + Load Barrier** (`< 1ms` mit ZGC) | **Hybrid Write Barrier (Go 1.8+)** eliminiert Stack-Rescan (`< 0.5ms` STW; **Mark Assist** bei Lastspitzen) | MIR **Drop Elaboration** + **Drop Flags**; **`0 ms` STW, null Barrieren, keine Objekt-Header** |
| **Interne Fragmentierung** | 8-Byte-Alignment, ZGC-Seitengrößen (G1 `Humongous`-Verschnitt beachten) | **67 Size Classes** (`≤ 12.5%` Verschnitt) + **Tiny Allocator** (`< 16B` `noscan`) | **`#[repr(Rust)]` Feld-Neuanordnung** gegen Padding + **Niche-Optimierung** + flaches `Vec<T>` |
| **Externe Fragmentierung** | **[Kompaktierung beim GC]**: G1 **Evacuation-Kopieren**, ZGC **Forwarding Table + nebenläufige Relokation** für `TLAB`-Bump-Allocation | **[Größenisolierung bei Allokation]**: TCMalloc-artige `mspan`-Bitmaps + `scan/noscan`-Trennung + Radix-Tree-**Seitenverschmelzung** & `madvise` | **[3-Schichten-Abwehr ohne Verschieben]**: ① Kontinuierliche Wert-Arrays; ② **`jemalloc` / `mimalloc`** Paging & `madvise`; ③ **`Arena/Bump` (`bumpalo`)** & **`Slab/SlotMap`-Pools** |

### 4.3 Versionshistorie: Evolution von GC & Fragmentierungslösungen

| Phase | Java (JDK 6/7 → JDK 25+) | Go (Go 1.0 → Go 1.25+) | Rust (Rust 1.0 → Edition 2024+) |
|---|---|---|---|
| **Grundlagen** | **JDK 6–7**: Parallel STW-Kompaktierung; starke CMS-Freelist-Fragmentierung; String-Pool ab JDK 7 im Heap | **Go 1.0–1.4**: 1.3 nebenläufiger Sweep + **zusammenhängende Stacks**; 1.4 **100% exakter GC** | **Rust 1.0–1.27**: 1.12–1.13 **MIR verlagert Drop Flags auf den Stack** + Feld-Reordering; **`jemalloc` standardmäßig integriert** |
| **Wendepunkt** | **JDK 8–10**: 8 **Metaspace**; **9 G1 als Standard**; **10 G1 Parallel Full GC (JEP 307)** | **Go 1.5–1.11**: 1.5 **Tri-Color-GC** + Bitmap-`mspan`; **1.8 Hybrid Write Barrier** (`< 1ms`); **1.11 64MB Sparse `heapArena`** | **Rust 1.28–1.39 (Edition 2018)**: **1.32 Wechsel auf OS `System` (`ptmalloc2`)** → explizites `jemalloc/mimalloc` für Server; **NLL**; `Pin` + `async` |
| **Reifephase** | **JDK 11–17**: 11 **ZGC Relokation**; 14 **CMS entfernt**; **16/17 ZGC `< 1ms` + In-place-Kompaktierung** & **JEP 387 Elastic Metaspace (Buddy Allocator)** | **Go 1.12–1.19**: **1.14 Radix-Tree Page Allocator** + Preemption; **1.16 `MADV_DONTNEED`**; **1.19 `GOMEMLIMIT`** | **Rust 1.40–1.69 (Edition 2021)**: Flache **SwissTable (`hashbrown`)**; Disjoint Closure Capture; `Future`-Slot-Wiederverwendung |
| **Moderne Ära** | **JDK 21–25+**: **21 Generational ZGC** (23 Standard); G1 bis **512MB Regions** & **22 Region Pinning**; **24/25 Compact Object Headers (12–16B → 8B)** | **Go 1.20–1.25+**: 1.21 **2MB THP-Ausrichtung**; **1.24 SwissTable-`map` ohne Overflow-Buckets** + `weak.Pointer` / `AddCleanup` | **Rust 1.70–1.85+ (Edition 2024)**: `OnceLock/LazyLock`; **Edition 2024** `async`-Closures, `RPIT use<..>`, engere `Drop`-Scopes & Arena-Allokatoren |

## 5. Index & Bücherliste (00_索引)

- [Wissensdatenbank-Index](<00_索引/知识库索引.md>) — vollständige Übersicht der Repository-Dateien (inkl. `.docx`-Versionen).
- [Wissensdatenbank-Inventar.csv](<00_索引/知识库清单.csv>) — vollständige dateiweise Inventarliste.
- [Bücherliste](<00_索引/书籍清单.md>) — Liste von 44 klassischen Büchern (PDFs nicht enthalten).

## Empfohlene Lesereihenfolge

- **Systematische Wiederholung**: zuerst die „Wissensnotizen" des jeweiligen Bereichs lesen → dann mit „Interviewfragen" prüfen → zuletzt den „Framework-Leitfaden" in die Praxis umsetzen (bei Rust kann das Beispielprojekt ausgeführt werden).
- **Interview-Vorbereitung**: direkt die „Interviewfragen (Auswahl)" lesen; bei Lücken zum entsprechenden Kapitel der „Wissensnotizen" zurückkehren.
- **Mindmap-Überblick**: für Java zuerst mit der [Baidu-Mindmap-Gliederung](<01_Java/百度脑图/README.md>) das Gesamtbild aufbauen.

## Repository-Struktur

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
   └─ 示例项目/axum-todo-api/   Quellcode (Cargo-Projekt)
```

## Namens- und Formatkonventionen

- Jeder Bereich folgt drei Dokumenttypen: `<Bereich> Wissensnotizen (überarbeitet)`, `<Bereich> Interviewfragen (Auswahl)`, `<Bereich> Gängige Frameworks & Praxisleitfaden` (Java verwendet eine „Baidu-Mindmap-Gliederung" statt des Framework-Leitfadens).
- Jedes Dokument wird in `.md` (Online-Lesen) und `.docx` (Herunterladen & Bearbeiten) bereitgestellt.
- Da die Vorschau einzelner Dateien bei GitHub auf etwa 100 KB begrenzt ist, werden zu große Sammlungen thematisch aufgeteilt (z. B. wird die Baidu-Mindmap-Sammlung in die Bände 1/2/3 aufgeteilt).
- Duplizierter Inhalt wurde entfernt: alle einzelnen `.md`-Gliederungen der Baidu-Mindmaps wurden in die 3 Bände zusammengeführt; die 21 ursprünglichen `.km`-Dateien wurden zu einer einzigen `百度脑图思维导图合集.km` zusammengeführt.

## Haftungsausschluss

Der Inhalt dieses Repositories dient ausschließlich dem persönlichen Lernen und Austausch; die Urheberrechte der Bücher liegen bei den jeweiligen Autoren und Verlagen. Die zusammengestellten Inhalte sind persönliche Lernnotizen und enthalten zwangsläufig Lücken — Korrekturen sind willkommen.

---

_Letzte Aktualisierung: 2027-01-01_
