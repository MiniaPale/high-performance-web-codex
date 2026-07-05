# High Performance Web Playbook

## Budgets

Use these as defaults until the product or repo has stricter numbers:

- First useful UI: under 1.5 s on a normal laptop and good network; under 3 s on a mid mobile/slow 4G profile.
- Interaction: visible response under 100 ms; avoid tasks over 50 ms on the main thread.
- Layout stability: reserve media/control space; avoid content jumping after data arrives.
- JavaScript: ship only what the route needs; split route/tool code; remove unused dependencies before tuning.
- Data: one request beats many; paginate/stream large lists; cache reads separately from mutations.

## Build Rules

1. **HTML first**
   Use semantic elements, real buttons/links/forms, browser validation where sufficient, and accessible names. JavaScript should enhance, not fake, native behavior.

2. **CSS before JavaScript**
   Use CSS for layout, responsive behavior, hover/focus, and simple animation. Animate `transform` and `opacity`; avoid layout-triggering animation.

3. **Render less**
   Keep component trees shallow, memoize only measured hot paths, virtualize long lists, batch state updates, and keep expensive derived data out of render.

4. **Move work off the critical path**
   Inline only truly critical CSS, lazy-load below-fold media, defer non-critical scripts, prefetch only high-confidence next routes, and postpone analytics/widgets.

5. **Make loading honest**
   Use skeletons only when shape is stable. Prefer immediate partial content, optimistic local feedback for safe mutations, and clear retry/recovery actions.

6. **Cache deliberately**
   Name the owner of freshness. Use HTTP cache for static assets, app/query cache for server data, and local storage only for small recoverable state. Every cache needs invalidation or expiry.

7. **Design API shape for screens**
   Avoid N+1 UI waterfalls. Return exactly what the screen needs, with stable IDs, pagination cursors, server-side filtering, and cheap conditional requests where useful.

8. **Keep failures local**
   Time out remote calls, abort stale requests, retry only idempotent work, preserve user input on failure, and make empty/error states actionable.

9. **Refactor by behavior**
   Tests pin behavior; refactors change shape. If a refactor and behavior change are both needed, separate them when cheap.

10. **Delete ceremony**
    Avoid one-use abstractions, config for constants, wrappers over native APIs, and premature service boundaries. Add them only when duplication or risk is already real.

## Usability And Polish

- Make every control obvious, reachable by keyboard, and stable under hover, focus, loading, and error states.
- Give immediate local feedback for taps, typing, drag, save, upload, delete, and navigation.
- Reserve dimensions for media, boards, toolbars, counters, and dynamic labels so the interface does not jump.
- Prefer fewer, clearer choices on the primary path; move rare controls behind menus or secondary panels.
- Keep copy short and concrete. Buttons should say the action; errors should say what happened and what to do next.
- Test the smallest and widest likely viewports. Text must not overlap, clip, or become unreadably tiny.

## Performance Triage

- Slow first load: inspect bundle size, blocking scripts/styles, image sizes, font loading, cache headers, server TTFB, and request count.
- Janky interaction: inspect long tasks, render count, layout thrash, expensive event handlers, sync JSON parsing, and oversized DOM.
- Slow navigation: inspect route code split, data waterfall, cache hit rate, prefetch accuracy, and duplicate requests.
- Slow data screens: inspect query shape, pagination, indexes, serialization size, and client-side filtering of large datasets.
- Flaky UX: inspect race conditions, aborted requests, stale cache writes, optimistic update rollback, and missing disabled/pending states.

## Source-Distilled Heuristics

- From web performance: latency compounds across DNS, TCP, TLS, request, response, parse, render. Remove round trips before micro-optimizing code.
- From high-performance JavaScript: DOM access, script loading, loops, closures, timers, and event handlers matter because they compete for one user-facing thread.
- From refactoring: readable structure is a performance feature for teams; it lets future fixes hit the real bottleneck without fear.
- From Software Engineering at Google: code is read and changed more than written. Optimize for sustainable ownership, reviewability, tests, and migrations.
- From DDIA and Phoenix Architecture: caching, replication, queues, and distribution buy speed or availability by spending complexity. State the consistency tradeoff.
- From Fluent/Effective Python: use language idioms and standard protocols. Small clear functions beat clever expression piles.

## Self-Critique Pass

Before finalizing web code, answer:

1. What user-visible budget did this improve or protect?
2. What work did I remove instead of optimizing?
3. What happens on slow network, failed request, duplicate click, stale data, and small screen?
4. Is any abstraction used once?
5. Is there a cheaper native/browser/server feature?
6. What check would fail if the important behavior regressed?
