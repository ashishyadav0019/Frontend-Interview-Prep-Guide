# Frontend Interview Prep

A structured prep kit for frontend interviews at Senior to Staff Engineer level.  
Covers concept recall, live coding, system design, and behavioral rounds.

---

## Morning-of Cheat Sheet

> **[quick-review.md](./docs/quick-review.md)** — all Quick Recall bullets from JS, TS, React, MFE, and System Design in one file. Read this on interview day.

---

## Navigate by Interview Round

| Round | Start here |
|---|---|
| Recruiter screen / fundamentals | [trivia-questions.md](./docs/practice/trivia-questions.md) |
| Live coding / take-home | [coding-problems.md](./docs/practice/coding-problems.md) |
| Frontend system design | [system-design.md](./docs/system-design/system-design.md) |
| MFE / architecture deep-dive | [mfe-architecture.md](./docs/system-design/mfe-architecture.md) |
| Behavioral / leadership | [behavioral.md](./docs/behavioral/behavioral.md) |
| Depth upgrade | [depth-playbook.md](./docs/practice/depth-playbook.md) |

---

## All Study Files

### Fundamentals

| File | Covers |
|---|---|
| [javascript.md](./docs/fundamentals/javascript.md) | CRP, event loop, closures, async/await, memory, coercion, browser performance |
| [typescript.md](./docs/fundamentals/typescript.md) | Interfaces, generics, utility types, mapped types, conditional types |
| [react.md](./docs/fundamentals/react.md) | Fiber, Suspense, RSC, hooks, state management, rendering optimisation |
| [css.md](./docs/fundamentals/css.md) | Box model, Flexbox, Grid, stacking context, specificity, custom properties, animations, CSS architecture |
| [testing.md](./docs/fundamentals/testing.md) | Unit, integration, E2E strategy and trade-offs |
| [security.md](./docs/fundamentals/security.md) | XSS, CORS, CSP, caching headers, auth patterns |
| [advanced.md](./docs/fundamentals/advanced.md) | Event loop + INP, layout thrashing, bundle size, React concurrent mode, BFF security, testing trophy |

### System Design

| File | Covers |
|---|---|
| [system-design.md](./docs/system-design/system-design.md) | 35 topics — autocomplete, chat, newsfeed, CDN, SSR/CSR, Web Vitals |
| [mfe-architecture.md](./docs/system-design/mfe-architecture.md) | MFE from first principles — shell/remote, module federation, real code |
| [mfe-interview-guide.md](./docs/system-design/mfe-interview-guide.md) | Staff-level MFE Q&A — SSR/CSR, FOUC, isomorphic contracts, 15+ team scaling |
| [mfe-mock-qa.md](./docs/system-design/mfe-mock-qa.md) | Mock Q&A with curveballs — read the day before an MFE round |

### Practice

| File | Covers |
|---|---|
| [trivia-questions.md](./docs/practice/trivia-questions.md) | 66 questions — event loop, closures, prototypes, React lifecycle, CORS, CSS — each with Staff note + Quick Recall |
| [coding-problems.md](./docs/practice/coding-problems.md) | 100 problems with difficulty, time limits, self-check criteria — throttle, debounce, virtual DOM, event emitter |
| [bridge-questions.md](./docs/practice/bridge-questions.md) | 10 cross-domain questions — TS + React + MFE + async, with full answer frameworks |
| [depth-playbook.md](./docs/practice/depth-playbook.md) | Narratives for depth questions — testing maturity, arch decisions, perf stories |

### Behavioral

| File | Covers |
|---|---|
| [behavioral.md](./docs/behavioral/behavioral.md) | STAR answers, leadership stories, impact numbers, conflict examples |

### Resources

| File | Covers |
|---|---|
| [resources.md](./docs/resources/resources.md) | Curated videos — system design, Web Vitals, React optimisation, mock interviews |

---

## How to Study Each Format

**Fundamentals** — Each answer ends with a Quick Recall block. Cover the full answer, read only the quick recall, say it out loud. If you stumble, read once then retry. Target: 60–90 seconds per answer.

**Trivia** — Read the question, stop, answer out loud before reading. Mark anything you fumbled. Revisit only marked ones on Day 7 and Day 14.

**Coding Problems** — Timer on before you start: 20 min easy / 35 min medium / 45 min hard. Self-check after: edge cases covered, complexity stated, thinking narrated.

**System Design** — Use RADIO: **R**equirements → **A**rchitecture → **D**ata model → **I**nterface → **O**ptimisations. Say the architecture section out loud in under 3 minutes before going deep.

**Behavioral** — Use STAR: **S**ituation (1 sentence) → **T**ask (1 sentence) → **A**ction (3–4 sentences of your decisions) → **R**esult (metric or outcome). Action dominates.

---

## 2-Week Study Plan

90–150 minutes per day.

### Week 1 — Fundamentals + Coding Speed

| Day | Focus |
|---|---|
| 1 | 8 trivia questions + 1 easy coding problem |
| 2 | javascript.md (Q1–Q8) + 1 medium coding problem |
| 3 | react.md (Q1–Q7) + 1 medium coding problem |
| 4 | typescript.md (Q1–Q6) + 1 easy coding problem |
| 5 | react.md (Q8–Q15) + 8 trivia + css.md (Q1–Q4) |
| 6 | 1 timed coding problem (45 min, no notes) + written postmortem |
| 7 | Revisit weak trivia + re-solve 1 earlier problem from memory |

### Week 2 — Architecture + Mock Rounds

| Day | Focus |
|---|---|
| 8 | system-design.md (2 topics) + 4 trivia |
| 9 | mfe-architecture.md + 1 medium/hard coding problem |
| 10 | mfe-interview-guide.md + 4 trivia |
| 11 | 1 full timed mock coding round (45 min, hard problem) |
| 12 | 2 system design topics + write trade-off notes + 1 bridge question |
| 13 | Mixed mock: 4 trivia + 1 coding problem + 1 system design topic |
| 14 | mfe-mock-qa.md + behavioral.md — read all answers out loud |

---

## Daily Session Template

1. **Warm-up (15 min)** — 3 trivia, answer out loud before reading
2. **Core (45–75 min)** — 1 timed coding problem or 1 system design topic with RADIO outline
3. **Review (15 min)** — note: what edge case did I miss, what trade-off could I have added
