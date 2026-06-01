# CSS Notes — Staff Engineer Level

## PART 1: BOX MODEL & LAYOUT FUNDAMENTALS

---

## Q1) What is the box model and why does `box-sizing: border-box` matter?

Every element is a rectangular box with four areas: content → padding → border → margin. The critical decision is how `width` and `height` are calculated.

`content-box` (default): `width` applies to content only — padding and border are added on top. A `width: 200px` element with `padding: 10px; border: 1px` actually renders at 222px. This makes layout math fragile.

`border-box`: `width` includes padding and border. A `200px` element with padding and border stays `200px` wide. Layout math becomes intuitive.

```css
/* Set globally — this is standard practice in every modern codebase */
*, *::before, *::after {
  box-sizing: border-box;
}
```

At Staff level: enforce `border-box` globally via design system reset. Any component library that ships without this forces consumers to override it — that is a design system bug, not a quirk.

### Quick recall
- `content-box`: width = content only. Padding + border added on top.
- `border-box`: width includes padding + border. Predictable layout math.
- Set globally via `*, *::before, *::after` reset — not opt-in per component.

---

## Q2) What is a Block Formatting Context (BFC) and when does it matter?

A BFC is an independent layout region where block-level boxes are laid out. Key properties: it contains its children (even floats), does not overlap adjacent floats, and margin collapse does not cross its boundary.

BFC is created by: `overflow` (any value except `visible`), `display: flow-root` (cleanest), `display: flex/grid`, `position: absolute/fixed`, `contain: layout`.

```css
/* Modern way to create a BFC without side effects */
.container {
  display: flow-root; /* creates BFC, no overflow clipping side effects */
}
```

**Real use cases:**
- Clearing floats without a clearfix hack.
- Preventing margin collapse between parent and first child.
- Preventing a sidebar float from overlapping the main content column.

At Staff level: understanding BFC explains why certain CSS patterns work and others don't. "Why does `overflow: hidden` clear floats?" — it creates a BFC. Knowing this lets you pick the right tool instead of cargo-culting fixes.

### Quick recall
- BFC: independent layout region. Contains floats, prevents margin collapse crossing.
- Created by: `display: flow-root` (preferred), `overflow != visible`, flex/grid containers.
- `display: flow-root` is the clean modern way — no side effects.

---

## Q3) How do Flexbox and Grid differ, and when do you use each?

**Flexbox** is one-dimensional — it distributes items along a single axis (row or column). Ideal when content drives size and you need items to grow/shrink fluidly.

**Grid** is two-dimensional — items are placed in both rows and columns simultaneously. Ideal for page layouts, card grids, and any design that has both row and column structure.

```css
/* Flexbox — nav bar, button group, card content */
.nav {
  display: flex;
  align-items: center;  /* cross-axis alignment */
  gap: 1rem;
}

/* Grid — page layout, product grid */
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "sidebar header"
    "sidebar main"
    "sidebar footer";
}
```

**The practical rule:** If you're thinking about one axis, use Flexbox. If you're thinking about rows AND columns, use Grid. They compose well — a Grid layout can contain Flex components.

**Key Flexbox properties:**
- `flex: 1 1 auto` — grow, shrink, basis. Shorthand preferred.
- `align-items` / `justify-content` — cross-axis vs main-axis alignment.
- `flex-wrap: wrap` — allow wrapping (turning 1D into pseudo-2D is often a Grid use case).

**Key Grid properties:**
- `grid-template-columns: repeat(auto-fill, minmax(200px, 1fr))` — responsive columns without media queries.
- `grid-area` — named placement for maintainable layouts.
- `subgrid` — align nested items to the parent grid (CSS Grid Level 2).

At Staff level: design system components should use Flexbox for internal layout and expose consistent gap/spacing APIs. Page layouts belong in Grid. Mixing them arbitrarily creates inconsistent mental models across teams.

### Quick recall
- Flexbox: one axis. Content-driven sizing. Nav, toolbars, card internals.
- Grid: two axes. Layout-driven placement. Page structure, card grids.
- `repeat(auto-fill, minmax(200px, 1fr))` — responsive grid without media queries.
- Compose: Grid for layout, Flexbox for components inside it.

---

## Q4) How does CSS positioning work and what creates a stacking context?

**Position values:**
- `static` (default): normal flow, `top/left/z-index` have no effect.
- `relative`: offset from its normal position, stays in flow, creates stacking context at `z-index != auto`.
- `absolute`: removed from flow, positioned relative to nearest non-static ancestor.
- `fixed`: relative to viewport — not the containing block.
- `sticky`: hybrid — relative until scroll threshold, then fixed within its scroll container.

**Stacking context** is what makes `z-index` work. `z-index` only has meaning within the same stacking context. A child cannot visually escape its stacking context regardless of its `z-index`.

**What creates a stacking context:**
- `position: relative/absolute/fixed/sticky` with `z-index` other than `auto`
- `opacity < 1`
- `transform`, `filter`, `will-change: transform`
- `isolation: isolate` (explicit, clean)

```css
/* Classic z-index trap */
.modal-overlay { z-index: 9999; } /* inside a transform container — won't escape it */

/* Fix: promote to body-level portal OR use isolation */
.parent-that-has-transform {
  isolation: isolate; /* create explicit stacking context */
}
```

At Staff level: stacking context bugs are among the most confusing layout issues. Modal portals (`ReactDOM.createPortal`) exist specifically to escape stacking context constraints. When a modal renders behind a header with `z-index: 1`, it is almost always a stacking context problem, not a `z-index` number problem.

### Quick recall
- `z-index` only works within the same stacking context.
- Stacking context created by: positioned element with z-index, opacity < 1, transform, filter, `isolation: isolate`.
- Modal portals escape stacking context — that is the architectural reason for portals.
- `isolation: isolate` is the explicit, clean way to create a stacking context.

---

## PART 2: SPECIFICITY & CASCADE

---

## Q5) How does CSS specificity and the cascade work?

Specificity is a weight system that determines which declaration wins when multiple selectors target the same element and property. Weight is calculated as three buckets: `[ID, Class/Attr/Pseudo-class, Element/Pseudo-element]`.

```
Selector             Specificity
html body p          [0, 0, 3]
.nav a               [0, 1, 1]
#header .nav a       [1, 1, 1]
style=""             [1, 0, 0, 0] (inline — always wins except !important)
!important           Overrides everything (avoid)
```

**Cascade order** (highest wins): `!important` > inline style > ID > class/attribute/pseudo-class > element.

**CSS Cascade Layers (modern):** `@layer` lets you define explicit cascade order between groups of styles, eliminating specificity battles in large codebases.

```css
@layer reset, base, components, utilities;

@layer components {
  .btn { background: blue; }
}

@layer utilities {
  .bg-red { background: red; } /* wins over components regardless of specificity */
}
```

At Staff level: specificity wars in large codebases (endless `!important`, ever-increasing selector chains) are a design system maintenance failure. CSS cascade layers, CSS Modules, or scoped styling (CSS-in-JS) are the architectural solutions — not `!important`.

### Quick recall
- Specificity: ID > class/attr/pseudo-class > element. Inline style beats all.
- Cascade order: `!important` > inline > ID > class > element.
- `@layer` defines explicit cascade order between style groups — eliminates specificity wars.
- Never use `!important` except in utility classes or to override third-party styles.

---

## Q6) What are CSS Custom Properties and how do they enable theming?

CSS custom properties (CSS variables) are defined with `--name: value` and accessed with `var(--name)`. Unlike preprocessor variables, they are live at runtime — changing one via JS or a class swap updates every consumer instantly.

```css
/* Design token layer */
:root {
  --color-primary: #0066cc;
  --color-primary-hover: #0052a3;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --radius-base: 4px;
  --font-size-base: 1rem;
}

/* Dark mode via class swap — no JS needed for styling */
[data-theme="dark"] {
  --color-primary: #4da6ff;
  --color-primary-hover: #80bdff;
}

/* Component consumes tokens */
.btn-primary {
  background: var(--color-primary);
  border-radius: var(--radius-base);
  padding: var(--spacing-sm) var(--spacing-md);
}
.btn-primary:hover {
  background: var(--color-primary-hover);
}
```

**Fallback syntax:** `var(--color, #000)` — second argument is the fallback if variable is undefined.

**Scope:** Variables follow the cascade. Override at component level:
```css
.compact-card {
  --spacing-md: 0.5rem; /* overrides for this subtree only */
}
```

At Staff level: CSS custom properties ARE the design token layer. Hardcoded color values in component styles are a design system bug. All tokens should flow through variables, and theming (dark mode, high contrast, brand variants) is a variable swap — zero JS for styling changes.

### Quick recall
- CSS custom properties: `--name: value` defined, `var(--name)` consumed.
- Live at runtime — JS can update them, no rebuild required.
- Scope follows the cascade — override at any level.
- Design tokens should ALL be CSS variables. Hardcoded values are a design system smell.
- Dark mode = `[data-theme="dark"]` override of token values. No JS for styling.

---

## PART 3: ANIMATIONS & PERFORMANCE

---

## Q7) Which CSS properties are safe to animate and why?

The browser's rendering pipeline has three layers where work can happen: CPU (layout + paint) and GPU (composite). Animating properties that trigger layout or paint forces expensive CPU work on every frame, causing jank.

**Compositor-only properties (safe, 60fps):**
- `transform` (translate, scale, rotate)
- `opacity`
- `filter` (in modern browsers)

These are promoted to the compositor thread — no layout or paint recalculation required.

**Expensive properties (avoid animating):**
- `width`, `height`, `margin`, `padding` → trigger layout (most expensive)
- `background-color`, `color`, `box-shadow` → trigger paint (moderate)
- `border-radius` → can trigger paint

```css
/* Bad — triggers layout recalc every frame */
.card:hover {
  transition: width 0.3s; /* DO NOT DO */
}

/* Good — compositor only */
.card:hover {
  transition: transform 0.3s ease;
  transform: scale(1.02);
}
```

**FLIP technique** (First, Last, Invert, Play): animate position changes using `transform` instead of animating `left/top`:
1. Record element's current position (First)
2. Apply the end state (Last)
3. Invert using `transform` to return to starting appearance (Invert)
4. Remove the invert transform with a transition (Play)

**`will-change`:** Hints to the browser to promote an element to its own compositor layer. Use sparingly — each promoted layer consumes GPU memory. Only use when an animation is about to start, and remove it after.

```css
.menu {
  will-change: transform; /* hint before animation triggers */
}
/* Remove after animation ends via JS class swap */
```

At Staff level: enforce `transform` and `opacity` for all animations in the design system. Any component shipping `transition: width` or `transition: background-color` on hover is a performance regression waiting to happen at scale.

### Quick recall
- Compositor-safe: `transform`, `opacity`. Animate only these for 60fps.
- `width/height/margin` → layout. `background-color` → paint. Both are expensive.
- FLIP: animate position using `transform` not `top/left`.
- `will-change`: use sparingly, promotes layer to GPU. Memory cost is real.

---

## Q8) What are the CSS architecture trade-offs: BEM, CSS Modules, CSS-in-JS?

**BEM (Block Element Modifier):**
- Naming convention: `.block__element--modifier`
- Pros: zero tooling, works everywhere, explicit intent in class names
- Cons: verbose class names, no scoping (global by nature), convention-enforced not compiler-enforced

**CSS Modules:**
- CSS scoped to component via generated class names at build time
- Pros: true isolation, regular CSS syntax, co-located with component
- Cons: requires build tooling, cross-component styles need `:global()`, no dynamic styling without inline styles

**CSS-in-JS (styled-components, Emotion):**
- Styles defined in JS, scoped to component, can use props/state dynamically
- Pros: full dynamic styling, TypeScript integration, dead code elimination, critical CSS extraction
- Cons: runtime overhead (style injection), larger bundle, SSR hydration complexity, vendor lock-in

**Tailwind / utility-first:**
- Pre-defined atomic utility classes applied directly in HTML
- Pros: zero CSS growth at scale, consistent spacing/color scale, no naming decisions
- Cons: verbose JSX/HTML, custom designs require config, learning curve for non-standard values

```tsx
// CSS-in-JS — dynamic, typed
const Button = styled.button<{ variant: "primary" | "ghost" }>`
  background: ${p => p.variant === "primary" ? "var(--color-primary)" : "transparent"};
`;

// CSS Modules — scoped, static
import styles from "./Button.module.css";
<button className={styles.primary} />
```

At Staff level: the right choice depends on team size, SSR requirements, and design system maturity. For a new greenfield design system with TypeScript: CSS Modules or CSS-in-JS with atomic extraction (Vanilla Extract, Panda CSS). For a mature codebase: consistency beats switching costs — document the existing convention and enforce it via linting.

### Quick recall
- BEM: naming convention, no tooling, global scope. Works everywhere.
- CSS Modules: build-time scoping, regular CSS, no runtime cost.
- CSS-in-JS: dynamic styling, runtime cost, SSR complexity.
- Tailwind: utility-first, no CSS growth at scale, verbose markup.
- Staff decision: SSR requirements + team size + design system maturity drive the choice.

---

## PART 4: RESPONSIVE DESIGN & CSS ARCHITECTURE

---

## Q9) What is the difference between media queries and container queries?

**Media queries** respond to viewport dimensions — the size of the browser window. They work well for page-level layout but break down for reusable components: a card component in a narrow sidebar needs different styles than the same card in a wide main column, but a media query can't express this.

**Container queries** respond to the size of the component's *containing element* — solving exactly the reusable component problem.

```css
/* Media query — responds to viewport */
@media (min-width: 768px) {
  .card { display: flex; }
}

/* Container query — responds to parent container size */
.card-wrapper {
  container-type: inline-size; /* register as query container */
  container-name: card;
}

@container card (min-width: 400px) {
  .card { display: flex; }
}
```

**Container queries are now baseline** (all major browsers). Use them for component-level responsiveness. Use media queries for page-level breakpoints, global font scaling, and accessibility features (`prefers-reduced-motion`, `prefers-color-scheme`).

**Fluid typography with `clamp()`:**
```css
:root {
  --font-size-heading: clamp(1.5rem, 4vw, 3rem);
  /* min: 1.5rem | fluid: 4vw | max: 3rem */
}
```

At Staff level: a design system that uses media queries for component-level responsiveness has a composability problem. Container queries allow components to be dropped into any layout and self-adapt — that is the correct abstraction level.

### Quick recall
- Media queries: respond to viewport. Good for page-level breakpoints.
- Container queries: respond to parent container. Good for reusable components.
- `container-type: inline-size` registers the containment context.
- `clamp(min, fluid, max)` for fluid typography without breakpoints.
- Use `prefers-reduced-motion`, `prefers-color-scheme` in media queries for accessibility.

---

## Q10) How do you handle font loading performance and prevent layout shift?

Web fonts are a common source of CLS (Cumulative Layout Shift) and invisible text flashes.

**`font-display` values:**
- `auto` — browser default, usually swap behavior
- `swap` — shows fallback immediately, swaps to web font when loaded (CLS risk if different size)
- `optional` — shows fallback, only uses web font if already cached (no layout shift, best for performance)
- `fallback` — 100ms block period, then swap if loaded within 3s

**Size-adjusted fallback** (modern approach — eliminates CLS from font swap):
```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-display: swap;
}

/* Fallback with matching metrics */
@font-face {
  font-family: "Inter-fallback";
  src: local("Arial");
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
  size-adjust: 107%;
}
```

**Preloading critical fonts:**
```html
<link rel="preload" as="font" href="/fonts/inter-400.woff2" crossorigin>
```

At Staff level: font loading strategy belongs in the design system, not individual components. The correct default: `font-display: optional` for body text (no shift, graceful degradation), `font-display: swap` + size-adjusted fallback for headings where brand font is important.

### Quick recall
- `font-display: swap` → shows fallback immediately, risk of CLS on swap.
- `font-display: optional` → no layout shift, best for performance. Use for body text.
- Size-adjusted fallback (`ascent-override`, `size-adjust`) — matches fallback metrics to web font.
- `<link rel="preload">` for critical fonts — reduces FOIT.

---

## Q11) What is CSS `contain` and `content-visibility` and why do they matter at scale?

**`contain`** tells the browser that an element and its subtree are independent — changes inside cannot affect the outside. This enables layout/paint optimizations.

```css
.widget {
  contain: layout paint; /* changes inside don't trigger layout outside */
}
contain: strict; /* = layout + paint + size */
```

**`content-visibility: auto`** is the most impactful performance property most teams never use. It tells the browser to skip rendering off-screen elements entirely — not just lazy-loading, but skipping layout and paint. For long pages with many complex components, this can reduce initial render time by 50%+.

```css
.article-card {
  content-visibility: auto;
  contain-intrinsic-size: 0 300px; /* reserve space to prevent CLS on scroll */
}
```

**Real-world impact:** A page with 1000 comment cards using `content-visibility: auto` renders only the visible viewport's worth of cards. The browser skips layout calculation for off-screen content entirely.

At Staff level: `content-visibility: auto` is free performance for long-page layouts. It belongs in the design system for any card/list/feed component. No JavaScript virtualization required for moderate list lengths (< ~5000 items). For extreme lists (10k+ items), combine with React windowing (`react-virtual`).

### Quick recall
- `contain: layout paint` — changes inside don't trigger layout recalc outside.
- `content-visibility: auto` — browser skips rendering off-screen elements entirely.
- `contain-intrinsic-size` — reserve space to prevent CLS when content appears.
- Free perf for long-page layouts — ship it in the design system by default.
- For 10k+ items: combine with React windowing.
