# Distillation Audit

Method: adapted from `kangarooking/cangjie-skill` RIA-TV++.

## Sources

- `Web性能权威指南.pdf`: network latency, TCP/TLS/HTTP, browser APIs, critical path thinking.
- `MicrosoftWord-高性能JavaScript编程.doc.epub`: script loading, DOM cost, loops, events, Ajax, deployment practices.
- `JavaScript高级程序设计(第3版).mobi`: JavaScript runtime, DOM/events, objects, functions, browser model.
- `重构：改善既有代码的设计（第2版）.epub`: behavior-preserving refactoring, tests, code smells, small transformations.
- `dokumen_pub_software_engineering_at_google_lessons_learned_from.epub`: sustainable engineering, review, testing, ownership, migration, tooling.
- `数据密集型应用系统设计 .epub`: reliability, scalability, consistency, replication, partitioning, logs, transactions.
- `凤凰架构：构建可靠的大型分布式系统_周志明_Z_Library.epub`: service boundaries, remote calls, microservices, observability, resilience.
- `流畅的Python.mobi`: idiomatic language use, protocols, data model, functions, async/concurrency thinking.
- `Effective_Python...epub`: source is mostly image pages; only table-of-contents text was machine-readable. Its contribution is limited to Pythonic clarity themes also cross-checked against Fluent Python.

## Verified Units

1. **Round-trip removal beats local cleverness**
   Verified across Web Performance, High Performance JavaScript, DDIA, and Phoenix Architecture. Use it for first-load, navigation, and API screen design.

2. **Main-thread discipline**
   Verified across High Performance JavaScript, JavaScript Advanced Programming, and Web Performance. Use it for interaction smoothness, rendering, events, and hydration.

3. **Native platform before custom machinery**
   Verified across browser performance material, Python idiom books, refactoring, and Google engineering. Use it to reject unnecessary dependencies and wrappers.

4. **Behavior-first refactoring**
   Verified across Refactoring and Software Engineering at Google, with support from language idiom books. Use it when touching messy code while preserving delivery speed.

5. **Explicit freshness and consistency**
   Verified across DDIA, Phoenix Architecture, Web Performance caching, and frontend data-loading concerns. Use it for caches, optimistic UI, offline state, retries, and API mutations.

6. **Small observable failure domains**
   Verified across distributed systems books and Google engineering. Use it for timeouts, aborts, retries, graceful degradation, and service/API boundaries.

7. **Readable code is operational leverage**
   Verified across Refactoring, Google engineering, Fluent Python, Effective Python TOC, and JavaScript material. Use it for naming, small functions, tests, and reviewability.

## Rejected Or Limited Units

- Broad "use microservices for scale" was rejected. The sources frame distribution as a tradeoff, not a default.
- Broad "use caching for speed" was limited. Every cache must name freshness, ownership, and invalidation.
- Broad "optimize JavaScript loops" was demoted. Modern web bottlenecks are usually network, rendering, payload, and unnecessary work unless profiling says otherwise.
- Effective Python was not fully distilled because the provided EPUB is image-heavy and not OCR-readable in the current environment.

## Pressure Tests

- Should trigger: "Make this dashboard feel instant on slow 4G."
- Should trigger: "Review this React page for jank and bundle bloat."
- Should trigger: "Design the data loading and caching for this product list."
- Should trigger: "Refactor this web feature without making it slower."
- Should not trigger: "Write a native iOS settings screen."
- Boundary: "Optimize a backend batch job with no web surface." Use backend/system skills instead unless it changes web latency.

## Self-Critique Revision

Initial impulse: create many atomic skills per book. Rejected because the user's goal is a Codex-operational website skill, and many skills would fragment triggering. Final design keeps one triggerable skill with two references, preserving cangjie verification while staying cheap to load.
