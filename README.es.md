<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

# Base de Conocimiento de Programación (Java / Go / Rust)

> Una base de conocimiento personal orientada al desarrollo backend, organizada en tres áreas: **Java / Go / Rust**. El contenido son principalmente **documentos Markdown** (cada uno con su `.docx` de Word del mismo nombre), además de mapas mentales de Baidu y proyectos de ejemplo. Los PDF de libros no se incluyen en el repositorio por tamaño y derechos de autor (ver la [Lista de libros](<00_索引/书籍清单.md>)).
>
> Fecha de recopilación: 2027-01-01

## Navegación rápida

| Área | Apuntes | Entrevista | Framework / Práctica |
|---|---|---|---|
| **Java** | [Apuntes de conocimiento (curados)](<01_Java/Java知识笔记合集（整理版）.md>) | [Preguntas de entrevista (selección)](<01_Java/Java面试题（精编版）.md>) | [Esquema de mapas mentales Baidu](<01_Java/百度脑图/README.md>) |
| **Go** | [Apuntes de conocimiento (curados)](<02_Go/Go知识笔记合集（整理版）.md>) | [Preguntas de entrevista (selección)](<02_Go/Go面试题（精编版）.md>) | [Frameworks comunes y guía práctica](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [Apuntes de conocimiento (curados)](<03_Rust/Rust知识笔记合集（整理版）.md>) | [Preguntas de entrevista (selección)](<03_Rust/Rust面试题（精编版）.md>) | [Frameworks comunes y guía práctica](<03_Rust/Rust常用框架与实战指南.md>) · [Proyecto de ejemplo](<03_Rust/示例项目/axum-todo-api>) |

## 1. Java (01_Java)

- [Apuntes de Java (curados)](<01_Java/Java知识笔记合集（整理版）.md>) — 14 capítulos: bases y colecciones, JVM, concurrencia, Spring, MySQL, Redis, Netty, redes de computadoras, Linux, patrones de diseño, estructuras de datos y algoritmos, microservicios distribuidos.
- [Preguntas de entrevista de Java (selección)](<01_Java/Java面试题（精编版）.md>) — 12 capítulos de preguntas frecuentes: bases de Java, JVM, multihilo/pools de hilos/bloqueos, MySQL, Redis, Spring, Spring Boot, RabbitMQ, DDD, Netty, microservicios y sistemas distribuidos.
- [Mapas mentales de Baidu](<01_Java/百度脑图/README.md>) — 21 mapas mentales fusionados en 3 volúmenes de esquemas (con `.docx`); 21 archivos `.km` originales fusionados en un único `百度脑图思维导图合集.km`.

## 2. Go (02_Go)

- [Apuntes de Go (curados)](<02_Go/Go知识笔记合集（整理版）.md>) — 17 capítulos: sintaxis, Slice, Map, interfaces, Context, Channel, planificación GMP, bloqueos y sincronización, control de concurrencia, escape de memoria, GC, ecosistema de frameworks y diagnóstico.
- [Preguntas de entrevista de Go (selección)](<02_Go/Go面试题（精编版）.md>) — 56 preguntas y respuestas frecuentes + 7 problemas de código.
- [Frameworks comunes de Go y guía práctica](<02_Go/Go常用框架与实战指南.md>) — net/http, Gin, Echo, GORM, go-zero, configuración/logging/DI, pruebas y pprof, patrones de concurrencia, despliegue.

## 3. Rust (03_Rust)

- [Apuntes de Rust (curados)](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18 capítulos: toolchain, ownership, préstamos y lifetimes, sistema de tipos, Trait, punteros inteligentes, concurrencia, async, módulos y Cargo, Unsafe y macros.
- [Preguntas de entrevista de Rust (selección)](<03_Rust/Rust面试题（精编版）.md>) — 62 preguntas y respuestas frecuentes + 7 problemas de código.
- [Frameworks comunes de Rust y guía práctica](<03_Rust/Rust常用框架与实战指南.md>) — Tokio, Axum 0.8, Actix-web 4, sqlx, serde, tracing, tower-http, estratificación y despliegue.
- [Proyecto de ejemplo axum-todo-api](<03_Rust/示例项目/axum-todo-api>) — API REST mínima con Axum 0.8 + Tokio (pasa `cargo check`).

## 4. Comparativa: Java vs Go vs Rust

### 4.1 Características del lenguaje, concurrencia y ecosistema

| Dimensión | Java (JDK 17 / 21+) | Go (Go 1.22+) | Rust (Edition 2021 / 2024) |
|---|---|---|---|
| **Enfoque principal** | Sistemas empresariales complejos, middleware distribuido y Big Data | Infraestructura cloud-native, microservicios de alta concurrencia | Programación de sistemas de costo cero, gateways y motores de almacenamiento |
| **Abstracción y tipos** | Herencia simple + `interface`; genéricos con **borrado de tipos** | Composición (embedding) + `interface` implícita; genéricos (1.18+) | `struct` + `enum` algebraico + `Trait`; **monomorfización sin costo en ejecución** |
| **Nulos y errores** | `null` + excepciones `try / catch / finally` | `nil` + retorno explícito `(val, err)` + `panic / recover` | **Sin `null`**; `Option<T>` y `Result<T, E>` + `?` verificados al compilar |
| **Concurrencia** | Hilos SO + pools + `JUC` + **Hilos Virtuales (JDK 21+)** | **Goroutines GMP (pila dinámica de 2KB)** + `channel` (CSP) | Hilos SO + **`async/await` sin pila (Tokio)**; **`Send / Sync` impide carreras de datos** |

### 4.2 Recolección de basura (GC) y mitigación de fragmentación de memoria

| Dimensión | Java (GC generacional/regional con compactación) | Go (GC concurrente no generacional ni compactador) | Rust (Propiedad en compilación + primitivas opcionales) |
|---|---|---|---|
| **Paradigma de liberación** | **GC de rastreo por generaciones/regiones** (G1 / ZGC generacional) | **Análisis de escape a la pila** + **mark-sweep tricolor concurrente** | **Sin GC de rastreo**; **OBRA / RAII** inserta `Drop` estáticamente en MIR (`Rc/Arc` y EBR opcionales) |
| **Barreras y STW** | `OopMap` + Card Table; **CMS incremental / G1 SATB / punteros coloreados ZGC + barrera de lectura** (`< 1ms` ZGC) | **Barrera de escritura híbrida (Go 1.8+)** evita reescanear pilas (`< 0.5ms` STW; **Mark Assist** bajo alta asignación) | **Drop Elaboration** + **Drop Flags**; **`0 ms` STW, cero barreras y cero cabeceras de objeto** |
| **Fragmentación interna** | Alineación de 8B, páginas dinámicas ZGC (atención a regiones `Humongous` en G1) | **67 Size Classes** (desperdicio `≤ 12.5%`) + **Tiny Allocator** (`< 16B` `noscan`) | **Reordenación automática de campos `#[repr(Rust)]`** + **optimización Niche** + `Vec<T>` plano |
| **Fragmentación externa** | **[Compactación en GC]**: **evacuación** entre regiones G1 y **reubicación concurrente ZGC** con tabla de reenvío para `TLAB` bump-pointer | **[Aislamiento por tamaño al asignar]**: `mspan` tipo TCMalloc con bitmaps iguales + separación `scan/noscan` + **fusión de páginas** y `madvise` | **[Defensa en 3 capas sin mover objetos]**: ① Arrays contiguos por valor; ② **`jemalloc` / `mimalloc`** + `madvise`; ③ **`Arena/Bump` (`bumpalo`)** y pools **`Slab/SlotMap`** |

### 4.3 Evolución por versiones: GC y manejo de fragmentación

| Etapa | Java (JDK 6/7 → JDK 25+) | Go (Go 1.0 → Go 1.25+) | Rust (Rust 1.0 → Edition 2024+) |
|---|---|---|---|
| **Base inicial** | **JDK 6–7**: Parallel STW; grave fragmentación externa en listas libres de CMS; String Pool al heap en JDK 7 | **Go 1.0–1.4**: 1.3 sweep concurrente + **pilas contiguas**; 1.4 **GC 100% exacto** | **Rust 1.0–1.27**: 1.12–1.13 **MIR mueve Drop Flags a la pila** + reordenación de campos; **`jemalloc` integrado por defecto** |
| **Giro arquitectónico** | **JDK 8–10**: 8 **Metaspace**; **9 G1 por defecto**; **10 G1 Full GC paralelo (JEP 307)** | **Go 1.5–1.11**: 1.5 **GC tricolor** + bitmaps; **1.8 barrera híbrida** (`< 1ms`); **1.11 `heapArena` disperso de 64MB** | **Rust 1.28–1.39 (Edition 2018)**: **1.32 cambia al asignador `System` (`ptmalloc2`)** → `jemalloc/mimalloc` explícito en servidores; **NLL**; `Pin` + `async` |
| **Madurez** | **JDK 11–17**: 11 **ZGC concurrente**; 14 **elimina CMS**; **16/17 ZGC `< 1ms` + compactación in-situ** y **JEP 387 Buddy Allocator en Metaspace** | **Go 1.12–1.19**: **1.14 asignador de páginas Radix-Tree**; **1.16 `MADV_DONTNEED`**; **1.19 `GOMEMLIMIT`** | **Rust 1.40–1.69 (Edition 2021)**: **SwissTable (`hashbrown`)** plana; captura disjunta en closures; reutilización de slots en `Future` |
| **Frontera actual** | **JDK 21–25+**: **21 ZGC generacional** (23 por defecto); G1 hasta **512MB** y **22 Region Pinning**; **24/25 cabeceras compactas (12–16B → 8B)** | **Go 1.20–1.25+**: 1.21 **alineación THP 2MB**; **1.24 `map` SwissTable sin buckets de desbordamiento** + `weak.Pointer` / `AddCleanup` | **Rust 1.70–1.85+ (Edition 2024)**: `OnceLock/LazyLock`; **Edition 2024** closures `async`, `RPIT use<..>`, `Drop` más estricto y Arenas locales |

## 5. Índice y lista de libros (00_索引)

- [Índice de la base de conocimiento](<00_索引/知识库索引.md>) — visión general completa de los archivos del repositorio (incluidas las versiones `.docx`).
- [Inventario de la base de conocimiento.csv](<00_索引/知识库清单.csv>) — inventario completo archivo por archivo.
- [Lista de libros](<00_索引/书籍清单.md>) — lista de 44 libros clásicos (PDF no incluidos).

## Orden de lectura recomendado

- **Repaso sistemático**: lee primero los «Apuntes» del área correspondiente → luego «Preguntas de entrevista» para comprobarte → por último la «Guía de frameworks» para ponerlo en práctica (en Rust puedes ejecutar el proyecto de ejemplo).
- **Preparación de entrevistas**: ve directamente a «Preguntas de entrevista (selección)»; cuando encuentres un vacío, vuelve al capítulo correspondiente de los «Apuntes».
- **Vista general con mapas**: para Java, empieza con el [esquema de mapas mentales Baidu](<01_Java/百度脑图/README.md>) para construir la imagen global.

## Estructura del repositorio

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
   └─ 示例项目/axum-todo-api/   código fuente (proyecto Cargo)
```

## Convenciones de nombres y formato

- Cada área sigue tres tipos de documento: `<área> Apuntes de conocimiento (curados)`, `<área> Preguntas de entrevista (selección)`, `<área> Frameworks comunes y guía práctica` (Java usa un «esquema de mapas mentales Baidu» en lugar de la guía de frameworks).
- Cada documento se ofrece en `.md` (lectura en línea) y `.docx` (descarga y edición).
- Como el límite de previsualización de un archivo en GitHub es de unos 100 KB, las colecciones demasiado grandes se dividen por tema (p. ej., la colección de mapas mentales Baidu se divide en los volúmenes 1/2/3).
- Se ha eliminado el contenido duplicado: todos los esquemas `.md` individuales de los mapas mentales Baidu se fusionaron en los 3 volúmenes; los 21 archivos `.km` originales se fusionaron en un único `百度脑图思维导图合集.km`.

## Aviso legal

El contenido de este repositorio es solo para estudio e intercambio personal; los derechos de autor de los libros pertenecen a sus autores y editoriales. El contenido recopilado son apuntes personales de estudio y, sin duda, contiene omisiones — se agradecen las correcciones.

---

_Última actualización: 2027-01-01_
