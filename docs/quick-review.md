# Quick Review — Cheat Sheet

> Read this the morning of your interview.  
> For each section: cover the answer, say the bullets aloud. If you stumble, re-read that answer.

---

## JavaScript

### CRP & Rendering

**Critical Rendering Path**
- CRP directly affects FCP, LCP, INP
- DOM → CSSOM → Render Tree → Layout → Paint → Composite
- Staff responsibility: define org-wide standards, enforce via CI, monitor via RUM

**CSS blocks rendering / JS blocks parsing**
- CSS blocks rendering — browser needs complete CSSOM before Render Tree
- `defer`: parse first, execute in order after. Best default for app scripts
- `async`: parallel download, execute immediately. Good for analytics
- Classic sync script: blocks parser. Never in critical path

**Critical CSS**
- Inline critical, async-load the rest
- Automate extraction in build pipeline — manual doesn't scale
- Re-audit when design tokens or layout structure changes

**Images**
- Not a render-blocker but critical for LCP and CLS
- `loading="lazy"` for below-fold, `fetchpriority="high"` for LCP image
- Always set explicit `width` and `height` to prevent CLS

**Layout thrashing**
- Read all geometry first, then write all styles — never interleaved
- `offsetWidth`, `getBoundingClientRect`, `scrollTop` are layout-triggering reads
- Use `requestAnimationFrame` to align writes with frame boundaries
- `ResizeObserver` / `IntersectionObserver` for reactive measurement without polling

**Bundle size**
- Cost = download + parse + execute. All three matter
- Mobile CPU is the real bottleneck for most global users
- INP degrades when main thread is blocked by large JS evaluation
- Enforce budgets in CI. Module federation for MFE shared dep deduplication

**Core Web Vitals**
- LCP < 2.5s: preload, SSR, modern image formats, no render-blocking above fold
- INP < 200ms: break long tasks, Web Workers, `startTransition`
- CLS < 0.1: explicit image dimensions, reserve space for async content
- Measure in production with `web-vitals` library + RUM dashboard
- Staff: own SLOs and enforce regression detection in CI

---

### Event Loop & Async

**Event loop priority**
- Sync → all microtasks drain → [render opportunity] → one macrotask → repeat
- Microtasks: Promises, `queueMicrotask`, MutationObserver
- Macrotasks: setTimeout, setInterval, I/O callbacks, rAF
- Promise chain flood can starve rendering — React 18 yields via `MessageChannel`

**setTimeout(fn, 0)**
- "0ms" = earliest possible future macrotask, not now
- `queueMicrotask` for sub-macrotask scheduling (lower overhead)
- `requestAnimationFrame` for visual work (aligned to render cycle)
- `scheduler.yield()` for chunking long tasks cooperatively

**Promises**
- Preferred: structured flow, centralized error propagation, composable
- `unhandledrejection` event for global Promise error monitoring in production
- `Promise.all`: all-or-nothing. `Promise.allSettled`: all outcomes, never throws
- `Promise.race`: first to settle. `Promise.any`: first to succeed

**async/await pitfalls**
- Sequential awaits when parallel possible → use `Promise.all([a, b])`
- Missing `await` = floating Promise — use `no-floating-promises` ESLint rule
- `forEach + async` is broken — use `for...of` or `Promise.all(map(...))`
- Catch to handle, re-throw the rest — never swallow unknown errors silently

**Retry / Cancellation / Deduplication**
- Retry: exponential backoff + jitter prevents thundering herd
- Cancellation: `AbortController` — always handle `AbortError` separately
- Deduplication: `Map` of in-flight Promises, delete in `.finally()`
- Concurrency limit: `Promise.race` on active Set

---

### Memory

**Garbage collection**
- GC = reachability, not reference counting (no circular reference bugs)
- V8: young generation (Scavenge, fast) + old generation (Mark-Sweep, expensive)
- GC pauses are the enemy of smooth 60fps — minimize long-lived allocation in hot paths

**Memory leaks**
- Forgotten event listeners (always `removeEventListener` / cleanup in `useEffect` return)
- Closures holding large objects unintentionally
- Detached DOM nodes still referenced in JS variables
- Unbounded Maps/caches that grow forever — use `WeakMap` or LRU eviction
- Timers and intervals never cleared (`clearInterval` on unmount)
- DevTools: Heap Snapshot comparison + retainer tree

**WeakMap / WeakSet**
- Keys held weakly — entry auto-removed when key is GC'd
- Use for: DOM node caches, per-object metadata, object-keyed memoization
- Not iterable, no `.size` — by design

**Hot path optimization**
- No allocation in animation frames or tight loops
- Object pooling for frequently created/destroyed objects
- Typed arrays (`Float32Array`, `Int32Array`) for numeric-heavy data
- Profile with Chrome Performance tab — look for GC pauses (grey bars) in flame chart

---

### Language Fundamentals

**Closures**
- Function retains access to outer scope variables after that scope returns
- Foundation of: private state, factory patterns, React hooks
- Watch for unintended retention of large objects → memory leaks

**Currying**
- `f(a, b, c)` → `f(a)(b)(c)` — chain of unary functions
- Enables partial application and reusable function factories
- Used in middleware pipelines, Redux selectors, event handler factories

**`call` / `apply` / `bind`**
- `call`: invoke now, spread args
- `apply`: invoke now, array args
- `bind`: return new function with pre-bound context, invoke later
- Arrow functions capture `this` lexically — no binding needed

**Type coercion**
- `+` with a string = concatenation. All other arithmetic coerces to number
- `null` → 0, `undefined` → NaN, `false` → 0, `true` → 1, `[]` → 0, `{}` → NaN
- Always use `===`. Only acceptable `==` idiom: `x == null` (catches null + undefined)
- `NaN !== NaN` — use `Number.isNaN()`

**Falsy / Truthy**
- Falsy: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`
- `[]` and `{}` are **truthy** — always check `.length` not truthiness
- `{count && <X />}` in JSX renders `"0"` when count is 0 — use `count > 0 &&`

**`??` vs `||`**
- `||` swallows all falsy including `0` and `""`
- `??` (nullish coalescing) only swallows `null` and `undefined`
- Use `??` for defaults when `0`, `false`, `""` are valid values

---

## TypeScript

### Type System

**`interface` vs `type`**
- `interface`: object shapes, extendable, declaration-mergeable — prefer for public contracts
- `type`: unions, intersections, computed types — required for complex type logic
- Never mix randomly — define one team convention and stick to it

**Structural typing**
- TypeScript checks shape, not name — two unrelated interfaces with the same shape are assignable
- Excess property checking only applies to object literals (not variable assignments)
- Use branded types to enforce semantic identity: `type UserId = string & { readonly __brand: "UserId" }`

**Discriminated unions**
- Shared literal field + union → TypeScript narrows automatically in switch/if
- Use `assertNever(x: never): never` as default case for exhaustiveness checking
- New status variants become compile errors at every unhandled switch — far better than runtime bugs

---

### Generics

**When to use generics**
- When: logic is same, type varies, relationship must be preserved (input type flows to output type)
- Avoid: single-use `T` with no constraint — that is just `any` with extra steps

**Constraints**
- `extends` constrains what types are accepted
- `K extends keyof T` is the pattern for type-safe property access
- `T extends { id: number }` to require a specific shape

**Conditional types + `infer`**
- Conditional types = type-level ternary: `T extends Promise<infer U> ? U : T`
- `infer` extracts a type from within a conditional — used to unwrap Promise, Array, etc.
- Generic defaults prevent repetitive type arguments: `interface Page<Meta = DefaultMeta>`

**Generic React components**
- Type flows from usage, not component internals: `function Select<T>({ options }: SelectProps<T>)`
- Common in design systems: `Table<T>`, `List<T>`, `Select<T>`, `Autocomplete<T>`
- Arrow functions need `<T,>` in `.tsx` to avoid JSX ambiguity

---

### Utility Types

**Essential utilities**
- `Partial<T>` for patch/update payloads — all fields optional
- `Omit<T, "id">` for create payloads — strip generated fields before sending to API
- `Pick<T, "id" | "name">` for projections — subset of a type
- `Record<K, V>` for typed maps and dictionaries

**Filtering unions**
- `Extract<Status, "loading" | "success">` — keep matching members
- `Exclude<Status, "idle" | "loading">` — remove matching members

**Deriving types from functions**
- `ReturnType<typeof fn>` + `Awaited<T>` to get async function return type
- `Parameters<typeof fn>` to get function argument types
- Derive types from existing functions — avoids duplication and drift

**Custom utilities**
- `DeepPartial<T>`: recursively optional — `{ [K in keyof T]?: DeepPartial<T[K]> }`
- `PickByValue<T, V>`: pick fields matching a value type — uses key remapping with `as`
- `NonNullableFields<T>`: strip null/undefined from all fields

**Mapped + template literal types**
- Mapped types transform every key: `[K in keyof T as ...]`
- Template literal types: string manipulation at type level — `type EventName<T extends string> = \`on${Capitalize<T>}\``
- Used in design systems to generate typed handler prop names automatically

---

### Org-Level TypeScript

- `"strict": true` is non-negotiable — no exceptions for new code
- Generate types from API specs (`openapi-typescript`, `graphql-code-generator`, `z.infer`)
- Shared type packages for monorepos/microfrontends — prevents silent type drift
- `satisfies` operator: validates value matches type without widening it (TS 4.9+)
- Migrating existing codebases: use `// @ts-strict-ignore` as temporary scaffolding, reduce over time

---

## React

### Rendering & Fiber

**What happens when state changes**
- Render phase: interruptible, computes what changes (work-in-progress Fiber tree)
- Commit phase: synchronous, three sub-phases — before-mutation → mutation → layout
- `useLayoutEffect` → after DOM mutation, before paint (use for DOM measurements)
- `useEffect` → after paint, outside commit phase (use for side effects)

**React Fiber**
- Old stack reconciler: synchronous, blocks main thread for large trees
- Fiber: linked list of work units — scheduled, pauseable, resumeable, prioritizable
- Render phase interruptible; commit phase is not
- Foundation for: Suspense, transitions, concurrent rendering, Server Components

**Lanes and priority**
- Lanes = bitmask priority system (sync > input > transition > idle)
- `startTransition` → marks update as non-urgent (low-priority lane), interruptible and abandonable
- `useDeferredValue` → renders with stale value until React has time to commit new one
- Both keep urgent interactions (typing/clicking) snappy during expensive renders

**Automatic batching (React 18)**
- All state updates batched automatically — including inside setTimeout, Promises, native handlers
- `flushSync` to opt out and force synchronous render (rare)
- Always use functional updates when next state depends on current: `setCount(prev => prev + 1)`

---

### Hooks & Memoization

**`useMemo` vs `useCallback`**
- `useMemo` → memoizes a computed value
- `useCallback` → memoizes a function reference (identity)
- Only useful when passed to `React.memo` children or used as `useEffect` dependency
- Both add overhead: dependency array allocation + comparison on every render

**When NOT to memoize**
- Cheap computations where overhead > benefit
- When the real fix is better state colocation or component splitting
- Profile with React DevTools Profiler before optimizing
- React Compiler (Forget) automates most of this — write clean code first

**Keys**
- Key = identity, not position — they diverge when list order changes
- Index key causes state attached to wrong item on reorder
- Index acceptable only for truly static, never-reordered lists
- Use stable IDs from backend/domain model

---

### Data Fetching & Suspense

**Fetch patterns**
- Fetch-on-render: waterfall — each child waits for parent to render before starting fetch
- Render-as-you-fetch: initiate at route/loader layer before render begins, components suspend if not ready
- Modern routers (Next.js App Router, TanStack Router) implement render-as-you-fetch natively

**Suspense**
- Declarative loading boundary — replaces scattered `if (loading)` checks
- Enables progressive rendering and streaming SSR
- Internally: pending read throws Promise → boundary catches → shows fallback → retries on resolve
- `use()` hook in React 19 exposes this contract directly

**Error Boundary**
- Suspense handles pending. Error Boundary handles errors (class component or `react-error-boundary`)
- Always pair both: `<ErrorBoundary><Suspense fallback={<Sk />}><Component /></Suspense></ErrorBoundary>`

---

### State Management

**Decision map**
- Local component state → `useState` / `useReducer`
- Server/async state → React Query / SWR (handles caching, refetch, stale-while-revalidate)
- Simple global UI state → Context (low-frequency) or Zustand (selector-based, avoids over-render)
- Complex multi-team, predictable state → Redux Toolkit
- URL state → router params / search params

**Context performance**
- Every consumer re-renders on any context value change
- Split contexts by update frequency — coarse context is the #1 React perf killer
- Zustand selector pattern: `const count = useStore(state => state.count)` — only re-renders when count changes

**Rendering strategies**
- CSR: rich interactivity, weaker first-load / SEO
- SSR: better first paint + SEO for dynamic content per-request
- SSG: fastest/cheapest for static content (served from CDN)
- ISR: SSG freshness without full rebuild — revalidates in background
- Choose per route, not per application

**React Server Components**
- Zero client-side JS footprint — never shipped to browser bundle
- Can `async/await` directly, access DB/FS — no API layer needed
- Cannot use hooks, event handlers, or browser APIs
- `"use client"` marks boundary — everything below is client bundle
- Passes only serializable props to client components

---

## MFE

**Core mental model**
- MFE is an organizational solution, not a performance solution
- Shell owns: routing, auth, shared nav, error boundaries
- Remotes own: feature slice UI, BFF, backend API (vertical ownership)
- Module federation: shared deps (React, router) loaded once — no duplication

**When to use MFE**
- 3+ teams that block each other on deploys
- Independent deployment requirements
- Different release cadences per feature area
- Not for: single team, early-stage product — monolith first

**Cross-MFE communication**
- Custom events: decoupled, no shared state, best default
- Shared store (Zustand/Redux): tight coupling, avoid unless necessary
- URL/query params: shareable, bookmarkable, SSR-compatible
- Never import across MFE boundaries at runtime — version conflicts

**Performance**
- `singletonPlugin` for shared deps — prevents duplicate React instances
- Lazy load remotes — don't load all on shell boot
- Error boundaries per remote — one remote failure must not crash shell
- Bundle budgets per MFE enforced in CI

---

## System Design

**RADIO framework**
- **R**equirements: functional + non-functional + constraints
- **A**rchitecture: component diagram, data flow, key decisions
- **D**ata model: entities, relationships, normalization
- **I**nterface: API shape, events, component contracts
- **O**ptimisations: caching, CDN, lazy loading, perf budgets

**Caching layers**
- Browser cache: `Cache-Control: max-age, stale-while-revalidate`
- Service Worker: cache-first for assets, network-first for API
- CDN: edge caching, geo-distribution, cache invalidation on deploy
- In-memory: React Query / SWR stale-while-revalidate for server state

**Real-time patterns**
- Polling: simple, high latency, wasteful at scale
- Long-polling: lower latency, connection overhead
- WebSocket: bidirectional, low latency — use for chat, collaborative editing
- SSE: server → client only, auto-reconnect, HTTP/2 compatible — use for feeds, notifications

**API design**
- REST: resource-based, cacheable, widely understood
- GraphQL: client-specified fields, avoids over/under-fetching, complex caching
- BFF (Backend For Frontend): tailored API per client surface — reduces over-fetching without GraphQL complexity

**Observability**
- Error tracking: Sentry (capture + group + alert)
- RUM: Datadog / New Relic — Web Vitals in production
- Distributed tracing: OpenTelemetry for frontend-to-backend correlation
- Synthetic monitoring: Playwright checks running in production
- Staff: own the dashboard, own the SLOs, connect metric regressions to deploys automatically

---

## CSS

### Box Model

- `content-box`: width = content only. Padding + border added on top.
- `border-box`: width includes padding + border. Predictable layout math.
- Set globally via `*, *::before, *::after` reset — not opt-in per component.

### BFC & Display

- BFC: independent layout region. Contains floats, prevents margin collapse crossing.
- Created by: `display: flow-root` (preferred), `overflow != visible`, flex/grid containers.
- `display: flow-root` is the clean modern way — no side effects.

### Flexbox vs Grid

- Flexbox: one axis. Content-driven sizing. Nav, toolbars, card internals.
- Grid: two axes. Layout-driven placement. Page structure, card grids.
- `repeat(auto-fill, minmax(200px, 1fr))` — responsive grid without media queries.
- Compose: Grid for layout, Flexbox for components inside it.

### Positioning & Stacking Context

- `z-index` only works within the same stacking context.
- Stacking context created by: positioned element with z-index, opacity < 1, transform, filter, `isolation: isolate`.
- Modal portals escape stacking context — that is the architectural reason for portals.
- `isolation: isolate` is the explicit, clean way to create a stacking context.

### Specificity & Cascade

- Specificity: ID > class/attr/pseudo-class > element. Inline style beats all.
- Cascade order: `!important` > inline > ID > class > element.
- `@layer` defines explicit cascade order between style groups — eliminates specificity wars.
- Never use `!important` except in utility classes or to override third-party styles.

### Custom Properties

- CSS custom properties: `--name: value` defined, `var(--name)` consumed.
- Live at runtime — JS can update them, no rebuild required.
- Scope follows the cascade — override at any level.
- Design tokens should ALL be CSS variables. Hardcoded values are a design system smell.
- Dark mode = `[data-theme="dark"]` override of token values. No JS for styling.

### Animations & Performance

- Compositor-safe: `transform`, `opacity`. Animate only these for 60fps.
- `width/height/margin` → layout. `background-color` → paint. Both are expensive.
- FLIP: animate position using `transform` not `top/left`.
- `will-change`: use sparingly, promotes layer to GPU. Memory cost is real.

### CSS Architecture

- BEM: naming convention, no tooling, global scope. Works everywhere.
- CSS Modules: build-time scoping, regular CSS, no runtime cost.
- CSS-in-JS: dynamic styling, runtime cost, SSR complexity.
- Tailwind: utility-first, no CSS growth at scale, verbose markup.
- Staff decision: SSR requirements + team size + design system maturity drive the choice.

### Responsive Design

- Media queries: respond to viewport. Good for page-level breakpoints.
- Container queries: respond to parent container. Good for reusable components.
- `container-type: inline-size` registers the containment context.
- `clamp(min, fluid, max)` for fluid typography without breakpoints.
- Use `prefers-reduced-motion`, `prefers-color-scheme` in media queries for accessibility.

### Font Loading

- `font-display: swap` → shows fallback immediately, risk of CLS on swap.
- `font-display: optional` → no layout shift, best for performance. Use for body text.
- Size-adjusted fallback (`ascent-override`, `size-adjust`) — matches fallback metrics to web font.
- `<link rel="preload">` for critical fonts — reduces FOIT.

### contain & content-visibility

- `contain: layout paint` — changes inside don't trigger layout recalc outside.
- `content-visibility: auto` — browser skips rendering off-screen elements entirely.
- `contain-intrinsic-size` — reserve space to prevent CLS when content appears.
- Free perf for long-page layouts — ship it in the design system by default.
- For 10k+ items: combine with React windowing.
