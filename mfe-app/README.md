# MFE App — Micro Frontend with Vite Module Federation

A working Micro Frontend implementation: shell host + product and cart remotes, composed at runtime via Vite Module Federation.

---

## Structure

```
mfe-app/
├── apps/
│   ├── shell/      # Host app — routing, auth, error boundaries  (port 3000)
│   ├── product/    # Product MFE — remote module                 (port 3001)
│   └── cart/       # Cart MFE — remote module                    (port 3002)
└── package.json    # Monorepo scripts
```

---

## Setup

```bash
npm run install:all
```

---

## Running

| Command | What it does |
|---|---|
| `npm start` | Build remotes, then start all three apps |
| `npm run dev` | Start all apps without building remotes first |
| `npm run start:shell` | Shell only on port 3000 |
| `npm run start:product` | Product remote on port 3001 |
| `npm run start:cart` | Cart remote on port 3002 |

---

## How It Works

```
Shell (3000)
  ├── loads at runtime → Product MFE (3001)
  └── loads at runtime → Cart MFE (3002)
```

The shell uses `@originjs/vite-plugin-federation` to load product and cart as remote modules at runtime. Each app is independently built and deployed — the shell fetches their entry points when it needs them.

Shared dependencies (React, React DOM, React Router DOM) are declared as `shared` in the federation config and loaded once, preventing duplication across remotes.

---

## Key Files

| File | Purpose |
|---|---|
| [apps/shell/vite.config.js](./apps/shell/vite.config.js) | Federation host config — declares remotes |
| [apps/product/vite.config.js](./apps/product/vite.config.js) | Federation remote config — exposes ProductApp |
| [apps/cart/vite.config.js](./apps/cart/vite.config.js) | Federation remote config — exposes CartApp |
| [apps/shell/src/App.jsx](./apps/shell/src/App.jsx) | Shell routing + lazy-loads remote components |
| [apps/shell/src/ErrorBoundary.jsx](./apps/shell/src/ErrorBoundary.jsx) | Catches remote load failures gracefully |
