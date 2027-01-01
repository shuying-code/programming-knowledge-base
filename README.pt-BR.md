<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

# Base de Conhecimento de Programação (Java / Go / Rust)

> Uma base de conhecimento pessoal voltada ao desenvolvimento backend, organizada em três eixos: **Java / Go / Rust**. O conteúdo é composto principalmente por **documentos Markdown** (cada um com um `.docx` do Word de mesmo nome), além de mapas mentais do Baidu e projetos de exemplo. Os PDFs de livros não são incluídos no repositório por questões de tamanho e direitos autorais (veja a [Lista de livros](<00_索引/书籍清单.md>)).
>
> Data de organização: 2027-01-01

## Navegação rápida

| Eixo | Anotações | Entrevista | Framework / Prática |
|---|---|---|---|
| **Java** | [Anotações de conhecimento (organizadas)](<01_Java/Java知识笔记合集（整理版）.md>) | [Perguntas de entrevista (seleção)](<01_Java/Java面试题（精编版）.md>) | [Esboço dos mapas mentais Baidu](<01_Java/百度脑图/README.md>) |
| **Go** | [Anotações de conhecimento (organizadas)](<02_Go/Go知识笔记合集（整理版）.md>) | [Perguntas de entrevista (seleção)](<02_Go/Go面试题（精编版）.md>) | [Frameworks comuns e guia prático](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [Anotações de conhecimento (organizadas)](<03_Rust/Rust知识笔记合集（整理版）.md>) | [Perguntas de entrevista (seleção)](<03_Rust/Rust面试题（精编版）.md>) | [Frameworks comuns e guia prático](<03_Rust/Rust常用框架与实战指南.md>) · [Projeto de exemplo](<03_Rust/示例项目/axum-todo-api>) |

## 1. Java (01_Java)

- [Anotações de Java (organizadas)](<01_Java/Java知识笔记合集（整理版）.md>) — 14 capítulos: fundamentos e coleções, JVM, concorrência, Spring, MySQL, Redis, Netty, redes de computadores, Linux, padrões de projeto, estruturas de dados e algoritmos, microserviços distribuídos.
- [Perguntas de entrevista de Java (seleção)](<01_Java/Java面试题（精编版）.md>) — 12 capítulos de perguntas frequentes: fundamentos de Java, JVM, multithreading/pools de threads/locks, MySQL, Redis, Spring, Spring Boot, RabbitMQ, DDD, Netty, microserviços e sistemas distribuídos.
- [Mapas mentais Baidu](<01_Java/百度脑图/README.md>) — 21 mapas mentais fundidos em 3 volumes de esboços (com `.docx`); 21 arquivos `.km` originais fundidos em um único `百度脑图思维导图合集.km`.

## 2. Go (02_Go)

- [Anotações de Go (organizadas)](<02_Go/Go知识笔记合集（整理版）.md>) — 17 capítulos: sintaxe, Slice, Map, interfaces, Context, Channel, escalonamento GMP, locks e sincronização, controle de concorrência, escape de memória, GC, ecossistema de frameworks e diagnóstico.
- [Perguntas de entrevista de Go (seleção)](<02_Go/Go面试题（精编版）.md>) — 56 perguntas e respostas frequentes + 7 problemas de código.
- [Frameworks comuns de Go e guia prático](<02_Go/Go常用框架与实战指南.md>) — net/http, Gin, Echo, GORM, go-zero, configuração/logging/DI, testes e pprof, padrões de concorrência, implantação.

## 3. Rust (03_Rust)

- [Anotações de Rust (organizadas)](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18 capítulos: toolchain, ownership, empréstimos e lifetimes, sistema de tipos, Trait, ponteiros inteligentes, concorrência, assíncrono, módulos e Cargo, Unsafe e macros.
- [Perguntas de entrevista de Rust (seleção)](<03_Rust/Rust面试题（精编版）.md>) — 62 perguntas e respostas frequentes + 7 problemas de código.
- [Frameworks comuns de Rust e guia prático](<03_Rust/Rust常用框架与实战指南.md>) — Tokio, Axum 0.8, Actix-web 4, sqlx, serde, tracing, tower-http, estratificação e implantação.
- [Projeto de exemplo axum-todo-api](<03_Rust/示例项目/axum-todo-api>) — API REST mínima com Axum 0.8 + Tokio (passa no `cargo check`).

## 4. Comparativo: Java vs Go vs Rust

### 4.1 Recursos da linguagem, concorrência e ecossistema

| Dimensão | Java (JDK 17 / 21+) | Go (Go 1.22+) | Rust (Edition 2021 / 2024) |
|---|---|---|---|
| **Foco principal** | Sistemas corporativos complexos, middlewares distribuídos e Big Data | Infraestrutura cloud-native, microsserviços de alta concorrência | Programação de sistemas de custo zero, gateways e motores de armazenamento |
| **Abstração e tipos** | Herança simples + `interface`; genéricos com **type erasure** | Composição (embedding) + `interface` implícita; genéricos (1.18+) | `struct` + `enum` algébrico + `Trait`; **monomorfização sem custo em tempo de execução** |
| **Nulos e erros** | `null` + exceções `try / catch / finally` | `nil` + retorno explícito `(val, err)` + `panic / recover` | **Sem `null`**; `Option<T>` e `Result<T, E>` + `?` exigidos na compilação |
| **Concorrência** | Threads SO + pools + `JUC` + **Virtual Threads (JDK 21+)** | **Goroutines GMP (pilha dinâmica de 2KB)** + `channel` (CSP) | Threads SO + **`async/await` sem pilha (Tokio)**; **`Send / Sync` impede data races** |

### 4.2 Coleta de lixo (GC) e mitigação de fragmentação de memória

| Dimensão | Java (GC geracional/regional com compactação) | Go (GC concorrente não geracional e sem compactação) | Rust (Ownership em compilação + primitivas sob demanda) |
|---|---|---|---|
| **Paradigma de coleta** | **GC rastreador por gerações/regiões** (G1 / ZGC geracional) | **Análise de escape na pilha** + **mark-sweep tricolor concorrente** | **Sem GC rastreador**; **OBRA / RAII** insere `Drop` estaticamente no MIR (`Rc/Arc` e EBR sob demanda) |
| **Barreiras e STW** | `OopMap` + Card Table; **CMS incremental / G1 SATB / ponteiros coloridos ZGC + barreira de leitura** (`< 1ms` ZGC) | **Barreira de escrita híbrida (Go 1.8+)** elimina re-scan de pilhas (`< 0.5ms` STW; **Mark Assist** sob pico) | **Drop Elaboration** + **Drop Flags**; **`0 ms` STW, zero barreiras e zero cabeçalhos** |
| **Fragmentação interna** | Alinhamento de 8B, páginas dinâmicas ZGC (atenção a objetos `Humongous` no G1) | **67 Size Classes** (desperdício `≤ 12.5%`) + **Tiny Allocator** (`< 16B` `noscan`) | **Reordenação automática de campos `#[repr(Rust)]`** + **otimização Niche** + `Vec<T>` plano |
| **Fragmentação externa** | **[Compactação no GC]**: **evacuação** entre regiões G1 e **realocação concorrente ZGC** com tabela de encaminhamento para `TLAB` | **[Isolamento por tamanho na alocação]**: `mspan` estilo TCMalloc + divisão `scan/noscan` + **coalescência de páginas** e `madvise` | **[Defesa em 3 camadas sem mover objetos]**: ① Vetores contíguos por valor; ② **`jemalloc` / `mimalloc`** + `madvise`; ③ **`Arena/Bump` (`bumpalo`)** e pools **`Slab/SlotMap`** |

### 4.3 Evolução por versão: GC e tratamento de fragmentação

| Fase | Java (JDK 6/7 → JDK 25+) | Go (Go 1.0 → Go 1.25+) | Rust (Rust 1.0 → Edition 2024+) |
|---|---|---|---|
| **Base inicial** | **JDK 6–7**: Parallel STW; severa fragmentação externa em free-lists do CMS; String Pool no heap no JDK 7 | **Go 1.0–1.4**: 1.3 sweep concorrente + **pilhas contíguas**; 1.4 **GC 100% exato** | **Rust 1.0–1.27**: 1.12–1.13 **MIR move Drop Flags para a pilha** + reordenação de campos; **`jemalloc` embutido por padrão** |
| **Virada arquitetural** | **JDK 8–10**: 8 **Metaspace**; **9 G1 padrão**; **10 Full GC paralelo no G1 (JEP 307)** | **Go 1.5–1.11**: 1.5 **GC tricolor** + bitmaps; **1.8 barreira híbrida** (`< 1ms`); **1.11 `heapArena` esparso de 64MB** | **Rust 1.28–1.39 (Edition 2018)**: **1.32 troca para alocador `System` (`ptmalloc2`)** → `jemalloc/mimalloc` explícito em produção; **NLL**; `Pin` + `async` |
| **Maturidade** | **JDK 11–17**: 11 **realocação ZGC**; 14 **remove CMS**; **16/17 ZGC `< 1ms` + compactação in-place** e **JEP 387 Buddy Allocator no Metaspace** | **Go 1.12–1.19**: **1.14 alocador de páginas Radix-Tree**; **1.16 `MADV_DONTNEED`**; **1.19 `GOMEMLIMIT`** | **Rust 1.40–1.69 (Edition 2021)**: **SwissTable (`hashbrown`)**; captura disjunta em closures; reúso de slots em `Future` |
| **Fronteira atual** | **JDK 21–25+**: **21 ZGC geracional** (padrão no 23); G1 até **512MB** e **22 Region Pinning**; **24/25 cabeçalhos compactos (12–16B → 8B)** | **Go 1.20–1.25+**: 1.21 **alinhamento THP 2MB**; **1.24 `map` SwissTable sem overflow buckets** + `weak.Pointer` / `AddCleanup` | **Rust 1.70–1.85+ (Edition 2024)**: `OnceLock/LazyLock`; **Edition 2024** closures `async`, `RPIT use<..>`, escopo `Drop` mais estrito e Arenas locais |

## 5. Índice e lista de livros (00_索引)

- [Índice da base de conhecimento](<00_索引/知识库索引.md>) — visão geral completa dos arquivos do repositório (incluindo versões `.docx`).
- [Inventário da base de conhecimento.csv](<00_索引/知识库清单.csv>) — inventário completo arquivo por arquivo.
- [Lista de livros](<00_索引/书籍清单.md>) — lista de 44 livros clássicos (PDFs não incluídos).

## Ordem de leitura recomendada

- **Revisão sistemática**: leia primeiro as «Anotações» do eixo correspondente → depois as «Perguntas de entrevista» para se testar → por fim o «Guia de frameworks» para colocar em prática (no Rust você pode executar o projeto de exemplo).
- **Preparação para entrevista**: vá direto às «Perguntas de entrevista (seleção)»; ao encontrar lacunas, volte ao capítulo correspondente das «Anotações».
- **Visão geral por mapas**: para Java, comece pelo [esboço dos mapas mentais Baidu](<01_Java/百度脑图/README.md>) para construir a visão geral.

## Estrutura do repositório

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
   └─ 示例项目/axum-todo-api/   código-fonte (projeto Cargo)
```

## Convenções de nomenclatura e formato

- Cada eixo segue três tipos de documento: `<eixo> Anotações de conhecimento (organizadas)`, `<eixo> Perguntas de entrevista (seleção)`, `<eixo> Frameworks comuns e guia prático` (Java usa um «esboço dos mapas mentais Baidu» em vez do guia de frameworks).
- Cada documento é disponibilizado em `.md` (leitura online) e `.docx` (download e edição).
- Como o limite de pré-visualização de um único arquivo no GitHub é de cerca de 100 KB, coleções muito grandes são divididas por tema (por exemplo, a coleção de mapas mentais Baidu é dividida nos volumes 1/2/3).
- Conteúdo duplicado foi removido: todos os esboços `.md` individuais dos mapas mentais Baidu foram fundidos nos 3 volumes; os 21 arquivos `.km` originais foram fundidos em um único `百度脑图思维导图合集.km`.

## Aviso legal

O conteúdo deste repositório é destinado apenas a estudo e troca pessoais; os direitos autorais dos livros pertencem aos seus autores e editoras. O conteúdo compilado são anotações pessoais de estudo e inevitavelmente contém omissões — correções são bem-vindas.

---

_Última atualização: 2027-01-01_
