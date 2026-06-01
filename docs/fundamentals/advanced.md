# Staff-Level Supplements

> JavaScript/browser performance, React architecture, security, testing, and architect-level platform topics.

---

# PART 1: JAVASCRIPT & BROWSER PERFORMANCE

---

## Q1) How does the Event Loop impact Interaction to Next Paint (INP)?

The event loop is the scheduler that governs everything a browser does on the main thread. It processes the current synchronous call stack, then exhausts the **entire** microtask queue (Promises, `queueMicrotask`, `MutationObserver` callbacks) before moving to the next macrotask or rendering opportunity. This means that a flood of chained Promises or a single Long Task (>50ms) can prevent the browser from processing user input or committing a new frame — directly degrading INP.

Senior engineers identify Long Tasks using Chrome DevTools' Performance tab (red bars). Staff engineers go further: they encode yielding strategies into the architecture so no single feature can accidentally starve the event loop. `scheduler.yield()` is the modern, cooperative primitive for breaking up work; `setTimeout(fn, 0)` is the legacy equivalent. The key insight is that INP is not a rendering metric — it is a scheduler health metric.

```js
// Breaking a long synchronous task into chunks with scheduler.yield()
async function processLargeDataset(items) {
  const results = [];
  for (let i = 0; i < items.length; i++) {
    results.push(heavyTransform(items[i]));
    // Yield to browser every 50 items so input events can be processed
    if (i % 50 === 0) await scheduler.yield();
  }
  return results;
}
```

**Staff-level note:** At org scale, the question is not "did I yield?" but "does our build pipeline enforce that no bundle introduces Long Tasks?" Staff engineers set a performance budget in CI (e.g., no single chunk >150kb uncompressed), use `PerformanceObserver` with `longtask` entry type in RUM to alert on regressions, and own the playbook for bisecting an INP regression from a feature deploy.

### Quick recall
- Sync → all microtasks drain → [render opportunity] → one macrotask → repeat.
- Microtask flood (recursive Promises) can starve rendering just like a long sync task.
- `scheduler.yield()` is the modern cooperative yielding primitive; `setTimeout(0)` is the fallback.
- INP = scheduler health. Long Tasks >50ms are the enemy.
- Staff: instrument `longtask` PerformanceObserver in RUM, enforce budgets in CI.

---

## Q2) How do you architect a site to minimize Layout Thrashing?

Layout thrashing occurs when code repeatedly alternates between writing DOM styles and reading layout geometry (e.g., `offsetWidth`, `getBoundingClientRect`, `scrollTop`) in a loop. Each read after a pending write forces the browser to perform a synchronous reflow to resolve the up-to-date geometry — this is known as Forced Synchronous Layout and it destroys frame rate.

The micro-fix is mechanical: batch all reads first, then all writes. The Staff-level fix is architectural: enforce compositor-safe animations across the entire design system so the problem cannot be introduced in the first place. Moving animations to `transform` and `opacity` bypasses the Layout and Paint stages entirely — they run on the Compositor thread and cannot cause thrashing. CSS `contain: layout` isolates subtrees so changes inside cannot trigger reflow outside.

```js
// Bad — thrashing: forces layout on every iteration
elements.forEach(el => {
  el.style.width = el.offsetWidth + 10 + 'px'; // write then read in same loop
});

// Good — batch reads first, then writes
const widths = elements.map(el => el.offsetWidth);       // all reads
elements.forEach((el, i) => {
  el.style.width = widths[i] + 10 + 'px';                // all writes
});

// Best for scroll/resize — use observers, not polling
const ro = new ResizeObserver(entries => {
  // Triggered by actual size changes, not polling getBoundingClientRect in scroll handler
  entries.forEach(entry => updateLayout(entry.contentRect));
});
ro.observe(container);
```

**Staff-level note:** At design system scale, the fix is to enforce `transform`/`opacity` for all motion via a linting rule or design token constraint so individual engineers cannot accidentally ship `transition: width`. `ResizeObserver` and `IntersectionObserver` exist precisely to eliminate the scroll event + `getBoundingClientRect` polling pattern at the architectural level.

### Quick recall
- Read all geometry first, then write all styles — never interleaved in a loop.
- `offsetWidth`, `getBoundingClientRect`, `scrollTop` are layout-triggering reads.
- `transform`/`opacity` are compositor-only — no layout recalc, 60fps guaranteed.
- `contain: layout paint` isolates subtrees from global reflow.
- `ResizeObserver` / `IntersectionObserver` replace scroll polling patterns.
- Staff: encode these constraints into the design system via linting and token conventions.

---

## Q3) Why is JS Bundle Size a proxy for device-specific performance?

Bundle size is not just a network problem — it is a CPU problem with three distinct cost phases: **download**, **parse**, and **execution**. Network cost scales with connection speed; parse and execution cost scales with device CPU. On lower-end Android devices (which represent a substantial portion of global users), parsing and compiling a 1MB JS bundle can take 3–5 seconds even after the bytes have arrived. This is why identical bundle sizes produce wildly different Time to Interactive numbers across device tiers.

Beyond initial load, large bundles also degrade INP: evaluating JS during hydration or route transition creates Long Tasks that block the main thread from processing user input. A Staff engineer treats bundle size as a leading indicator of device-tier performance — a proxy metric that predicts experience on P75 and P90 devices before field data confirms it. Code splitting (dynamic `import()`), tree shaking (ESM static analysis), and Module Federation (shared deps across MFEs) are the primary architectural levers.

```js
// Route-level code splitting — bundle evaluated only when route is activated
const SettingsPage = lazy(() => import('./pages/Settings'));

// Feature-level splitting — non-critical feature loaded on demand
async function loadChartLibrary() {
  const { Chart } = await import('./lib/chart'); // loaded only when user opens chart view
  return new Chart(container, config);
}
```

**Staff-level note:** At org scale, bundle size management requires systematic tooling: enforce `bundlesize` or Webpack `performance.maxAssetSize` in CI to catch regressions before merge; run `webpack-bundle-analyzer` or `vite-bundle-visualizer` in the build pipeline; track bundle trends in an observability dashboard. Audit third-party dependencies for size/cost before adoption — `moment.js` vs `date-fns` vs `Temporal` is a canonical example of the difference. Module Federation enables shared React, router, and design system instances across MFEs so those are not duplicated in every app bundle.

### Quick recall
- JS cost = download + parse + execute. All three matter independently.
- Mobile CPU is the real bottleneck for global P75 users — not network.
- INP degrades when main thread is blocked by large JS evaluation during hydration.
- Route splitting (`lazy` + `import()`) and tree shaking are the primary bundle levers.
- Staff: enforce budgets in CI, track trends in observability, audit third-party deps.
- Module Federation for MFE shared dep deduplication.

---

## Q4) What are Web Workers and when should you offload computation to them?

The main thread in a browser handles everything: layout, paint, JavaScript execution, event handling, and user input. Any computation that takes more than ~50ms is a Long Task that degrades INP. **Web Workers** run JavaScript on a separate OS thread — completely off the main thread — communicating with it via `postMessage` and `onmessage`. They cannot access the DOM, `window`, or most browser APIs, but they can run pure CPU-bound computation without affecting user interaction responsiveness.

Good candidates for Worker offloading: image/video processing, cryptographic operations, data parsing (large JSON, CSV, binary formats), search/filtering over large datasets, ML inference. Poor candidates: anything that needs the DOM, anything trivial (the overhead of message serialization exceeds the benefit for small tasks). For high-frequency data sharing without serialization overhead, `SharedArrayBuffer` + `Atomics` allows zero-copy shared memory between the main thread and Workers.

```js
// main.js
const worker = new Worker(new URL('./heavy-worker.js', import.meta.url), { type: 'module' });

worker.postMessage({ items: largeDataset });
worker.onmessage = (e) => {
  renderResults(e.data.results); // only DOM work back on main thread
};

// heavy-worker.js
self.onmessage = (e) => {
  const results = e.data.items.map(heavyTransform); // runs off main thread
  self.postMessage({ results });
};

// SharedArrayBuffer for high-frequency zero-copy sharing (e.g., audio worklets, game loops)
const sab = new SharedArrayBuffer(Int32Array.BYTES_PER_ELEMENT * 1024);
const shared = new Int32Array(sab);
// Worker writes, main thread reads — use Atomics.load/store for safe concurrent access
Atomics.store(shared, 0, 42);
const value = Atomics.load(shared, 0);
```

**Staff-level note:** `SharedArrayBuffer` requires cross-origin isolation headers (`Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: require-corp`) because it re-enables Spectre-class timing attacks if misused. For most applications, simple `postMessage` with structured cloning is sufficient. The Staff-level decision is: establish a Worker pool pattern (reuse Workers rather than spawning per-task), define the interface contract for Worker messages in TypeScript, and decide which computation categories belong in Workers as an architecture convention — not a per-engineer judgment call.

### Quick recall
- Web Workers run JS on a separate thread — no DOM access, but zero main-thread impact.
- `postMessage` / `onmessage` for communication (structured clone serialization overhead).
- Good for: heavy data transforms, crypto, search, image processing, ML inference.
- `SharedArrayBuffer` + `Atomics` for zero-copy shared memory (requires COOP/COEP headers).
- Staff: Worker pool pattern, TypeScript message contracts, team-wide conventions on what belongs in Workers.

---

## Q5) What are Service Workers and what are the key caching strategies?

A Service Worker is a script that runs in a background thread separate from the page, acting as a programmable network proxy. It intercepts all fetch requests from the page and can respond from a cache, the network, or a combination. The lifecycle (`install` → `activate` → `fetch`) gives precise control over when new versions take effect. Service Workers enable offline support, push notifications, and background sync — critical for PWAs and resilient web apps.

The four canonical caching strategies each optimize for different trade-offs between freshness and availability:

- **Cache-first**: respond from cache immediately; fall back to network if not cached. Best for static assets that change infrequently (fonts, images, versioned JS/CSS).
- **Network-first**: try network; fall back to cache if network fails. Best for API responses where freshness matters but offline fallback is acceptable.
- **Stale-while-revalidate**: respond from cache immediately (fast), then update the cache in the background from the network. Best for content that tolerates slight staleness (news feeds, product listings).
- **Cache-only / Network-only**: edge cases for fully static offline assets or data that must never be stale.

```js
// service-worker.js
const CACHE_NAME = 'app-v1';
const STATIC_ASSETS = ['/app.js', '/styles.css', '/fonts/inter.woff2'];

self.addEventListener('install', (e) => {
  e.waitUntil(
    caches.open(CACHE_NAME).then(cache => cache.addAll(STATIC_ASSETS))
  );
});

self.addEventListener('fetch', (e) => {
  const url = new URL(e.request.url);

  // Cache-first for static/versioned assets
  if (STATIC_ASSETS.some(asset => url.pathname.endsWith(asset))) {
    e.respondWith(
      caches.match(e.request).then(cached => cached ?? fetch(e.request))
    );
    return;
  }

  // Stale-while-revalidate for API responses
  if (url.pathname.startsWith('/api/')) {
    e.respondWith(
      caches.open(CACHE_NAME).then(async cache => {
        const cached = await cache.match(e.request);
        const networkFetch = fetch(e.request).then(res => {
          cache.put(e.request, res.clone());
          return res;
        });
        return cached ?? networkFetch; // respond with cached immediately, update in background
      })
    );
  }
});
```

**Staff-level note:** Service Worker versioning is the most common source of stale-deployment bugs. When a new SW is installed, it enters `waiting` state until all existing tabs close. `skipWaiting()` + `clients.claim()` forces immediate activation but can cause version skew if a tab was mid-session. The Staff-level decision is a controlled activation strategy: prompt the user to reload, or use a stale-while-revalidate approach for the SW itself so updates roll in gracefully. Workbox (from Google) abstracts these patterns with a strategy API — appropriate for production use.

### Quick recall
- Service Worker: background thread, intercepts all fetches, enables offline and push.
- Cache-first: static assets. Network-first: fresh API data with offline fallback.
- Stale-while-revalidate: respond instantly from cache, update in background. Best balance.
- Lifecycle: `install` → `waiting` → `activate` → `fetch`. New SW waits until all tabs close.
- `skipWaiting()` + `clients.claim()` for immediate activation (careful with version skew).
- Staff: Workbox for production, define per-route caching strategy as architecture decision.

---

## Q6) When does WebAssembly make sense and what is the performance ceiling of JavaScript?

JavaScript has a performance ceiling set by three factors: it is dynamically typed (V8's JIT compiler speculates on types and deoptimizes on mismatch), it runs on the main thread with GC pauses, and it cannot directly access SIMD or hardware-level parallelism. **WebAssembly (WASM)** is a binary instruction format that runs at near-native speed in the browser — it is statically typed, compiles ahead-of-time, has no GC pauses (for memory-managed WASM modules), and can use SIMD intrinsics for vectorized computation.

WASM makes sense when JS hits its ceiling: video codec decoding, image compression, 3D physics simulation, cryptographic operations (hashing, key generation), and signal processing. It does NOT make sense for DOM manipulation, event handling, or typical CRUD application logic — the JS-to-WASM FFI boundary has overhead (serialization/deserialization), and the ergonomics of calling WASM from JS are non-trivial. The canonical evaluation: if a Python/C/Rust equivalent of the same operation is meaningfully faster and the computation is a real bottleneck in profiles, WASM is worth the complexity cost.

```js
// Loading and calling a WASM module compiled from Rust/C++
const { instance } = await WebAssembly.instantiateStreaming(fetch('/lib/codec.wasm'));
const { compress, decompress, memory } = instance.exports;

// Pass data to WASM via shared linear memory — avoids copying large buffers
const inputBuffer = new Uint8Array(memory.buffer, 0, inputData.length);
inputBuffer.set(inputData);
const compressedSize = compress(0, inputData.length); // WASM writes output to memory offset
const output = new Uint8Array(memory.buffer, inputData.length, compressedSize);
```

**Staff-level note:** The realistic answer for most frontend engineers is: you will not write WASM, but you will consume it. Figma, Google Earth, AutoCAD, and FFmpeg.wasm are consumer-facing examples. The Staff decision is knowing when to adopt a WASM dependency (it has real constraints: binary size, cold-start streaming compilation cost, threading via SharedArrayBuffer), versus accepting the JS performance ceiling and optimizing differently (Web Workers, chunked processing, data structure choices). Profile before reaching for WASM — most JS perf problems are algorithm or DOM access problems, not language ceiling problems.

### Quick recall
- WASM: near-native speed, statically typed, no GC pauses, supports SIMD.
- JS ceiling: JIT deoptimization, GC pauses, no hardware SIMD by default.
- WASM is worth it for: codecs, crypto, 3D physics, signal processing, heavy compression.
- WASM is NOT worth it for: DOM work, typical CRUD logic, code that is already I/O-bound.
- JS-to-WASM FFI has overhead — shared `memory` buffer avoids copying large data.
- Staff: profile JS ceiling first; most perf problems are algorithmic, not language-speed problems.

---

## Q7) What are the differences between ESM and CommonJS, and what is the dual package hazard?

**CommonJS (CJS)** is Node.js's original module system: synchronous `require()`, dynamic resolution, exports mutable objects. **ECMAScript Modules (ESM)** are the language-standard module system: static `import`/`export`, async-capable, resolved at parse time (enabling tree shaking), and live bindings (imports reflect current export value, not snapshot). CJS `require()` is evaluated at runtime; ESM imports are analyzed at parse time — this is the fundamental reason ESM is tree-shakeable and CJS is not.

Tree shaking requires static ESM: a bundler (Webpack, Rollup, esbuild) can analyze the import graph at build time and eliminate unreachable exports. CJS `require()` can be dynamic (`require(condition ? 'a' : 'b')`), making dead-code elimination impossible. For a library to be tree-shakeable: it must ship ESM (`"module"` field in `package.json` or `"exports"` with `"import"` condition), avoid side effects in module scope, and declare `"sideEffects": false` in `package.json`.

```json
// package.json — dual CJS/ESM package
{
  "name": "my-lib",
  "main": "./dist/index.cjs",       // CJS entry for Node.js require()
  "module": "./dist/index.esm.js",  // ESM entry for bundlers (non-standard but widely supported)
  "exports": {
    ".": {
      "import": "./dist/index.esm.js",   // ESM: import my-lib
      "require": "./dist/index.cjs",     // CJS: require('my-lib')
      "types": "./dist/index.d.ts"
    }
  },
  "sideEffects": false
}
```

**The dual package hazard**: when a package ships both CJS and ESM, and a consumer imports the same package via two different paths (e.g., `import` in one module and `require` in another, or a dependency chain where one dep uses CJS and another uses ESM), Node.js loads the package **twice** as two separate module instances. Singletons, caches, React context, and any module-level state will be duplicated — causing silent bugs. The correct fix is to ensure the entire dependency graph uses the same module format, or to ship a wrapper that explicitly handles the dual-format boundary.

**Staff-level note:** In a microfrontend or monorepo context, the dual package hazard compounds: shared libraries consumed by multiple MFEs via Module Federation can be loaded as different instances if the shared scope is misconfigured. Staff engineers define the build output format convention for shared packages, audit the bundler config for `shared` scope settings in Module Federation, and enforce that singleton packages (React, React-DOM, router) are always declared in the federation `shared` config with exact version pinning.

### Quick recall
- ESM: static imports, live bindings, async-capable, tree-shakeable. Standard module system.
- CJS: synchronous `require()`, dynamic resolution, not tree-shakeable.
- Tree shaking requires static ESM + `"sideEffects": false` in `package.json`.
- Dual package hazard: CJS + ESM both loaded → singleton state duplicated → silent bugs.
- `"exports"` map with `"import"` and `"require"` conditions is the correct dual-format API.
- Staff: enforce singleton packages in Module Federation `shared` config with exact version pinning.

---

# PART 2: REACT ARCHITECTURE & PATTERNS

---

## Q8) What is the architectural significance of React 18's Concurrent Mode?

Concurrent React moves rendering from a blocking, synchronous process to an **interruptible** one. The old stack reconciler processed the entire component tree top-to-bottom in a single synchronous pass — a large render could block the main thread for hundreds of milliseconds. Concurrent Mode introduces a two-phase model where the **Render phase** (diffing, computing changes) is interruptible, pausable, and can be abandoned if a higher-priority update arrives, while the **Commit phase** (applying DOM changes) remains synchronous to guarantee consistency.

The practical levers are `startTransition` and `useDeferredValue`. Marking an update as a transition tells React it is non-urgent — user typing or button clicks can interrupt it, and React will restart the render if interrupted rather than completing a stale one. This is what makes features like search-as-you-type non-blocking: the input update is urgent (sync), while the filtered results list is a transition (interruptible). `useDeferredValue` is the hook equivalent for derived values: it renders with a stale value until React has time to commit the fresh one.

```jsx
import { startTransition, useDeferredValue, useState } from 'react';

function Search() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  function handleChange(e) {
    const value = e.target.value;
    setQuery(value); // urgent — update input immediately

    startTransition(() => {
      setResults(expensiveFilter(allItems, value)); // non-urgent — can be interrupted
    });
  }

  return (
    <>
      <input value={query} onChange={handleChange} />
      <ResultsList items={results} />
    </>
  );
}

// Or with useDeferredValue for the derived list
function SearchWithDeferred({ query }) {
  const deferredQuery = useDeferredValue(query);
  const results = useMemo(() => expensiveFilter(allItems, deferredQuery), [deferredQuery]);
  return <ResultsList items={results} />;
}
```

**Staff-level note:** Concurrent Mode is the prerequisite for React Server Components, streaming SSR, and the `use()` hook. At Staff level, the architectural implication is that you can now decompose UI updates by priority as a first-class design concern — not a performance hack. The Lanes system (bitmask priorities: sync > input > transition > idle) is the implementation. Staff engineers define which updates in the product are urgent vs. transitional and enforce this via code review conventions and shared hooks that wrap `startTransition` for common patterns.

### Quick recall
- Render phase: interruptible, can be abandoned. Commit phase: synchronous.
- `startTransition`: marks update as non-urgent (low-priority lane), interruptible.
- `useDeferredValue`: renders with stale value until React has time to commit fresh one.
- Both keep urgent interactions (typing/clicking) snappy during expensive renders.
- Staff: define urgent vs. transition update conventions as org-wide architecture decision.

---

## Q9) How do you choose between Context, Zustand, and Redux Toolkit?

The choice hinges on two axes: **re-render scope** (how many components re-render on each update) and **traceability** (how easy it is to trace state changes to their source). Context API has no built-in selector mechanism — every consumer re-renders when any part of the context value changes. This makes Context appropriate only for low-frequency, coarse-grained data: themes, auth state, feature flags, locale. Using Context for high-frequency state (form fields, filtering, animations) is the single most common React performance mistake at scale.

Zustand offers a "bottom-up" approach with fine-grained selector subscriptions: `const count = useStore(state => state.count)` renders only when `count` changes — not when other state changes. This makes it ideal for complex interactive UI state where you need global access without the re-render penalty of Context. Redux Toolkit is the enterprise-scale standard where complex async flows (RTK Query), strict state-action traceability (time-travel debugging via DevTools), and large multi-team codebases require a strong convention. The cost is boilerplate and cognitive overhead that is unjustifiable for small-to-mid teams.

```js
// Context — theme, auth (coarse, low frequency)
const ThemeContext = createContext('light');
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  return <ThemeContext.Provider value={{ theme, setTheme }}>{children}</ThemeContext.Provider>;
}

// Zustand — interactive UI state with selectors (fine-grained, avoids over-render)
const useStore = create((set) => ({
  count: 0,
  user: null,
  increment: () => set(state => ({ count: state.count + 1 })),
}));

// Only re-renders when count changes — not when user changes
const count = useStore(state => state.count);

// Redux Toolkit — complex async + multi-team traceability
const userSlice = createSlice({
  name: 'user',
  initialState: { data: null, status: 'idle' },
  reducers: { /* sync reducers */ },
  extraReducers: (builder) => { /* RTK Query or createAsyncThunk cases */ },
});
```

**Staff-level note:** At Staff level the decision also includes the operational dimension: does your org have Redux DevTools workflows for debugging production issues? Does your team have Redux expertise? Switching from Redux to Zustand in a 3-year-old codebase has a large migration cost and unknown edge cases — consistency often beats theoretical optimality. The right Staff call is to define the canonical state management pattern for *new* features, enforce it via linting (no Context for high-frequency state), and plan a migration path for legacy code.

### Quick recall
- Context: no selectors — all consumers re-render on any value change. Low-frequency data only.
- Zustand: selector-based subscriptions — component re-renders only when selected slice changes.
- Redux Toolkit: complex async, DevTools traceability, multi-team scale. Higher boilerplate cost.
- Server/async state: React Query / SWR — separate concern from client state.
- Staff: define one pattern per use case, enforce via ESLint, plan migration path.

---

## Q10) What is the "Render-as-you-fetch" pattern?

"Fetch-on-render" is the default mental model: a component mounts, then triggers a `useEffect` to start fetching. If that component renders child components that also fetch, each child must wait for its parent to mount before starting its request — creating a **waterfall**. In a deeply nested component tree, this compounds: a 200ms fetch at each level with three levels of nesting produces 600ms of sequential latency that is entirely avoidable.

"Render-as-you-fetch" inverts this: requests are initiated **before** the component renders, at the router or loader level. Components declare what data they need via queries or loaders, and the framework starts all fetches in parallel as soon as the route is matched. When the component tree renders, data is either already available or the component suspends declaratively via `<Suspense>`. This pattern is natively implemented in React Router 6 (loaders), Next.js App Router (RSC + async layout), and TanStack Router (typed loaders).

```jsx
// Fetch-on-render — WATERFALL (bad)
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  useEffect(() => {
    fetchUser(userId).then(setUser); // starts AFTER component mounts
  }, [userId]);
  if (!user) return <Spinner />;
  return <UserOrders userId={user.id} />; // UserOrders also fetches on mount → waterfall
}

// Render-as-you-fetch — PARALLEL (good)
// In router loader (runs before render)
export async function loader({ params }) {
  const [user, orders] = await Promise.all([
    fetchUser(params.id),
    fetchOrders(params.id),    // both fetches start simultaneously
  ]);
  return { user, orders };
}

// Component receives data already resolved
export function UserProfile() {
  const { user, orders } = useLoaderData(); // no loading state needed
  return <UserOrdersView user={user} orders={orders} />;
}

// With React Query + prefetch (render-as-you-fetch approach)
queryClient.prefetchQuery({ queryKey: ['user', id], queryFn: () => fetchUser(id) });
// Component will find data in cache when it renders
```

**Staff-level note:** The render-as-you-fetch pattern requires framework-level support to implement correctly — it is not just a convention. Staff engineers choose a router that supports loaders (TanStack Router for type-safe loaders, Next.js App Router for RSC), define data dependencies as typed loader contracts, and enforce at code review that `useEffect`-based fetching is only used for imperative side effects, not initial data loading. The network waterfall is the single biggest source of perceived slowness in SPAs.

### Quick recall
- Fetch-on-render: waterfall — each component waits to mount before fetching.
- Render-as-you-fetch: data loading starts at router level before render, components suspend if not ready.
- `<Suspense>` + loaders = declarative loading boundary, no scattered `if (loading)` checks.
- Modern routers (Next.js App Router, TanStack Router) implement this natively.
- Staff: mandate loader-based fetching, no `useEffect` for initial data loads.

---

# PART 3: SECURITY & CACHING

---

## Q11) How does the BFF (Backend-for-Frontend) pattern improve security?

Token storage is the core security problem in SPAs. Storing JWTs in `localStorage` is vulnerable to XSS — any injected script can read and exfiltrate the token. Storing in `HttpOnly` cookies (inaccessible to JS) reduces XSS risk, but the client still receives the token in the network response and the cookie is automatically sent on cross-site requests without `SameSite` protection. The **BFF pattern** eliminates the token-on-the-client problem entirely.

In the BFF model, the frontend communicates only with a server-side proxy (the BFF). The BFF holds the actual access tokens in server memory or a secure server-side session store — the browser never sees the JWT. The browser authenticates with the BFF via an encrypted, `HttpOnly`, `Secure`, `SameSite=Strict` session cookie. The BFF exchanges that session for the actual API token when forwarding requests to backend services. Token exfiltration via XSS becomes structurally impossible because there is no token in the browser to steal.

```
Browser  ←──── session cookie (HttpOnly, SameSite=Strict) ────→  BFF
                                                                    │
                                                         JWT (server memory only)
                                                                    │
                                                            Backend APIs
```

**Staff-level note:** BFF architecture has additional benefits beyond security: the BFF can aggregate multiple backend calls into a single frontend request (reducing waterfall), can transform data shapes specific to the client's needs (avoiding over-fetching without full GraphQL), and provides a natural place to implement rate limiting and abuse detection at the API gateway level. At Staff level, the security model conversation also includes CSRF protection (double-submit cookie or SameSite=Strict for cookie-based auth), Content-Security-Policy to mitigate XSS impact even if it occurs, and Subresource Integrity (SRI) for third-party script verification.

### Quick recall
- `localStorage`: XSS-vulnerable — any script can read tokens. Never use for auth tokens.
- `HttpOnly` + `Secure` + `SameSite=Strict` cookie: baseline. JS cannot read; CSRF-resistant.
- BFF: server holds tokens entirely; browser only holds session cookie. Token exfiltration structurally prevented.
- BFF bonus: request aggregation, data shaping, rate limiting, abuse detection.
- Staff: pair BFF with CSP, CSRF protection, and SRI for defense in depth.

---

## Q12) What is the ideal caching strategy for a high-traffic SPA?

A production caching strategy must solve two competing goals: serve assets as fast as possible (maximize cache hit rate) while ensuring that when a new version deploys, users get the update immediately. These goals are in direct tension for a naive implementation. The solution is to differentiate caching policy by asset type based on whether the asset has a content-addressable filename.

**Hashed/fingerprinted assets** (JS chunks, CSS bundles, images with content-hash in filename): set `Cache-Control: public, max-age=31536000, immutable`. The filename changes whenever content changes, so there is never stale content risk — long-term caching is safe. **The HTML entry point** (e.g., `index.html`) references the hashed filenames, so it must be fresh on every request: `Cache-Control: no-cache` (which means "revalidate before using") or `max-age=0, must-revalidate`. A new deploy generates new hashed filenames; the fresh HTML points to the new filenames; old files remain in CDN cache for users mid-session.

```
Cache-Control: public, max-age=31536000, immutable   ← app.a3f2c1.js, styles.8b2d.css
Cache-Control: no-cache                              ← index.html
Cache-Control: public, max-age=300                  ← /api/config (5-min freshness)
Cache-Control: no-store                             ← /api/user/payment (never cache)
```

**Staff-level note:** At scale, the CDN is the first line of defense — edge caching must be configured per asset path pattern. A common mistake is setting the same `Cache-Control` header on all responses from the origin, forcing the CDN to proxy everything. Staff engineers configure per-path cache rules at the CDN layer (CloudFront behaviors, Cloudflare page rules), implement cache invalidation on deploy for the HTML entry (using deploy hook + CDN API), and monitor cache hit rate as a first-class metric. A CDN cache miss rate >10% on static assets is a configuration bug.

### Quick recall
- Hashed assets: `Cache-Control: immutable, max-age=31536000`. Filename changes with content — safe forever.
- HTML entry: `Cache-Control: no-cache` — revalidate every request to pick up new deploy.
- API responses: short `max-age` or `no-cache` depending on sensitivity.
- Sensitive data (payments, PII): `Cache-Control: no-store`.
- Staff: configure CDN per-path rules, automate cache invalidation on deploy, monitor cache hit rate.

---

## Q13) Why are Security Headers (CSP, HSTS) non-negotiable?

Security headers are the browser's enforcement mechanism for security policies declared by the server — they cannot be spoofed by client-side code and execute before any JavaScript runs. **Content Security Policy (CSP)** acts as a second layer of defense against XSS: even if an attacker successfully injects a script (via input sanitization failure or a supply chain compromise), a strict CSP can prevent the injected script from executing (no `unsafe-inline`), exfiltrating data to unknown domains (restrictive `connect-src`), or loading external resources (restricted `script-src`). CSP makes the impact of an XSS vulnerability containable rather than catastrophic.

**HTTP Strict Transport Security (HSTS)** solves protocol downgrade attacks. A user typing "example.com" in their browser defaults to HTTP — a MITM attacker can intercept this before the HTTPS redirect. HSTS tells the browser to always use HTTPS for the domain, refusing HTTP connections entirely (including on first visit after the max-age window passes). `includeSubDomains` extends this to all subdomains; `preload` requests inclusion in browser HSTS preload lists, protecting even first-ever visits.

```http
# Strict CSP — no inline scripts, only trusted sources
Content-Security-Policy:
  default-src 'self';
  script-src 'self' https://cdn.example.com;
  style-src 'self' 'nonce-{random}';
  img-src 'self' data: https://images.example.com;
  connect-src 'self' https://api.example.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';

# HSTS — force HTTPS, include subdomains, request preload
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload

# Additional hardening headers
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

**Staff-level note:** CSP is notoriously hard to get right — `unsafe-inline` is often added to unblock development and never removed, rendering CSP ineffective. The correct approach is nonce-based CSP for SSR apps (each response includes a server-generated nonce for legitimate inline scripts) or hash-based CSP for SSG apps. Staff engineers run CSP in report-only mode first (`Content-Security-Policy-Report-Only`) with a report URI to identify legitimate violations before enforcing. Automated CSP header generation as part of the build/deployment pipeline is the only maintainable approach at scale.

### Quick recall
- CSP: allowlist of trusted sources. Mitigates XSS impact even when injection occurs.
- No `unsafe-inline` or `unsafe-eval` in production CSP — these negate its protection.
- Use nonces (SSR) or hashes (SSG) for legitimate inline scripts.
- HSTS: forces HTTPS; prevents protocol downgrade MITM attacks.
- `includeSubDomains` + `preload` for maximum HSTS coverage.
- Staff: report-only mode first, automated header generation in pipeline, monitor CSP violation reports.

---

# PART 4: TESTING STRATEGY & TOOLING

---

## Q14) Why move from the "Testing Pyramid" to the "Testing Trophy"?

The Testing Pyramid (Kent Beck) advocates for many unit tests at the base, fewer integration tests, and even fewer E2E tests — based on the principle that unit tests are cheap and fast. The **Testing Trophy** (Kent C. Dodds) rebalances this: it deprioritizes unit tests in favor of **integration tests** as the highest-ROI layer. The core insight is that unit tests test implementation details — they answer "does this function return the right value?" Integration tests test user behavior — they answer "when a user clicks Submit, does the right data get sent and the right UI show?" The latter provides far higher confidence that the system actually works for users.

Unit tests for implementation details lead to brittle test suites: rename a function, change an internal state variable, refactor a component's internal logic — all tests break even though behavior is unchanged. Integration tests using React Testing Library (RTL) with `getByRole`, `userEvent`, and `screen.findBy*` survive implementation refactors because they interact with the component through its public interface (rendered output and user interactions), not its internals.

```jsx
// Unit test — tests implementation detail (brittle)
test('decrements internal count state', () => {
  const { result } = renderHook(() => useCounter());
  act(() => result.current.decrement());
  expect(result.current.state.count).toBe(-1); // testing state shape
});

// Integration test — tests user behavior (durable)
test('user can submit a review', async () => {
  render(<ReviewForm productId="123" />);

  await userEvent.type(screen.getByRole('textbox', { name: /your review/i }), 'Great product!');
  await userEvent.selectOptions(screen.getByRole('combobox', { name: /rating/i }), '5');
  await userEvent.click(screen.getByRole('button', { name: /submit/i }));

  await screen.findByText(/thank you for your review/i); // asserts user-visible outcome
  expect(mockApi.submitReview).toHaveBeenCalledWith({ productId: '123', rating: 5, text: 'Great product!' });
});
```

**Staff-level note:** The Testing Trophy is not about avoiding unit tests — pure utility functions, algorithms, and complex business logic deserve unit tests. The staff insight is about the *distribution*: integration tests covering user flows give you confidence that the product works; unit tests on complex logic give you confidence in algorithmic correctness. E2E tests (Playwright) cover critical paths (checkout, auth) where full browser behavior matters. Staff engineers define the testing strategy as an architecture document: what goes in each layer, what tooling to use, coverage thresholds per layer, and CI gate requirements.

### Quick recall
- Pyramid: many unit → few integration → fewer E2E. Tests implementation details.
- Trophy: static → unit → integration (highest ROI) → E2E.
- Integration tests with RTL: test user behavior through public interface, not internals.
- Use `getByRole`, `userEvent`, `findBy*` — semantic, durable, accessibility-aligned.
- Unit tests for: pure functions, algorithms, complex business logic in isolation.
- E2E for: critical user journeys (checkout, auth, core feature paths).
- Staff: define testing layer strategy and CI gates as architecture decision.

---

## Q15) How do you prevent "Flakiness" in Playwright E2E tests?

Test flakiness — tests that pass sometimes and fail sometimes without code changes — is the most damaging thing that can happen to an E2E test suite. Once engineers learn that red builds can be retried into green, the suite loses its reliability guarantee. Flakiness almost always stems from two root causes: **non-deterministic timing** (tests that depend on arbitrary `sleep()` or fixed timeouts to wait for async operations) and **non-deterministic external dependencies** (live API calls, third-party services, shared test data).

Playwright's architecture attacks the timing problem at the framework level: all built-in actions (`click`, `fill`, `press`) include auto-waiting that retries until the element is in an actionable state (visible, enabled, not animating, not obscured). The correct pattern is to use semantic locators (`getByRole`, `getByLabel`, `getByTestId`) combined with assertions that auto-retry (`expect(locator).toBeVisible()`) rather than `waitForTimeout()`. Network non-determinism is handled by `page.route()` — intercepting and mocking unstable API responses ensures tests exercise UI logic, not third-party API reliability.

```js
// Bad — arbitrary timeout, will fail on slow CI
await page.click('#submit-btn');
await page.waitForTimeout(2000); // fragile: assumes 2s is always enough
expect(await page.textContent('.success-message')).toContain('Submitted');

// Good — auto-waiting with semantic locators
await page.getByRole('button', { name: 'Submit' }).click();
await expect(page.getByRole('status')).toContainText('Submitted'); // retries until true or timeout

// Mock unstable network — test UI behavior without API dependency
await page.route('/api/payments', route => {
  route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify({ success: true, transactionId: 'tx_123' }),
  });
});
```

**Staff-level note:** Beyond individual test quality, Staff engineers eliminate flakiness at the infrastructure level: dedicated test environments with seeded deterministic data (no shared state between test runs), test isolation via unique user creation or database transactions that rollback, and parallel test sharding with no shared state between shards. Recording traces and screenshots on failure (Playwright's `--trace on`) is essential for debugging flaky CI failures. A flakiness rate >1% in CI should trigger a reliability sprint — it is not an acceptable background noise level.

### Quick recall
- Flakiness sources: arbitrary timeouts + non-deterministic external deps.
- Use auto-waiting built-ins: `click`, `fill`, etc. retry until element is actionable.
- Semantic locators: `getByRole`, `getByLabel`, `getByText` — not CSS selectors or XPaths.
- `expect(locator).toBeVisible()` retries automatically — never use `waitForTimeout`.
- `page.route()` to mock network responses for stable, deterministic tests.
- Staff: isolated test environments, seeded data, parallel sharding, `--trace on` for CI failures.

---

## Q16) When should you mock vs. spy in Jest?

Mocking and spying serve different purposes and over-using either leads to tests that no longer validate real behavior. **Mocking** (`jest.mock`, `vi.mock`) replaces a module or function entirely with a fake implementation — this is for isolating the system under test from external dependencies (APIs, databases, third-party libraries, file system) that are either slow, non-deterministic, or not available in the test environment. **Spying** (`jest.spyOn`) wraps an existing function to observe calls (arguments, call count, return values) without replacing the original implementation — this is for asserting that side effects happened without breaking the real behavior.

The most common misuse is mocking internal implementation details of the module under test. If you mock `calculateTotal` inside a `checkout` module to test `checkout`, you are testing that `checkout` calls `calculateTotal` — not that the checkout flow actually works. This couples the test to the implementation structure rather than the behavior. The rule: mock at **integration boundaries** (HTTP clients, event emitters, external service clients), spy on **observable side effects** (analytics calls, logging, callbacks passed into the function), never mock internals of the thing you are testing.

```js
// jest.mock — isolate from external HTTP dependency
jest.mock('../api/client', () => ({
  fetchUser: jest.fn().mockResolvedValue({ id: '1', name: 'Alice' }),
  updateUser: jest.fn().mockResolvedValue({ success: true }),
}));

// jest.spyOn — observe a side effect without replacing real implementation
const analyticsspy = jest.spyOn(analytics, 'track');

// Run the feature under test (real implementation executes)
await userService.updateEmail('alice@example.com');

// Assert the observable side effect happened
expect(analyticsSpy).toHaveBeenCalledWith('email_updated', { userId: '1' });
// Real analytics.track still ran (unless you also call .mockImplementation)
```

**Staff-level note:** At Staff level, the deeper principle is that over-mocking is a design smell: if a unit of code is impossible to test without mocking many internal collaborators, the code has too many direct dependencies and needs refactoring (dependency injection, interface-based design). The test difficulty is a signal about the design. Staff engineers establish mocking conventions in a testing guide: what categories of dependency should always be mocked (external HTTP, file I/O, timers), what should use real implementations (pure functions, in-memory stores), and what should use in-memory fakes (database operations via a test container or in-memory adapter).

### Quick recall
- `jest.mock` / `vi.mock`: replace entirely. Use for external deps (HTTP, DB, third-party).
- `jest.spyOn`: wrap + observe without replacing. Use for asserting side effects.
- Never mock internals of the code under test — couples tests to implementation details.
- Mock at integration boundaries only (network, file system, time, external services).
- Over-mocking = design smell: too many mocked collaborators signals tight coupling.
- Staff: write a mocking convention guide; define what category gets mocked vs. real vs. faked.
