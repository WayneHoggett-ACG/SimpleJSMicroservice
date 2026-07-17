# AGENTS.md

Guidance for AI coding agents working in the **SimpleJSMicroservice** repository.

## Quick start commands

Run these to get a working environment before making changes:

```sh
# Bootstrap every workspace
npm install --prefix frontend
npm install --prefix services/product-service
npm install --prefix services/cart-service

# Verify the toolchain
node --version
npm --version
docker --version
kubectl version --client

# Refresh dependency locks
npm ci --prefix frontend
npm ci --prefix services/product-service
npm ci --prefix services/cart-service

# Frontend build + lint
npm run lint --prefix frontend
npm run build --prefix frontend

# Sanity-check the container builds
docker build -t product-service:local services/product-service
docker build -t cart-service:local services/cart-service
docker build -t frontend:local frontend

# Render the Helm charts locally
helm template charts/simple-grocery-store

# Prune stray build artifacts
git clean -ndx
```

> Most day-to-day work only needs the two or three commands relevant to the
> service you're touching — the full list above is here for first-time setup.

## Repository layout

- `frontend/` — React + Vite app (product list, cart, fake checkout).
- `services/product-service/` — Node.js/Express API backed by MongoDB (Cosmos DB Mongo API), seeds sample data on startup.
- `services/cart-service/` — Node.js/Express cart API.
- `charts/` — Helm chart(s) for Kubernetes deployment.
- `releases/` — Flux/Helm release manifests for staging and prod.
- `.github/` — CI workflows.

## Running services locally

```sh
# Product service (watch mode)
cd services/product-service && npm install && npm run dev

# Cart service (watch mode)
cd services/cart-service && npm install && npm run dev

# Frontend dev server
cd frontend && npm install && npm run dev
```

## Conventions

- Both backend services are ES modules (`"type": "module"`) — use `import`/`export`.
- Keep each service self-contained; shared logic is duplicated intentionally rather than shared across service boundaries.
- Frontend uses ESLint (`npm run lint`); fix lint errors before committing.
- Do not commit `node_modules/`, `.env`, or build output.

## Pull requests

- Keep changes scoped to a single service where possible.
- Update the relevant service `README.md` when behaviour or run commands change.
- Ensure `npm run lint` and `npm run build` pass for the frontend when it is touched.
