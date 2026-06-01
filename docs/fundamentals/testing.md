# Testing — Staff/Architect Level

## Q1) What is the Testing Pyramid vs the Testing Trophy, and why does the distinction matter?

The Testing Pyramid (Kent Beck, popularized by Martin Fowler) prescribes a large base of unit tests, a middle layer of integration tests, and a narrow top of E2E tests. The shape is justified by cost: unit tests are fast, cheap, and isolated; E2E tests are slow, brittle, and expensive. The pyramid is still the right mental model for pure business logic, utility functions, and algorithmic code where the unit is meaningful on its own.

Kent C. Dodds proposed the Testing Trophy as a correction for modern frontend: a thin base of static analysis (TypeScript, ESLint), a large middle band of integration tests, a narrower layer of E2E, and a small top of unit tests. The argument is that isolated unit tests for UI components give false confidence — a component that passes every unit test can still fail catastrophically when composed with real data, real routing, and real API responses. Integration tests that render a full feature subtree with real component interactions and mocked network (via MSW) catch the failures that actually happen in production.

At Staff level, the right answer is "it depends on the domain." Payment logic, authorization rules, and pure transformation functions belong in the pyramid base. Feature slices with user flows belong in the trophy's wide integration band. Critical journeys (checkout, login, data export) belong in E2E. You own the model that explains *why* each test lives where it lives — not just that you have tests.

```
Testing Trophy              Testing Pyramid
─────────────               ─────────────────
   [E2E]                          [E2E]
 [Integration]               [Integration]
[Static analysis]            [Unit / Unit / Unit / Unit]
    [Unit]
```

### Staff-level note
Teams that land on "all unit" or "all E2E" have the same underlying problem: no one has articulated the testing strategy in terms of risk, failure modes, and cost of feedback. Your job is to write the org testing guide, not just write good tests yourself. Frame the pyramid vs trophy conversation as: where is the surface area of real failure in this codebase, and which test layer catches it cheapest?

### Quick recall
- Pyramid: many units, some integration, few E2E. Valid for logic-heavy domains.
- Trophy: few units, many integration, some E2E. Valid for UI-heavy feature slices.
- Integration tests often give higher ROI in frontend because they test the composition that actually fails.
- Staff owns the model, not just the metrics.

---

## Q2) What should you unit test, what should you not, and what is "testing implementation details"?

Unit tests are the right tool for logic that is complex, pure, and independently meaningful: transformation functions, validation rules, state machine reducers, utility helpers, and algorithmic business logic. These have clear inputs, outputs, and edge cases that are worth documenting in test form. They run in milliseconds, give exact failure feedback, and remain stable as long as behavior does not change.

You should *not* unit test implementation details — internal state values, private method calls, class instantiation sequence, or the specific name of a CSS class applied by a component. When your tests know about how something is implemented rather than what it does, every refactor breaks tests even when behavior is correct. This is coverage theater: 90% line coverage with tests that break on rename and pass on bug. The tell is when a test asserts on `wrapper.state().isLoading` instead of `expect(screen.getByText(/loading/i)).toBeInTheDocument()`.

The practical rule: write tests that would not need to change if you rewrote the internals while preserving the same behavior. A reducer test should assert on the output state given an input action — not on which helper functions were called internally. A component test should assert on what the user sees and can interact with — not on which React hooks fired.

```ts
// Bad — tests implementation details
test("sets isLoading to true when fetch starts", () => {
  const { result } = renderHook(() => useUserData(1));
  expect(result.current.isLoading).toBe(true); // internal state, not behavior
});

// Good — tests behavior observable to the user/consumer
test("shows a loading indicator while fetching", async () => {
  render(<UserProfile id={1} />);
  expect(screen.getByRole("status", { name: /loading/i })).toBeInTheDocument();
  expect(await screen.findByText("Alice")).toBeInTheDocument();
});
```

### Staff-level note
"Testing implementation details" is the root cause of the most expensive maintenance debt in test suites. When you review PRs, look for: mocking internal modules that are not public contracts, asserting on React component state or refs directly, or test setup that duplicates the module's internal wiring. Call it out and redirect toward behavioral assertions. Publish a team testing guide with explicit "do / do not" examples.

### Quick recall
- Test: outputs, side effects, and observable behavior.
- Do not test: internal state, private methods, call order of implementation helpers.
- Refactoring should never require changing tests if behavior is preserved.
- High line coverage with implementation-detail tests is false confidence.

---

## Q3) What is React Testing Library's philosophy, and how do accessible queries reinforce it?

React Testing Library (RTL) is built on one guiding principle: tests should resemble how users interact with your application. Users do not care about component state, props, or hook internals — they see a rendered page, find elements by visual labels and roles, and interact with them. Tests that follow this model are resilient to internal refactoring and, as a side effect, validate accessibility correctness.

The query priority order is a formal encoding of this philosophy. `getByRole` is at the top because it queries the accessibility tree — the same model used by screen readers. A button is found by its role (`button`) and accessible name (the label). If you cannot find your element by role, it usually means the element lacks correct semantics: a `<div onClick>` instead of `<button>`, a missing `aria-label`, or an unlabeled input. RTL's query priority is simultaneously a test guide and an a11y audit tool.

`getByTestId` is last resort precisely because it requires adding a `data-testid` attribute that users never see — it is coupling your test to implementation. Using it for every query defeats the purpose of behavioral testing and creates the same maintenance problem as snapshot testing internals.

```tsx
// Query priority: role > label > placeholder > text > testId
const user = userEvent.setup();
render(<SearchForm onSearch={mockSearch} />);

// Preferred — queries by accessible role and name
const input = screen.getByRole("searchbox", { name: /search/i });
const button = screen.getByRole("button", { name: /search/i });

await user.type(input, "react testing");
await user.click(button);

expect(mockSearch).toHaveBeenCalledWith("react testing");

// For async UI updates: findBy returns a Promise, waitFor for arbitrary conditions
expect(await screen.findByRole("list", { name: /results/i })).toBeInTheDocument();
```

### Staff-level note
Make the query priority order part of your PR review checklist. A `getByTestId` where a `getByRole` would work is a code smell worth calling out. More importantly: if the component cannot be queried by role, consider it a failing accessibility test, not just a testing inconvenience. RTL's ergonomics are designed so that inaccessible components are harder to test — use that friction as a signal in design review.

### Quick recall
- Test from the user's perspective: what they see, not what the component stores.
- Query priority: `role` > `labelText` > `placeholderText` > `text` > `displayValue` > `testId`.
- `findBy` for async, `waitFor` for complex async conditions.
- `userEvent.setup()` over `fireEvent` — simulates the full browser event chain.
- `getByRole` failure = likely accessibility defect.

---

## Q4) How do you write integration tests using RTL and Mock Service Worker (MSW)?

Integration tests at the feature level render a realistic component subtree — routing, context providers, composed child components — and mock only at the network boundary using Mock Service Worker. MSW intercepts `fetch`/`XHR` at the Service Worker level (in the browser) or at the network layer (in Node via `setupServer`), so your integration test exercises your actual data-fetching logic, error handling, loading states, and component composition, without hitting a real API.

This is the critical difference from mocking at the module level (`jest.mock('../../api/user')`). Module mocks skip all the code between the component and the mock — the data fetching hook, the error boundary, the retry logic, the response transformation. MSW lets all of that run against a fake server, catching integration bugs that module mocks would miss. The test failure surface is much closer to what users actually experience.

The pattern: define handlers per test (or share base handlers with per-test overrides), wrap the component tree with the same providers it has in production, interact via `userEvent`, and assert on the rendered output.

```ts
// msw/handlers.ts — base handlers shared across tests
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/user/:id", ({ params }) =>
    HttpResponse.json({ id: params.id, name: "Alice", role: "admin" })
  ),
];

// setupTests.ts
import { setupServer } from "msw/node";
import { handlers } from "./msw/handlers";

const server = setupServer(...handlers);
beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

// UserProfile.test.tsx
test("renders user data and admin badge", async () => {
  render(
    <QueryClientProvider client={new QueryClient()}>
      <MemoryRouter initialEntries={["/user/1"]}>
        <Routes>
          <Route path="/user/:id" element={<UserProfile />} />
        </Routes>
      </MemoryRouter>
    </QueryClientProvider>
  );

  expect(await screen.findByText("Alice")).toBeInTheDocument();
  expect(screen.getByRole("badge", { name: /admin/i })).toBeInTheDocument();
});

test("shows error state when user fetch fails", async () => {
  server.use(
    http.get("/api/user/:id", () => HttpResponse.json({ message: "Not found" }, { status: 404 }))
  );

  render(<UserProfile id="999" />);
  expect(await screen.findByRole("alert")).toHaveTextContent(/not found/i);
});
```

### Staff-level note
`onUnhandledRequest: "error"` in MSW server setup is a forcing function that catches missing handler coverage — any request your tests make that lacks a handler fails loudly. This prevents the silent test pass where a component makes a new API call and the test silently mocks it as `undefined`. Enforce this setting org-wide. Also define a shared `renderWithProviders` helper that wraps the standard provider tree, so tests do not diverge on which providers they include.

### Quick recall
- MSW intercepts at network layer, not module layer — all data fetching logic runs.
- Module mocks skip error handling, retry logic, and response transformation.
- Use `server.use(...)` for per-test overrides of the base handlers.
- `onUnhandledRequest: "error"` surfaces missing handler gaps.
- Share a `renderWithProviders` wrapper to keep provider setup consistent.

---

## Q5) When should you use E2E tests with Playwright, and how do you write stable ones?

E2E tests are expensive: they require a running application (or deployed preview), a browser process, and network access. They are slow compared to unit or integration tests and more susceptible to environmental flakiness. The correct use is narrow and deliberate: reserve E2E for critical business journeys where the cost of a production regression exceeds the cost of maintaining the test. Login flow, checkout, core data entry workflows, and critical third-party integrations are the right candidates. "Does this button render" is not.

Playwright writes stable tests by design if you follow its model. Locators auto-retry — they poll until the element matches, is visible, and is actionable. This means you rarely need explicit waits. The mistake most teams make is adding `page.waitForTimeout(2000)` — this makes tests slow and still flaky because the wait is arbitrary. Instead, assert on the state change you expect: `await expect(locator).toBeVisible()`, `await page.waitForURL(/confirmation/)`, or `await page.waitForResponse(/api\/order/)`. These wait for the right thing, not for an arbitrary duration.

Use semantic selectors in the same priority as RTL: `getByRole`, `getByLabel`, `getByText` first. Avoid CSS class selectors (`page.$('.btn-primary')`) — they break on style refactors. Avoid XPath. If a stable semantic selector is not possible, use `data-testid` as a last resort and make it a shared convention that `data-testid` attributes are public contracts, not internal implementation.

```ts
import { test, expect } from "@playwright/test";

test("complete checkout flow", async ({ page }) => {
  await page.goto("/shop");

  // Semantic locators — auto-retry, accessible, refactor-safe
  await page.getByRole("button", { name: /add to cart/i }).first().click();
  await page.getByRole("link", { name: /view cart/i }).click();
  await expect(page).toHaveURL(/\/cart/);

  await page.getByRole("button", { name: /proceed to checkout/i }).click();
  await page.getByLabel("Email").fill("user@example.com");
  await page.getByLabel("Card number").fill("4242424242424242");
  await page.getByLabel("Expiry").fill("12/26");
  await page.getByLabel("CVC").fill("123");

  // Wait for specific navigation — not a timeout
  await Promise.all([
    page.waitForURL(/\/confirmation/),
    page.getByRole("button", { name: /pay now/i }).click(),
  ]);

  await expect(page.getByRole("heading", { name: /order confirmed/i })).toBeVisible();
});
```

### Staff-level note
Flaky E2E tests are an org-level tax. A test that fails 1 in 10 runs creates noise that causes engineers to re-run CI without investigating, which trains the team to ignore test failures — the most dangerous outcome. Establish a flakiness SLA: any test that fails intermittently 3+ times in 30 days is quarantined to a non-blocking suite and assigned for remediation in the next sprint. Do not let flaky tests silently erode trust in the suite. Shard Playwright across CI workers (`--shard=1/4`) to keep E2E runtime under 10 minutes.

### Quick recall
- E2E is for critical journeys — not every feature, not every state.
- Locators auto-retry: no `waitForTimeout`. Wait for state, not time.
- Selector priority: `getByRole` > `getByLabel` > `getByText` > `getByTestId`.
- Never use CSS class selectors in Playwright.
- Flakiness SLA: quarantine, track, fix. Do not ignore.

---

## Q6) How do you mock network requests in Playwright with `page.route`?

`page.route` intercepts network requests at the browser level, allowing you to fulfill, abort, or modify responses without running a real API server. This is essential for testing error states, loading states, slow network conditions, and edge-case API responses that are difficult or impossible to reproduce against a real backend. It also makes E2E tests deterministic: tests do not depend on external service availability or data state.

The practical pattern: use `page.route` for a specific test that needs a controlled response, and keep your happy-path E2E tests pointed at a real staging environment or seeded test database. Mixing both approaches — real API for the main flow, mocked responses for error cases — gives you full coverage without making every E2E test hermetically isolated (which reduces confidence that the real integration works).

`page.route` patterns worth knowing: `route.fulfill` to return a custom response, `route.abort` to simulate network failure, `route.continue` to pass the request through (useful as a passthrough with logging), and `route.fetch` + `route.fulfill` to intercept, modify, and re-fulfill the real response.

```ts
test("shows error banner when orders API fails", async ({ page }) => {
  // Intercept before navigation so it applies from first request
  await page.route("**/api/orders", route =>
    route.fulfill({ status: 503, json: { message: "Service unavailable" } })
  );

  await page.goto("/dashboard");
  await expect(page.getByRole("alert")).toContainText(/service unavailable/i);
});

test("handles slow network gracefully (shows skeleton)", async ({ page }) => {
  await page.route("**/api/products", async route => {
    await new Promise(resolve => setTimeout(resolve, 2000)); // simulate slow response
    await route.continue();
  });

  await page.goto("/products");
  await expect(page.getByTestId("product-skeleton")).toBeVisible();
  await expect(page.getByRole("list", { name: /products/i })).toBeVisible({ timeout: 5000 });
});

test("intercept and modify real response", async ({ page }) => {
  await page.route("**/api/user/me", async route => {
    const response = await route.fetch();
    const body = await response.json();
    // Inject a specific permission to test permission-gated UI
    await route.fulfill({ json: { ...body, permissions: ["admin"] } });
  });

  await page.goto("/settings");
  await expect(page.getByRole("tab", { name: /admin panel/i })).toBeVisible();
});
```

### Staff-level note
Define a shared `page.route` fixture library in your Playwright project (`fixtures/routes.ts`) that encodes common error states (503, 401, network timeout, partial response). This prevents teams from writing ad-hoc mocks that diverge on response shape, and makes it easy to add an error-state test to any spec. Also: `page.route` runs per-test by default; use `test.beforeEach` or page fixtures for routes that should apply to all tests in a file.

### Quick recall
- `page.route` intercepts at browser level — works without a mock server.
- `route.fulfill` for custom responses, `route.abort` for network failure, `route.fetch` + `route.fulfill` to modify real responses.
- Use for: error states, slow network, edge-case API responses.
- Share a route fixture library to prevent ad-hoc mock divergence.
- Combine: real API for happy path, `page.route` for error branches.

---

## Q7) What is contract testing, and why is it critical in MFE architectures?

Contract testing verifies that an API consumer and provider agree on the shape, semantics, and behavior of their interface — without requiring them to be deployed and running together. It is the middle layer between unit tests (which test nothing about integration) and full E2E tests (which test everything but are slow and require all services up). In a microfrontend architecture, where multiple independently-deployed frontend teams depend on backend APIs, contract testing is the mechanism that prevents breaking changes from reaching production.

Pact is the most widely adopted tool. The consumer (frontend team) writes a consumer test that records interactions — the requests it makes and the response shapes it expects. Pact serializes this as a contract file (a "pact"). The provider (backend team) runs a verification step against the pact, replaying the recorded requests and asserting that its real implementation satisfies the contract. If the backend changes a field name, removes a field, or changes a response code, the verification fails before the change is deployed. This shifts the detection of integration mismatches from runtime to build time.

In MFE federation architectures, contract testing also applies at the MFE boundary: a host app is a consumer of the remote module's exported API (its props interface, event shapes, custom element attributes). Writing pact-like contracts for these boundaries — or at minimum, TypeScript interface contracts with breaking-change detection — prevents silent runtime failures when a remote team changes an export that the host depends on.

```ts
// Consumer test (frontend) — records the contract
import { PactV3, MatchersV3 } from "@pact-foundation/pact";

const provider = new PactV3({
  consumer: "checkout-mfe",
  provider: "order-service",
  dir: "./pacts",
});

describe("order service contract", () => {
  test("returns order summary for valid order ID", async () => {
    await provider
      .given("order 123 exists")
      .uponReceiving("a request for order 123")
      .withRequest({ method: "GET", path: "/api/orders/123" })
      .willRespondWith({
        status: 200,
        body: {
          id: MatchersV3.string("123"),
          total: MatchersV3.number(99.99),
          status: MatchersV3.string("confirmed"),
          items: MatchersV3.eachLike({ name: MatchersV3.string("Widget") }),
        },
      })
      .executeTest(async (mockServer) => {
        const result = await fetchOrder("123", mockServer.url);
        expect(result.status).toBe("confirmed");
      });
  });
});
```

### Staff-level note
Contract tests only work as a governance mechanism if both sides run them in CI and the pact broker is a required gate before deployment. Pact Broker (hosted or self-hosted via Pactflow) stores pacts, tracks verification results, and provides the `can-i-deploy` CLI command — a provider answers the question "has every consumer that depends on me verified against my latest changes?" before deploying. Setting this up is an infrastructure investment; the return is elimination of the "we changed the API and didn't tell the frontend teams" class of incident.

### Quick recall
- Contract testing: consumer records interactions, provider verifies against them.
- Catches breaking API changes before runtime, without running both services together.
- Pact Broker + `can-i-deploy` gate makes it an actual deployment safeguard, not just a test.
- In MFE: apply contracts to federation boundaries (exported props interfaces, event shapes).
- Without contract tests, MFE teams discover integration breaks in staging or production.

---

## Q8) What is visual regression testing, and what does it catch that unit tests miss?

Visual regression testing captures pixel-level screenshots of UI components and compares them against a baseline, failing when the rendered output changes unexpectedly. It catches a class of bugs that functional tests are structurally incapable of: CSS regressions (a z-index change obscures a button), design token drift (a spacing change shifts every card), font rendering differences, responsive breakpoint regressions, and dark mode inconsistencies. These are real production bugs that appear in user complaints but never appear in test failures because the DOM structure and component logic are unchanged.

The canonical workflow uses Storybook as the component catalogue and Chromatic (or Percy) as the visual regression service. Storybook stories define component states; Chromatic renders each story in a headless browser on every PR and diffs pixel-by-pixel against the last accepted baseline. A designer or frontend engineer reviews visual diffs in the Chromatic UI, accepts or rejects changes, and the PR is blocked from merging until all unexpected visual changes are reviewed. This makes visual changes intentional and reviewable, not accidental and invisible.

What it catches that unit tests miss: text truncation that only appears at a specific viewport width, a CSS specificity bug that adds 4px margin in one browser, a color token that was renamed but not updated in a legacy component, an animation that gets stuck mid-frame in a particular story state, or a dark mode story where text is white on white. None of these have code logic changes; all of them would be invisible to a `getByRole` assertion.

```ts
// Storybook story — each variant becomes a visual test target
import type { Meta, StoryObj } from "@storybook/react";
import { Button } from "./Button";

const meta: Meta<typeof Button> = {
  component: Button,
  parameters: {
    // Chromatic captures all viewport sizes for this story
    chromatic: { viewports: [375, 768, 1280] },
  },
};
export default meta;

type Story = StoryObj<typeof Button>;

export const Primary: Story = { args: { variant: "primary", children: "Save changes" } };
export const Destructive: Story = { args: { variant: "destructive", children: "Delete" } };
export const Disabled: Story = { args: { variant: "primary", disabled: true, children: "Save" } };
export const Loading: Story = { args: { variant: "primary", loading: true, children: "Saving…" } };
// Dark mode story — critical for catching dark mode CSS regressions
export const PrimaryDark: Story = {
  args: { variant: "primary", children: "Save changes" },
  parameters: { backgrounds: { default: "dark" } },
};
```

### Staff-level note
Visual regression without a review workflow is useless — screenshots accumulate and no one looks at them. The value comes from making the baseline update an intentional decision: a designer approves the changed screenshot, and that approval is recorded. Chromatic's PR integration makes this a natural part of the review process. At org scale: define which story states get visual coverage (at minimum: all interactive states, all variants, light/dark, and the two primary breakpoints), and require new Storybook stories for every new component. Treat visual baselines as a design contract, not just a test artifact.

### Quick recall
- Visual regression catches CSS bugs, token drift, and layout shifts — not just logic.
- Storybook stories + Chromatic/Percy is the standard pattern.
- Each story state = one visual test case across viewports and themes.
- Requires a review workflow to be useful: baseline updates must be intentional.
- Catches what `getByRole` and `toBeVisible` never will: pixel-level regressions.

---

## Q9) How do you implement accessibility testing at each layer of the pyramid?

Accessibility testing spans all test layers, and each layer catches different classes of defects. Automated testing catches approximately 30–40% of WCAG issues — the mechanical, deterministic ones: missing alt text, insufficient color contrast (partially), missing form labels, invalid ARIA attribute values, buttons with no accessible name, heading hierarchy violations. The remainder require human judgment: cognitive load, logical reading order, keyboard operability of custom widgets, screen reader announcement clarity, and focus management that is technically present but confusing in practice.

At the unit/integration layer, `jest-axe` runs the axe-core accessibility engine against the rendered DOM inside a Jest test. It catches issues at the component level before they reach the browser. The pattern: render the component with RTL, pass the container to `axe`, and assert zero violations. This catches missing labels, invalid ARIA, and role violations during the standard component test run — no additional tooling or workflow change required for developers.

At the E2E layer, axe-core integrates with Playwright via `@axe-core/playwright` or the `axe-playwright` package. Running an axe scan on key pages in your Playwright suite catches violations that only appear in composed page context — a modal that steals focus and traps the keyboard, a notification that announces to screen readers but is visually hidden in a confusing way, or a data table with missing column headers. The E2E axe scan complements the component-level scan, not replaces it.

```ts
// jest-axe — unit/integration layer (runs in Jest/RTL test)
import { axe, toHaveNoViolations } from "jest-axe";
expect.extend(toHaveNoViolations);

test("button has no accessibility violations", async () => {
  const { container } = render(
    <Button onClick={jest.fn()}>Save changes</Button>
  );
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});

// axe-playwright — E2E layer (runs in Playwright)
import { checkA11y, injectAxe } from "axe-playwright";

test("dashboard page has no critical accessibility violations", async ({ page }) => {
  await page.goto("/dashboard");
  await injectAxe(page);
  await checkA11y(page, undefined, {
    // Focus on critical violations — ignore informational notices in CI
    runOnly: { type: "tag", values: ["wcag2a", "wcag2aa"] },
    // Exclude known third-party widgets from scan scope
    exclude: [["[data-third-party-widget]"]],
  });
});
```

### Staff-level note
Automated a11y testing in CI is a floor, not a ceiling. It catches what is definitively wrong — aria attributes on the wrong elements, missing labels, contrast failures. It does not catch: content that is technically present but confusing to screen reader users, keyboard flows that are logically broken but mechanically valid, or interactive patterns (custom datepickers, drag-and-drop) that require explicit ARIA authoring patterns. Establish a quarterly manual audit process with actual assistive technology (NVDA/JAWS on Windows, VoiceOver on macOS/iOS) for critical user journeys. Budget it as part of the feature delivery process, not an afterthought.

### Quick recall
- Automated testing catches ~30-40% of WCAG issues — the deterministic ones.
- `jest-axe`: axe-core in Jest — catches component-level violations during CI.
- `@axe-core/playwright`: page-level scans in E2E — catches composed-page violations.
- RTL query failures on `getByRole` signal missing ARIA/semantic structure.
- Automated a11y is a floor. Manual testing with real assistive technology is required.

---

## Q10) How do you implement performance testing in CI — Lighthouse CI and Web Vitals regression detection?

Performance testing in CI detects regressions before they ship: a PR that adds a 200KB dependency, breaks lazy loading, or introduces a synchronous script in the critical path should fail CI just as a broken unit test does. Without automated performance gates, performance degrades continuously and invisibly — each individual change looks harmless, but the cumulative effect is a page that took 1.2s LCP six months ago and now takes 3.8s.

Lighthouse CI (LHCI) runs Google Lighthouse in CI on each PR against a served or deployed version of the application and compares scores against a configured budget. It captures LCP, INP, CLS, TBT (Total Blocking Time), and the Lighthouse performance score. You configure assertion thresholds in `lighthouserc.js` — the build fails if a metric regresses below the threshold. The key decision is where you measure: against a static build served locally (fast, deterministic, no real network), or against a deployed preview URL (more realistic, but dependent on deployment pipeline). Local serves are better for catching egregious regressions; deployed previews are better for real-world signal.

For real user performance monitoring (RUM), the `web-vitals` library reports field data — actual Core Web Vitals from real users in real conditions — to your analytics pipeline. This catches regressions that Lighthouse CI misses: issues that only appear on real mobile hardware, under real network conditions, or with real data payloads. The complete picture is: Lighthouse CI for regression gates in CI, web-vitals + RUM dashboard for field data SLOs in production.

```js
// lighthouserc.js
module.exports = {
  ci: {
    collect: {
      // Serve the built app locally
      startServerCommand: "npx serve dist -p 3000",
      url: ["http://localhost:3000/", "http://localhost:3000/dashboard"],
      numberOfRuns: 3, // Average over 3 runs to reduce variance
    },
    assert: {
      assertions: {
        "categories:performance": ["error", { minScore: 0.85 }],
        "first-contentful-paint": ["error", { maxNumericValue: 2000 }],
        "largest-contentful-paint": ["error", { maxNumericValue: 2500 }],
        "total-blocking-time": ["error", { maxNumericValue: 300 }],
        "cumulative-layout-shift": ["error", { maxNumericValue: 0.1 }],
        "uses-optimized-images": "warn",
        "unused-javascript": ["warn", { maxNumericValue: 100000 }],
      },
    },
    upload: {
      target: "lhci", // Upload to LHCI server for trend tracking
      serverBaseUrl: "https://lhci.your-org.internal",
      token: process.env.LHCI_BUILD_TOKEN,
    },
  },
};

// web-vitals in application — production field data
import { onLCP, onINP, onCLS, onFCP, onTTFB } from "web-vitals";

function reportMetric(metric) {
  // Send to your analytics/observability stack
  analytics.track("web_vital", {
    name: metric.name,
    value: Math.round(metric.name === "CLS" ? metric.value * 1000 : metric.value),
    rating: metric.rating, // "good" | "needs-improvement" | "poor"
    navigationType: metric.navigationType,
  });
}

onLCP(reportMetric);
onINP(reportMetric);
onCLS(reportMetric);
onFCP(reportMetric);
onTTFB(reportMetric);
```

### Staff-level note
The most common mistake is running Lighthouse CI once with a single threshold and calling it done. The useful practice is trend-based alerting: LHCI server (self-hosted or via Lighthouse CI GitHub Action with history) tracks scores over time, and you alert when any metric degrades more than 5% from the 30-day average. Point-in-time thresholds miss gradual degradation; trend alerting catches it. Connect LHCI runs to deploy events so you can identify which PR caused a regression automatically. Set p75 SLOs on field data (web-vitals RUM), not just median — the worst quartile of your users defines the true user experience floor.

### Quick recall
- Lighthouse CI: automated perf gate in CI, fails build on budget violations.
- Run 3 times and average — single runs are noisy.
- Track trends over time (LHCI server) — point-in-time thresholds miss gradual degradation.
- `web-vitals` + RUM: field data SLOs on p75, not median.
- Connect LHCI events to deploys for automatic regression attribution.

---

## Q11) What does test coverage actually measure, what does it miss, and what should you actually track?

Coverage percentage measures which lines, branches, functions, and statements were executed during the test suite. It is a measure of test surface, not test quality. A codebase with 95% line coverage and tests that only assert `expect(true).toBe(true)` is not well-tested — every line is covered, no behavior is verified. Coverage is a lower bound: low coverage means there is definitely untested code; high coverage tells you nothing about whether the tests are meaningful.

Branch coverage is the most useful individual metric because it verifies that conditional logic has been exercised in both directions — the happy path and the error path, the empty state and the populated state, the authorized user and the unauthorized user. A function with 100% line coverage can still have zero branch coverage if no test exercises the else branch or the error case. Line coverage without branch coverage gives false confidence precisely in the places where bugs hide.

What coverage does not tell you: whether the right thing was asserted (you can execute a line and assert nothing), whether edge cases are covered (executing the happy path covers most lines), or whether the behavior tested maps to real user scenarios. The practical guidance: do not set a blanket coverage percentage as an org target. Instead, identify the highest-risk paths in your codebase — authorization logic, payment flows, data transformation pipelines, state machines — and require meaningful branch coverage on those. Allow lower coverage on pure presentation components that are better tested visually.

```ts
// jest.config.ts — meaningful coverage configuration
export default {
  collectCoverageFrom: [
    "src/**/*.{ts,tsx}",
    "!src/**/*.stories.{ts,tsx}",     // Storybook files
    "!src/**/*.test.{ts,tsx}",        // Test files themselves
    "!src/types/**",                  // Type-only files
    "!src/**/index.{ts,tsx}",         // Barrel files
  ],
  coverageThresholds: {
    // Global minimums — intentionally low, not the target
    global: {
      branches: 60,
      functions: 70,
      lines: 70,
      statements: 70,
    },
    // Per-path overrides — enforce higher standards on critical domains
    "./src/auth/": {
      branches: 90,
      functions: 95,
      lines: 95,
    },
    "./src/payment/": {
      branches: 95,
      functions: 95,
      lines: 95,
    },
  },
};
```

### Staff-level note
"We need to hit 80% coverage" is a metric that produces gaming behavior: developers write tests that execute code without asserting anything meaningful, add trivial tests to hit the number, and avoid testing hard-to-cover code paths that are often exactly the risky ones. The right framing for leadership: coverage thresholds on critical paths (auth, payments, data integrity), mutation testing on core logic to measure assertion quality, and a code review process that validates behavioral coverage rather than line coverage. Mutation testing (Stryker) is the Staff-level tool that catches "covered but not verified" — it introduces synthetic bugs and checks whether your tests catch them.

### Quick recall
- Coverage measures surface executed, not behavior verified.
- Branch coverage is more useful than line coverage — it verifies conditional paths.
- High coverage ≠ good tests. Low coverage = definitely missing tests.
- Set thresholds on critical-path domains, not blanket line %.
- Mutation testing (Stryker) catches "covered but not asserted" — the real blind spots.

---

## Q12) How do you test Microfrontend applications — remotes in isolation, integrated, and at federation boundaries?

Testing MFEs requires thinking at three levels: the remote tested in isolation (it works on its own), the remote integrated into the host (it composes correctly), and the federation contract boundary (the import shape is stable across independent deployments). Each level requires a different strategy, and each catches a different class of failure.

Testing a remote in isolation means treating it as a standalone application. It has its own Jest/RTL test suite for component logic and integration behavior, its own Storybook for visual states, and its own Playwright smoke tests run against a local serve of just that remote. Isolation testing is where you verify that the remote's internal logic, error states, and component behavior are correct, independent of the host. This is the cheapest, fastest feedback and should cover the majority of the test surface.

Testing in integration means mounting the host with a real (or build-artifact-served) remote federation. This is where you catch: the remote's custom event shape does not match what the host expects to receive, the remote reads from a shared store that the host provides but the contract drifted, or the remote's CSS leaks into the host layout because scope isolation was assumed but not enforced. Integration tests at this level are slower and require a built artifact of the remote — typically run in CI on merge to main, not on every PR. For federation-level contract tests, define TypeScript interfaces for every remote's public API (exported component props, emitted events, shared store slice shape) and run a type-level contract check as part of the remote's CI pipeline.

```ts
// 1. Remote tested in isolation — standard RTL test
// packages/checkout-mfe/src/CheckoutFlow.test.tsx
test("emits checkout:completed event with order data on success", async () => {
  const onComplete = jest.fn();
  render(<CheckoutFlow onCheckoutCompleted={onComplete} />, {
    wrapper: ({ children }) => (
      <MockAuthProvider user={mockUser}>
        <MockCartProvider cart={mockCart}>
          {children}
        </MockCartProvider>
      </MockAuthProvider>
    ),
  });

  await user.click(screen.getByRole("button", { name: /pay now/i }));
  await waitFor(() => expect(onComplete).toHaveBeenCalledWith(
    expect.objectContaining({ orderId: expect.any(String), total: expect.any(Number) })
  ));
});

// 2. Federation contract — TypeScript interface as contract
// packages/checkout-mfe/src/types/public-api.ts (exported by remote)
export interface CheckoutMFEProps {
  onCheckoutCompleted: (result: CheckoutResult) => void;
  onCheckoutAbandoned?: () => void;
}

export interface CheckoutResult {
  orderId: string;
  total: number;
  currency: string;
}

// host app imports this type — breaking changes are caught by tsc in CI
import type { CheckoutMFEProps } from "checkout-mfe/types/public-api";

// 3. Integration smoke test — host + built remote
// e2e/integration/checkout-integration.spec.ts
test("host app renders checkout remote and receives completion event", async ({ page }) => {
  // Points at a locally-composed build of host + remote artifacts
  await page.goto("http://localhost:4000/shop");
  await page.getByRole("button", { name: /checkout/i }).click();

  // Verifies the remote loaded and rendered (federation bootstrap succeeded)
  await expect(page.getByRole("heading", { name: /checkout/i })).toBeVisible();
});
```

### Staff-level note
The hardest MFE testing problem is cross-team coordination: the checkout remote team does not know they broke the host team's integration until staging. The solution is contract testing at the federation boundary: the host team defines consumer contracts (what props and events they expect from the remote), and the remote team runs provider verification against those contracts in their CI pipeline. Pact or a custom TypeScript-interface-as-contract approach both work. The non-negotiable is that a remote cannot merge a change that breaks a registered consumer contract. Without this gate, MFE architecture becomes an antipattern that moves integration failures from compile time to runtime in production.

### Quick recall
- Remote in isolation: RTL + MSW, Storybook, local Playwright smoke tests.
- Federation boundary contracts: TypeScript interfaces as public API, verified in CI (`tsc --noEmit`).
- Integration tests: host + built remote artifact, run on merge to main.
- Contract tests at federation boundary prevent cross-team runtime surprises.
- Custom event shapes and shared store slices must be versioned and tested as contracts.

---

## Q13) How do you own the testing strategy as a Staff/Architect engineer across teams?

This is what distinguishes a Staff answer from a Senior answer. Senior engineers write thorough tests for their own code. Staff engineers define and defend a testing strategy across teams, make it easy to follow and hard to violate, and connect test investment to business outcomes that engineering leadership can reason about.

The work breaks into four areas. Standards: write the org testing guide — which tool for which layer, when to use RTL vs Playwright, query priority rules, mock strategy (module mock vs MSW vs Playwright route), async patterns, and coverage expectations per domain. Make it concrete with examples from your actual codebase, not generic toy examples. Tooling: standardize `jest.config`, `playwright.config`, MSW setup, and Storybook config across repos through shared packages or scaffolding templates. A new team should be able to adopt the org test stack in an afternoon, not weeks. Infrastructure: own CI configuration as infrastructure — shard Playwright, parallelize Jest with `--runInBand` disabled, monitor test suite runtime trends, set a flakiness SLA and enforce it. Advocacy: frame testing investment in terms leadership cares about — mean time to detect (MTTD) for regressions, deployment frequency impact, reduction in P0/P1 incidents, on-call burden reduction. These are business metrics that justify the engineering investment.

```
Staff testing strategy checklist:
──────────────────────────────────────────────────────
Standards
  [ ] Org testing guide published and linked from CONTRIBUTING.md
  [ ] Tool selection rationale documented (unit vs RTL vs Playwright)
  [ ] Mock strategy documented (when to use MSW vs jest.mock vs page.route)
  [ ] Coverage policy: thresholds on critical paths, not blanket %

Tooling
  [ ] Shared jest.config base package across repos
  [ ] Shared playwright.config base with shard config and reporter
  [ ] Shared renderWithProviders helper with standard provider tree
  [ ] Shared MSW handlers for common API responses
  [ ] Shared Playwright fixtures for auth, routing, and network mocks

Infrastructure
  [ ] Jest parallel execution — workers configured per CI runner
  [ ] Playwright sharded across N workers (--shard=1/N)
  [ ] Test runtime trends tracked — alert on 20%+ growth in 30 days
  [ ] Flakiness SLA: quarantine tests with 3+ intermittent failures in 30 days
  [ ] Coverage reports stored per-build, trend-tracked in dashboards

Advocacy
  [ ] MTTD baseline measured before/after test investments
  [ ] Deployment frequency tracked relative to test suite health
  [ ] P0/P1 incident post-mortems include "could a test have caught this?"
  [ ] Performance budget and a11y violations tracked as quality metrics
```

### Staff-level note
The most common failure mode for testing strategy at scale is that it lives only in one person's head. Write it down. The testing guide should answer the question "I am writing feature X — what tests do I write?" with enough specificity that a mid-level engineer makes the right call independently. The second most common failure mode is treating flaky tests as a normal cost of doing business. They are not — they are a correctness signal you have chosen to ignore. The flakiness SLA is the most high-leverage policy you can implement because it forces teams to either fix the instability or acknowledge the risk explicitly.

### Quick recall
- Standards: testing guide with concrete examples from the actual codebase.
- Tooling: shared configs, shared fixtures, shared helpers — new team onboards in an afternoon.
- Infrastructure: own CI runtime as infrastructure, shard, parallelize, monitor trends.
- Flakiness SLA: quarantine and fix, never silently re-run and ignore.
- Advocacy: MTTD, deploy frequency, P0 reduction — not test count or coverage %.
