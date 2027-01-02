# Contributing to programming-knowledge-base

欢迎纠错、补充面试题或新增 Java / Go / Rust 主题笔记！

## 内容规范

1. 尽量保持既有目录结构：`00_索引/`、`01_Java/`、`02_Go/`、`03_Rust/`。
2. Markdown 标题层级清晰，代码块务必标注语言类型（如 `java`、`go`、`rust`）。
3. 涉及版本特性或 GC / 内存机制演进时，请标注具体版本号（如 JDK 21、Go 1.24、Rust Edition 2024）。
4. **不要提交受版权保护的书籍 PDF 或商业课程资料**。
5. 如修改了可运行示例（如 `03_Rust/示例项目/axum-todo-api`），请在提交前运行 `cargo check` / `cargo test`。