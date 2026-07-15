# AGENTS.md

Guidance for AI agents working in this repository.

## What this is

A "Simple Grocery Store" microservice demo app, deployed to Kubernetes (AKS)
via a Helm chart and Flux. It is a **monorepo of independent Node.js services
plus a React frontend** — there is no root `package.json` and no workspace
tooling. Each service/app manages its own dependencies and is built into its
own container image.

## Layout

- `frontend/` — React 19 + Vite SPA (product list, cart, fake checkout).
- `services/product-service/` — Express API for products (port **5001**).
- `services/cart-service/` — Express API for the cart (port **5002**).
- `charts/simple-grocery-store/` — Helm chart; per-env overrides in
  `charts/simple-grocery-store/values/{staging,production}.yaml`.
- `releases/` — Flux `HelmRelease` manifests.
- `backend/src/index.js` — **legacy/empty stub, not used.** The old monolithic
  backend was split into the two services under `services/`. Ignore it.
- `frontend/src/App-clean.jsx` — an alternate/experimental copy; the app uses
  `frontend/src/App.jsx`.

### How the frontend reaches the APIs

The frontend calls **relative** `/api/...` paths. In dev, `vite.config.js`
proxies `/api/products` → `:5001` and `/api/cart` → `:5002`. In the cluster the
same routing is handled by Kubernetes services/ingress. So both APIs must be
running (on their default ports) for the dev proxy to work.

## Data store (product-service)

The product service **runs without a database.** On startup it reads
`MONGO_URI`; if set and reachable it uses MongoDB (Cosmos DB Mongo API in prod)
via Mongoose, otherwise it silently falls back to an **in-memory store**
(`src/store.js`, `useMongo` flag). It seeds sample products on startup either
way. So you can run and test the product API with no Mongo installed.

## Commands

```sh
# Lint (frontend only — services have no linter configured)
cd frontend && npm run lint

# Build frontend production bundle
cd frontend && npm run build

# Production start (no watch)
cd services/product-service && npm start
cd services/cart-service && npm start
```

**There are no tests** in this repo — no test runner or `test` script exists in
any package. Don't invent a `npm test`. The only automated "testing" is a ZAP
baseline security scan against the deployed staging site in CI.

## CI/CD (important for agents)

`.github/workflows/main.yml` runs on push to `main`:

1. Builds all three images with **Azure ACR build** (`az acr build`), tagged
   with the GitHub run number.
2. Bumps the `tag:` values in `values/staging.yaml`, **commits and pushes back
   to `main`**, waits for Flux to roll it out, then runs a ZAP scan.
3. Promotes to production by bumping `values/production.yaml` and pushing.

Notes:
- The workflow **commits to the repo as part of running.** Pushes that only
  touch `charts/simple-grocery-store/values/**` are path-ignored to avoid
  triggering the pipeline on its own tag-bump commits.
- Azure resource group / ACR / AKS names are **discovered dynamically** (`az
  ... list`), not hard-coded — the workflow assumes a single RG/ACR/AKS.
- Image tags are integers (run numbers), edited via `sed`. If you touch tag
  formatting, keep the `sed -E "/<service>:/,/tag:/ ..."` blocks in sync.

## Conventions

- All packages are ESM (`"type": "module"`) — use `import`, not `require`.
- Keep each service self-contained; don't add cross-service imports or a shared
  root package.
