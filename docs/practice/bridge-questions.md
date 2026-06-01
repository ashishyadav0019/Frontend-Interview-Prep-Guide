# Bridge Questions — Cross-Domain Interview Challenges

These questions span multiple domains. They appear in Staff/Architect rounds because they test whether you can connect concepts, not just recall them in isolation.

Each entry has: the question, what it actually tests, time estimate, key concepts to demonstrate, and an answer framework.

---

## B1) Write a generic `useFetch<T>` hook with cancellation, retry, and typed error handling

> Tests: TypeScript generics + React hooks + async patterns + AbortController  
> Time: 35–45 min  
> Level: Hard

### What the interviewer wants to see
- Generic typing where `T` flows from call site to return type
- AbortController wired to `useEffect` cleanup
- Retry with backoff (not just naive retry)
- Discriminated union state model (not separate `loading`/`error`/`data` booleans)
- No floating Promises

### Answer framework

```tsx
type FetchState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error; retryCount: number };

interface UseFetchOptions {
  retries?: number;
  retryDelay?: number; // base delay in ms (exponential backoff applied)
  enabled?: boolean;
}

function useFetch<T>(
  url: string,
  options: UseFetchOptions = {}
): FetchState<T> & { refetch: () => void } {
  const { retries = 3, retryDelay = 300, enabled = true } = options;
  const [state, setState] = useState<FetchState<T>>({ status: "idle" });
  const [trigger, setTrigger] = useState(0);

  useEffect(() => {
    if (!enabled) return;

    const controller = new AbortController();
    let attempt = 0;

    setState({ status: "loading" });

    async function execute() {
      while (attempt <= retries) {
        try {
          const res = await fetch(url, { signal: controller.signal });
          if (!res.ok) throw new Error(`HTTP ${res.status}`);
          const data: T = await res.json();
          setState({ status: "success", data });
          return;
        } catch (err) {
          if ((err as Error).name === "AbortError") return; // cancelled — do not update state

          if (attempt === retries) {
            setState({ status: "error", error: err as Error, retryCount: attempt });
            return;
          }

          const delay = retryDelay * 2 ** attempt + Math.random() * 100;
          await new Promise(resolve => setTimeout(resolve, delay));
          attempt++;
        }
      }
    }

    execute();
    return () => controller.abort();
  }, [url, enabled, trigger]);

  return { ...state, refetch: () => setTrigger(n => n + 1) };
}
```

### Key talking points
- Discriminated union on `status` is better than three separate booleans — exhaustive switch catches missing cases
- `AbortError` must be handled separately — it is not a real error, just a cleanup signal
- Exponential backoff + jitter prevents thundering herd on retry storms
- `trigger` state as refetch mechanism avoids stale closure issues
- `enabled` flag is the React Query pattern for conditional fetching

---

## B2) How would you type a cross-MFE event bus in TypeScript?

> Tests: TypeScript advanced types + MFE architecture + event-driven design  
> Time: 20–30 min  
> Level: Medium-Hard

### What the interviewer wants to see
- Typed event map so consumers get autocomplete and type errors on wrong payload
- No `any` in the subscriber callback
- Ability to extend the event map per MFE without modifying the core type

### Answer framework

```ts
// Shared types package — imported by all MFEs
type EventMap = {
  "cart:item-added": { productId: string; quantity: number };
  "cart:item-removed": { productId: string };
  "user:logged-in": { userId: string; email: string };
  "user:logged-out": undefined;
  "navigation:route-changed": { path: string; previousPath: string };
};

type EventName = keyof EventMap;
type EventPayload<E extends EventName> = EventMap[E];
type Subscriber<E extends EventName> = (payload: EventPayload<E>) => void;

class TypedEventBus {
  private listeners = new Map<EventName, Set<Subscriber<EventName>>>();

  on<E extends EventName>(event: E, handler: Subscriber<E>): () => void {
    if (!this.listeners.has(event)) this.listeners.set(event, new Set());
    this.listeners.get(event)!.add(handler as Subscriber<EventName>);
    // Return unsubscribe function — callers must call this on unmount
    return () => this.listeners.get(event)?.delete(handler as Subscriber<EventName>);
  }

  emit<E extends EventName>(
    event: E,
    ...args: EventPayload<E> extends undefined ? [] : [EventPayload<E>]
  ): void {
    this.listeners.get(event)?.forEach(handler => handler(args[0] as EventPayload<E>));
  }
}

// Usage — fully typed
const bus = new TypedEventBus();

const unsub = bus.on("cart:item-added", ({ productId, quantity }) => {
  // productId: string, quantity: number — typed from EventMap
  updateCartUI(productId, quantity);
});

bus.emit("cart:item-added", { productId: "p123", quantity: 2 }); // ✅
bus.emit("cart:item-added", { productId: "p123" }); // ❌ compile error — quantity missing
bus.emit("user:logged-out"); // ✅ no payload — correct

// Cleanup in React
useEffect(() => {
  return bus.on("user:logged-in", handler);
}, []);

// Extending the event map in a specific MFE (declaration merging)
declare module "@company/shell" {
  interface EventMap {
    "deals:coupon-applied": { code: string; discount: number };
  }
}
```

### Key talking points
- `EventMap` as the single source of truth — adding a new event and forgetting to update subscribers becomes a compile error
- Unsubscribe function return pattern prevents memory leaks in MFEs
- Declaration merging lets individual MFEs extend the event map without touching shared package
- This pattern is essentially a type-safe EventEmitter — familiar to Node developers

---

## B3) Design a Suspense-compatible data layer for a MFE shell

> Tests: React advanced patterns + MFE architecture + system design  
> Time: 30–40 min  
> Level: Hard

### What the interviewer wants to see
- Understanding of the throw-Promise Suspense contract
- How remotes can share data without prop drilling through the shell
- Request deduplication across remotes that need the same data
- Cache invalidation strategy

### Answer framework

The challenge: each MFE loads independently, but multiple remotes may need the same user/session data. Without a shared data layer, each remote makes its own fetch on mount — duplicate requests and waterfall loading.

**Architecture: Shell-owned resource cache + React context**

```tsx
// Shell creates resources at boot — before remotes mount
// Resource implements the throw-Promise Suspense contract

function createResource<T>(fetcher: () => Promise<T>) {
  let status: "pending" | "success" | "error" = "pending";
  let result: T;
  let error: unknown;

  const promise = fetcher().then(
    data => { status = "success"; result = data; },
    err  => { status = "error"; error = err; }
  );

  return {
    read(): T {
      if (status === "pending") throw promise;   // Suspense catches this
      if (status === "error")   throw error;     // ErrorBoundary catches this
      return result!;
    },
    invalidate() {
      // Reset and re-fetch — triggers Suspense fallback again
      status = "pending";
      promise; // re-run fetcher via closure
    }
  };
}

// Shell bootstraps shared resources
const resources = {
  currentUser: createResource(() => fetchCurrentUser()),
  featureFlags: createResource(() => fetchFeatureFlags()),
};

const ResourceContext = createContext(resources);

// Shell App
function ShellApp() {
  return (
    <ResourceContext.Provider value={resources}>
      <ErrorBoundary fallback={<ErrorPage />}>
        <Suspense fallback={<ShellSkeleton />}>
          <RemoteProductMFE />
          <RemoteCartMFE />
        </Suspense>
      </ErrorBoundary>
    </ResourceContext.Provider>
  );
}

// Remote consumes — no fetch, no useEffect, no loading state
function RemoteCartMFE() {
  const { currentUser } = useContext(ResourceContext);
  const user = currentUser.read(); // suspends if not ready, throws if error
  return <Cart userId={user.id} />;
}
```

### Key talking points
- Shell initiates fetches at boot before remotes mount — parallel with remote JS loading
- All remotes share one Promise for `currentUser` — zero duplicate requests
- Suspense boundary in shell coordinates loading UI — remotes don't need local spinners
- Resource invalidation (on logout, refresh) triggers Suspense fallback across all consumers
- This is exactly how Relay and the `use()` hook in React 19 work internally

---

## B4) Write `debounce` and `throttle` in TypeScript with correct generic signatures

> Tests: TypeScript generics + closures + timing patterns  
> Time: 20 min  
> Level: Medium

### Answer framework

```ts
// Debounce — delays execution until N ms of silence
function debounce<T extends (...args: Parameters<T>) => ReturnType<T>>(
  fn: T,
  wait: number
): (...args: Parameters<T>) => void {
  let timer: ReturnType<typeof setTimeout>;

  return function (this: unknown, ...args: Parameters<T>) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), wait);
  };
}

// Throttle — executes at most once per N ms
function throttle<T extends (...args: Parameters<T>) => ReturnType<T>>(
  fn: T,
  limit: number
): (...args: Parameters<T>) => void {
  let inThrottle = false;

  return function (this: unknown, ...args: Parameters<T>) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;
      setTimeout(() => { inThrottle = false; }, limit);
    }
  };
}

// Usage — TypeScript infers argument types
const debouncedSearch = debounce((query: string, page: number) => search(query, page), 300);
const throttledScroll = throttle((e: ScrollEvent) => updatePosition(e), 100);
```

### Key talking points
- `Parameters<T>` preserves the original function's argument types
- `this` typing prevents losing context in event handler usage
- Debounce = search input, resize handler, form validation (wait for user to stop)
- Throttle = scroll handler, mouse move, rate-limiting API calls
- Leading vs trailing edge: production debounce should support both (leading=true for immediate response)

---

## B5) How would you implement virtual scrolling in React without a library?

> Tests: DOM geometry + React performance + measurement timing  
> Time: 40–45 min  
> Level: Hard

### Answer framework

```tsx
interface VirtualListProps<T> {
  items: T[];
  itemHeight: number; // fixed height simplification
  containerHeight: number;
  renderItem: (item: T, index: number) => React.ReactNode;
  overscan?: number; // extra items to render outside viewport
}

function VirtualList<T>({ items, itemHeight, containerHeight, renderItem, overscan = 3 }: VirtualListProps<T>) {
  const [scrollTop, setScrollTop] = useState(0);

  const totalHeight = items.length * itemHeight;

  const startIndex = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan);
  const visibleCount = Math.ceil(containerHeight / itemHeight) + overscan * 2;
  const endIndex = Math.min(items.length - 1, startIndex + visibleCount);

  const visibleItems = items.slice(startIndex, endIndex + 1);
  const offsetY = startIndex * itemHeight;

  const handleScroll = useCallback((e: React.UIEvent<HTMLDivElement>) => {
    setScrollTop(e.currentTarget.scrollTop);
  }, []);

  return (
    <div
      style={{ height: containerHeight, overflow: "auto", position: "relative" }}
      onScroll={handleScroll}
    >
      {/* Full height spacer — keeps scrollbar accurate */}
      <div style={{ height: totalHeight, position: "relative" }}>
        {/* Visible window, offset to correct scroll position */}
        <div style={{ transform: `translateY(${offsetY}px)` }}>
          {visibleItems.map((item, i) => (
            <div key={startIndex + i} style={{ height: itemHeight }}>
              {renderItem(item, startIndex + i)}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

### Key talking points
- Total height spacer keeps scrollbar proportional — critical for UX
- `transform: translateY` instead of `position + top` — compositor only, no layout recalc
- Overscan prevents blank flash at scroll boundaries
- Fixed height is a simplification — variable height needs a size measurement cache (`ResizeObserver`) and cumulative offset array
- For production: `react-virtual` (TanStack) handles variable heights, horizontal lists, and grid virtualization

---

## B6) Design the state management architecture for an e-commerce MFE with 5 product teams

> Tests: MFE architecture + state management + system design  
> Time: 30 min  
> Level: Hard (system design)

### Answer framework

The core problem: 5 MFEs need different data, some shared (user session, cart count), some isolated (product detail, recommendation engine). A global Redux store shared across MFEs creates tight coupling and defeats the purpose of independent deployment.

**State categories and ownership:**

| State | Owner | Technology |
|---|---|---|
| User session, auth tokens | Shell | React Context (read), EventBus (write) |
| Cart count (badge in header) | Shell | Shell state, updated via events |
| Cart items, checkout state | Cart MFE | Cart-local Redux or Zustand |
| Product catalog, filters | Product MFE | Product-local React Query |
| Recommendations | Reco MFE | Reco-local React Query |
| URL / navigation state | Shell router | URL params (shareable, SSR-compatible) |

**Architecture decisions:**
1. No global store crossing MFE boundaries — each MFE owns its domain state
2. Shell owns shared UI state (nav open, modal open, header cart count)
3. Cross-MFE writes happen via typed EventBus (B2 pattern above) — cart MFE emits `cart:updated`, shell updates badge
4. Server state (API data) is local to the MFE that owns it — React Query per MFE, no dedup needed (different domains)
5. User session is injected at shell boot via Context — remotes read it, never modify it directly

**What NOT to do:**
- Global Redux store exported from shell and imported by remotes — version coupling nightmare
- `window.__sharedState` — untyped, no reactivity, debug nightmare
- Prop drilling session data through every remote — breaks component encapsulation

### Key talking points
- State ownership follows team ownership — Cart team owns cart state
- Cross-MFE communication should be events (async, decoupled) not shared stores (sync, coupled)
- Shell is the integrator, not the state owner for domain data
- Each MFE can evolve its state technology independently

---

## B7) How would you enforce type safety across MFE boundaries at build time?

> Tests: TypeScript + MFE architecture + monorepo tooling  
> Time: 20 min  
> Level: Medium

### Answer framework

MFE boundaries are runtime contracts — module federation loads remote modules at runtime, bypassing TypeScript's static analysis. Without extra tooling, type drift between remotes causes runtime crashes, not compile errors.

**Solution: shared types package + contract tests**

```
packages/
  shared-types/         ← consumed by all MFEs
    src/
      events.ts         ← EventMap (see B2)
      user.ts           ← User, Session types
      cart.ts           ← CartItem, OrderLine types
      api-contracts.ts  ← Request/Response types generated from OpenAPI spec
```

```ts
// Generate types from OpenAPI spec — never hand-write backend contracts
// package.json script:
// "generate:types": "openapi-typescript ./api/openapi.yaml -o ./packages/shared-types/src/api.ts"

// Remote exposes typed surface
export type { CartApp, CartAppProps } from "./CartApp";

// Shell imports type for type-checking only (not included in bundle)
import type { CartApp } from "cart/CartApp";
```

**Federated type declarations:**
Each remote generates a `.d.ts` declaration file as part of its build. The shell's `tsconfig` references these via path mapping:

```json
{
  "compilerOptions": {
    "paths": {
      "cart/*": ["./remotes/cart/dist/types/*"],
      "product/*": ["./remotes/product/dist/types/*"]
    }
  }
}
```

**Contract tests (runtime safety net):**
Even with types, a remote could break its exported interface between builds. Contract tests (Pact or custom) verify at integration test time that the remote's actual exports match the declared types.

### Key talking points
- Module federation is a runtime contract — TypeScript cannot see across it by default
- Shared types package is the source of truth for cross-MFE data shapes
- Generated types from OpenAPI prevent hand-written drift
- `.d.ts` files from remote builds + `paths` config gives IDE autocomplete without bundling the remote
- Contract tests catch version skew that TypeScript can't — deploy-time verification

---

## B8) Write a React hook for optimistic updates with automatic rollback on failure

> Tests: React patterns + async error handling + state management  
> Time: 30–35 min  
> Level: Hard

### Answer framework

```tsx
interface UseOptimisticOptions<T> {
  onMutate: (optimisticValue: T) => Promise<void>;
  onError?: (error: Error, rolledBackValue: T) => void;
}

function useOptimistic<T>(
  value: T,
  { onMutate, onError }: UseOptimisticOptions<T>
) {
  const [optimisticValue, setOptimisticValue] = useState<T>(value);
  const [isPending, setIsPending] = useState(false);
  const previousRef = useRef<T>(value);

  // Sync external value changes when not in pending state
  useEffect(() => {
    if (!isPending) setOptimisticValue(value);
  }, [value, isPending]);

  const mutate = useCallback(async (newValue: T) => {
    previousRef.current = optimisticValue; // snapshot before optimistic update
    setOptimisticValue(newValue);          // apply optimistic update immediately
    setIsPending(true);

    try {
      await onMutate(newValue);
    } catch (err) {
      // Roll back to snapshot
      setOptimisticValue(previousRef.current);
      onError?.(err as Error, previousRef.current);
    } finally {
      setIsPending(false);
    }
  }, [optimisticValue, onMutate, onError]);

  return { value: optimisticValue, mutate, isPending };
}

// Usage — like button
function LikeButton({ postId, initialLiked, initialCount }: LikeButtonProps) {
  const { value: liked, mutate, isPending } = useOptimistic(initialLiked, {
    onMutate: async (newLiked) => {
      await api.setLike(postId, newLiked);
    },
    onError: (err) => {
      toast.error("Failed to update like — rolled back");
    }
  });

  return (
    <button
      disabled={isPending}
      onClick={() => mutate(!liked)}
      aria-pressed={liked}
    >
      {liked ? "♥ Liked" : "♡ Like"}
    </button>
  );
}
```

### Key talking points
- `useRef` for snapshot — avoids stale closure on the rollback value
- `isPending` disables the button — prevents double-mutation
- Sync external value only when not pending — prevents race between server confirmation and optimistic state
- React 19 ships `useOptimistic` natively with a slightly different signature
- Real-world: React Query's `onMutate`/`onError` in `useMutation` implements this pattern in a cache layer

---

## B9) How would you implement a feature flag system that works across MFEs?

> Tests: MFE architecture + system design + runtime config  
> Time: 25–30 min  
> Level: Medium-Hard

### Answer framework

Feature flags for MFEs have an extra constraint: flags must be available before any MFE renders (to gate component trees, not just show/hide), and flags must be consistent across all MFEs in a session (MFE-A and MFE-B must agree on whether "new-checkout" is on).

**Architecture:**
```
Shell boot:
  1. Fetch flags from flag service (edge-cached, ~10ms)
  2. Store in shell memory + expose via Context
  3. Remotes read flags from Context — never fetch independently

Flag service:
  - LaunchDarkly / Statsig / custom service
  - Evaluation at edge (CDN worker) for lowest latency
  - User segmentation: userId, cohort, geo, device type
  - Returns: { flagName: boolean | string | number }
```

```tsx
// Shell
const flags = await fetchFlags(userId); // fetched once at boot
<FlagContext.Provider value={flags}>
  <RemoteProductMFE />
  <RemoteCartMFE />
</FlagContext.Provider>

// Type-safe flag access
type FeatureFlags = {
  "new-checkout-flow": boolean;
  "recommendation-algorithm": "v1" | "v2" | "v3";
  "max-cart-items": number;
};

function useFlag<K extends keyof FeatureFlags>(key: K): FeatureFlags[K] {
  const flags = useContext(FlagContext);
  return flags[key];
}

// In a remote
function CheckoutButton() {
  const useNewFlow = useFlag("new-checkout-flow");
  return useNewFlow ? <NewCheckout /> : <LegacyCheckout />;
}
```

**Key concerns:**
- **Flash of old content:** Fetch flags before first render (SSR or shell boot) — never after mount
- **Stale flags:** Background refetch every 5–10 min, update via SSE stream for instant rollout
- **Flag explosion:** Audit and delete flags older than 2 releases — flags are tech debt
- **Testing:** Each MFE test suite should be able to inject arbitrary flag values

### Key talking points
- Flag fetch belongs in shell boot — not in each remote's mount lifecycle
- Consistent state across MFEs requires a shared source (Context) not per-MFE fetches
- Type-safe `useFlag<K>` hook prevents typos in flag names
- Flag cleanup policy is a Staff-level concern — flags that live forever become invisible coupling

---

## B10) You find that your MFE shell has a 4s TTI on mobile. Walk through your diagnosis and fix strategy.

> Tests: Performance debugging + MFE architecture + Core Web Vitals  
> Time: 20 min  
> Level: Hard (open-ended)

### Answer framework — what to say in an interview

**Step 1: Measure first, do not guess**
- Chrome DevTools Performance tab — record page load on Slow 4G + 4x CPU throttle (simulates mid-range Android)
- Identify: is the bottleneck network (large bundles), parse/eval (slow JS execution), or main thread tasks (long tasks blocking interaction)?
- Check Long Tasks (>50ms) in the flame chart
- `web-vitals` SDK in production: what does the p75 TTI look like for real users?

**Step 2: Common MFE-specific causes and fixes**

| Cause | Signal | Fix |
|---|---|---|
| All remotes loaded eagerly | Network waterfall shows 5+ parallel JS requests at boot | Lazy-load remotes — only load when route is active |
| Shared deps not deduplicated | Bundle analyzer shows React loaded 3x | Configure `shared` in federation plugin with `singleton: true` |
| Shell boots all remotes before hydrating | Long task at start from federation runtime | Boot shell first, hydrate, then load remotes on demand |
| Large remote bundles | Single remote chunk > 200kb | Code-split within each remote, route-based splitting |
| Blocking third-party scripts | Third-party in critical path | Move to `async`/`defer`, load after TTI |
| No SSR | First meaningful paint waits for all JS | Add SSR to shell, stream HTML before remotes load |

**Step 3: Prioritize by impact/effort**
- Lazy-loading remotes: high impact, low effort — do first
- Singleton shared deps: high impact, medium effort — do second
- SSR: highest impact, highest effort — plan as a project

**Staff-level additions:**
- Set a TTI budget (e.g., p75 < 2s) and enforce via Lighthouse CI in the deploy pipeline
- Alert on regression: new deploy breaks budget → automatic rollback or required sign-off
- Real device lab testing — not just DevTools throttling

### Key talking points
- Never speculate without data — always measure first
- The MFE-specific TTI killers are: eager remote loading and duplicated shared deps
- Lazy-loading remotes is the single highest-ROI fix in most MFE architectures
- Staff responsibility: make TTI regression visible and gate deploys on it
