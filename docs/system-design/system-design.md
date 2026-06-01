# Frontend System Design Catalog

- Total topics: **35**

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Requirements](#2-requirements)
- [3. Architecture](#3-architecture)
- [4. Data Model](#4-data-model)
- [5. Interface Communication](#5-interface-communication)
- [6. API Design](#6-api-design)
- [7. Optimizations](#7-optimizations)
- [8. Design Auto Complete Search](#8-design-auto-complete-search)
- [9. Design Chat App](#9-design-chat-app)
- [10. Design Google Calendar](#10-design-google-calendar)
- [11. Design Sprint Board](#11-design-sprint-board)
- [12. Design Facebook Newsfeed](#12-design-facebook-newsfeed)
- [13. Design Pinterest](#13-design-pinterest)
- [14. Rich Text Editor](#14-rich-text-editor)
- [15. Design Mentions](#15-design-mentions)
- [16. Build ChatGPT (Frontend)](#16-build-chatgpt-frontend)
- [17. Design Airbnb](#17-design-airbnb)
- [18. General System Design Fundamentals (Bonus)](#18-general-system-design-fundamentals-bonus)
- [19. SSR vs CSR](#19-ssr-vs-csr)
- [20. Security](#20-security)
- [21. XSS vs CORS](#21-xss-vs-cors)
- [22. Image Caching Strategies](#22-image-caching-strategies)
- [23. Broadcast Channels](#23-broadcast-channels)
- [24. IndexedDB](#24-indexeddb)
- [25. Core Web Vitals](#25-core-web-vitals)
- [26. Web Accessibility](#26-web-accessibility)
- [27. ARIA Roles](#27-aria-roles)
- [28. Network Requests](#28-network-requests)
- [29. Web Protocols Cheat Sheet](#29-web-protocols-cheat-sheet)
- [30. Image Optimization Strategies](#30-image-optimization-strategies)
- [31. Apollo Cache](#31-apollo-cache)
- [32. Normalization](#32-normalization)
- [33. Design E-Commerce Platform](#33-design-e-commerce-platform)
- [34. Design Netflix](#34-design-netflix)
- [35. Design a Scalable Frontend Architecture](#35-design-a-scalable-frontend-architecture)

---

## 1. Introduction

> Difficulty: Medium | Framework: RADIO

### What Is a Frontend System Design Interview?

Frontend system design interviews test your ability to architect large, scalable UI systems — not just individual components, but entire frontend architectures. Interviewers assess whether you are operating at junior, mid, or senior level based on how you reason about architecture, trade-offs, and scalability across users, teams, and feature complexity.

### Frontend vs Backend System Design

| Aspect | Backend | Frontend |
|---|---|---|
| Main Focus | Scalable distributed systems | Scalable UI architectures |
| Scale Discussion | Servers, databases, traffic | Components, app structure, users |
| Typical Concepts | Sharding, load balancing, rate limiting | State management, routing, lazy loading |
| Data Handling | Table schemas, replication, indexing | Client-side stores, caching, fetching |
| Performance | Latency, throughput, uptime | Bundle size, TTI, re-renders |

### How You'll Be Graded

| Category | What Interviewers Look For |
|---|---|
| Scope and Requirements | Did you clarify the problem before designing? |
| Architecture and State Management | Is your component and state strategy sound? |
| Data Handling and API Design | Are your data flow and caching choices justified? |
| Performance and Optimization | Did you address bundle size, rendering, and accessibility? |
| Communication and Trade-offs | Can you explain why you chose one option over another? |

### The RADIO Framework

RADIO is a practical interview structure, not a strict script. Use it to ensure you cover every dimension:

| Letter | Meaning | What It Covers |
|---|---|---|
| R | Requirements | Clarify scope, functional and non-functional needs |
| A | Architecture | Component hierarchy, state, routing, patterns |
| D | Data Model | Client store shape, normalization, persistence |
| I | Interface | Protocol choice, API shape, UX edge cases |
| O | Optimizations | Performance, accessibility, security, observability |

**Interview time allocation:** ~10% Requirements, ~30% Architecture, ~30% Deep dives, ~20% Trade-offs and wrap-up.

### Quick recall
- Frontend system design focuses on UI architecture, state management, data flow, and performance
- Interviewers want to see structured thinking and explicit trade-off reasoning
- RADIO = Requirements, Architecture, Data Model, Interface, Optimizations
- Senior answers discuss trade-offs; junior answers name familiar technology
- Always clarify scope before drawing boxes

---

## 2. Requirements

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: What must the system do? What is in scope vs out of scope?
- Non-functional: Performance targets, mobile support, offline needs, accessibility, security, scalability, observability

### Architecture

Spend no more than 10% of your interview on requirements. Your goal is to rapidly establish what you are building, at what scale, and with which constraints — before touching architecture.

**Step 1 — Functional requirements.** Divide into must-have and nice-to-have:

| Type | Examples |
|---|---|
| Must-have | Infinite scrolling feed, reactions, post creation, basic profiles |
| Nice-to-have | i18n, analytics, advanced privacy controls, accessibility features |

**Step 2 — Non-functional requirements.**

| Area | Examples |
|---|---|
| Performance | Feed loads in under 500ms |
| Mobile support | Mobile-first, responsive layouts |
| Offline access | Cache recent posts, support reads offline |
| Accessibility | Keyboard navigation, screen-reader support |
| Security | Secure auth, XSS prevention |
| Scalability | Must serve millions of DAUs |
| Observability | Error logging, performance monitoring |
| Data consistency | Real-time vs eventual consistency decision |

**Step 3 — Napkin math (optional, 60 seconds max).** Ground your architecture in numbers:

```
10M DAUs, 2 posts/user/day = 20M posts/day
Peak posts/sec: (20M / 24 / 3600) × 2 ≈ 460 posts/sec

5 feed fetches/user/day = 50M feed requests/day
Peak feed req/sec: (50M / 24 / 3600) × 2 ≈ 1,167 req/sec
```

**Step 4 — User roles and access patterns.** Regular users, admins, guests. Authentication required or public?

**Step 5 — Data requirements.** User data, post data, media (CDN), metadata for analytics and logging.

### Key trade-offs
| Decision | Option A | Option B | When to pick |
|---|---|---|---|
| Scope | Clarify before designing | Jump to solution | Always clarify first |
| Scale math | Estimate publicly | Skip | Estimate when scale affects architecture choices |

### Staff-level considerations
- Clarifying requirements protects you from designing the wrong thing
- Napkin math reveals whether you need CDN, pagination, or real-time infrastructure
- Non-functional requirements (accessibility, i18n, offline) are often where senior engineers distinguish themselves

### Quick recall
- Split into functional (must-have, nice-to-have) and non-functional (perf, scale, a11y, security)
- Do quick scale math to anchor architecture decisions
- Clarify user roles and data types before proceeding
- Keep this section to 10% of interview time
- Non-functional requirements surface senior-level thinking

---

## 3. Architecture

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: Is this a read-heavy or write-heavy UI? Real-time or batch?
- Non-functional: How many engineers will own this? Does it need SSR? What are re-render tolerance levels?

### Architecture

Architecture is the most important and time-consuming section — aim for 30% of your interview. Start with a high-level diagram and return to add detail as you discuss data flow, performance, and state management.

**Key principle:** Focus on client-side architecture. Treat the server as a blackbox exposing APIs. Draw rectangular boxes representing components, with arrows showing data flow. Nest child components inside parent containers.

**MVVM pattern (recommended for complex UIs like Airbnb):**

```
User → React Router → BookingsListContainer
  ↓
  useViewModel() — bridges UI and business logic
    → Store (useContext) — holds global state
    → Network Layer — all API calls
  ↓
  BookingsListContainerView (dumb render)
    → VirtualizedList
      → BookingsCard
        → ImageSlideShow
    → Img Manager → Image Cache → Image Service
```

**MVC pattern (recommended for action-heavy UIs like Sprint Board):**

```
User Action → Board Controller
  → Data Model Store (source of truth)
    → Server sync
  → Views (SprintBoard, CreateComposer)
    → Child Components (columns, tickets)
```

```jsx
// MVVM pseudocode
<App>
  <Router>
    <Route path="/bookings"><BookingsListContainer /></Route>
  </Router>
</App>

// Container calls useViewModel() for data + actions
// View receives props only — zero business logic
// ImgManager checks cache before fetching from ImageService
```

**Commonalities across all architectures:**
- Component hierarchy with clear separation of concerns
- Dumb/presentational components vs smart containers
- Unidirectional data flow
- Reusable UI widgets isolated from business logic
- Data flow documented: where state lives, how it moves

| Aspect | Description |
|---|---|
| Performance | Virtualization, lazy loading, debouncing |
| Scalability | Pagination, horizontal scaling patterns |
| Maintainability | Modular components, tests, coding standards |
| Security | XSS prevention, auth, CSRF |
| UX | Responsive, accessible, internationalized |

### Key trade-offs
| Pattern | MVVM | MVC | When to pick |
|---|---|---|---|
| Business logic location | ViewModel hook | Controller class | MVVM for React hooks model; MVC for class-based or team familiarity |
| Testing | ViewModel unit-testable in isolation | Controller unit-testable in isolation | Both are valid; pick based on team convention |
| Complexity | Slightly more layering | More direct | MVVM scales better for complex data transformations |

### Staff-level considerations
- Architecture choice has team ownership implications — MVVM maps well to hook-based teams
- Return to this diagram throughout the interview as new requirements surface
- Call out where error boundaries, loading states, and offline handling live in your diagram
- Observability hooks (logging, analytics) should be placed in the network/controller layer, not the view

### Quick recall
- Focus on client-side only; treat server as blackbox
- Use MVVM for React (ViewModel hook bridges store and UI) or MVC for action-driven boards
- Dumb components render; containers/view-models fetch, transform, and dispatch
- Draw component hierarchy with arrows showing data flow direction
- Architecture section is ~30% of interview time — return to it as deep dives happen

---

## 4. Data Model

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: What entities does the UI need? What relationships exist between them?
- Non-functional: Does data need to persist across refreshes? Offline support required? How frequently does it update?

### Architecture

Spend about half this section on state management choices and half on the actual client data model shape. Aim for 15% of total interview time.

**State management options:**

| Type | Description | Best for |
|---|---|---|
| useState | Local component state, built-in | Isolated UI pieces, form fields |
| useContext | Global state via React tree, no library | Auth, theme, language, small-medium apps |
| Redux | Strict global state with reducers and devtools | Large, complex codebases needing audit trail |
| Zustand | Minimal global state store, simple API | Growing apps wanting less Redux boilerplate |
| Recoil | Atomic state, derived data | Complex derived state across many components |
| MobX | Observable-based reactivity | Complex reactivity with minimal wiring |

**Rule:** Use scoped (local) state by default. Only reach for global state when data is shared across distant components.

| State Type | Impact on Re-renders |
|---|---|
| Scoped (useState) | Only owning component and its children re-render |
| Global (useContext/Redux) | All consumers re-render on any state change |

**Client-side persistence options:**

| Storage | Pros | Cons |
|---|---|---|
| localStorage | Simple, persists, easy | Synchronous, small limit, strings only |
| sessionStorage | Same but clears on tab close | Data lost on close |
| IndexedDB | Large capacity, async, complex objects | Complex API, browser quirks |
| Cookies | Sent with requests, auth/session use | Tiny size, less secure for data |

**Client data model — TypeScript shape:**

```ts
type App = {
  user: User;
  settings: UserSettings;
  feed: Feed;
};

type Feed = {
  items: FeedItem[];
  page: number;
  size: number;
};

type FeedItem = {
  type: 'post' | 'announcement' | 'update';
  creationDate: string;
  author: User;
  content: FeedItemContent;
  comments: FeedItemComment[];
};

type FeedItemContent = {
  title: StyledText;
  body: StyledText;
  media?: Media;
};

type User = { id: string; name: string; avatarUrl?: string };
type Media = { url: string; type: 'image' | 'video' | 'audio' };
type StyledText = { /* rich text, colors, links, mentions */ };
```

**Normalized vs non-normalized state:**

```ts
// Non-normalized: author duplicated in every post
const feed = [{ id: "p1", author: { id: "u1", name: "Alice" }, ... }];

// Normalized: entities stored once, referenced by ID
const users = { u1: { id: "u1", name: "Alice" } };
const posts = { p1: { id: "p1", authorId: "u1", commentIds: ["c1"] } };
const comments = { c1: { id: "c1", authorId: "u2", text: "Nice!" } };
```

### Key trade-offs
| Option | Non-normalized | Normalized | When to pick |
|---|---|---|---|
| Read complexity | Simple, no reconstruction | Requires dereferencing IDs | Non-normalized for mostly-read, rarely-updated data (news feed) |
| Update consistency | Must update in multiple places | Single source of truth | Normalized for relational data updated frequently (chat, board) |
| Cache efficiency | More memory per entity | Deduplicates shared entities | Normalized for apps with lots of shared entities (users in many records) |

### Staff-level considerations
- Choosing global state for everything creates hidden performance problems — scoped state is the default
- Normalization decisions affect how optimistic updates and cache invalidation work
- For feeds with minimal shared entities, non-normalized is pragmatically fine
- Model design should drive component design, not the reverse
- Type your client model explicitly in TypeScript — it is the contract between your API layer and your components

### Quick recall
- Prefer useState for local state, useContext for lightweight global state
- Normalized store = entities by ID — prevents duplication, simplifies updates
- Non-normalized is fine for read-heavy, rarely-mutated data like a news feed
- Client data model should mirror the UI's actual rendering needs
- IndexedDB for offline/large datasets; localStorage for small, simple persistence

---

## 5. Interface Communication

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: Does the feature need real-time updates? Bidirectional communication? One-way streaming?
- Non-functional: Latency tolerance, scale, fallback requirements for older browsers

### Architecture

The "I" in RADIO covers how the frontend communicates with the backend. Choose your protocol based on the product's real-time needs before designing API endpoints. Spend about 5% of interview time on protocol selection.

| Protocol | Description | Best Use Case | Pros | Cons |
|---|---|---|---|---|
| HTTP (REST) | Stateless request-response | CRUD, feeds, most APIs | Simple, cacheable, debuggable | No real-time push |
| Short Polling | Client requests on a timer | Low-frequency updates | Easy to implement | Wastes bandwidth |
| Long Polling | Server holds connection until update | Near real-time, legacy fallback | More responsive than short polling | Ties up server resources |
| Server-Sent Events (SSE) | Server pushes to client (one-way) | Live feeds, AI streaming, notifications | Simple API, auto-reconnect, HTTP-native | One-way only |
| WebSockets | Full-duplex persistent connection | Chat, collaborative editing, multiplayer | Real-time, low-latency, bidirectional | Stateful server, harder to scale |
| GraphQL | Client-defined queries | Complex nested data, SPAs, mobile | Reduces over/under-fetching, type-safe | Schema required, learning curve |

**Decision guide:**
- Real-time two-way → WebSockets
- Server-to-client streaming (AI responses) → SSE
- Standard data fetching → REST or GraphQL
- Chat, collaborative editing → WebSockets
- Notifications → SSE or WebSockets

### Key trade-offs
| Option | WebSockets | SSE | When to pick |
|---|---|---|---|
| Direction | Bidirectional | Server → client only | WebSockets for chat/collab; SSE for AI streaming, notifications |
| Complexity | Stateful, harder to load-balance | Stateless, HTTP-compatible | SSE if you only need server push |
| Reconnection | Manual | Built-in | SSE for simpler reconnection logic |

### Staff-level considerations
- Protocol choice affects infrastructure: WebSockets need sticky sessions or a pub/sub broker
- SSE works over HTTP/2 and naturally supports load balancing — prefer it over WebSockets for unidirectional streams
- For most news feeds and dashboards, HTTP polling or REST is sufficient and simpler to operate
- Always plan a fallback for clients that cannot maintain persistent connections

### Quick recall
- Match protocol to product: chat → WebSocket, AI streaming → SSE, feed → REST
- SSE = server push over HTTP, one-way, auto-reconnect, easy to load-balance
- WebSocket = bidirectional, persistent, stateful, needs sticky sessions
- HTTP REST remains the default for most data-fetching use cases
- Protocol choice drives backend infrastructure requirements

---

## 6. API Design

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: What endpoints does the UI need? What data shape does each view require?
- Non-functional: Authentication mechanism, versioning strategy, error format, pagination approach

### Architecture

API design is the bridge between client and server. Spend up to 20% of interview time here. Define request/response shapes explicitly — this shows you think about the consumer contract.

**Protocol by use case:**

| App Type | Example Feature | Protocol |
|---|---|---|
| Chat | Real-time messaging | WebSockets |
| News Feed | Infinite scroll | HTTP REST |
| Notifications | Instant alerts | SSE or WebSockets |
| Collaborative editing | Multi-user document | WebSockets |
| AI streaming | Token-by-token response | SSE |
| Profile / settings | Fetch and update preferences | HTTP REST or GraphQL |

**Facebook-style feed API example:**

```
// Get Feed — cursor-based pagination
GET /api/v1/feed
Headers: { Authorization: Bearer <token>, X-User-ID: user_123 }
Query: { cursor: string, limit: number, post_types: PostType[] }

// Response
{
  "data": [
    {
      "id": "post_1",
      "author": { "id": "user_123", "name": "Alice" },
      "content": "Hello world",
      "createdAt": "2024-05-19T18:24:00Z",
      "media": [{ "url": "https://cdn.example.com/img.jpg", "type": "image" }],
      "comments": [{ "id": "c1", "author": { "id": "u2", "name": "Bob" }, "text": "Nice!" }]
    }
  ],
  "nextCursor": "YXJyYXljb25uZWN0aW9uOjEw",
  "hasMore": true
}

// Create Post
POST /api/v1/feed
Headers: { Authorization: Bearer <token> }
Body: { title: string, media: Media[] }
Response: { id: string, status: "created" }
```

**Why cursor-based pagination?** Unlike offset pagination, cursors handle rapidly-changing data. New posts arriving between fetches won't cause duplicates or skipped items. The server returns a pointer to the last seen item; the client uses it for the next fetch.

**API best practices:**
- Version all endpoints: `/api/v1/...`
- Use consistent naming: snake_case or camelCase throughout
- Pass auth in `Authorization` header, never in URLs
- Return correct HTTP status codes (200, 201, 400, 401, 404, 500)
- Return meaningful error objects: `{ error: string, message: string, status: number }`
- Support filtering and sorting to reduce payload size
- Document the contract — frontend and backend must agree on shape

### Key trade-offs
| Option | Cursor pagination | Offset pagination | When to pick |
|---|---|---|---|
| Data consistency | Stable even as data changes | Can skip/duplicate on rapid changes | Cursor for feeds and real-time data |
| Random access | Not possible | Easy to jump to page N | Offset for admin tables, export, known position |
| DB performance | Efficient at any depth | Slow at large offsets | Cursor for large datasets |

### Staff-level considerations
- API contracts should be treated as a versioned interface — breaking changes require a new version
- Idempotency keys on write operations prevent duplicate submissions on retry
- Consider BFF (Backend for Frontend) pattern when multiple clients need different data shapes
- Request headers like `X-Request-ID` enable distributed tracing across services
- Over-fetching can be reduced with GraphQL field selection or sparse fieldsets in REST

### Quick recall
- Version your API (`/api/v1/...`) and document the contract
- Cursor pagination over offset for feeds and real-time data
- Return consistent error shapes with status codes
- Auth in headers, never in URLs
- Design endpoints around the UI's data needs, not the database schema

---

## 7. Optimizations

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: Which parts of the UI are performance-critical? What is the target TTI / LCP?
- Non-functional: Target devices (low-end mobile?), network conditions, accessibility requirements

### Architecture

Optimizations are your chance to stand out. Spend 20% of interview time here. Focus on the optimizations that fit the specific scenario — not a laundry list.

**Network optimizations:**
- HTTP/2 multiplexing: send multiple requests over a single connection
- Brotli/GZIP compression on all text assets (JS, CSS, JSON)
- Caching: browser cache headers, CDN, Apollo/React Query for API responses
- Batch requests: group similar fetches to reduce round trips
- Image optimization: compress, resize on demand via microservice, WebP format
- Bundle splitting: app code vs vendor code; lazy-load heavy UI sections

**Rendering optimizations:**
- SSR for above-the-fold content; CSR for dynamic interactions
- Virtualization (`react-window`, `react-virtualized`) for long lists — render only visible items
- Skeleton screens and shimmer loaders to improve perceived performance
- Code splitting and dynamic `import()` for route-level chunks
- Tree shaking to eliminate dead code from bundles
- `requestIdleCallback` / `requestAnimationFrame` for deferred non-critical work
- `React.memo` and `useMemo` to prevent unnecessary re-renders
- Debounce/throttle scroll and input handlers

**Measuring performance:**
- **Local:** Chrome DevTools, Lighthouse, PageSpeed Insights
- **Real-user monitoring (RUM):** track TTI, FCP, LCP, CLS, FPS in production via Datadog, Sentry, or custom telemetry

**User experience optimizations:**
- Handle all states: loading (skeletons), error (retry button), empty, success
- Avoid duplicate requests and race conditions with `AbortController`
- Mobile-first responsive design, tested on real devices
- Preload above-the-fold images; lazy-load below-the-fold

**Accessibility (a11y):**
- Keyboard navigation for all interactive elements
- Semantic HTML5 elements (`<nav>`, `<main>`, `<article>`)
- ARIA roles, states, and properties for dynamic content
- Sufficient color contrast (WCAG AA minimum)
- Support for `prefers-reduced-motion`

**Security optimizations:**
- XSS: sanitize all user-generated content before rendering; never use `dangerouslySetInnerHTML` with untrusted data
- Rate limiting on write endpoints; CAPTCHA for public forms
- CORS: configured per-domain, no wildcard `*` in production
- CSRF tokens on all state-changing requests
- Store session tokens in `httpOnly` secure cookies, not `localStorage`
- Content Security Policy (CSP) headers to prevent inline script injection
- HTTPS everywhere; redirect HTTP to HTTPS

### Key trade-offs
| Option | SSR | CSR | When to pick |
|---|---|---|---|
| Initial load | Fast, SEO-friendly | Slower, JS must load first | SSR for content-heavy, SEO-required pages |
| Interactivity | Needs hydration step | Fast once JS is loaded | CSR for highly-interactive dashboards |
| Infrastructure | Requires server runtime | Static hosting possible | SSR adds deployment complexity |

### Staff-level considerations
- Performance work should be data-driven — measure RUM before optimizing
- Establish Core Web Vitals SLOs (LCP < 2.5s, CLS < 0.1, INP < 200ms) and monitor regressions in CI
- Bundle size budgets enforced in CI prevent gradual bloat
- Security is a layered practice: sanitize inputs, validate server-side, audit dependencies regularly

### Quick recall
- Network: compression, HTTP/2, CDN, caching, image optimization
- Rendering: SSR above-fold + CSR interactions, virtualization, code splitting, tree shaking
- Measure first: RUM telemetry beats guesswork
- Security: XSS sanitization, CSP, httpOnly cookies, CORS, CSRF tokens
- Accessibility: semantic HTML, ARIA, keyboard navigation, color contrast

---

## 8. Design Auto Complete Search

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: Text-only or rich results (images, links)? API-driven or client-side data? Keyboard navigation required? Infinite scrolling in results?
- Non-functional: Latency target, offline support, i18n, fuzzy matching, debounce strategy

### Architecture

An autocomplete component is a reusable, composable widget. Its architecture separates the input trigger, the results display, and the data-fetching strategy into distinct layers.

**Component structure:**

```
<AutoComplete>
  <InputUI />           — captures keystrokes, triggers controller
  <ResultsUI />         — renders suggestion list
  <Controller />        — decides cache vs network, manages state
    → Cache            — in-memory map keyed by query string
    → Server           — API endpoint for dynamic results
```

**Key design decisions:**
1. **Debounce input** — wait for idle time (200–300ms) before firing API call
2. **Cache keyed by query** — prevent redundant network requests for the same prefix
3. **Race condition handling** — use a request map so the UI always shows results for the current input, not an out-of-order response
4. **Pagination** — support cursor or offset; use IntersectionObserver for infinite scroll in the dropdown
5. **Offline mode** — serve cached results, show "offline" indicator, block network requests

**Data model:**

```ts
type AutoCompleteProps = {
  dataContext: NetworkContext | ClientContext;
  cacheContext?: { type: 'network-only' | 'network-and-cache' | 'cache-only' };
  debounce?: boolean;
  debounceDuration?: number;
  minQueryLength?: number;
  onChange?: (val: string) => void;
  onSelect?: (result: AutoCompleteResult) => void;
  resultsRenderer?: (result: AutoCompleteResult) => JSX.Element;
};

type AutoCompleteResult = {
  title?: string;
  subtitle?: string;
  avatar?: string;
  action?: { type: 'deeplink' | 'expand'; url: string };
};
```

**Cache structures (best to worst):**

```ts
// Option 1: Hash map (simple, fast, per-session)
const cache = { "go": [result1], "goo": [result1, result2] };

// Option 2: Normalized store (best for long-lived apps)
const store = {
  results: { 1: { id: 1, text: "google" }, 2: { id: 2, text: "gmail" } },
  searches: { "go": [1], "goo": [1, 2] }
};
```

### Key trade-offs
| Option | Hash map cache | Normalized store | When to pick |
|---|---|---|---|
| Simplicity | High | Medium | Hash map for simple/short-lived sessions |
| Deduplication | None — entries repeated | Entries stored once | Normalized for long sessions with repeated results |
| Update consistency | Must update in all keys | Update once | Normalized when results can change (user profile updates) |

### Staff-level considerations
- Race conditions in autocomplete are a common production bug — keying results by query string in a map prevents out-of-order display
- Accessibility: `role="combobox"`, `role="listbox"`, `aria-autocomplete="both"`, keyboard arrow navigation
- On mobile, consider different debounce durations (users type slower on touch)
- Observability: log query → result count, cache hit rate, error rate per query

### Quick recall
- Debounce keystrokes (200-300ms) before firing API calls
- Cache results keyed by query string to prevent redundant fetches
- Handle race conditions: show results for the current input, not the last response
- Use IntersectionObserver for infinite scroll in the dropdown
- Semantic ARIA roles: `combobox` on input, `listbox` on results container

---

## 9. Design Chat App

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: Real-time send/receive, offline message queuing, conversation list, message history
- Non-functional: Delivery receipts, typing indicators (out of scope initially), latency minimization, accessibility, global audience

### Architecture

Chat is the canonical WebSocket use case. The frontend maintains a persistent connection for real-time delivery and uses HTTP for auth and initial data loading.

**MVC component structure:**

```
Model:
  User { id, name, avatarUrl }
  Message { id, conversationId, senderId, text, isSent, timestamp }
  Conversation { id, participantIds, lastMessageId }

View:
  ConversationsScreen — list of active conversations
  ConversationDetailScreen — messages within one conversation

Controller:
  Handles user events, WebSocket messages, offline queue flush
```

**Auth + WebSocket flow:**
1. User logs in → receives JWT via `POST /api/auth/login`
2. Client opens `wss://` connection with JWT in handshake header
3. Incoming messages delivered over WebSocket; UI updates in real-time
4. Offline messages stored in IndexedDB → flushed when connection restores

**Normalized client store:**

```ts
interface ClientStore {
  users: { [id: string]: User };
  messages: { [id: string]: Message };
  conversations: { [id: string]: Conversation };
  currentConversationId: string | null;
}
```

**API endpoints:**

```
POST   /api/auth/login                           — authenticate, receive JWT
GET    /api/conversations?afterId=&limit=10      — paginated conversation list
GET    /api/conversations/:id/messages?afterId=  — cursor-paginated messages
POST   /api/conversations/:id/messages           — send message
PUT    /api/messages/:id/status                  — mark offline message as sent
```

**Pagination:** Use cursor-based (not offset) because messages are inserted continuously. Cursor prevents duplicates or skipped messages when new messages arrive between page fetches.

**Scroll implementation:** IntersectionObserver for infinite scroll — runs off the main thread, avoids custom scroll debouncing.

### Key trade-offs
| Option | WebSockets | Long Polling | When to pick |
|---|---|---|---|
| Latency | Sub-100ms | 1-3s typical | WebSockets for real-time chat |
| Infrastructure | Sticky sessions or pub/sub broker | Standard HTTP servers | Long polling if WebSocket infrastructure is not available |
| Connection cost | Persistent, one per session | Per-request overhead | WebSockets more efficient at scale |

### Staff-level considerations
- Offline queue in IndexedDB with idempotency keys prevents duplicate sends on reconnect
- Virtualize the message list (`react-window`) — conversations with thousands of messages will thrash the DOM without it
- Typing indicators require throttled WebSocket events (send "typing" every 3s max)
- Observability: track message delivery latency, WebSocket reconnection rate, offline queue depth
- For multi-device support, use server-side fan-out with a pub/sub layer (Redis, Kafka)

### Quick recall
- WebSockets for bidirectional real-time messaging; HTTP for auth and history
- Store offline messages in IndexedDB; flush on reconnect with idempotency
- Normalize client store: users, messages, conversations as separate dictionaries
- Cursor pagination for messages — stable under continuous new data
- Virtualize the message list for performance; IntersectionObserver for infinite scroll

---

## 10. Design Google Calendar

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: View events (day/week/month), create/edit/delete events, conflict detection, conflict resolution
- Non-functional: Time zone support, responsive across devices, accessibility (keyboard navigation, screen readers), performance for large event sets

### Architecture

Calendar is a data-heavy, interaction-heavy UI that benefits from MVC architecture. The client manages view state (current view mode, date range) while the server provides event data.

**MVC breakdown:**

```
Model:
  Event { id, title, startTime, endTime, location, attendees[], isRecurring }
  User { id, name, email }
  ViewState { currentView: 'day' | 'week' | 'month', selectedDate }

View:
  CalendarView       — renders grid for chosen view mode
  EventDetailView    — displays/edits a single event
  CreateEventModal   — form for new event creation

Controller:
  EventController     — CRUD for events, conflict resolution
  ConflictController  — detects overlapping events
```

**Conflict detection algorithm:**

```js
function detectConflicts(events) {
  const sorted = events.sort((a, b) => new Date(a.startTime) - new Date(b.startTime));
  const conflictGroups = [];
  for (let i = 0; i < sorted.length - 1; i++) {
    if (new Date(sorted[i].endTime) > new Date(sorted[i + 1].startTime)) {
      // group events that overlap
      addToConflictGroup(sorted[i], sorted[i + 1], conflictGroups);
    }
  }
  return conflictGroups;
}
```

**API endpoints:**

```
GET  /events?startDate=&endDate=     — filtered by visible date range
POST /events                          — create event
PUT  /events/:id                      — update event
DEL  /events/:id                      — delete event
GET  /events/conflicts                — list conflicting events
PUT  /events/conflicts/:id            — resolve conflict (reschedule or cancel)
```

**Pagination:** Load events by visible date window. On view change (e.g., month → week), re-query with the new range. Lazy-load event details on click.

**Client store:**

```ts
{
  events: Event[];         // current view's events
  users: User[];           // attendees
  views: { currentView: 'week', selectedDate: string };
  filters: {};
}
```

### Key trade-offs
| Option | HTTP REST | WebSockets | When to pick |
|---|---|---|---|
| Real-time sync | Polling or long-poll | Push updates instantly | WebSockets if shared calendars need live sync; REST otherwise |
| Complexity | Simple CRUD | Session management | REST first; add WebSocket for collaborative calendars |
| Conflict resolution | Optimistic update + server check | Immediate server push on conflict | Either; optimistic is better UX |

### Staff-level considerations
- All event times stored in UTC server-side; convert to user's timezone client-side using `Intl.DateTimeFormat`
- Recurring events are a significant complexity surface — generate occurrences client-side or expand server-side with an `until` boundary
- Optimistic concurrency: detect conflicts client-side immediately, confirm server-side
- Virtualize calendar grids for month view with many events
- Service workers for offline calendar reads

### Quick recall
- MVC: Event model, CalendarView, EventController + ConflictController
- Store times in UTC, convert to local timezone in the UI
- Conflict detection: sort by start time, compare adjacent event overlaps
- Paginate by date range matching current view window
- Virtualize large event lists; debounce search/filter operations

---

## 11. Design Sprint Board

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: View/manage current sprint, create tickets (title, description, assignee, priority), drag-and-drop to reorder within and across columns, add custom columns
- Non-functional: Optimistic updates, shimmer loading states, accessibility (keyboard drag-and-drop), responsive, i18n, CSR preferred

### Architecture

Sprint board is an MVC application where the controller handles drag-and-drop events, the model store syncs with the server, and views are pure rendering components.

**Component structure:**

```
<App>
  <BoardController>
    <SprintBoard>
      <Column (Todo) />
      <Column (In Progress) />
      <Column (Done) />
    </SprintBoard>
    <CreateComposer />
  </BoardController>
</App>
```

**Drag-and-drop flow:**
1. `ondragstart` — controller records dragged ticket ID
2. `ondragover` — highlight target column
3. `ondrop` — controller gets new column ID, applies optimistic update to store, fires server update
4. On server success — confirm; on failure — roll back to previous position

**API:**

```ts
// Get board with paginated tickets
GET /api/board/:boardId?limit=&page=
// Create ticket
POST /api/ticket  { title, points, boardId }
// Move ticket
POST /api/ticket/move  { boardId, ticketId, targetColumnId }
// Create column
POST /api/column  { boardId, name }
```

**Protocol choice:** GraphQL for board data — allows clients to fetch exactly the fields needed for the current view (column names + ticket summaries) without over-fetching full ticket detail.

**Optimizations:**
- IntersectionObserver for paginating tickets within columns
- Virtualize ticket lists in long columns
- Hybrid SSR for initial board load, CSR for interactions
- Code-split ticket modal and other heavy UI
- Vendor bundle splitting for independent caching

### Key trade-offs
| Option | Optimistic update | Wait for server | When to pick |
|---|---|---|---|
| UX | Instant, feels real-time | Delayed, may feel sluggish | Optimistic for drag-and-drop, always |
| Complexity | Must implement rollback | Simpler | Optimistic is worth the complexity for interactive boards |
| Consistency | Possible brief divergence | Always consistent | Optimistic with server confirmation is the right balance |

### Staff-level considerations
- Ticket ordering must be stored server-side (a sort index field) to survive page reloads and multi-user sessions
- Multi-user collaboration requires WebSocket push or SSE for board updates — otherwise two users can conflict silently
- Accessibility: keyboard-navigable drag-and-drop using `aria-grabbed`, `aria-dropeffect`, and arrow key handlers
- Observability: track ticket move latency, failed server updates, and board load time per column count

### Quick recall
- MVC: BoardController handles drag events, DataModelStore syncs with server, Views render
- Optimistic updates for drag-and-drop: update store immediately, confirm/rollback on server response
- GraphQL to fetch exactly board + column + ticket fields needed
- IntersectionObserver for infinite scroll within columns
- Store sort index server-side for stable multi-user ordering

---

## 12. Design Facebook Newsfeed

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: Infinite-scroll feed of posts (text, images), reactions (like, heart), create/edit/delete posts, basic user profiles
- Non-functional: Performance (< 500ms per feed load), mobile-first, offline-friendly caching, near-real-time updates, accessible, secure

### Architecture

News feed is a read-heavy, mostly-consumed UI. It benefits from an MVC architecture with cursor-based pagination, virtualization, and a non-normalized client store (minimal shared entities to update).

**Component hierarchy:**

```
<FeedContainerView>
  <PostComposer />          — create new posts
  <FeedList>
    <VirtualizedList>
      <FeedItem>
        <HeaderView />      — author, timestamp
        <BodyView />        — text, media
        <ReactionsBar />    — like, comment counts
      </FeedItem>
    </VirtualizedList>
  </FeedList>
</FeedContainerView>
```

**Data flow:**
- Controller fetches feed via `GET /api/v1/feed?cursor=&limit=`
- Normalizes response into DataModelStore
- FeedList renders from store using a virtualized list
- New post via `POST /api/v1/feed` — optimistic insert at top, confirm with server

**Non-normalized store is appropriate here** because posts are mostly consumed, not updated. Author names are not edited frequently. The tradeoff of some duplication is worth the simpler read path.

```ts
const feedStore = {
  pagination: { next_cursor: "abc123" },
  results: [
    { id: "p1", author: { id: "u1", name: "Alice" }, content: "...", reactions: { likes: 20 } }
  ]
};
```

**Performance strategy:**
- SSR for above-the-fold posts (first 3-5 items), CSR for infinite scroll
- Cursor-based pagination — stable as new posts arrive
- IntersectionObserver to trigger next page fetch
- Virtualization: recycle DOM nodes for scrolled-out posts
- Images: lazy-load with `loading="lazy"`, `srcset` for responsive sizes, WebP format
- Shimmer placeholders during loading

**Security:**
- XSS: sanitize all user-generated post content before rendering
- CORS: configured per trusted origin
- HTTPS everywhere

### Key trade-offs
| Option | SSR + CSR hybrid | CSR only | When to pick |
|---|---|---|---|
| Initial load | Fast, SEO-friendly, above-fold visible immediately | Slower, blank screen until JS hydrates | Hybrid for social feeds needing SEO and fast FCP |
| Complexity | Requires server setup (Next.js) | Simple static hosting | Hybrid is standard for production social feeds |

### Staff-level considerations
- Real-time updates (new posts from friends) can be handled with SSE pushing a "new posts available" notification, then the user pulls with a banner click — avoids disruptive feed re-ordering
- Pagination cursor should be opaque and server-generated (base64 encoded position), not a page number
- Like reactions require optimistic updates: increment client-side immediately, confirm server-side
- Image CDN with on-demand resizing reduces storage requirements and bandwidth

### Quick recall
- Non-normalized store for news feed — posts are consumed, not frequently updated
- SSR above-fold + cursor-paginated CSR for infinite scroll
- Virtualize the feed list to handle thousands of DOM nodes
- Shimmer loaders, loading/error/empty states for every network call
- SSE or polling for "new posts available" — let user choose to refresh rather than auto-reorder

---

## 13. Design Pinterest

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: Masonry grid of pins (variable-height images), infinite scroll, responsive across devices, logged-in vs logged-out content, pinning/saving
- Non-functional: SSR for initial load (SEO), CSR for interactions, image optimization, virtualization for scroll performance

### Architecture

Pinterest's defining characteristic is the masonry grid — variable-height items arranged across equal-width columns. This requires a height-balancing algorithm and careful image loading strategy.

**Component hierarchy:**

```
<HomepageView>
  <MasonryComponent>
    <FeedItem pin={pin} />   — positioned absolutely or in column
  </MasonryComponent>
</HomepageView>
```

**Masonry layout options:**

Option 1 — Column-based (CSS columns):
```css
.masonry-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}
```
Pro: Simple. Con: Changes DOM order — keyboard navigation follows column order, not visual row order.

Option 2 — Absolute positioning with height-balance algorithm:
```js
function arrangeHeightBalanced(pins, numCols, colWidth, gap) {
  const columnHeights = Array(numCols).fill(0);
  return pins.map(pin => {
    const shortestCol = columnHeights.indexOf(Math.min(...columnHeights));
    const left = shortestCol * (colWidth + gap);
    const top = gap + columnHeights[shortestCol];
    columnHeights[shortestCol] = top + pin.height;
    return { ...pin, left, top, width: colWidth };
  });
}
```
Pro: Preserves DOM order for accessibility; enables virtualization. Con: Complex, must recalculate on resize.

**Image loading strategy — parallel load, ordered paint (preferred):**
1. Fetch pin data from server
2. Calculate masonry layout
3. Load all images in parallel via `new Image()` off-DOM
4. Paint images in order using `React.Suspense` as they become ready

This provides smooth progressive reveal without disjointed layout jumps.

**API:**
```
GET /api/feed?cursor=&size=20
Headers: { Authorization: Bearer <jwt> }
Response: { fetched: 20, nextCursor: "...", data: [{ id, images: { 75: {...}, 150: {...} }, alt_text }] }
```

**Performance:**
- Use `transform: translate(x, y)` instead of `top/left` — avoids layout reflows
- Debounce resize events for layout recalculation
- Web Workers for layout calculations off the main thread
- Virtualize: render only in-viewport pins, recycle DOM nodes on scroll

### Key trade-offs
| Option | CSS columns | Absolute positioning | When to pick |
|---|---|---|---|
| Accessibility | DOM order disrupted | DOM order preserved | Absolute positioning for accessible keyboard navigation |
| Virtualization | Difficult | Natural fit | Absolute positioning enables proper windowing |
| Complexity | Low | High | CSS columns for prototype; absolute for production |

### Staff-level considerations
- Web Worker for layout calculation prevents main-thread jank during resize
- Image sizing strategy: server returns multiple resolutions, client selects via `srcset` + `sizes`
- LRU cache in localStorage for recent pins — avoids re-fetching on browser back navigation
- Exponential backoff retry for failed image loads

### Quick recall
- Masonry = height-balanced column algorithm; pin shortest column first
- Absolute positioning preserves DOM order for accessibility and enables virtualization
- Parallel load + ordered paint provides smooth progressive image reveal
- Virtualize the grid; only render in-viewport pins
- Web Worker for layout math to keep main thread free

---

## 14. Rich Text Editor

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: Block elements (headings, lists, blockquotes), inline styles (bold, italic, links), media insertion, undo/redo, @mentions, hashtags
- Non-functional: Cross-browser consistency, mobile support, accessibility, performance with large documents, debounced saves

### Architecture

A WYSIWYG rich text editor is one of the most complex frontend components. The core decision is the rendering implementation strategy.

**Implementation options:**

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| `<textarea>` | Simple, browser-native, no quirks | Text only, no rich formatting | Too limited |
| `contentEditable` | Native cursor, keyboard events, accessible | Cross-browser inconsistencies, custom model required | Viable but complex |
| External library (Lexical, Draft.js, Slate.js) | Battle-tested, rich API, @mentions, accessibility | Dependency, bundle size, limited deep customization | **Recommended** |

**Recommended: Lexical or Draft.js** for production editors. These libraries solve cursor management, undo/redo, and cross-browser consistency that would take months to reimplement.

**MVC architecture:**

```
Server / GQL Layer — save/load document content
Model             — document state (text nodes, formatting, cursor position)
Controller        — processes input events, dispatches model changes
Views:
  InputFieldView  — the editing surface
  PopoverView     — @mention/hashtag dropdown, link editor
Interactors:
  FieldInteractor  — keystrokes, clicks, touch → Controller
  PopoverInteractor — selection, navigation in popover
```

**Debouncing saves:**

```js
function debounce(func, wait) {
  let timeout;
  return function(...args) {
    clearTimeout(timeout);
    timeout = setTimeout(() => func(...args), wait);
  };
}
const debouncedSave = debounce(saveToServer, 250);
```

**Caching strategy:**
```js
class EditorCache {
  constructor() { this.cache = {}; }
  get(key) { return this.cache[key]; }
  set(key, value) { this.cache[key] = value; }
}
// Store editor state snapshot for crash recovery
cache.set('editorState', editor.getEditorState());
```

**Props interface:**

```ts
interface RichEditorProps {
  onChange?: (json: string) => void;
  onFetchMentions: (page: number, size: number) => void;
  debounceInterval?: number;
  cacheType?: 'apollo' | 'local' | 'session' | 'none';
  cacheTTL?: number;
  placeholder?: string;
  autoFocus?: boolean;
}
```

### Key trade-offs
| Option | Lexical/Draft.js | Custom contentEditable | When to pick |
|---|---|---|---|
| Time to production | Days | Weeks-months | Library unless extremely custom requirements |
| Bundle size | +~50-100KB | Minimal | Library tradeoff is usually worth it |
| Customization | Moderate (plugin API) | Complete | Build custom only if the library API is fundamentally inadequate |

### Staff-level considerations
- Undo/redo history stack must be bounded to prevent memory bloat on long sessions
- Debounce interval should be tunable per use case (250ms for live preview, 1000ms for autosave)
- IndexedDB for offline draft persistence with crash recovery
- Operational Transforms or CRDTs required for real-time collaborative editing (complex — treat as a separate system design)

### Quick recall
- Use Lexical or Draft.js — battle-tested, accessible, @mention support out of the box
- Debounce keystrokes before updating state or firing saves (250ms typical)
- Cache editor state for crash recovery using IndexedDB or localStorage
- MVC: Model = document state, Controller = input handler, Views = editing surface + popover
- Undo/redo is built into library frameworks — document the history stack depth limit

---

## 15. Design Mentions

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: @mention and #hashtag triggers in text editor, popover with real-time results, keyboard navigation, links to profiles/topics, undo support
- Non-functional: Low latency, debounced queries, normalized cache, offline (serve cached results), i18n, ARIA compliance

### Architecture

Mentions are a feature layer on top of the rich text editor (see topic 14). The same MVC architecture applies, with the addition of a popover controller that responds to `@` and `#` triggers.

**Trigger detection flow:**
1. User types `@` → controller opens MentionPopover, begins debounced query
2. User continues typing → debounced query fires against mentions API
3. Results arrive → PopoverView renders list with keyboard navigation
4. User selects → mention entity inserted into document model as an immutable node
5. User deletes → if cursor is within mention span, entire mention node is removed

**Popover positioning options:**
- `position: absolute` relative to parent — simple but z-index management required
- React Portal — renders outside DOM hierarchy, cleanly handles overflow and z-index

**GraphQL API:**

```graphql
query getMentions($input: MentionInput) {
  id, type, title, url, photo
}

mutation createMessage($input: MessageInput) {
  text, metadata  # metadata contains mention ranges: [{ offset, length, entityId }]
}
```

**Rendering @mentions in saved text:**

```js
function renderText(text, metadata) {
  // metadata: [{ offset, length, type, entityId, url }]
  // Walk text, wrap substrings at given offsets in styled spans/links
  return processedSegments;
}
```

**Edge cases:**
- **Partial deletion** — if cursor lands inside a mention span, delete the entire entity node
- **Undo** — maintain action stack; undoing a mention selection restores the raw `@partial` text
- **New search cancellation** — cancel in-flight request when input changes (use AbortController)
- **Race conditions** — key queries by current input value; discard results for stale queries

**Network optimization:**
- Debounce at 200ms
- Normalize results cache: store entities by ID, searches map to entity ID arrays
- TTL on cached results (stale after 60s)

### Key trade-offs
| Option | React Portal for popover | Absolute positioned | When to pick |
|---|---|---|---|
| Z-index handling | Clean, renders outside DOM | Must manage stacking contexts | Portal when editor is inside overflow-hidden container |
| Positioning | Manual calculation required | Relative to parent automatically | Absolute when no overflow constraints |

### Staff-level considerations
- Mention entities must be immutable nodes in the document model — they cannot be partially edited
- For large user bases (millions of users), mention search needs server-side prefix indexing (trie or Elasticsearch)
- The metadata format for storing mentions in the database should use offset/length ranges, not embedded HTML
- Observability: track mention query latency, cache hit rate, selection rate per query

### Quick recall
- @mention trigger → debounced query → popover results → immutable entity node on select
- Debounce queries (200ms); normalize results cache by entity ID
- Handle deletions atomically — remove entire mention node if cursor is within span
- Use React Portal for popover to avoid z-index and overflow issues
- Metadata stored as offset/length ranges alongside plain text, not as embedded HTML

---

## 16. Build ChatGPT (Frontend)

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: Prompt input, streaming word-by-word response, conversation history, model switching (GPT-3.5/GPT-4)
- Non-functional: Real-time streaming (low latency), high availability, rate limiting, mobile-responsive, retry on network loss, secure input handling

### Architecture

ChatGPT's frontend is a streaming-first application. The key architectural challenge is rendering token-by-token updates without causing excessive React re-renders.

**Component structure:**

```jsx
<App>
  <ConvosContainer />     — sidebar: paginated conversation history
  <ChatWindow>
    <MessageList />       — virtualized list of messages
    <TypingIndicator />   — animates while streaming
    <MessageInput />      — user prompt, input sanitization
    <SendMessageBtn />    — rate-limited, reCAPTCHA gated
  </ChatWindow>
</App>
```

**Streaming response via SSE:**

```js
const eventSource = new EventSource('/api/conversation/stream');

eventSource.onmessage = (event) => {
  if (event.data === "[DONE]") { eventSource.close(); return; }
  const chunk = JSON.parse(event.data);
  updateLastMessage(chunk.choices[0].delta.content);
};
```

**Token buffering to reduce re-renders:**

```ts
// Batch tokens, flush via requestAnimationFrame
const [tokenBuffer, setTokenBuffer] = useState<string[]>([]);
const flushRef = useRef(false);

useEffect(() => {
  const flush = () => {
    if (flushRef.current && tokenBuffer.length > 0) {
      setRenderedMessage(prev => prev + tokenBuffer.join(""));
      setTokenBuffer([]);
      flushRef.current = false;
    }
    requestAnimationFrame(flush);
  };
  const id = requestAnimationFrame(flush);
  return () => cancelAnimationFrame(id);
}, [tokenBuffer]);
```

**Data model:**

```ts
type Message = {
  id: string;
  conversation_id: string;
  text: string;
  gpt_response: boolean;
  parent_message_id?: string;
  created_at: string;
  rating?: number;
};

type ConversationPreview = { id: string; title: string; updated_at: string };
```

**API endpoints:**

| Action | Endpoint | Notes |
|---|---|---|
| Create conversation | `POST /v1/conversation` | Returns `{ id }` |
| List conversations | `GET /v1/conversations?cursor=&limit=20` | Paginated |
| Get messages | `GET /v1/conversation/:id/messages?cursor=&limit=20` | Paginated |
| Send message (stream) | `POST /v1/conversation/:id/message` | SSE response stream |
| Rate message | `POST /v1/conversation/:id/message/rating` | Feedback |

**Edge case handling:**

| Case | Strategy |
|---|---|
| Empty/spam input | Debounce and validate; reject if empty or too short |
| Rapid multi-send | `AbortController` to cancel prior stream before starting new |
| Tab reload | Persist session in localStorage / backend |
| Network loss | Reconnect SSE using `Last-Event-ID` to resume without duplicates |
| Token expired | Re-authenticate and auto-retry the last request |

### Key trade-offs
| Option | SSE | WebSockets | When to pick |
|---|---|---|---|
| Direction | Server → client | Bidirectional | SSE for AI streaming — server always drives the response |
| Load balancing | Stateless, HTTP-compatible | Sticky sessions needed | SSE is simpler to deploy at scale |
| Reconnection | Built-in with `Last-Event-ID` | Manual | SSE for simpler reconnection logic |

### Staff-level considerations
- Per-token React state updates cause 30–60fps re-renders — buffer tokens and flush via `requestAnimationFrame` to batch DOM updates
- Smart auto-scroll: only scroll to bottom if user is already at the bottom, never interrupt mid-scroll review
- `Idempotency-Key` on message POSTs prevents duplicate messages on client retry
- Rate limiting per user + per IP; reCAPTCHA on send to prevent abuse
- Partial Markdown rendering: parse and highlight code blocks as they stream in

### Quick recall
- SSE for streaming: server pushes tokens, `[DONE]` signals completion
- Buffer tokens (10-20) and flush via `requestAnimationFrame` to avoid per-token re-renders
- Virtualize the message list for large conversation histories
- `AbortController` to cancel prior requests when user sends a new prompt
- `Last-Event-ID` for SSE reconnection without losing stream position

---

## 17. Design Airbnb

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: Responsive grid of hotel/property listings, manual image carousel per tile, pagination, localized pricing, accessible keyboard navigation
- Non-functional: Fast initial load (SSR), smooth scrolling, optimized image delivery, error handling with retry, no offline support needed

### Architecture

Airbnb is the canonical MVVM example: a ViewModel hook bridges the network/store layer and the view layer, keeping presentational components completely dumb.

**Component hierarchy:**

```jsx
<BookingsListContainer>       // smart: calls useViewModel()
  <BookingsListContainerView> // handles loading/error/success states
    <BookingsList>            // maps hotels to grid
      <BookingsCard>          // title, price, carousel
        <ImageSlideShow />    // local state: current image index
      </BookingsCard>
    </BookingsList>
  </BookingsListContainerView>
</BookingsListContainer>
```

**MVVM data flow:**

```
useViewModel()
  → Network Manager → Server (REST /api/hotels)
  → Store (useContext) ← global: hotel list, pagination, loading
  → Returns: { hotels, loading, error, page, fetchNextPage }

BookingsListContainer uses useViewModel()
BookingsList renders from hotels array
ImageSlideShow manages local currentIndex state only
```

**API design:**

```ts
// GET /api/hotels?page=1&pageSize=20
// Headers: Authorization, Accept-Language, X-Currency
type GetHotelsResponse = {
  hotels: Hotel[];
  page: number;
  pageSize: number;
  total: number;
};

type Hotel = {
  id: string;
  title: string;
  pricePerNight: number;
  currency: string;  // ISO code
  images: string[];
  location: string;
  rating: number;
};
```

**SSR vs CSR for this use case:**
- SSR for the initial grid load — fast FCP, SEO-friendly for listing pages
- CSR for all interactions — pagination, carousel swiping, hover states

**Image optimization:**
1. User scrolls to tile → `Img Manager` checks cache
2. Cache hit → serve immediately; cache miss → fetch from `Image Service`
3. Only load first carousel image; prefetch next/previous on hover (desktop) or swipe start (mobile)
4. Progressive loading: low-res placeholder → full-res on load
5. `React.memo` on `ImageSlideShow` — prevents re-render unless images array changes

**Graceful loading:**
- Shimmer skeleton cards while hotels fetch
- `onError` handler on `<img>` → fallback image or broken indicator
- Exponential backoff retry for failed image fetches
- Error boundary per card — one broken card doesn't break the grid

### Key trade-offs
| Option | Page-based pagination | Cursor-based | When to pick |
|---|---|---|---|
| Hotel listings | Suitable — stable data, user expects pages | Overkill — listings rarely change mid-browse | Page-based for static listing grids |
| Social feeds | Unstable — new items arrive constantly | Required — prevents duplicates | Cursor for real-time data |

### Staff-level considerations
- Scoped state for carousel index (`useState` inside `ImageSlideShow`) prevents grid-wide re-renders on image swipe
- Diff-check incoming hotel data before updating store — don't replace tiles that haven't changed
- `react-slick` or `swiper.js` preferred over custom carousel — handles touch, keyboard, accessibility
- Cache-Control headers on API responses reduce repeat fetches on browser back navigation

### Quick recall
- MVVM: `useViewModel()` handles data; dumb components render props only
- SSR for initial grid; CSR for interactions and pagination
- Local state in `ImageSlideShow` for carousel index — isolated from grid re-renders
- Img Manager + cache layer: serve from cache, fetch from service on miss
- Shimmer loaders, error boundaries per card, progressive image loading

---

## 18. General System Design Fundamentals (Bonus)

> Difficulty: Hard | Framework: R.A.I.L.S

### Requirements (clarify these first)
- Functional: What does the system need to do in one sentence? Who are the users?
- Non-functional: Expected QPS, latency SLAs, availability targets, read/write ratio, compliance requirements

### Architecture

This section covers backend system design for engineers interviewing for full-stack roles. Use the **R.A.I.L.S** framework:

| Letter | Meaning | Focus |
|---|---|---|
| R | Requirements | Scope, scale, constraints, actors |
| A | Architecture | Services, communication, data flow |
| I | Interfaces | API contracts, service boundaries |
| L | Latency, Load, Limits | QPS estimates, bottlenecks, SLOs |
| S | Storage and Scaling | DB choice, sharding, caching, replication |

**Example: Facebook News Feed architecture breakdown:**

- **Client App** → API Gateway → Feed Service
- **Post Service** — create/store posts; publishes to event queue
- **User Graph Service** — friendship/follow relationships
- **Feed Service** — assembles personalized feed; caches hot timelines in Redis
- **Media Service** — image/video storage and CDN
- **Database** — PostgreSQL for posts + users; Redis for cached feeds

**Core concepts by category:**

| Topic | Key Points |
|---|---|
| Databases | Relational (Postgres/MySQL) vs NoSQL (Mongo/Cassandra/DynamoDB); ACID, transactions; normalization; sharding vs replication |
| Caching | CDN, Redis/Memcached; cache-aside, write-through, write-back; LRU eviction; TTL |
| Async processing | Message queues (Kafka, SQS); at-least-once vs exactly-once delivery; consumer groups |
| Load balancing | Round-robin, least-connections; L4 vs L7; sticky sessions |
| Rate limiting | Token bucket, sliding window counter; per-user, per-IP; Redis-backed |
| Fault tolerance | Circuit breakers, retry with backoff, bulkheads, graceful degradation |
| Observability | Structured logging, distributed tracing (OpenTelemetry), health checks, alerting |
| Infrastructure | Containerization (Docker), orchestration (Kubernetes), CI/CD, blue/green deploys |
| Security | TLS, OAuth2/JWT, RBAC, input validation, secrets management |

**Indexing quick reference:**

| Index Type | Use Case |
|---|---|
| B-tree (default) | Range queries, ORDER BY, date filtering |
| Hash index | Exact match lookups only (=) |
| Composite | Multi-column WHERE + ORDER BY (order of columns matters) |
| Covering | All queried columns in index — no table lookup needed |
| Full-text | Keyword search in large text bodies |

**Kafka vs traditional DB for event streaming:**

| Feature | Kafka | Traditional DB |
|---|---|---|
| Throughput | Millions of msgs/sec | Low-moderate |
| Real-time streaming | Native | Polling adds latency |
| Decoupling | Multiple independent consumers | Tight coupling |
| Reprocessing | Consumer can rewind to any offset | Requires complex replay logic |

### Key trade-offs
| Decision | SQL | NoSQL | When to pick |
|---|---|---|---|
| Schema | Strict, enforced | Flexible | SQL for relational data with joins; NoSQL for document/time-series at scale |
| Consistency | Strong (ACID) | Eventual (BASE) | SQL for financial/transactional; NoSQL for high-write social data |
| Horizontal scale | Hard (sharding is complex) | Built-in for most NoSQL | NoSQL for planet-scale write workloads |

### Staff-level considerations
- Always clarify scale before designing — 1K users vs 100M users require fundamentally different architectures
- Justify technology choices: "I'm using Redis because it supports sorted sets for feed ranking and has sub-millisecond read latency"
- Fan-out strategies: fan-out on write (precompute feeds) vs fan-out on read (assemble at query time)
- Consistency vs availability tradeoff (CAP theorem) should be explicitly stated for each data store choice

### Quick recall
- R.A.I.L.S: Requirements, Architecture, Interfaces, Latency/Load, Storage/Scaling
- Always ask scale, latency, read/write ratio before designing
- Redis for caching feeds and rate limiting; Kafka for async event processing
- Normalize data in SQL; denormalize for read performance at scale
- Circuit breakers + retry with backoff for resilient service-to-service calls

---

## 19. SSR vs CSR

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Does the page need SEO? Is it content-heavy or interaction-heavy?
- Non-functional: Target devices, initial load performance targets, deployment complexity tolerance

### Architecture

SSR and CSR are rendering strategies that trade initial load speed, SEO, and infrastructure complexity against interactivity speed and deployment simplicity.

**Server-Side Rendering (SSR):**
- Server generates full HTML per request and sends to browser
- User sees content before JavaScript parses or executes
- Search engine crawlers receive complete HTML — excellent SEO
- Works well on low-powered devices and slow networks
- Drawback: every request requires server compute; subsequent interactions may require round trips

**Client-Side Rendering (CSR):**
- Server sends a minimal HTML shell; browser downloads JS, fetches data, renders
- After initial load, subsequent navigation is very fast (SPA model)
- Poor SEO unless pre-rendering or SSR is added
- Poor experience on slow networks or low-powered devices during initial load
- Ideal for highly-interactive dashboards, internal tools, apps behind login

```
// Hybrid (Next.js): SSR the listing page, CSR the interactive filters
// getServerSideProps → renders first paint with real data
// After hydration, React takes over for interactions
```

### Key trade-offs
| Option | SSR | CSR | Hybrid (SSR + CSR) |
|---|---|---|---|
| Initial load | Fast, content-first | Slow, blank screen | Fast for first paint |
| SEO | Excellent | Poor (without extra work) | Excellent |
| Interactivity | Needs hydration step | Fast after JS loads | Best of both |
| Infrastructure | Server required | Static hosting | Server required |
| Best for | Content sites, e-commerce, marketing | Dashboards, admin tools, apps behind auth | Most production apps |

### Staff-level considerations
- Hydration mismatch is a common SSR bug — server and client renders must produce identical HTML
- Streaming SSR (React 18) allows sending HTML chunks before the full page renders — improves TTFB
- Partial hydration and islands architecture (Astro, Qwik) reduce JS sent to client for mostly-static pages
- Core Web Vitals are directly impacted: SSR improves LCP; CSR risks CLS during hydration

### Quick recall
- SSR: server renders full HTML; fast FCP, great SEO, server-dependent
- CSR: browser renders from JS; slow initial load, poor SEO, fast subsequent navigation
- Hybrid (Next.js): SSR first paint + CSR interactions — the production standard
- Use SSR for SEO-critical content; CSR for apps behind auth
- Streaming SSR improves TTFB by sending HTML progressively

---

## 20. Security

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: What sensitive data is handled? What user-generated content is rendered?
- Non-functional: Compliance requirements (GDPR, PCI), threat model, dependency audit cadence

### Architecture

Frontend security is a layered defense. No single measure is sufficient — combine sanitization, transport security, access control, and policy headers.

**Cross-Site Scripting (XSS) prevention:**
- Sanitize all user-generated content before rendering
- Never use `dangerouslySetInnerHTML` with untrusted data
- Use `DOMPurify` when raw HTML must be rendered
- React escapes JSX content automatically — do not bypass it
- Set a strong Content Security Policy (CSP) header

**CSRF protection:**
- Anti-CSRF tokens on all state-changing requests
- `SameSite=Strict` or `SameSite=Lax` cookie attribute
- Double-submit cookie pattern for stateless CSRF protection

**Authentication and authorization:**
- Store session tokens in `httpOnly`, `Secure` cookies — not `localStorage`
- JWT expiry + refresh token rotation
- Never trust client-side authorization checks — validate all permissions server-side
- Multi-factor authentication for sensitive operations

**Secure communications:**
- HTTPS everywhere; redirect HTTP → HTTPS with HSTS header
- Certificate pinning for mobile clients in high-security contexts

**Input validation:**
- Client-side validation for UX only; always re-validate server-side
- Parameterized queries to prevent SQL injection (backend concern but worth mentioning)

**Dependency security:**
- Run `npm audit` in CI; fail builds on high-severity vulnerabilities
- Pin dependency versions; review `package-lock.json` changes

**Error handling:**
- Never expose stack traces or internal paths in user-facing error messages
- Log detailed errors server-side only

### Key trade-offs
| Option | httpOnly cookies | localStorage for tokens | When to pick |
|---|---|---|---|
| XSS exposure | Protected — JS cannot read | Vulnerable — XSS can steal token | httpOnly cookies always for session tokens |
| CSRF exposure | Requires CSRF token | Not vulnerable to CSRF | Trade-off: cookies need CSRF protection |

### Staff-level considerations
- Content Security Policy is the strongest XSS mitigation — define allowed script sources explicitly
- Third-party scripts (analytics, ads) are the most common XSS vector — audit and sandbox them
- Subresource Integrity (SRI) for CDN-loaded scripts prevents supply-chain injection
- Security reviews should be part of the PR process for any feature touching auth or user-generated content

### Quick recall
- XSS: sanitize user content, use CSP headers, avoid `dangerouslySetInnerHTML`
- CSRF: anti-CSRF tokens, `SameSite` cookie attribute
- Store session tokens in `httpOnly` cookies, not `localStorage`
- HTTPS everywhere with HSTS
- Audit dependencies in CI; never expose sensitive data in error messages

---

## 21. XSS vs CORS

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Is user-generated content rendered? Are cross-origin requests needed?
- Non-functional: Security posture, trusted origin list

### Architecture

XSS and CORS are often confused but address entirely different problems.

**XSS (Cross-Site Scripting)** is an attack vector. An attacker injects malicious scripts into a page that other users view. The script executes in the victim's browser, potentially stealing cookies, session tokens, or performing actions as the user.

| XSS Type | Description |
|---|---|
| Stored XSS | Malicious script saved to DB; served to all visitors of that page |
| Reflected XSS | Script embedded in URL; executes when victim clicks the link |
| DOM-based XSS | Vulnerability in JS that manipulates the DOM using attacker-controlled data |

**Preventing XSS:**
```js
// Bad: renders raw HTML
element.innerHTML = userInput;

// Good: text content only
element.textContent = userInput;

// Good: sanitize when HTML is required
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

**CORS (Cross-Origin Resource Sharing)** is a browser security feature, not an attack. It controls which cross-origin requests a browser will permit. The Same-Origin Policy blocks cross-origin fetches by default; CORS headers relax that restriction selectively.

**Key CORS headers:**
- `Access-Control-Allow-Origin: https://trusted.com` — allow specific origin
- `Access-Control-Allow-Methods: GET, POST` — allowed methods
- `Access-Control-Allow-Headers: Content-Type, Authorization` — allowed headers

**Preflight request:** For non-simple requests (custom headers, PUT/DELETE), the browser sends an `OPTIONS` preflight to check CORS policy before the real request.

**Summary:**
- XSS = attacker injects scripts into your page → prevent with sanitization and CSP
- CORS = browser restricts cross-origin requests → configure on the server to allow trusted origins
- Never set `Access-Control-Allow-Origin: *` in production for authenticated endpoints

### Key trade-offs
| Option | Strict CORS (specific origins) | Permissive CORS (*) | When to pick |
|---|---|---|---|
| Security | High — limits cross-origin access | None — any site can call your API | Always use specific origins in production |
| Development | Requires explicit origin list | Convenient for local dev | Use `*` only in local/dev environments |

### Quick recall
- XSS = injection attack; prevent with sanitization, CSP, framework escaping
- CORS = browser policy; configure server to allow trusted origins only
- Never `Access-Control-Allow-Origin: *` for authenticated APIs in production
- Preflight (`OPTIONS`) fires before non-simple requests — server must respond to it
- Three XSS types: stored (DB), reflected (URL), DOM-based (JS manipulation)

---

## 22. Image Caching Strategies

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: What image types need caching? Static assets vs user-generated content vs dynamic images?
- Non-functional: Cache freshness requirements, bandwidth constraints, CDN availability

### Architecture

Image caching is a layered strategy combining browser cache, CDN edge caching, and application-level decisions.

**Strategy overview:**

| Strategy | Mechanism | Best for |
|---|---|---|
| Browser caching | `Cache-Control`, `ETag`, `Last-Modified` headers | All static and semi-static images |
| CDN edge caching | Distributed edge servers globally | Any image with global user base |
| Lazy loading | `loading="lazy"` or IntersectionObserver | Images below the fold |
| Responsive images | `srcset` + `sizes` attributes | Multi-device support |
| Service workers | Programmatic cache with custom strategies | Offline apps, advanced scenarios |
| Data URIs | Inline image data in HTML/CSS | Very small icons only |

**Cache-Control header patterns:**
```
// Immutable static assets (hashed filename)
Cache-Control: public, max-age=31536000, immutable

// Semi-static (changes occasionally)
Cache-Control: public, max-age=86400

// User-generated content (must revalidate)
Cache-Control: no-cache  (with ETag for conditional requests)
```

**Versioning strategy:** Append a content hash to the filename (`logo.abc123.png`). When the image changes, the filename changes, forcing cache busting without invalidating the CDN.

**Progressive loading pattern:**
```html
<!-- Load low-res placeholder immediately, swap to full-res when loaded -->
<img 
  src="placeholder-blur.jpg"
  data-src="full-res.jpg"
  loading="lazy"
  width="400" height="300"
  alt="Description"
/>
```

Setting explicit `width` and `height` prevents Cumulative Layout Shift (CLS) — the browser reserves space before the image loads.

### Key trade-offs
| Option | Long cache TTL | Short cache TTL | When to pick |
|---|---|---|---|
| Performance | High — fewer origin requests | Lower — more revalidation | Long TTL for content-hashed static assets |
| Freshness | Risk of stale content | Always fresh | Short TTL for user-generated or frequently-updated images |
| CDN cost | Lower — more cache hits | Higher — more origin pulls | Match TTL to content change frequency |

### Quick recall
- Browser cache via `Cache-Control` headers; hash filenames for immutable assets
- CDN distributes images close to users — always use a CDN for global image delivery
- `loading="lazy"` defers below-fold image loads; IntersectionObserver for more control
- `srcset` + `sizes` for responsive images — browser picks the right resolution
- Set explicit `width` and `height` on `<img>` to prevent layout shift (CLS)

---

## 23. Broadcast Channels

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Does the app need to sync state across multiple browser tabs or windows of the same origin?
- Non-functional: Same-origin constraint, message serialization requirements

### Architecture

`BroadcastChannel` is a browser API for same-origin tab-to-tab communication. It is useful for syncing auth state, theme changes, cart updates, or any shared state across multiple open tabs.

**How it works:**
1. Create a named channel: `const ch = new BroadcastChannel('app-state')`
2. Send a message: `ch.postMessage({ type: 'AUTH_LOGOUT' })`
3. All other tabs with the same channel name receive the message via `ch.onmessage`

```js
// Tab 1 — sender (e.g., user logs out)
const channel = new BroadcastChannel('auth');
channel.postMessage({ type: 'LOGOUT' });

// Tab 2 — receiver
const channel = new BroadcastChannel('auth');
channel.onmessage = (event) => {
  if (event.data.type === 'LOGOUT') {
    clearSessionAndRedirect();
  }
};
```

**Use cases:**
- Auth logout: log out in one tab, all tabs redirect to login
- Shopping cart: add item in one tab, other tabs reflect the update
- Theme switching: change dark/light mode, all tabs update
- Real-time data sync: push feed updates to inactive tabs

**Constraints:**
- Same-origin only (same protocol + domain + port)
- Messages must be JSON-serializable (structured clone algorithm)
- Channel stays alive as long as at least one script holds a reference

**Alternatives:**
- `localStorage` events — fires `storage` event in other tabs when localStorage changes
- Service Worker `postMessage` — broader capabilities but more complex
- SharedWorker — shared execution context across tabs

### Key trade-offs
| Option | BroadcastChannel | localStorage events | When to pick |
|---|---|---|---|
| API simplicity | Very simple pub/sub | Slightly less direct | BroadcastChannel for clean messaging |
| Persistence | No — ephemeral messages only | Yes — data written to storage | localStorage events when data also needs persistence |
| Browser support | Modern browsers only | All browsers | localStorage for broader compatibility |

### Quick recall
- `BroadcastChannel` = same-origin tab-to-tab messaging
- Use for: auth state sync, cart updates, theme changes across tabs
- Messages are ephemeral — no persistence, no history
- Same-origin constraint: same protocol, domain, and port
- Close the channel when the component unmounts to prevent memory leaks

---

## 24. IndexedDB

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Does the app need offline data access? Large client-side datasets? Complex structured data?
- Non-functional: Storage size requirements, async performance, browser compatibility

### Architecture

IndexedDB is the browser's built-in key-value object store with support for large datasets, indexes, and transactions. It is the right choice when `localStorage` is too small or when structured, queryable data is needed on the client.

**Key characteristics:**
- **Asynchronous** — all operations return Promises (or use events); never blocks the main thread
- **Large capacity** — typically gigabytes (quota-managed by browser, not a fixed limit)
- **Structured data** — stores JavaScript objects, not just strings
- **Transactional** — operations are grouped in ACID transactions
- **Indexed** — create indexes on object properties for efficient range queries
- **Origin-scoped** — data is isolated per origin (protocol + domain + port)

**Comparison with other storage:**

| Storage | Capacity | Sync/Async | Structured | Offline | Use case |
|---|---|---|---|---|---|
| cookies | ~4KB | Sync | No | Yes | Session tokens |
| localStorage | ~5-10MB | Sync | No (strings) | Yes | Simple key-value |
| sessionStorage | ~5-10MB | Sync | No | No | Tab-session data |
| IndexedDB | GBs | Async | Yes | Yes | Offline apps, large datasets |

**Common use cases:**
- Offline-first apps: cache API responses for offline reads
- Draft persistence: save editor state between sessions
- Chat message history: store message cache locally
- Image cache: store binary blobs for offline image display

**Recommended library:** Use `idb` (a small Promise-based wrapper) instead of raw IndexedDB API to avoid callback complexity:

```js
import { openDB } from 'idb';
const db = await openDB('my-app', 1, {
  upgrade(db) { db.createObjectStore('messages', { keyPath: 'id' }); }
});
await db.put('messages', { id: 'm1', text: 'Hello', timestamp: Date.now() });
const msg = await db.get('messages', 'm1');
```

### Key trade-offs
| Option | IndexedDB | localStorage | When to pick |
|---|---|---|---|
| Capacity | GBs | ~5-10MB | IndexedDB for anything beyond simple small data |
| API complexity | Higher (async, transactions) | Trivial (sync key-value) | localStorage for simple flags/preferences |
| Structure | Rich objects with indexes | Strings only | IndexedDB for structured, queryable data |

### Quick recall
- IndexedDB = async, large-capacity, structured, transactional browser storage
- Use it for offline apps, draft persistence, chat message cache, image blobs
- Always use `idb` library or a similar wrapper — raw IndexedDB API is verbose
- Transactions ensure atomicity — group related reads/writes
- Origin-scoped: data persists across page reloads and browser restarts

---

## 25. Core Web Vitals

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Which pages are performance-critical? What is the user's device and network profile?
- Non-functional: Target scores (LCP < 2.5s, INP < 200ms, CLS < 0.1), SEO ranking implications

### Architecture

Core Web Vitals are Google's user-centric performance metrics. They directly influence search rankings and are the primary language for discussing frontend performance SLOs.

**The three Core Web Vitals (2024 current set):**

**1. Largest Contentful Paint (LCP)**
- Measures: perceived loading speed — when the largest visible element fully renders
- Target: < 2.5 seconds
- Common causes of poor LCP: large images, render-blocking resources, slow server response
- Fixes: optimize critical images (preload, WebP, proper sizing), eliminate render-blocking CSS/JS, use SSR for above-fold content

**2. Interaction to Next Paint (INP)** (replaced FID in 2024)
- Measures: responsiveness — worst-case interaction latency throughout the page visit
- Target: < 200ms
- Common causes: long JavaScript tasks blocking the main thread, heavy event handlers
- Fixes: break up long tasks with `setTimeout`/`scheduler.yield()`, optimize event handlers, reduce third-party script impact

**3. Cumulative Layout Shift (CLS)**
- Measures: visual stability — total unexpected layout shift during the page session
- Target: < 0.1
- Common causes: images without dimensions, dynamically injected content above existing content, web fonts causing FOUT
- Fixes: set explicit `width` and `height` on images/videos, reserve space for dynamic content, use `font-display: optional`

**Measuring Core Web Vitals:**
- **Lab data:** Chrome DevTools, Lighthouse, PageSpeed Insights — useful for development
- **Field data (RUM):** Google Search Console CrX report, `web-vitals` JS library — reflects real users
- **Monitoring:** Integrate `web-vitals` into your telemetry pipeline; alert on regression

```js
import { getLCP, getINP, getCLS } from 'web-vitals';
getLCP(metric => sendToAnalytics('lcp', metric.value));
getINP(metric => sendToAnalytics('inp', metric.value));
getCLS(metric => sendToAnalytics('cls', metric.value));
```

### Key trade-offs
| Metric | Primary lever | Common mistake |
|---|---|---|
| LCP | Image optimization + SSR | Using CSR for image-heavy above-fold content |
| INP | Main thread optimization | Long synchronous event handlers, heavy third-party scripts |
| CLS | Explicit image dimensions + font loading | Injecting banners/ads above content after load |

### Staff-level considerations
- Establish Core Web Vitals SLOs and monitor p75 in production (Google uses p75 to classify pages)
- Performance budget alerts in CI catch regressions before they ship
- Third-party scripts are frequently the largest INP and LCP degraders — audit and defer them
- LCP element changes depending on device — measure on mobile and desktop separately

### Quick recall
- LCP < 2.5s: preload hero images, SSR above-fold content, eliminate render-blocking resources
- INP < 200ms: break up long tasks, optimize event handlers, reduce main-thread blocking
- CLS < 0.1: set explicit image dimensions, reserve space for dynamic content
- Measure field data (real users) not just Lighthouse scores
- `web-vitals` library for in-app RUM collection

---

## 26. Web Accessibility

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Which user groups need support? Visual impairments, motor disabilities, cognitive disabilities?
- Non-functional: WCAG compliance level (AA is the standard), testing strategy (automated + manual)

### Architecture

Accessibility is not a feature — it is a quality attribute built into every component. Accessible code is typically more semantic, more maintainable, and better for SEO.

**Semantic HTML is the foundation:**

| Element | Purpose | Why it matters |
|---|---|---|
| `<nav>` | Navigation landmarks | Screen readers announce navigation regions |
| `<main>` | Primary content | Skip links target this; only one per page |
| `<article>` | Self-contained content | Screen readers understand article boundaries |
| `<button>` | Clickable action | Keyboard focusable by default; use for actions |
| `<a href>` | Navigation link | Keyboard focusable; distinguished from buttons |
| `<label>` | Form label | Associates label with input for assistive tech |

**Key accessibility practices:**

1. **Keyboard navigation** — all interactive elements must be reachable and operable with keyboard alone. Tab order follows DOM order; custom components must add `tabIndex` and keydown handlers.

2. **Focus management** — visible focus styles are required (remove `outline: none` without a replacement). When a modal opens, move focus inside it; when it closes, return focus to the trigger.

3. **Alt text for images** — descriptive for informative images; `alt=""` for decorative images so screen readers skip them.

4. **Color contrast** — WCAG AA requires 4.5:1 for normal text, 3:1 for large text. Use tooling (e.g., Axe, Lighthouse) to audit.

5. **Form accessibility** — every input must have a visible `<label>` or `aria-label`. Error messages must be associated with the input via `aria-describedby`.

6. **Skip links** — `<a href="#main-content">Skip to main content</a>` at the top of the page allows keyboard users to bypass navigation.

7. **ARIA only as a last resort** — prefer native HTML semantics. Use ARIA only when building custom components that have no native HTML equivalent.

8. **Responsive design** — layout must reflow at 320px width and 400% zoom without horizontal scrolling.

**Testing approach:**
- Automated: Axe DevTools, Lighthouse (catches ~30% of issues)
- Manual: keyboard-only navigation, screen reader testing (NVDA + Chrome, VoiceOver + Safari)
- User testing: include users who rely on assistive technology

### Key trade-offs
| Approach | Native HTML semantics | ARIA roles on `<div>` | When to pick |
|---|---|---|---|
| Reliability | Browser and AT handle behavior | Must implement all keyboard/state behavior manually | Always prefer native; ARIA for unavoidable custom widgets |
| Maintenance | Lower | Higher — must keep ARIA states in sync | Native HTML is lower-maintenance accessible |

### Quick recall
- Semantic HTML first: `<button>`, `<nav>`, `<main>`, `<label>` before ARIA
- Keyboard navigation: all interactives are Tab-focusable; visible focus styles required
- Alt text: descriptive for informative images; `alt=""` to hide decorative ones
- Color contrast: 4.5:1 minimum for normal text (WCAG AA)
- Test with keyboard + screen reader, not just automated tools

---

## 27. ARIA Roles

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Are there custom interactive widgets without native HTML equivalents?
- Non-functional: Which assistive technologies need to be supported?

### Architecture

ARIA (Accessible Rich Internet Applications) is a set of HTML attributes that communicate the role, state, and properties of UI elements to assistive technologies when native HTML semantics are insufficient.

**The ARIA rule: Native HTML first.** Only use ARIA when a native element cannot achieve the required behavior or semantics.

**Common ARIA roles:**

| Role | Usage | Example |
|---|---|---|
| `button` | Non-`<button>` element acting as button | `<div role="button" tabindex="0">` |
| `link` | Non-`<a>` element acting as link | `<div role="link" tabindex="0">` |
| `heading` | Non-heading element as heading | `<div role="heading" aria-level="2">` |
| `navigation` | Navigation region | `<nav role="navigation">` |
| `alert` | Important, time-sensitive message | `<div role="alert">Error!</div>` |
| `dialog` | Modal dialog | `<div role="dialog" aria-modal="true">` |
| `listbox` | List of selectable options | Autocomplete dropdown |
| `combobox` | Input with associated listbox | Autocomplete input |
| `menu` / `menuitem` | Navigation or action menu | Dropdown menus |

**Key ARIA attributes:**

| Attribute | Purpose | Example |
|---|---|---|
| `aria-label` | Accessible name (no visible label) | `<button aria-label="Close dialog">X</button>` |
| `aria-labelledby` | References visible element as label | `<section aria-labelledby="section-title">` |
| `aria-describedby` | Points to additional description | `<input aria-describedby="help-text">` |
| `aria-hidden` | Hides element from assistive tech | `<div aria-hidden="true">` (decorative) |
| `aria-expanded` | State of expandable widget | `<button aria-expanded="false">` |
| `aria-haspopup` | Element opens a popup | `<button aria-haspopup="listbox">` |
| `aria-live` | Announces dynamic content changes | `<div aria-live="polite">New message</div>` |
| `aria-pressed` | Toggle button state | `<button aria-pressed="true">Bold</button>` |
| `aria-disabled` | Non-interactive state | `<button aria-disabled="true">` |
| `aria-checked` | Checkbox/radio state | `<div role="checkbox" aria-checked="true">` |

**ARIA live regions** are critical for dynamic content (notifications, chat messages, form errors):
```html
<!-- polite: announced at next idle moment -->
<div aria-live="polite" aria-atomic="true" id="status"></div>

<!-- assertive: interrupts immediately — use sparingly -->
<div aria-live="assertive">Critical error occurred</div>
```

### Key trade-offs
| Approach | Native `<select>` | `role="listbox"` on `<div>` | When to pick |
|---|---|---|---|
| Built-in behavior | Full keyboard, focus, scroll | Must implement everything manually | Native unless styling requirements force custom |
| Styling control | Limited | Complete | Custom only if native element cannot be styled adequately |
| Screen reader support | Excellent across all AT | Varies — requires careful implementation | Native provides the most consistent AT support |

### Quick recall
- ARIA supplements, never replaces, native HTML semantics
- `role`, `aria-*` states, and keyboard handlers all three must be implemented for custom widgets
- `aria-live="polite"` for non-critical updates; `assertive` for critical errors only
- `aria-label` for buttons with no visible text; `aria-labelledby` to reference visible text
- Test all ARIA implementations with actual screen readers, not just automated tools

---

## 28. Network Requests

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: How fresh does data need to be? Is offline support required?
- Non-functional: Network reliability, retry tolerance, cache size constraints

### Architecture

Data fetching strategy selection determines the balance between data freshness, request frequency, and offline capability.

**Three primary strategies:**

**Network Only:**
- Always fetch from server; never serve from cache
- Pros: guaranteed fresh data
- Cons: fails offline; adds latency for every interaction
- Use for: real-time data (stock prices, live scores), critical financial data

**Network and Cache (stale-while-revalidate):**
- Serve cached data immediately, then refresh from network in background
- Pros: instant perceived performance, eventually consistent
- Cons: brief window of stale data
- Use for: social feeds, product listings, dashboards — most applications

**Cache Only:**
- Serve only from cache; no network request
- Pros: instant response, works offline
- Cons: data may be very stale; cache must be pre-populated
- Use for: app shell assets, reference data (e.g., country lists), offline-first scenarios

**React Query / SWR pattern (stale-while-revalidate in practice):**

```js
// SWR: show cached data immediately, refresh in background
const { data, error, isLoading } = useSWR('/api/feed', fetcher, {
  revalidateOnFocus: true,
  staleTime: 60_000,     // data considered fresh for 60s
  cacheTime: 300_000,    // cache kept for 5 min after component unmounts
});
```

**Preventing duplicate requests and race conditions:**
```js
// Cancel in-flight request when component unmounts or new request fires
const controller = new AbortController();
fetch('/api/data', { signal: controller.signal });
return () => controller.abort();
```

**Retry strategies:**
- Idempotent requests (GET): retry with exponential backoff
- Non-idempotent (POST): do NOT auto-retry without idempotency key
- Show user-facing retry UI for failed mutations

### Key trade-offs
| Strategy | Network Only | SWR (Network + Cache) | Cache Only |
|---|---|---|---|
| Freshness | Always fresh | Eventually fresh | Potentially stale |
| Offline support | None | Partial (shows stale) | Full |
| Perceived performance | Depends on network | Fast (instant cache hit) | Instant |
| Best for | Real-time critical data | Most app data | Reference data, offline |

### Staff-level considerations
- React Query and SWR implement stale-while-revalidate by default — use them over raw `fetch`
- Background refetch on window focus can cause unnecessary requests — tune `revalidateOnFocus`
- Cache key design matters: include all query parameters that affect the result
- Optimistic updates (write to cache immediately, confirm server-side) reduce perceived latency for mutations

### Quick recall
- Network only: always fresh, no offline, adds latency
- Stale-while-revalidate: serve cache immediately, refresh background — best for most UIs
- Cache only: instant, offline-capable, potentially stale
- Use `AbortController` to cancel stale in-flight requests
- React Query / SWR implement SWR strategy out of the box

---

## 29. Web Protocols Cheat Sheet

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: What communication pattern is needed: request-response, streaming, bidirectional?
- Non-functional: Latency requirements, infrastructure constraints, browser compatibility

### Architecture

Protocol selection is one of the most impactful architectural decisions. Match the protocol to the communication pattern of the feature.

**HTTP/1.1 vs HTTP/2:**

| Feature | HTTP/1.1 | HTTP/2 |
|---|---|---|
| Connection | One request per TCP connection (keep-alive helps) | Multiplexed: many requests over one TCP connection |
| Performance | Head-of-line blocking per connection | Eliminates head-of-line blocking within a connection |
| Headers | Plain text, repeated per request | Binary, compressed (HPACK), sent once |
| Server push | Not supported | Server can push resources before client requests |
| Adoption | Universal | Wide modern browser support |

**Polling vs Long Polling:**

| Type | How it works | Pros | Cons |
|---|---|---|---|
| Short polling | Client requests every N seconds | Simple, stateless | Wastes bandwidth; stale data between polls |
| Long polling | Server holds request open until data available or timeout | Near-real-time without persistent connection | Server resource usage; more complex |

**Server-Sent Events (SSE):**
- Server pushes text events over a persistent HTTP connection (one-way: server → client)
- Built-in reconnection via `Last-Event-ID` header
- Works over HTTP/2; stateless from load balancer perspective
- Text-only (but JSON payloads work fine)
- Use for: AI token streaming, live notifications, dashboards

```js
const es = new EventSource('/api/stream');
es.onmessage = (e) => console.log(JSON.parse(e.data));
es.onerror = () => es.close();
```

**WebSockets:**
- Full-duplex, persistent TCP connection (bidirectional)
- Binary or text frames
- Requires sticky sessions or pub/sub broker for horizontal scaling
- Use for: real-time chat, collaborative editing, multiplayer games

**GraphQL:**
- Client defines exact data shape in query; server returns only requested fields
- Reduces over-fetching and under-fetching
- Single endpoint (`/graphql`); type-safe schema
- `useQuery` / `useMutation` with Apollo or urql
- Subscriptions (WebSocket-backed) for real-time data

**Protocol decision matrix:**

| Use case | Protocol |
|---|---|
| Standard data fetch (feed, profile) | HTTP REST |
| Complex nested data (SPA with many entity types) | GraphQL |
| Real-time chat, collaborative editing | WebSockets |
| AI streaming, live notifications, dashboards | SSE |
| Low-frequency status updates | Short or long polling |

### Key trade-offs
| Option | SSE | WebSockets | When to pick |
|---|---|---|---|
| Directionality | Server → client only | Bidirectional | SSE for AI/notification streams; WS for chat/collab |
| Load balancing | Stateless HTTP — easy | Stateful — sticky sessions or broker needed | SSE simpler to operate at scale |
| Browser support | All modern + EventSource polyfill | All modern browsers | Both widely supported |

### Quick recall
- HTTP/2 multiplexes requests over one connection — always enable on servers
- SSE = server push over HTTP, one-way, auto-reconnect, no sticky sessions
- WebSockets = bidirectional, persistent, requires sticky sessions or pub/sub
- GraphQL = precise data fetching, type-safe, single endpoint
- Match protocol to communication pattern: unidirectional → SSE, bidirectional → WebSocket

---

## 30. Image Optimization Strategies

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: What are the image types (hero, thumbnail, user-generated)? What devices are targeted?
- Non-functional: Core Web Vitals targets (LCP), bandwidth constraints, CDN availability

### Architecture

Image optimization is one of the highest-leverage performance improvements available. Images are typically the largest assets on any page.

**1. Progressive image loading:**
Show a low-resolution or blurred placeholder immediately; swap to full-resolution when loaded. Users see content instantly instead of a blank space.

**2. Responsive images with `srcset`:**
```html
<img 
  src="default.jpg"
  srcset="small.jpg 320w, medium.jpg 640w, large.jpg 1280w"
  sizes="(max-width: 640px) 100vw, 640px"
  alt="Description"
/>
```
Browser selects the optimal size based on device viewport and pixel density.

**3. Lazy loading:**
```html
<!-- Native browser lazy loading -->
<img src="image.jpg" loading="lazy" alt="Description" />
```
Defers loading of off-screen images until they enter the viewport. Reduces initial page weight significantly on image-heavy pages.

**4. Explicit dimensions to prevent CLS:**
```html
<img src="image.jpg" width="400" height="300" alt="Description" />
```
Browser reserves space before image loads, preventing layout shift.

**5. Modern formats:**
- WebP: ~30% smaller than JPEG at equivalent quality
- AVIF: even smaller than WebP but less universal browser support
- Use `<picture>` with format fallbacks:
```html
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description">
</picture>
```

**6. CDN with on-demand resizing:**
Services like Cloudinary, imgix, or AWS CloudFront + Lambda@Edge resize and transform images on request. The frontend requests exactly the dimensions needed:
```
https://cdn.example.com/image.jpg?w=400&h=300&format=webp&quality=80
```

**7. Image sprites (for icons):**
Combine many small icons into a single sprite sheet to reduce HTTP requests. SVG sprites or CSS sprites.

**8. Service workers for offline image cache:**
Cache image responses in a service worker cache for offline access and faster repeat views.

### Key trade-offs
| Option | Native lazy loading | IntersectionObserver | When to pick |
|---|---|---|---|
| Simplicity | One attribute | Custom JS | Native for standard lazy loading |
| Control | Limited threshold | Full control over trigger | IntersectionObserver for pre-load threshold tuning |
| Browser support | All modern | All modern | Native preferred; IO for advanced scenarios |

### Quick recall
- `srcset` + `sizes` for responsive images — browser picks the right resolution
- `loading="lazy"` for below-fold images
- Set explicit `width` + `height` to prevent CLS
- WebP over JPEG for ~30% size savings
- CDN with on-demand resize removes the need to store multiple static image sizes

---

## 31. Apollo Cache

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Is the app using GraphQL? Does it need optimistic updates or offline reads?
- Non-functional: Cache memory constraints, staleness tolerance, complex pagination

### Architecture

Apollo Client's `InMemoryCache` is a normalized, in-memory GraphQL response cache. Understanding it is essential for building performant GraphQL frontends.

**InMemoryCache — normalized storage:**
Apollo automatically normalizes query responses. Each object is stored once in a flat dictionary keyed by `__typename:id`. References across objects replace full nested objects.

```
// What Apollo stores internally after a feed query
{
  "Post:1": { id: "1", title: "Hello", "__ref": "Author:a1" },
  "Post:2": { id: "2", title: "World", "__ref": "Author:a1" },
  "Author:a1": { id: "a1", name: "Alice" }
}
```

Updating `Author:a1.name` updates it everywhere — all posts referencing that author update simultaneously.

**Fetch policies:**

| Policy | Behavior | Use case |
|---|---|---|
| `cache-first` (default) | Serve from cache; only fetch if cache miss | Most queries |
| `cache-and-network` | Serve cache immediately, then refresh | Stale-while-revalidate pattern |
| `network-only` | Always fetch; write to cache | Real-time data |
| `cache-only` | Serve from cache only; error if not found | Offline reads |
| `no-cache` | Always fetch; don't write to cache | One-off requests |

**Optimistic UI:**
```js
const [likePost] = useMutation(LIKE_POST, {
  optimisticResponse: {
    likePost: { id: postId, likes: currentLikes + 1, __typename: 'Post' }
  }
});
// UI updates immediately; rolls back if mutation fails
```

**Cache eviction and garbage collection:**
- `cache.evict({ id: 'Post:1' })` — remove specific entity
- `cache.gc()` — remove all unreachable objects from cache
- Set `typePolicies` to control how fields are merged during pagination

**Field policies for pagination:**
```js
const cache = new InMemoryCache({
  typePolicies: {
    Query: {
      fields: {
        feed: relayStylePagination(), // merges cursor-paginated results
      }
    }
  }
});
```

**Persisted cache** (offline + fast reload):
```js
import { persistCache, LocalStorageWrapper } from 'apollo3-cache-persist';
await persistCache({ cache, storage: new LocalStorageWrapper(localStorage) });
```

### Key trade-offs
| Option | `cache-first` | `network-only` | When to pick |
|---|---|---|---|
| Freshness | May be stale | Always fresh | `cache-first` for most UI; `network-only` for real-time data |
| Performance | Instant from cache | Full network RTT | `cache-first` reduces perceived latency |
| Complexity | Low | Low | `cache-and-network` for SWR pattern |

### Quick recall
- Apollo normalizes responses: each entity stored once by `__typename:id`
- Updating one entity updates all components that reference it — no stale duplicates
- `cache-first` default; `cache-and-network` for stale-while-revalidate
- Optimistic UI updates cache immediately; rolls back on error
- `typePolicies` + `relayStylePagination()` for cursor-paginated feeds

---

## 32. Normalization

> Difficulty: Easy | Framework: RADIO

### Requirements (clarify these first)
- Functional: Does the app have shared entities (users referenced across many records)?
- Non-functional: Update frequency, consistency requirements, memory constraints

### Architecture

Normalization is the practice of storing each entity type exactly once, referenced by ID, rather than nesting full objects within other objects. It prevents data duplication and ensures consistency when entities update.

**Example: blog posts with authors**

**Non-normalized (raw server response, stored as-is):**
```json
{
  "posts": [
    { "id": "1", "title": "First Post", "author": { "id": "a1", "name": "Alice" } },
    { "id": "2", "title": "Second Post", "author": { "id": "a1", "name": "Alice" } }
  ]
}
```
Problem: "Alice" is duplicated. If Alice changes her name, we must update it in every post object.

**Normalized:**
```json
{
  "Post": {
    "1": { "id": "1", "title": "First Post", "authorId": "a1" },
    "2": { "id": "2", "title": "Second Post", "authorId": "a1" }
  },
  "Author": {
    "a1": { "id": "a1", "name": "Alice" }
  }
}
```
Updating `Author.a1.name` updates it everywhere. No duplication.

**When to normalize:**

| Scenario | Recommendation |
|---|---|
| High-frequency entity updates (user profiles, chat senders) | Normalize |
| Read-heavy, rarely-updated content (news feed posts) | Non-normalized is fine |
| Real-time collaborative data (board tickets, doc edits) | Normalize |
| Simple list of items with no shared sub-entities | Non-normalized is simpler |

**Normalizr library** can automate normalization from API responses:
```js
import { normalize, schema } from 'normalizr';
const author = new schema.Entity('authors');
const post = new schema.Entity('posts', { author });
const normalizedData = normalize(apiResponse.posts, [post]);
```

**Apollo Client and RTK Query normalize automatically** — you don't need to do this manually when using those tools.

### Key trade-offs
| Option | Normalized store | Non-normalized | When to pick |
|---|---|---|---|
| Update consistency | Single source of truth | Must update in multiple places | Normalize when entities appear in many places |
| Read complexity | Requires dereferencing IDs | Direct access | Non-normalized for simple, non-relational lists |
| Memory efficiency | Better for repeated entities | Higher for repeated entities | Normalize for data with many shared sub-entities |

### Quick recall
- Normalization: store each entity once by ID, reference by ID everywhere else
- Prevents stale duplicates when a shared entity (e.g., user profile) updates
- Use for: chat apps, kanban boards, any relational data with shared entities
- Apollo Client and RTK Query normalize automatically
- Non-normalized is fine for mostly-consumed, rarely-updated content like a news feed

---

## 33. Design E-Commerce Platform

> Difficulty: Medium | Framework: RADIO

### Requirements (clarify these first)
- Functional: Product discovery (search, browse, filter/sort), product detail pages (variants, gallery, recommendations), cart, checkout (address, payment, confirmation), order history and tracking
- Non-functional: Fast first load on mobile networks, high availability during sale spikes, secure checkout, resilient UX with retry/fallback

### Architecture

E-commerce is a conversion-critical application. Every 100ms of latency costs measurable revenue. The frontend must be fast, reliable, and secure — especially through the checkout funnel.

**Page-level architecture:**
```
Home           — personalized hero + curated sections (SSR + CSR)
Listing page   — paginated product grid, filter state in URL params
PDP            — product detail, variants, media gallery, recommendations
Cart           — optimistic updates, cross-tab sync
Checkout       — step-based flow (address → payment → confirm), session-persisted
Account        — order history, tracking, returns
```

**Domain module structure:**
- Catalog module — product data, search, filtering
- Pricing module — price formatting, discounts, currency
- Cart module — cart state, item management
- Checkout module — multi-step form, payment integration
- Orders module — order history, tracking
- User module — auth, profile, preferences

**State strategy:**
- Local UI state for form fields, carousel index, accordion open state
- Domain store (Zustand or Redux) for cart, session, user
- Server state cache (React Query / SWR) for product listings, search results

**Cart optimistic update pattern:**
```js
// Add to cart: update local store immediately, sync server in background
const addItem = async (product) => {
  cartStore.add(product);                    // optimistic
  try {
    await api.post('/cart/items', product);  // confirm
  } catch {
    cartStore.remove(product.id);            // rollback
    showError('Failed to add item');
  }
};
```

**Checkout resilience:**
- Persist step progress in `sessionStorage` — survives accidental navigation back
- Idempotency keys on payment submissions — prevent double-charges on retry
- Show clear error messages for inventory-gone, price-changed, or payment-failed states

**Performance plan:**
- Code-split checkout and account modules — lazy-load on route entry
- Listing page: filter state in URL for shareable links and browser back support
- PDP: prefetch adjacent recommendations on hover / focus
- Image CDN with on-demand transforms; lazy-load below-fold gallery images
- Short TTL + SWR for catalog/search (prices change, inventory depletes)

**Security:**
- Secure cookies + CSRF for auth tokens
- Validate all address and coupon inputs both client and server side
- Strong CSP; sanitize any user-generated review content
- PCI compliance: never handle raw card numbers — delegate to Stripe/Braintree iframe

### Key trade-offs
| Decision | SSR listing pages | CSR only | Why |
|---|---|---|---|
| SEO | Critical for organic discovery | Requires extra work | SSR for all public-facing product pages |
| Checkout | CSR is fine (no SEO needed) | Same | Checkout is behind auth; CSR is simpler |

### Staff-level considerations
- Price and inventory can change mid-checkout — validate both at order confirmation, not just at add-to-cart
- Cart consistency across tabs: use BroadcastChannel to sync cart state across open tabs
- Recommendation service failure should not block product page render — use isolated fetch with fallback UI
- A/B testing infrastructure should be integrated at the cart and checkout level for conversion optimization

### Quick recall
- SSR listing and product pages for SEO; CSR checkout and account
- Cart: optimistic add/remove with server rollback on failure
- Checkout: session-persisted multi-step form; idempotency keys on payment
- Code-split checkout and account modules; lazy-load on route entry
- Short TTL cache for pricing and inventory — data changes frequently

---

## 34. Design Netflix

> Difficulty: Hard | Framework: RADIO

### Requirements (clarify these first)
- Functional: Personalized home feed (rows by genre/ranking), title detail page (cast, episodes, trailer), playback with resume support, watchlist and continue-watching sync
- Non-functional: Perceived instant navigation, reliable playback startup, consistent across TV/web/tablet/mobile, resilience under peak traffic

### Architecture

Netflix is a streaming platform where the browsing experience must feel instant and the playback must be reliable. Key challenges: personalized feed freshness, cross-device state sync, and adaptive playback.

**Module structure:**
```
App Shell (lightweight, always loaded)
  ├── Home Feed module
  ├── Search module
  ├── Title Details module
  ├── Player module (lazy-loaded)
  ├── Watchlist module
  └── Profile module
```

**Feed strategy:**
- Fetch hero section + first 2 rows on initial load; defer lower-priority rows
- Prefetch title metadata and trailer thumbnails for hovered/focused items
- Skeleton UIs for rails — visible immediately, replaced as data arrives
- Fallback rails (e.g., "Top Picks") when personalization service fails

**Playback architecture:**
```
User clicks play
  → Manifest fetch (minimal bootstrap — title + stream URLs)
  → Playback starts with initial quality based on bandwidth estimate
  → Background: fetch full metadata (cast, episodes, ratings)
  → Heartbeat updates persist resume position (debounced, every 5-10s)
  → ABR (Adaptive Bitrate): player switches quality in real-time based on network
```

**Client-side caching:**
- Recently viewed titles cached in memory for back-navigation
- Continue-watching list cached locally; refreshed on app foreground
- Feed rows stale-while-revalidate — show instantly, refresh in background

**Cross-device progress sync:**
- Resume position stored in backend via debounced heartbeat
- On app open, fetch latest resume position — eventual consistency is acceptable
- Conflict resolution: server timestamp wins on concurrent play from two devices

**Accessibility:**
- Keyboard-first navigation model for TV-remote-like experience
- ARIA labels for playback controls, timeline scrubber, volume
- Focus management: opening episode list moves focus inside; closing returns to trigger
- Clear error states for geo-restrictions, content unavailability, device limits

**Performance:**
- Responsive image sizes for title art: thumbnail, poster, backdrop
- Progressive image loading with aspect ratio preserved
- Retry with exponential backoff for metadata calls
- Route-level code splitting; player module loaded only on play intent

### Key trade-offs
| Option | Personalization fresh per request | Cached + background refresh | When to pick |
|---|---|---|---|
| Freshness | Up-to-date recommendations | Slightly stale (seconds-minutes) | Cached is fine — personalization rarely changes in seconds |
| Performance | Adds latency to every page load | Instant from cache | Cached + SWR for most rails |

### Staff-level considerations
- The continue-watching position must be durable — use a dedicated write-ahead log or event queue, not a simple DB write, to avoid lost progress on network hiccups
- For TV app navigation, spatial navigation (up/down/left/right focus) is a distinct engineering problem from web tab order
- Playback telemetry (rebuffer rate, startup time, error rate by device/region) is the primary SLO — instrument every playback event
- Peak traffic during popular title releases can be 10x normal — pre-scale and implement graceful degradation

### Quick recall
- Fetch hero + first rows first; defer lower-priority rails with skeletons
- Prefetch title metadata on hover/focus for instant detail page loads
- Playback: minimal bootstrap → start streaming → hydrate metadata in background
- Debounced heartbeat persists resume position; eventual consistency for cross-device sync
- ABR (adaptive bitrate) adjusts video quality in real-time based on network conditions

---

## 35. Design a Scalable Frontend Architecture

> Difficulty: Easy (but broad) | Framework: RADIO

### Requirements (clarify these first)
- Functional: How many teams will work on this? How many distinct product surfaces?
- Non-functional: Release velocity targets, performance budgets, test coverage requirements, onboarding time for new engineers

### Architecture

A scalable frontend architecture solves for team scale as much as user scale. The patterns below apply whether you have 5 engineers or 50.

**Architectural layers:**
```
┌─────────────────────────────────────────────────────┐
│  App Shell (routing, auth, layout, feature flags)   │
├─────────────────────────────────────────────────────┤
│  Domain Feature Modules (owned by product teams)    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │  Catalog  │ │   Cart   │ │  Account │  ...       │
│  └──────────┘ └──────────┘ └──────────┘            │
├─────────────────────────────────────────────────────┤
│  Shared UI Library (design system, primitives)      │
├─────────────────────────────────────────────────────┤
│  Shared Utilities (API client, analytics, logging)  │
└─────────────────────────────────────────────────────┘
```

**State model:**
- **Server state** (React Query/SWR) — data from APIs, with caching and background refresh
- **Domain state** (Zustand/Redux) — cart, session, feature flags, user preferences
- **Transient UI state** (useState/useReducer) — modals open, form draft, accordion state

**Typed API boundaries:**
All cross-module communication uses explicit TypeScript contracts. Domain modules expose stable, versioned interfaces. Breaking changes require a deprecation period.

**Team and code organization:**
- Folder structure mirrors domain ownership: `/features/catalog/`, `/features/checkout/`
- Shared design system package published as an internal npm package
- Unified linting, testing, and CI policies across all feature modules
- Architecture Decision Records (ADRs) document major choices for future reference

**Performance and delivery:**
- Route-level code splitting with `React.lazy()` + `Suspense`
- Asset budgets in CI: warn at +10KB, fail at +50KB on core bundles
- Caching tier per data class:
  - Critical (auth, user session): no cache
  - Warm (feed, listings): SWR with 60s TTL
  - Optional (recommendations, content metadata): 5 min TTL, lazy-load
- Feature flags for controlled rollouts and instant kill-switches

**Reliability and quality:**
- Error boundaries per domain route — isolate failures
- Contract tests on API adapters — catch backend response changes before they break the UI
- Accessibility checks in CI (Axe) as PR gate
- Incident dashboards tied to user journey SLOs (e.g., "% of users who complete checkout")

**Evolution strategy:**
1. Start with a well-structured monolith (modular monolith pattern)
2. Extract independently deployable slices only when team or product scale genuinely demands it
3. Protect shared platform interfaces before scaling deployment topology

### Key trade-offs
| Option | Modular monolith | Micro-frontends | When to pick |
|---|---|---|---|
| Operational complexity | Low | High (independent deploys, cross-team versioning) | Monolith until team/product scale genuinely demands independence |
| Code sharing | Easy — all in one repo | Complex — shared libraries need versioning | Monolith makes sharing and refactoring much easier |
| Team autonomy | Moderate | High | Micro-frontends only when team boundaries are very clear and stable |

### Staff-level considerations
- Architecture entropy is inevitable — schedule regular architectural reviews and ADR audits
- The biggest scaling problem is almost always team coordination, not user traffic
- Design system governance: who can add a new primitive? Who approves design token changes? Define this early.
- Observability per user journey (not just per component) is what enables SLO-driven reliability engineering

### Quick recall
- Layered architecture: app shell → domain features → shared UI → shared utilities
- Three state types: server state (React Query), domain state (Zustand), transient UI state (useState)
- Route-level code splitting; asset budgets enforced in CI
- Error boundaries per domain route; contract tests on API adapters
- Start with a modular monolith; extract micro-frontends only when team scale demands it
