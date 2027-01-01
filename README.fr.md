<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

# Base de connaissances en programmation (Java / Go / Rust)

> Une base de connaissances personnelle orientée backend, organisée en trois axes : **Java / Go / Rust**. Le contenu est principalement constitué de **documents Markdown** (chacun accompagné d'un `.docx` Word du même nom), ainsi que de cartes mentales Baidu et de projets d'exemple. Les PDF de livres ne sont pas inclus dans le dépôt pour des raisons de taille et de droits d'auteur (voir la [Liste des livres](<00_索引/书籍清单.md>)).
>
> Date de compilation : 2027-01-01

## Navigation rapide

| Axe | Notes | Entretien | Framework / Pratique |
|---|---|---|---|
| **Java** | [Notes de connaissance (organisées)](<01_Java/Java知识笔记合集（整理版）.md>) | [Questions d'entretien (sélection)](<01_Java/Java面试题（精编版）.md>) | [Plan des cartes mentales Baidu](<01_Java/百度脑图/README.md>) |
| **Go** | [Notes de connaissance (organisées)](<02_Go/Go知识笔记合集（整理版）.md>) | [Questions d'entretien (sélection)](<02_Go/Go面试题（精编版）.md>) | [Frameworks courants et guide pratique](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [Notes de connaissance (organisées)](<03_Rust/Rust知识笔记合集（整理版）.md>) | [Questions d'entretien (sélection)](<03_Rust/Rust面试题（精编版）.md>) | [Frameworks courants et guide pratique](<03_Rust/Rust常用框架与实战指南.md>) · [Projet d'exemple](<03_Rust/示例项目/axum-todo-api>) |

## 1. Java (01_Java)

- [Notes Java (organisées)](<01_Java/Java知识笔记合集（整理版）.md>) — 14 chapitres : bases et collections, JVM, concurrence, Spring, MySQL, Redis, Netty, réseaux informatiques, Linux, design patterns, structures de données et algorithmes, microservices distribués.
- [Questions d'entretien Java (sélection)](<01_Java/Java面试题（精编版）.md>) — 12 chapitres de questions fréquentes : bases de Java, JVM, multithreading/pools de threads/verrous, MySQL, Redis, Spring, Spring Boot, RabbitMQ, DDD, Netty, microservices et systèmes distribués.
- [Cartes mentales Baidu](<01_Java/百度脑图/README.md>) — 21 cartes mentales fusionnées en 3 volumes de plans (avec `.docx`) ; les 21 fichiers `.km` originaux fusionnés en un seul `百度脑图思维导图合集.km`.

## 2. Go (02_Go)

- [Notes Go (organisées)](<02_Go/Go知识笔记合集（整理版）.md>) — 17 chapitres : syntaxe, Slice, Map, interfaces, Context, Channel, ordonnancement GMP, verrous et synchronisation, contrôle de concurrence, échappement mémoire, GC, écosystème de frameworks et diagnostic.
- [Questions d'entretien Go (sélection)](<02_Go/Go面试题（精编版）.md>) — 56 questions-réponses fréquentes + 7 problèmes de code.
- [Frameworks courants Go et guide pratique](<02_Go/Go常用框架与实战指南.md>) — net/http, Gin, Echo, GORM, go-zero, configuration/logging/DI, tests et pprof, patterns de concurrence, déploiement.

## 3. Rust (03_Rust)

- [Notes Rust (organisées)](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18 chapitres : chaîne d'outils, ownership, emprunts et lifetimes, système de types, Trait, pointeurs intelligents, concurrence, async, modules et Cargo, Unsafe et macros.
- [Questions d'entretien Rust (sélection)](<03_Rust/Rust面试题（精编版）.md>) — 62 questions-réponses fréquentes + 7 problèmes de code.
- [Frameworks courants Rust et guide pratique](<03_Rust/Rust常用框架与实战指南.md>) — Tokio, Axum 0.8, Actix-web 4, sqlx, serde, tracing, tower-http, architecture en couches et déploiement.
- [Projet d'exemple axum-todo-api](<03_Rust/示例项目/axum-todo-api>) — API REST minimale Axum 0.8 + Tokio (passe `cargo check`).

## 4. Comparaison : Java vs Go vs Rust

### 4.1 Langage, concurrence et écosystème

| Dimension | Java (JDK 17 / 21+) | Go (Go 1.22+) | Rust (Edition 2021 / 2024) |
|---|---|---|---|
| **Positionnement** | Systèmes métiers complexes, middlewares distribués et Big Data | Infrastructure cloud-native, microservices haute concurrence | Programmation système sans surcoût, passerelles et moteurs de stockage |
| **Abstraction et types** | Héritage + `interface` ; génériques par **effacement de type** | Composition (embedding) + `interface` implicite ; génériques (1.18+) | `struct` + `enum` algébrique + `Trait` ; **monomorphisation à coût nul à l'exécution** |
| **Null et erreurs** | `null` + exceptions `try / catch / finally` | `nil` + retours explicites `(val, err)` + `panic / recover` | **Pas de `null`** ; `Option<T>` et `Result<T, E>` + `?` vérifiés à la compilation |
| **Concurrence** | Threads OS + pools + `JUC` + **Virtual Threads (JDK 21+)** | **Goroutines GMP (pile dynamique 2 Ko)** + `channel` (CSP) | Threads OS + **`async/await` sans pile (Tokio)** ; **`Send / Sync` bloque les data races** |

### 4.2 Ramasse-miettes (GC) et gestion de la fragmentation mémoire

| Dimension | Java (GC générationnel/régional compactant) | Go (GC concurrent non générationnel et non compactant) | Rust (Propriété à la compilation + primitives à la carte) |
|---|---|---|---|
| **Paradigme mémoire** | **GC traçant par générations/régions** (G1 / ZGC générationnel) | **Analyse d'échappement sur la pile** + **mark-sweep tricolore concurrent** | **Aucun GC traçant** ; **OBRA / RAII** injecte `Drop` dans le MIR (`Rc/Arc` et EBR au besoin) |
| **Barrières et STW** | `OopMap` + Card Table ; **CMS incrémental / G1 SATB / pointeurs colorés ZGC + barrière de lecture** (`< 1ms` ZGC) | **Barrière d'écriture hybride (Go 1.8+)** sans rescan des piles (`< 0.5ms` STW ; **Mark Assist** sous forte charge) | **Drop Elaboration** + **Drop Flags** ; **`0 ms` STW, zéro barrière, zéro en-tête d'objet** |
| **Fragmentation interne** | Alignement 8 octets, pages ZGC (attention aux régions `Humongous` de G1) | **67 Size Classes** (perte `≤ 12.5%`) + **Tiny Allocator** (`< 16B` `noscan`) | **Réordonnancement des champs `#[repr(Rust)]`** + **optimisation Niche** + `Vec<T>` contigu |
| **Fragmentation externe** | **[Compactage au GC]** : **évacuation** par régions G1 et **relocalisation concurrente ZGC** (table de transfert) pour allocation `TLAB` | **[Isolation par taille à l'allocation]** : `mspan` de type TCMalloc + séparation `scan/noscan` + **fusion de pages** (radix tree) et `madvise` | **[Défense en 3 couches sans déplacement]** : ① Tableaux de valeurs contigus ; ② **`jemalloc` / `mimalloc`** + `madvise` ; ③ **`Arena/Bump` (`bumpalo`)** et pools **`Slab/SlotMap`** |

### 4.3 Évolution par version : GC et gestion de la fragmentation

| Étape | Java (JDK 6/7 → JDK 25+) | Go (Go 1.0 → Go 1.25+) | Rust (Rust 1.0 → Edition 2024+) |
|---|---|---|---|
| **Fondations** | **JDK 6–7** : Parallel STW ; forte fragmentation externe des listes libres CMS ; String Pool dans le tas dès JDK 7 | **Go 1.0–1.4** : 1.3 balayage concurrent + **piles contiguës** ; 1.4 **GC 100 % exact** | **Rust 1.0–1.27** : 1.12–1.13 **MIR déplace les Drop Flags sur la pile** + réordonnancement des champs ; **`jemalloc` intégré par défaut** |
| **Tournant** | **JDK 8–10** : 8 **Metaspace** ; **9 G1 par défaut** ; **10 Full GC parallèle pour G1 (JEP 307)** | **Go 1.5–1.11** : 1.5 **GC tricolore** + bitmaps ; **1.8 barrière hybride** (`< 1ms`) ; **1.11 `heapArena` épars de 64 Mo** | **Rust 1.28–1.39 (Edition 2018)** : **1.32 passage à l'allocateur `System` (`ptmalloc2`)** → `jemalloc/mimalloc` explicite en prod ; **NLL** ; `Pin` + `async` |
| **Maturité** | **JDK 11–17** : 11 **relocalisation ZGC** ; 14 **retrait de CMS** ; **16/17 ZGC `< 1ms` + compactage sur place** et **JEP 387 Buddy Allocator Metaspace** | **Go 1.12–1.19** : **1.14 allocateur de pages Radix-Tree** ; **1.16 `MADV_DONTNEED`** ; **1.19 `GOMEMLIMIT`** | **Rust 1.40–1.69 (Edition 2021)** : **SwissTable (`hashbrown`)** ; capture disjointe des closures ; réutilisation des slots `Future` |
| **Ère moderne** | **JDK 21–25+** : **21 ZGC générationnel** (défaut en 23) ; régions G1 jusqu'à **512 Mo** & **22 Region Pinning** ; **24/25 en-têtes compacts (12–16 o → 8 o)** | **Go 1.20–1.25+** : 1.21 **alignement THP 2 Mo** ; **1.24 `map` SwissTable sans buckets de débordement** + `weak.Pointer` / `AddCleanup` | **Rust 1.70–1.85+ (Edition 2024)** : `OnceLock/LazyLock` ; **Edition 2024** closures `async`, `RPIT use<..>`, portée `Drop` resserrée et Arenas locales |

## 5. Index et liste de livres (00_索引)

- [Index de la base de connaissances](<00_索引/知识库索引.md>) — vue d'ensemble complète des fichiers du dépôt (y compris les versions `.docx`).
- [Inventaire de la base de connaissances.csv](<00_索引/知识库清单.csv>) — inventaire complet fichier par fichier.
- [Liste des livres](<00_索引/书籍清单.md>) — liste de 44 livres classiques (PDF non inclus).

## Ordre de lecture recommandé

- **Révision systématique** : lisez d'abord les « Notes » de l'axe correspondant → puis les « Questions d'entretien » pour vous tester → enfin le « Guide des frameworks » pour la mise en pratique (en Rust, vous pouvez exécuter le projet d'exemple).
- **Préparation d'entretien** : allez directement aux « Questions d'entretien (sélection) » ; en cas de lacune, revenez au chapitre correspondant des « Notes ».
- **Vue d'ensemble par cartes** : pour Java, commencez par le [plan des cartes mentales Baidu](<01_Java/百度脑图/README.md>) pour construire la vue globale.

## Structure du dépôt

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
   └─ 示例项目/axum-todo-api/   code source (projet Cargo)
```

## Conventions de nommage et de format

- Chaque axe suit trois types de documents : `<axe> Notes de connaissance (organisées)`, `<axe> Questions d'entretien (sélection)`, `<axe> Frameworks courants et guide pratique` (Java utilise un « plan des cartes mentales Baidu » à la place du guide de frameworks).
- Chaque document est fourni en `.md` (lecture en ligne) et `.docx` (téléchargement et édition).
- La limite de prévisualisation d'un fichier sur GitHub étant d'environ 100 Ko, les collections trop volumineuses sont découpées par thème (par ex. la collection de cartes mentales Baidu est découpée en volumes 1/2/3).
- Le contenu en double a été supprimé : tous les plans `.md` individuels des cartes mentales Baidu ont été fusionnés dans les 3 volumes ; les 21 fichiers `.km` originaux ont été fusionnés en un seul `百度脑图思维导图合集.km`.

## Avertissement

Le contenu de ce dépôt est destiné uniquement à l'étude et à l'échange personnels ; les droits d'auteur des livres appartiennent à leurs auteurs et éditeurs. Le contenu compilé est constitué de notes personnelles d'étude et comporte inévitablement des omissions — les corrections sont les bienvenues.

---

_Dernière mise à jour : 2027-01-01_
