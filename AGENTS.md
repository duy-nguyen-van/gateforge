# Agent context (monorepo)

GateForge IAM monorepo: Go API + React SPA, shipped as a single embedded binary in production.

## Repository layout

| Path | Responsibility |
|------|----------------|
| [`api/`](api/) | Canonical OpenAPI 3.0.3 contract for public SDKs |
| [`backend/`](backend/) | Go IAM service — API, OIDC, DB, migrations |
| [`frontend/`](frontend/) | React SPA — login, admin console |
| [`sdk/`](sdk/) | Official Go + TypeScript client SDKs |
| [`docker/`](docker/) | Production multi-stage Dockerfile and compose |
| [`deployments/`](deployments/) | Runbooks, systemd, Caddy split-deploy config |
| [`performance/`](performance/) | k6 benches, seed tools, capacity methodology |
| [`Makefile`](Makefile) | Dev, prod, and SDK build entry points |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | CI for backend, frontend, and prod binary |
| [`.github/workflows/sdk.yml`](.github/workflows/sdk.yml) | OpenAPI validation, generation drift, SDK tests |

Per-package agent rules: `backend/.cursor/`, `frontend/.cursor/`. Read those when working inside a package.

## Definition of Done

**Single source of truth:** [`.cursor/rules/quality-bar.mdc`](.cursor/rules/quality-bar.mdc).  
Runbook: [`.cursor/skills/quality-gates/SKILL.md`](.cursor/skills/quality-gates/SKILL.md).

## API / SDK

Public contract is [`api/openapi.yaml`](api/openapi.yaml). After public HTTP changes: update that file → `make sdk-generate` → commit `sdk/` outputs. Rule: [`.cursor/rules/api-sdk-contract.mdc`](.cursor/rules/api-sdk-contract.mdc).

## Development

```bash
make bootstrap        # Postgres, Redis, migrations, API (:3000), Admin UI (:5173)
make dev              # alias for bootstrap
make dev-backend      # Go API on :3000
make dev-frontend     # Vite SPA on :5173 (proxies API/OIDC to backend)
```

Env templates: `backend/cmd/server/.env.example`, `frontend/.env.example`.

## Production

```bash
make build-prod       # frontend build → embed → bin/gateforge-iam-server
make docker-build     # hybrid image via docker/Dockerfile
```

See [`deployments/README.md`](deployments/README.md).

## Documentation

| Doc | Purpose |
|-----|---------|
| [`README.md`](README.md) | Monorepo quick start |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Development workflow, PR expectations |
| [`SECURITY.md`](SECURITY.md) | Vulnerability reporting |
| [`backend/AGENTS.md`](backend/AGENTS.md) | Backend layer map, routes, patterns |
| [`frontend/AGENTS.md`](frontend/AGENTS.md) | Frontend routes, auth, API client |
| [`backend/docs/README.md`](backend/docs/README.md) | IAM feature hub |
| [`api/README.md`](api/README.md) | Canonical OpenAPI for SDKs |
| [`sdk/README.md`](sdk/README.md) | Official Go and TypeScript SDKs |
| [`performance/README.md`](performance/README.md) | Performance benches |
