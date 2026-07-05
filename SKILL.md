---
name: high-performance-web-codex
description: Use when Codex designs, builds, reviews, refactors, or optimizes a website, frontend app, backend-for-frontend, API-backed UI, or performance-sensitive web feature. Trigger on requests for silky UI, high performance, clean code, fast loading, smooth interaction, responsive layout, JavaScript/TypeScript frontend work, web architecture, caching, rendering, data loading, reliability, or code-quality tradeoffs. Do not use for native mobile, non-web backend-only work, or pure prose unless it affects a web product.
---

# High Performance Web Codex

Build websites that feel instant, stay maintainable, and fail gracefully. Prefer the simplest working design, but do not be lazy about measurement, accessibility, data correctness, or trust boundaries.

## Load First

Read `references/playbook.md` before making or reviewing substantive web code. Read `references/source-techniques.md` when the task needs book-derived tactics or when improving the skill. For architecture-heavy decisions, also read `references/distillation.md`.

## Operating Loop

1. Identify the user-visible path: first load, navigation, input, animation, data mutation, or failure recovery.
2. Set a concrete budget before coding: bytes, requests, main-thread work, database/API round trips, interaction latency, and visual stability.
3. Remove work before optimizing work: fewer dependencies, fewer requests, less state, less JavaScript, fewer abstraction layers.
4. Use native platform features first: semantic HTML, CSS layout/animation, browser cache, HTTP semantics, forms, constraints, streaming, lazy loading.
5. Implement the smallest readable change that meets the budget.
6. Verify with the cheapest relevant check: build, unit test, browser screenshot, profiler trace, network waterfall, Lighthouse/Web Vitals, or an assert-style self-check.
7. Critique once before finishing: what is slow, fragile, overbuilt, inaccessible, or hard to delete?

## Default Decisions

- Optimize for perceived speed before peak throughput: show useful UI early, keep input responsive, avoid layout shifts, and make loading/error states real.
- Treat the browser main thread as scarce. Avoid long tasks, repeated layout reads/writes, oversized hydration, unnecessary re-renders, and synchronous parsing of large payloads.
- Treat the network as hostile. Reduce round trips, cache with explicit invalidation, compress, paginate, stream, preconnect only when proven useful, and avoid chatty APIs.
- Keep data contracts boring: stable schemas, idempotent mutations, timeouts, retries only where safe, and explicit stale/fresh states.
- Refactor only around the change. Improve names, extract small functions, delete duplication, and add tests at behavior boundaries.

## When Building

1. Start with product flow and constraints, not a component inventory.
2. Pick the least moving architecture that can handle the current data shape.
3. Design loading, empty, error, offline/slow-network, and permission states with the happy path.
4. Make the first screen useful with minimal JavaScript; defer non-critical code and media.
5. Keep interaction local when possible; sync remote state deliberately.

## When Optimizing

1. Reproduce the slow path and name the bottleneck: network, rendering, JavaScript, data, server, or perception.
2. Fix the highest-cost shared cause, not one visible symptom.
3. Re-measure or run an equivalent check. If no measurement is possible, state the proxy used.

## When Reviewing

Lead with blocking issues: user-visible slowness, broken accessibility, data loss risk, security/trust-boundary bugs, and untested behavior changes. Then call out unnecessary complexity and cheaper native alternatives.

## Boundaries

- Do not add a framework, state manager, animation library, cache layer, design system, queue, or service split without a current measured need.
- Do not sacrifice accessibility basics, input validation, security controls, or data-loss prevention for speed.
- Do not hide performance debt behind vague claims. Name the budget and the check.
