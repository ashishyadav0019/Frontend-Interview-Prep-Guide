This is the comprehensive, **Staff-level Interview Guide** for Micro Frontend (MFE) Architecture. It covers the full lifecycle—from rendering and performance to scaling 15+ teams and dynamic discovery.

---

# The Staff Engineer's MFE Interview Guide

---

## 1. Rendering & Performance Strategy

### Q: When should an MFE use SSR (Server-Side) vs. CSR (Client-Side)?

**A:**

The decision is route-centric, not application-wide. For SEO-critical, high-traffic surfaces — product listing pages, landing pages, anything Google must index — SSR is mandatory. The reason is LCP (Largest Contentful Paint): if the content arrives in the first HTML byte, the browser starts painting immediately without waiting for JavaScript to hydrate. At scale, a 400ms LCP difference on a product page translates directly to conversion rate.

For authenticated, interaction-heavy surfaces — user dashboards, internal tooling, "Your Orders" pages — CSR is the right choice. Search engines don't crawl authenticated routes, so SSR provides no SEO value. Server-rendering those routes wastes compute, adds cold-start latency on serverless functions, and complicates local developer experience. The better investment is aggressive CDN caching for the shell and lazy-loading the MFE on first authenticated navigation.

The production pattern that reconciles both is an **isomorphic contract**: every MFE guards browser-only APIs with `typeof window !== 'undefined'`, and the shell hydrates initial data via `window.__INITIAL_DATA__`. This lets the orchestration layer toggle an MFE between SSR and CSR per-route without touching the MFE's component code — critical when a feature team decides a route needs better SEO six months after launch.

```js
// Isomorphic data guard — MFE works in both SSR and CSR contexts
const initialData =
  typeof window !== 'undefined' && window.__INITIAL_DATA__?.product
    ? window.__INITIAL_DATA__.product
    : null;

function ProductApp() {
  const [data, setData] = useState(initialData);

  useEffect(() => {
    // Only fetch on client-side if no SSR data was injected
    if (!data) {
      fetchProductData().then(setData);
    }
  }, []);

  return <ProductList data={data} />;
}
```

> **Staff-level note:** A junior answer picks one mode globally. A senior answer picks per-route. A staff answer explains the *contract* between the shell and the MFE that makes the choice swappable at runtime — and mentions that you also need to instrument which routes are actually crawled, because org assumptions about SEO are frequently wrong.

**Quick recall:**
- SSR for SEO-critical routes (product pages, landing pages) — improves LCP directly
- CSR for authenticated, interactive tools — saves server cost, no SEO value there
- Isomorphic contract (`typeof window` guards + `window.__INITIAL_DATA__`) decouples the mode from the component code
- The shell orchestration layer, not the MFE, decides which rendering mode to use per-route
- Monitor Core Web Vitals (LCP, CLS, FID) per-route post-deploy to validate the rendering decision

---

### Q: How do you prevent the "Flash of Unstyled Content" (FOUC) in SSR?

**A:**

FOUC in an SSR context is caused by a timing gap: the HTML arrives styled from the server, but when React hydrates, the CSS-in-JS library re-evaluates styles client-side, briefly clearing the server-injected styles before re-applying them. This causes a visible flicker and a measurable CLS (Cumulative Layout Shift) spike.

The fix is a **Style Collector** pattern. During the server-side `renderToString` pass, a style sheet collector (Styled Components' `ServerStyleSheet`, Emotion's `CacheProvider` with `createEmotionServer`, or MUI's `createGenerateClassName`) intercepts every style created during rendering and serializes them. The result is injected as a `<style>` block in the `<head>` before the component HTML, ensuring the page is pixel-perfect before any JavaScript executes. When React hydrates, it finds the styles already present and skips the re-render cycle.

For CSS Modules — which are the better default for MFEs because they eliminate runtime overhead — the problem doesn't exist the same way: styles are extracted at build time and referenced by hashed class names. The prevention mechanism is simpler: inline only the critical above-the-fold CSS in the shell's `index.html`, and let the rest load asynchronously. The distinction between "critical path CSS" and "rest of styles" is where the architecture conversation becomes interesting.

```js
// server.js — Style Collector pattern with Styled Components
import { renderToString } from 'react-dom/server';
import { ServerStyleSheet } from 'styled-components';

function renderMFE(App) {
  const sheet = new ServerStyleSheet();
  try {
    const html = renderToString(sheet.collectStyles(<App />));
    const styleTags = sheet.getStyleTags(); // <style> blocks with all collected CSS

    return `
      <head>
        ${styleTags}  <!-- injected before HTML body — no FOUC possible -->
      </head>
      <body>
        <div id="root">${html}</div>
      </body>
    `;
  } finally {
    sheet.seal();
  }
}
```

> **Staff-level note:** The FOUC question is a proxy for "do you understand the hydration lifecycle?" The staff answer names the root cause (style recalculation during hydration), explains why CSS Modules avoid it structurally, and distinguishes between critical CSS inlining and full style collection — rather than treating them as the same solution.

**Quick recall:**
- FOUC root cause: CSS-in-JS recalculates styles on client hydration, briefly unstyling already-rendered HTML
- Fix: `ServerStyleSheet` (Styled Components) or `createEmotionServer` (Emotion) — collect during `renderToString`, inject in `<head>`
- CSS Modules avoid the problem structurally — build-time extraction, no runtime recalculation
- Critical CSS inlining (in shell's `index.html`) is a complementary technique for the shell frame, not MFE internals
- Always validate with CLS score post-deploy — FOUC shows up as layout shift even if the flicker is imperceptible

---

## 2. Scaling & Governance (15+ Teams)

### Q: How do you stop 15 MFEs from making 15 parallel `/me` API calls on page load?

**A:**

This is a classic distributed initialization problem. The naive fix — "deduplicate with a boolean flag" — breaks down the moment you consider async timing: if two MFEs call `getUser()` in the same microtask tick, both see the flag as `false` and both initiate a fetch before either sets it to `true`. The correct fix is **Promise deduplication**.

The shared auth service returns a Promise, not data. The first caller creates the Promise (fires the fetch) and stores it. Every subsequent caller receives the same Promise reference — including calls that arrive before the first one resolves. When the fetch completes, all 15 pending `.then()` handlers resolve simultaneously. The browser sees exactly one network request regardless of how many MFEs boot concurrently.

The second layer is **cache invalidation**. The service needs a TTL or explicit invalidation mechanism — otherwise a token refresh or logout doesn't propagate. The pattern is: a `logout()` call sets the stored Promise to `null`, so the next `getUser()` call triggers a fresh fetch. Token expiry is handled by checking the stored response's `exp` field before returning the cached promise.

```js
// services/auth.js — Promise deduplication singleton
let _userPromise = null;

export const authService = {
  getUser() {
    if (!_userPromise) {
      // First caller fires the network request and stores the Promise
      _userPromise = fetch('/api/me')
        .then(r => r.json())
        .catch(err => {
          _userPromise = null; // On failure, allow retry
          throw err;
        });
    }
    // All callers — including those that arrive before the first resolves —
    // get the same Promise. One network request, regardless of call count.
    return _userPromise;
  },

  invalidate() {
    _userPromise = null; // Force fresh fetch on next getUser()
  }
};

// Any MFE
import { authService } from '@company/auth';
const user = await authService.getUser(); // safe to call from 15 MFEs simultaneously
```

> **Staff-level note:** The key insight is that the deduplication unit must be the Promise itself, not a boolean flag. A staff answer also addresses the failure case (what happens when the fetch fails — you must clear the Promise or subsequent calls never retry) and the invalidation case (logout, token expiry). An answer that only covers the happy path is incomplete.

**Quick recall:**
- Promise deduplication: store the in-flight Promise, not the data — all callers share the same Promise reference
- Boolean flag pattern fails: two concurrent calls see `false` before either sets `true`
- Clear the Promise on fetch failure so callers can retry, not permanently block
- Explicit `invalidate()` method for logout/token refresh — invalidation is as important as deduplication
- This pattern also works for feature flags, remote config, and any shared initialization call

---

### Q: How do you handle Design System upgrades without a "UI Mismatch"?

**A:**

The mismatch problem has two layers: visual tokens (colors, spacing, typography) and component behavior (breaking API changes). They require different mechanisms.

For visual tokens, the solution is CSS Custom Properties injected by the shell at `:root`. Every MFE references variables like `--ds-color-primary` rather than hardcoded hex values. A brand update — changing `#0066CC` to `#FF4D00` — is a single shell-level change that propagates instantly to all 15 MFEs without any MFE redeployment. This is the correct abstraction because visual tokens are shared state, and the shell is the shared state owner.

For component behavior — when a Button's `onClick` API changes, or a Modal gains a required `aria-label` prop — CSS variables are insufficient. The solution is sub-path versioning (`@company/ui-kit/v3`) combined with codemods. Teams import from the versioned path, allowing the Platform team to introduce breaking changes without forcing simultaneous upgrades. Codemods automate the mechanical parts of migration (import rewriting, prop renaming), reducing the upgrade to a single `npx run-codemod` command per MFE repo. The Platform team's job is to maintain v2 and v3 in parallel for a defined sunset window (typically one quarter), then deprecate.

The governance mechanism that prevents drift is a **CI lint rule** that fails any MFE that imports from an EOL version path. Teams get an automated reminder, not a surprise breakage.

```css
/* shell/src/tokens.css — injected once, applies everywhere */
:root {
  --ds-color-primary: #0066CC;
  --ds-color-danger:  #D32F2F;
  --ds-spacing-md:    16px;
  --ds-radius-btn:    6px;
  --ds-font-base:     'Inter', sans-serif;
}

/* Brand update: change one value in the shell → all 15 MFEs reflect it instantly */
```

```js
// @company/ui-kit codemod — automates v2 → v3 migration
// Run once per MFE repo: npx @company/ui-kit-codemod v3
module.exports = function transformer(file, api) {
  const j = api.jscodeshift;
  return j(file.source)
    .find(j.ImportDeclaration, { source: { value: '@company/ui-kit/v2' } })
    .replaceWith(path =>
      j.importDeclaration(
        path.node.specifiers,
        j.literal('@company/ui-kit/v3')
      )
    )
    .toSource();
};
```

> **Staff-level note:** A common weak answer is "we use a shared component library." The staff answer separates token-level changes (CSS variables, instant propagation, no redeployment) from API-level changes (versioned paths, codemods, sunset windows) and explains the governance mechanism that enforces the boundary. It also names the Platform team's cost: maintaining parallel versions is real work and must be planned for.

**Quick recall:**
- CSS Custom Properties at `:root` for visual tokens — one shell change propagates to all MFEs instantly
- Sub-path versioning (`/v2`, `/v3`) for breaking component API changes — teams migrate on their own schedule
- Codemods reduce mechanical migration work — lower the cost of upgrading
- CI lint rule fails imports from deprecated version paths — automated enforcement, not documentation
- Platform team must budget for maintaining parallel versions during sunset windows (typically one quarter)

---

## 3. Dynamic Discovery & Orchestration

### Q: How do you add new MFEs without redeploying the Shell's code or config?

**A:**

Static configuration — hardcoding MFE URLs in the shell's webpack or Vite config — creates a deployment dependency that negates one of MFE's core value propositions. Every new team or new route requires a shell deploy, which means shell team involvement, release coordination, and a bottleneck. The fix is a **Dynamic Discovery** pattern backed by a runtime manifest.

The manifest is a small JSON file hosted on a CDN, acting as a service registry. It maps logical MFE names to their current `remoteEntry.js` URLs. The shell fetches this manifest at startup — before any routing occurs — and stores it in a module-level variable. When a route is matched, the shell's generic MFE wrapper looks up the remote URL from the manifest, injects a `<script>` tag if not already present, and then dynamically `import()`s the exposed component. A new team registers their MFE by updating the manifest (a one-line JSON change) — no shell code changes, no shell deploy.

The critical production detail is the manifest fetch strategy: the manifest itself should be `Cache-Control: no-cache` (always revalidated) but with short `stale-while-revalidate` so returning users don't wait. New MFE registrations propagate within one page refresh. The `remoteEntry.js` files themselves are immutable (content-hashed), so the manifest is the only file that must always be fresh.

```json
// cdn.example.com/mfe-manifest.json — the service registry
{
  "version": 2,
  "remotes": {
    "product":      "https://cdn.example.com/product/v3.1.0/remoteEntry.js",
    "cart":         "https://cdn.example.com/cart/v2.4.1/remoteEntry.js",
    "recommendations": "https://cdn.example.com/recommendations/v1.0.0/remoteEntry.js"
  },
  "routes": {
    "/products":         "product",
    "/cart":             "cart",
    "/recommendations":  "recommendations"
  }
}
```

```js
// shell/src/mfe-loader.js — generic runtime loader
let manifest = null;

async function loadManifest() {
  if (!manifest) {
    const res = await fetch('https://cdn.example.com/mfe-manifest.json', {
      cache: 'no-cache'
    });
    manifest = await res.json();
  }
  return manifest;
}

// Promise-based remote for Webpack Module Federation
// Resolves the URL from the manifest at runtime, not build time
window.__mfe_remotes__ = new Proxy({}, {
  get(_, name) {
    return {
      async init(shareScope) { /* MF init */ },
      async get(module) {
        const { remotes } = await loadManifest();
        const url = remotes[name];
        if (!url) throw new Error(`MFE not found in manifest: ${name}`);
        await loadScript(url); // inject <script> tag
        return window[name].get(module);
      }
    };
  }
});
```

> **Staff-level note:** The weak answer describes a manifest file. The staff answer explains the shell fetch strategy (cache headers matter), the Promise-based remote pattern that defers URL resolution to runtime, and the failure modes: what happens when the manifest is unreachable (stale fallback), what happens when an MFE URL returns 404 (graceful degradation via ErrorBoundary). It also mentions that manifest updates must be atomic — partial updates during a deploy can cause the shell to try loading a non-existent bundle.

**Quick recall:**
- Manifest JSON on CDN maps MFE names to `remoteEntry.js` URLs — the service registry
- Promise-based Module Federation remotes resolve the URL at runtime, not at shell build time
- Manifest must be `no-cache` / `stale-while-revalidate` — new MFEs propagate within one page refresh
- New team onboards by updating the manifest only — zero shell code changes, zero shell redeploy
- Failure modes to address: manifest unreachable (stale fallback), MFE URL 404 (ErrorBoundary fallback)

---

### Q: What is the technical difference between Module Federation and Script Injection?

**A:**

Script injection is transport: it adds a `<script>` tag to the DOM and waits for execution. The script runs, exposes globals, done. It has no knowledge of what dependencies the loaded code needs, what version of React it was built against, or whether the host already has React loaded. Two scripts that both expect React may each bundle their own copy, or they may fight over a global `window.React` reference — neither is safe at scale.

Module Federation is a **runtime dependency orchestrator** layered on top of transport. It solves three problems that raw script injection cannot: shared scope negotiation, singleton enforcement, and semantic version resolution. When a federated remote boots, it first checks Module Federation's shared scope registry to find any already-loaded copies of its dependencies. If the host has React 18.2 and the remote requires `^18.2.0`, the remote reuses the host's copy — zero bytes downloaded. If the remote requires React 19 and the host has React 18, MF logs a version mismatch warning and falls back to the host's version (unless `strictVersion: true` is set, in which case it throws). This negotiation happens synchronously during module initialization, before any component code runs.

The second distinction is the module graph. Module Federation exposes named modules (like `'./ProductApp'`) and maintains a proper ES module import graph. This means tree-shaking works across remotes, named exports are type-safe (with TypeScript federation plugins), and the browser's module cache deduplicates correctly. Script injection gives you a global — opaque to the module system, invisible to bundlers, untreatable by TypeScript.

```js
// Script injection — no dependency awareness
function loadMFE(url) {
  return new Promise((resolve) => {
    const script = document.createElement('script');
    script.src = url;
    script.onload = () => resolve(window.ProductMFE); // depends on global pollution
    document.head.appendChild(script);
  });
}
// Risks: window.React conflict, duplicate React, no version check

// Module Federation — shared scope negotiation at runtime
// vite.config.js / webpack.config.js
shared: {
  react: {
    singleton: true,          // enforce one instance
    requiredVersion: '^18.2.0',
    strictVersion: false,     // warn but don't crash on mismatch
  }
}
// MF negotiates: "do you have react ^18.2.0? yes → reuse it. no → fetch it."
```

> **Staff-level note:** Most answers stop at "MF handles sharing." The staff answer explains the shared scope mechanism specifically, distinguishes between `singleton`, `strictVersion`, and `requiredVersion` semantics, and can describe what happens at runtime when versions don't match. It also notes that script injection remains relevant for non-JS assets or legacy MFEs that can't be refactored — the two approaches aren't mutually exclusive.

**Quick recall:**
- Script injection = transport only; no dependency awareness, relies on globals
- Module Federation = runtime shared scope registry with SemVer negotiation
- `singleton: true` enforces one instance; `requiredVersion` sets the contract; `strictVersion` controls whether a mismatch throws or warns
- MF enables tree-shaking and type-safe named exports across remotes; script injection cannot
- Version mismatch without `strictVersion: true` silently uses the host's version — test this path explicitly

---

## 4. Quality & Observability

### Q: How do you ensure a shared MFE (like a Header) doesn't break other pages?

**A:**

A Header MFE is a platform-level component: it renders on every page, it's owned by a team that doesn't control the pages it appears on, and a regression in it affects every user's every session. The quality gate must be proportionally strict.

The first layer is **visual regression testing with Playwright**. We maintain golden screenshot baselines for every supported viewport and theme variant. Every PR that touches the Header runs a screenshot comparison against the golden set. A 2-pixel button shift, a font-weight change, a color deviation — any of these fails the build. The critical implementation detail is Dockerization: font rendering and subpixel antialiasing vary between macOS, Linux, and CI environments. Running Playwright inside a pinned Docker image with known font packages eliminates environment-caused false positives. Without Docker, developers spend more time debating "it looks fine on my machine" than fixing actual regressions.

The second layer is **contract testing for the Header's props interface**. The Header exposes a contract — which props it accepts, which events it emits — and downstream MFEs consume that contract. Pact or a custom schema test validates that any Header change doesn't violate what consumers depend on. This catches breaking changes that visual regression misses: a renamed prop, a removed callback, a changed event payload.

The third layer is **error boundary telemetry with tagged attribution**. When the Header throws in production, the ErrorBoundary captures the error with `mfe_name: 'header'` and `mfe_version` metadata and sends it to Sentry or Datadog. Without this tagging, the error appears in the shell's error feed with no indication of origin — impossible to route to the right team.

```js
// visual-regression/header.spec.ts — Playwright golden comparison
import { test, expect } from '@playwright/test';

test.describe('Header MFE visual regression', () => {
  const viewports = [
    { name: 'desktop', width: 1440, height: 900 },
    { name: 'mobile',  width: 375,  height: 812 },
  ];

  for (const viewport of viewports) {
    test(`header renders correctly at ${viewport.name}`, async ({ page }) => {
      await page.setViewportSize(viewport);
      await page.goto('http://localhost:3000/');
      await page.waitForSelector('[data-testid="header"]', { state: 'visible' });

      // Screenshot comparison — fails build if ANY pixel differs from golden
      await expect(page.locator('[data-testid="header"]'))
        .toHaveScreenshot(`header-${viewport.name}.png`, { maxDiffPixels: 0 });
    });
  }
});
```

```dockerfile
# Dockerfile.playwright — pinned environment for consistent rendering
FROM mcr.microsoft.com/playwright:v1.44.0-jammy
WORKDIR /app
COPY . .
RUN npm ci
CMD ["npx", "playwright", "test", "--project=chromium"]
```

> **Staff-level note:** A weak answer says "we write tests." A staff answer names the specific test type (visual regression, not unit tests), explains why Docker is required for determinism, adds the contract testing layer for API regressions, and mentions the observability dimension — tests prevent future breaks, telemetry catches current ones in production.

**Quick recall:**
- Playwright visual regression with golden baselines — catches pixel-level regressions automatically in CI
- Run in Docker with a pinned image — eliminates false positives from environment rendering differences
- Contract testing (Pact or custom schema) catches props/event API regressions visual regression misses
- ErrorBoundary with `mfe_name` + `mfe_version` tagging — makes production errors routable to the right team
- Define clear ownership: platform team owns Header CI gates; feature teams can't bypass them without a waiver

---

### Q: How do you debug errors across a distributed MFE setup?

**A:**

The fundamental challenge of distributed debugging is correlation: an error in production is a stack trace with no context about which MFE caused it, what the user was doing, or which request chain it belongs to. Restoring that context requires three coordinated mechanisms.

The first is **Correlation IDs** propagated across the request chain. The shell generates a UUID on page load (`sessionId`), and every MFE includes it as a header (`X-Correlation-ID`) on every API call. Backend services pass it forward. When an error occurs anywhere in the chain — shell, MFE, BFF, microservice — the correlation ID links all the logs together in one query.

The second is **MFE metadata tagging** on every error and performance event. Every `console.error`, every Sentry event, every RUM (Real User Monitoring) span is enriched with `mfe_name` and `mfe_version`. This makes the answer to "which team's code caused this?" a filter operation, not a manual investigation. It also enables team-specific SLA dashboards: the Cart team's error rate is measurable independently of the Product team's.

The third is **OpenTelemetry distributed tracing** from the browser through the backend. A user click in the Product MFE generates a trace span. The API call to the BFF carries the trace context in headers. The microservice creates a child span. When the microservice fails, the trace visualizer shows the complete path: `Product MFE → add-to-cart API → inventory service → timeout`. Without this, backend engineers see an isolated timeout with no idea which frontend action triggered it.

```js
// shell/src/observability.js — correlation ID generation and propagation
const sessionId = crypto.randomUUID();

// Patch fetch globally so every MFE's API call carries the correlation ID
const originalFetch = window.fetch;
window.fetch = function(url, options = {}) {
  return originalFetch(url, {
    ...options,
    headers: {
      'X-Correlation-ID': sessionId,
      ...options.headers,
    }
  });
};

// MFE error reporting enriched with team metadata
export function reportError(error, mfeContext) {
  Sentry.captureException(error, {
    tags: {
      mfe_name:    mfeContext.name,
      mfe_version: mfeContext.version,
      session_id:  sessionId,
    }
  });
}
```

```js
// product/src/ProductApp.jsx — MFE registers its context
import { reportError } from '@company/observability';

window.addEventListener('error', (event) => {
  reportError(event.error, {
    name:    'product',
    version: __MFE_VERSION__, // injected at build time by Vite define()
  });
});
```

> **Staff-level note:** A weak answer mentions "we use Sentry." The staff answer describes the three-layer model: correlation IDs for request chain linkage, MFE metadata for team attribution, and OpenTelemetry for cross-service tracing. It also mentions that the `fetch` patch must happen in the shell — not each MFE — to ensure consistent propagation even if an MFE's instrumentation is missing.

**Quick recall:**
- Correlation IDs (UUID per session) propagated as `X-Correlation-ID` header on every API call — links logs across the chain
- `mfe_name` + `mfe_version` tags on every error and RUM event — makes errors routable to the correct team
- OpenTelemetry distributed traces from browser click to backend service — enables root cause analysis across team boundaries
- Patch `window.fetch` in the shell, not individual MFEs — guarantees propagation even if an MFE's instrumentation is absent
- Team-specific dashboards in Datadog/Grafana per `mfe_name` — each team owns their own error rate SLA

---

## 5. The "Staff" Perspective

### Q: How does a Platform Team avoid becoming a bottleneck?

**A:**

Platform teams become bottlenecks when they position themselves as gatekeepers — manually reviewing every MFE deployment, approving every manifest update, answering every "how do I do X" question in Slack. This pattern doesn't scale past 5–6 feature teams and creates adversarial dynamics where feature teams work around the platform rather than with it.

The transition to non-bottleneck is a shift from **active management to self-service governance**. The platform team's output changes from "approvals and reviews" to "tools, contracts, and automated gates." A new MFE team should be able to onboard, configure their deployment pipeline, and ship their first production change using a CLI template and documentation — without any async communication with the platform team. The onboarding CLI (`@company/create-mfe`) scaffolds the repo, configures CI, adds the manifest entry, and sets up the required linting rules. The platform team writes the CLI once; it serves every team indefinitely.

Governance is enforced by **CI contracts, not code reviews**. The manifest update process is a validated PR: an automated check confirms that the new MFE's `requiredVersion` ranges are compatible with the shell's shared deps, that the `remoteEntry.js` URL is reachable, and that the MFE bundle passes a size budget check. The platform team defined the rules once; the CI enforces them on every deployment. This inverts the bottleneck: instead of the platform team reviewing every change, they only review changes to the rules themselves — a much smaller surface area.

The platform team's remaining focus is infrastructure that feature teams cannot build themselves: shell performance, federation orchestration, design token propagation, observability tooling, and the security boundary. These are force-multiplying investments, not coordination tax.

```bash
# @company/create-mfe — self-service scaffolding CLI
npx @company/create-mfe my-feature-mfe

# Scaffolds:
#   my-feature-mfe/
#     package.json          (peerDeps pre-configured)
#     vite.config.js        (federation config with shared deps)
#     .github/workflows/    (CI/CD pipeline pre-wired to S3 + manifest update)
#     src/App.jsx           (isomorphic contract boilerplate)
#
# Registers in manifest:
#   mfe-manifest.json updated with "my-feature-mfe" entry
#
# No platform team approval required.
```

```bash
# ci/validate-manifest.sh — automated contract check on every manifest PR
# Replaces manual platform team review

set -e
echo "Validating manifest update..."

node scripts/check-dep-matrix.js      # React version compatibility
node scripts/check-remote-urls.js     # All remoteEntry.js URLs are reachable
node scripts/check-bundle-budgets.js  # No MFE bundle exceeds 250KB gzipped

echo "All checks passed. Manifest update approved automatically."
```

> **Staff-level note:** A common answer says "we provide good documentation." The staff answer distinguishes between documentation (passive, requires teams to find and read it) and self-service tooling (active, guides teams through the correct path). It also names the platform team's real value surface: the infrastructure work that feature teams cannot do themselves. A platform team that spends most of its time reviewing PRs is misallocating its leverage.

**Quick recall:**
- Self-service scaffolding CLI (`create-mfe`) — new teams onboard without async platform team involvement
- CI gates replace manual reviews — platform team defines rules once, automation enforces them on every deploy
- Automated manifest validation: dep compatibility, URL reachability, bundle size budget
- Platform team's real leverage: shell architecture, federation orchestration, observability tooling — not PR reviews
- Track "time to first production deploy" for new MFE teams as a platform health metric — target under one sprint

---

## Final Interview Advice

Always ground answers in **organizational impact**, not just technical mechanics. The most persuasive MFE answers at the staff level connect every technical decision to a team autonomy or delivery speed outcome.

> "The real value of MFE isn't technical — it's organizational. A monolith with 10 teams means every deploy needs a meeting. With MFE, each team ships on their own schedule and the shell picks up the change. At scale with 50+ teams, that compounds into months of recovered engineering time per year. But none of it works without discipline: shared deps must be pinned, bundles must be lazy, and the shell must stay lean. Skipping any of these turns MFE from a performance win into a performance disaster that nobody notices until it's too late."
