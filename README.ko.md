<p align="center">🌐 <b>Language</b>：<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a></p>

# 프로그래밍 지식 베이스 (Java / Go / Rust)

> 백엔드 개발자를 위한 개인 지식 베이스로, **Java / Go / Rust** 세 방향으로 정리했습니다. 내용은 주로 **Markdown 문서**이며(각 문서에 동일 이름의 Word `.docx` 포함), Baidu 마인드맵과 예제 프로젝트도 포함합니다. 도서 PDF는 용량 및 저작권 문제로 저장소에 포함하지 않습니다([도서 목록](<00_索引/书籍清单.md>) 참조).
>
> 정리 날짜: 2027-01-01

## 빠른 탐색

| 방향 | 노트 | 면접 | 프레임워크 / 실전 |
|---|---|---|---|
| **Java** | [지식 노트 모음(정리판)](<01_Java/Java知识笔记合集（整理版）.md>) | [면접 질문(정선판)](<01_Java/Java面试题（精编版）.md>) | [Baidu 마인드맵 개요](<01_Java/百度脑图/README.md>) |
| **Go** | [지식 노트 모음(정리판)](<02_Go/Go知识笔记合集（整理版）.md>) | [면접 질문(정선판)](<02_Go/Go面试题（精编版）.md>) | [자주 쓰는 프레임워크와 실전 가이드](<02_Go/Go常用框架与实战指南.md>) |
| **Rust** | [지식 노트 모음(정리판)](<03_Rust/Rust知识笔记合集（整理版）.md>) | [면접 질문(정선판)](<03_Rust/Rust面试题（精编版）.md>) | [자주 쓰는 프레임워크와 실전 가이드](<03_Rust/Rust常用框架与实战指南.md>) · [예제 프로젝트](<03_Rust/示例项目/axum-todo-api>) |

## 1. Java (01_Java)

- [Java 지식 노트 모음(정리판)](<01_Java/Java知识笔记合集（整理版）.md>) — 14장: 기초와 컬렉션, JVM, 동시성 프로그래밍, Spring, MySQL, Redis, Netty, 컴퓨터 네트워크, Linux, 디자인 패턴, 자료구조와 알고리즘, 분산 마이크로서비스.
- [Java 면접 질문(정선판)](<01_Java/Java面试题（精编版）.md>) — 12장 빈출 면접 질문: Java 기초, JVM, 멀티스레딩/스레드 풀/락, MySQL, Redis, Spring, Spring Boot, RabbitMQ, DDD, Netty, 마이크로서비스와 분산.
- [Baidu 마인드맵](<01_Java/百度脑图/README.md>) — 21개 마인드맵을 3권 개요(`.docx` 포함)로 병합; 21개 원본 `.km`를 단일 `百度脑图思维导图合集.km`로 병합.

## 2. Go (02_Go)

- [Go 지식 노트 모음(정리판)](<02_Go/Go知识笔记合集（整理版）.md>) — 17장: 문법, Slice, Map, 인터페이스, Context, Channel, GMP 스케줄링, 락과 동기화, 동시성 제어, 메모리 이스케이프, GC, 프레임워크 생태계와 문제 해결.
- [Go 면접 질문(정선판)](<02_Go/Go面试题（精编版）.md>) — 빈출 Q&A 56개 + 코드 문제 7개.
- [Go 자주 쓰는 프레임워크와 실전 가이드](<02_Go/Go常用框架与实战指南.md>) — net/http, Gin, Echo, GORM, go-zero, 설정/로깅/DI, 테스트와 pprof, 동시성 패턴, 배포.

## 3. Rust (03_Rust)

- [Rust 지식 노트 모음(정리판)](<03_Rust/Rust知识笔记合集（整理版）.md>) — 18장: 툴체인, 소유권, 차용과 라이프타임, 타입 시스템, Trait, 스마트 포인터, 동시성, 비동기, 모듈과 Cargo, Unsafe와 매크로.
- [Rust 면접 질문(정선판)](<03_Rust/Rust面试题（精编版）.md>) — 빈출 Q&A 62개 + 코드 문제 7개.
- [Rust 자주 쓰는 프레임워크와 실전 가이드](<03_Rust/Rust常用框架与实战指南.md>) — Tokio, Axum 0.8, Actix-web 4, sqlx, serde, tracing, tower-http, 계층화와 배포.
- [axum-todo-api 예제 프로젝트](<03_Rust/示例项目/axum-todo-api>) — Axum 0.8 + Tokio 최소 REST API (`cargo check` 통과).

## 4. Java vs Go vs Rust 핵심 비교

### 4.1 언어 특성, 동시성 및 생태계 비교

| 항목 | Java (JDK 17 / 21+) | Go (Go 1.22+) | Rust (Edition 2021 / 2024) |
|---|---|---|---|
| **핵심 포지션** | 대규모 엔터프라이즈 비즈니스, 분산 미들웨어 및 빅데이터 | 클라우드 네이티브 인프라, 고동시성 마이크로서비스 | 제로 코스트 시스템 프로그래밍, 고성능 게이트웨이/스토리지 엔진 |
| **추상화 및 다형성** | 단일 상속 + `interface`, 타입 소거 제네릭 | 구조체 임베딩(조합) + 암시적 `interface`, 제네릭(1.18+) | `struct` + 대수적 `enum` + `Trait`, **단형성화 제네릭(런타임 비용 0)** |
| **Null 및 에러 처리** | `null` + `try / catch / finally` 예외 | `nil` + 명시적 `(val, err)` 반환 + `panic / recover` | **`null` 없음**, `Option<T>` / `Result<T, E>` + `?` 컴파일 타임 강제 |
| **동시성 모델** | OS 스레드 + 스레드 풀 + `JUC` + **가상 스레드(JDK 21+)** | **GMP 유저 스페이스 goroutine(2KB 동적 스택)** + `channel` | OS 스레드 + **`async/await`(Tokio)**, **`Send / Sync`로 데이터 레이스 원천 차단** |

### 4.2 가비지 컬렉션(메모리 회수) 및 메모리 단편화 해결 원리 비교

| 핵심 차원 | Java (세대별/리전 이동 압축 GC) | Go (비세대별·비이동 동시 GC) | Rust (컴파일 타임 소유권 + 선택적 프리미티브) |
|---|---|---|---|
| **회수 패러다임** | 런타임 **세대별/Region 추적 GC** (G1 / 세대별 ZGC) | **이스케이프 분석 스택 우선 할당** + **동시 삼색 마크-스윕** | **런타임 추적 GC 없음**; **OBRA / RAII**로 MIR에서 `Drop` 정적 삽입(`Rc/Arc`, EBR 선택) |
| **배리어 및 정확도** | `OopMap` + Card Table/RSet; **CMS 증분 업데이트 / G1 SATB / ZGC 컬러 포인터 + 로드 배리어 자가 치유** | 비 GC 시 배리어 비활성; **하이브리드 라이트 배리어**로 스택 재스캔 STW 제거 | MIR **Drop Elaboration** + 조건부 이동 **Drop Flag** 즉시 해제; **배리어·객체 헤더 0** |
| **STW 및 지연 시간** | G1 `약 10~200ms`; **세대별 ZGC `< 1ms`** | STW **`< 0.5ms`** (과도한 할당 시 **Mark Assist** 배압 지연 주의) | **`0 ms` (전역 STW 및 백그라운드 스캔 없음)**, 가장 예측 가능한 P999 |
| **내부 단편화 제어** | 8B 객체 정렬, ZGC 다중 페이지 (G1 `Humongous` 꼬리 낭비 주의) | **67단계 Size Class** (`≤ 12.5%` 낭비 제한) + **Tiny Allocator** (`< 16B` `noscan` 패킹) | **`#[repr(Rust)]` 필드 자동 재배열** + **Niche 최적화** + 헤더 없는 연속 `Vec<T>` |
| **외부 단편화 해결** | **[GC 시점 이동 압축]**: G1 리전 **Evacuation 복사**, ZGC **포워딩 테이블 + 로드 배리어 동시 재배치**로 `TLAB` 범프 할당 유지 | **[할당 시점 크기 격리]**: TCMalloc식 동일 크기 `mspan` 비트맵 슬롯 + `scan/noscan` 분리 + 기수 트리 **페이지 병합** 및 `madvise` 반환 | **[비이동 3중 방어선]**: ① 평탄한 연속 값 배열, ② **`jemalloc` / `mimalloc`** 페이지 격리·분할 프리리스트·`madvise`, ③ **`Arena/Bump`(`bumpalo`) 일괄 리셋** 및 **`Slab/SlotMap`** |

### 4.3 버전별 GC 및 메모리 단편화 해결 진화 과정

| 단계 | Java (JDK 6/7 → JDK 25+) | Go (Go 1.0 → Go 1.25+) | Rust (Rust 1.0 → Edition 2024+) |
|---|---|---|---|
| **초기 기반기** | **JDK 6~7**: Parallel STW 압축, CMS 프리리스트 외부 단편화, JDK 7 문자열 상수 풀 힙 이동 | **Go 1.0~1.4**: 1.3 동시 스윕 + **연속 스택 전환**, 1.4 **100% 정확식 GC**로 오판 페이지 잔류 제거 | **Rust 1.0~1.27**: 1.12~1.13 **MIR로 Drop Flag 스택 분리** + 필드 자동 재배열, **기본 `jemalloc` 내장** |
| **아키텍처 전환기** | **JDK 8~10**: 8 **Metaspace** 도입, **9 G1 기본화**, **10 G1 병렬 Full GC**로 대용량 단편화 복구 가속 | **Go 1.5~1.11**: 1.5 **동시 삼색 GC** + 비트맵 `mspan`, **1.8 하이브리드 배리어**(`< 1ms`), **1.11 64MB 희소 `heapArena`** | **Rust 1.28~1.39 (Edition 2018)**: **1.32 기본 할당기를 OS `System`(`ptmalloc2`)으로 전환**(`jemalloc/mimalloc` 수동 교체 표준화), **NLL**, `Pin`+`async` |
| **성숙 정밀기** | **JDK 11~17**: 11 **ZGC 동시 재배치**, 14 **CMS 제거**, **16/17 ZGC `< 1ms` + 제자리 압축** & **JEP 387 버디 할당기로 Metaspace 단편화 해결** | **Go 1.12~1.19**: **1.14 기수 트리 페이지 할당기**(빠른 페이지 병합), **1.16 `MADV_DONTNEED`**, **1.19 `GOMEMLIMIT`** | **Rust 1.40~1.69 (Edition 2021)**: `HashMap` **SwissTable** 전환, 클로저 필드 단위 캡처 조기 `drop`, `Future` 슬롯 재사용 |
| **최신 프런티어** | **JDK 21~25+**: **21 세대별 ZGC**(23 기본·24 단일 세대 제거), G1 **512MB Region** & **22 Region Pinning**, **24/25 컴팩트 객체 헤더(12~16B→8B)** | **Go 1.20~1.25+**: 1.21 **2MB THP 대페이지 정렬**, **1.24 SwissTable `map` 오버플로 버킷 단편화 제거** + `weak.Pointer` / `AddCleanup` | **Rust 1.70~1.85+ (Edition 2024)**: `OnceLock/LazyLock`, **Edition 2024** `async` 클로저·`RPIT use<..>`·`if let` `Drop` 범위 축소, 로컬 Arena 할당기 |

## 5. 인덱스와 도서 목록 (00_索引)

- [지식 베이스 인덱스](<00_索引/知识库索引.md>) — 저장소 파일 전체 개요(`.docx` 버전 포함).
- [지식 베이스 목록.csv](<00_索引/知识库清单.csv>) — 파일별 전체 목록.
- [도서 목록](<00_索引/书籍清单.md>) — 44권의 고전 도서 목록(PDF 미포함).

## 추천 학습 순서

- **체계적 복습**: 해당 방향의 "지식 노트 모음"을 먼저 읽고 → "면접 질문"으로 점검 → 마지막으로 "프레임워크와 실전 가이드"로 실습(Rust는 예제 프로젝트 실행 가능).
- **면접 돌파**: "면접 질문(정선판)"을 바로 읽고, 막히는 부분은 "지식 노트 모음"의 해당 장으로 돌아가기.
- **마인드맵 개관**: Java는 먼저 [Baidu 마인드맵 개요](<01_Java/百度脑图/README.md>)로 전체 구조 파악.

## 디렉터리 구조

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
   └─ 示例项目/axum-todo-api/   소스 코드(Cargo 프로젝트)
```

## 명명 및 형식 규칙

- 각 방향은 세 종류 문서로 통일: `<방향> 지식 노트 모음(정리판)`, `<방향> 면접 질문(정선판)`, `<방향> 자주 쓰는 프레임워크와 실전 가이드`(Java는 "Baidu 마인드맵 개요"로 프레임워크 가이드 대체).
- 모든 문서는 `.md`(온라인 열람)와 `.docx`(다운로드·편집) 두 형식을 제공.
- GitHub 단일 파일 미리보기 한도가 약 100 KB이므로, 너무 큰 모음은 주제별로 분할(예: Baidu 마인드맵 모음은 "1 / 2 / 3"권으로 분할).
- 중복 내용 제거: Baidu 마인드맵 각 `.md` 개요는 모두 3권 모음으로 병합; 21개 원본 `.km`는 단일 `百度脑图思维导图合集.km`로 병합.

## 면책 조항

본 저장소의 내용은 개인 학습과 교류 목적으로만 제공됩니다. 도서 저작권은 원저자와 출판사에 있습니다. 정리 내용은 개인 학습 노트이며 누락이 있을 수 있으니 지적을 환영합니다.

---

_최종 정리: 2027-01-01_
