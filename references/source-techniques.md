# Source Techniques

This file records the book-derived techniques that feed the skill. It is an operational index, not a book summary.

## Web Performance: The Definitive Guide

- Model latency as a chain: DNS, TCP, TLS, request, response, parsing, rendering. Remove round trips first.
- Use HTTP semantics: cache headers, compression, conditional requests, connection reuse, and multiplexing where supported.
- Keep the critical rendering path short: unblock CSS/JS, size images, avoid blocking script work, and deliver useful content early.
- Pick browser transport deliberately: fetch/XHR for request-response, SSE for server push, WebSocket/WebRTC only when bidirectional or low-latency transport is truly needed.

## High Performance JavaScript

- Treat JavaScript as a scarce main-thread resource: load less, defer non-critical code, and keep handlers short.
- Avoid DOM thrash: batch reads and writes, minimize live collection work, cache selectors only when reused, and prefer document fragments or framework batching.
- Keep loops and data transforms simple; optimize only measured hot paths.
- Use event delegation for repeated elements and remove listeners/timers that outlive their UI.
- Ship minified/compressed assets and split code by route or feature.

## JavaScript Advanced Programming

- Respect the browser model: events, DOM, BOM, prototypes, closures, and async behavior shape performance and correctness.
- Avoid accidental globals, unclear `this`, mutation-heavy shared objects, and closure-retained memory.
- Prefer clear object boundaries and stable interfaces over clever prototype tricks.
- Handle feature differences with capability checks, not browser folklore.

## Refactoring, Second Edition

- Refactor under behavior protection: tests first when behavior matters, then small reversible transformations.
- Attack code smells that slow change: long functions, duplicated logic, large classes/modules, shotgun surgery, primitive obsession, and unclear names.
- Separate behavior changes from reshaping when cheap.
- Extract only when it clarifies current code; do not create abstractions for imaginary variants.

## Software Engineering At Google

- Optimize for code that will be read, reviewed, changed, and migrated by others.
- Prefer simple APIs, ownership clarity, automated tests, readable reviews, and incremental migration plans.
- Make large changes mechanical and staged; keep compatibility until callers move.
- Tooling should remove repeated human judgment, not add process theater.

## Designing Data-Intensive Applications

- State the target property: reliability, scalability, maintainability, consistency, latency, or availability.
- Name every consistency tradeoff. Caches, replicas, queues, and partitions create stale reads and ordering problems.
- Make mutations idempotent where retries are possible.
- Use logs, streams, and durable boundaries when workflows must survive partial failure.
- Design data models around query shape and evolution, not only storage neatness.

## Phoenix Architecture

- Remote calls are not local calls: timeouts, retries, circuit breakers, idempotency, tracing, and degradation are part of the design.
- Split services only when ownership, scaling, deployment, or fault isolation already justifies the cost.
- Prefer observable failure domains over hidden coupling.
- Design APIs with compatibility and evolution in mind.

## Fluent Python

- Use language protocols and idioms instead of custom ceremony.
- Keep functions small, composable, and explicit about side effects.
- Prefer built-in collections, iterators, context managers, decorators, and standard library tools before custom infrastructure.
- Treat concurrency/async as a design boundary: keep blocking work out of event loops and make cancellation/cleanup explicit.

## Effective Python

The provided EPUB is mostly image pages, so only the table of contents was machine-readable. Distilled usable signals are limited and cross-checked with Fluent Python:

- Follow style conventions and clear naming.
- Replace complex expressions with helper functions.
- Know text/bytes boundaries.
- Prefer comprehensions and built-ins when they stay readable.
- Use exceptions, context managers, and standard library tools deliberately.
