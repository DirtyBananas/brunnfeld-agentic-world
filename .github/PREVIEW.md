# Preview & Build Pipeline

This repo is a two-part monorepo: a Node/`tsx` medieval-village simulation server
(root) and a Vite + React viewer (`viewer/`). The CI/preview pipeline is tailored
to that shape.

## Tiers in place

| Tier | Workflow | What it does |
|------|----------|--------------|
| Build artifact | `Web Build Artifact (viewer)` (`.github/workflows/web-build-artifact.yml`) | Installs (`npm install`) and builds (`npm run build`) the `viewer/` frontend, then uploads `viewer/dist` as the `viewer-dist` artifact. Proves the frontend compiles. |

Triggers: push to `main` or `claude/repo-organization-artifacts-tnwgtb`, plus manual `workflow_dispatch`.

## Why no live GitHub Pages preview

The viewer has **no bundled/static dataset**. `viewer/src/store.ts` consumes the
world entirely via:

- the live SSE stream at `/stream`
- `/api/tick`, `/api/ticks` fetches

These are proxied (in dev, `viewer/vite.config.ts`) to the backend at
`http://localhost:3333`. The backend (root `npm run server` -> `tsx src/server.ts`)
drives the agents using an LLM and, per `.env.example`, **requires a key**
(`OPENROUTER_API_KEY`, or a fallback to the Claude Code CLI).

Consequently, a static Pages deploy would build fine but render an **empty,
non-functional world** with no backend behind `/api` and `/stream`. We deliberately
do not deploy to Pages to avoid shipping a broken-looking preview, and we use **zero
secrets** in CI.

## How to run a true live preview (local)

```bash
# 1. Backend (simulation + HTTP/SSE server on :3333)
npm install
cp .env.example .env        # then set OPENROUTER_API_KEY (or rely on Claude Code CLI)
npm run server

# 2. Viewer (in a second terminal)
cd viewer
npm install
npm run dev                 # Vite dev server; proxies /api, /stream, /assets -> :3333
```

A hosted live preview would need: a host running the Node backend, an
`OPENROUTER_API_KEY` (or the Claude Code CLI), and the viewer served against it.

## Optional: static shell on Pages (not recommended)

If you only want the compiled shell published under a subpath
(`https://USER.github.io/brunnfeld-agentic-world/`), set a base path at build time,
e.g. in `viewer/vite.config.ts`:

```ts
export default defineConfig({ base: '/brunnfeld-agentic-world/', /* ... */ })
```

or `vite build --base=/brunnfeld-agentic-world/`. Note: it remains a
non-functional shell without the backend, which is why the pipeline does not do
this automatically.
