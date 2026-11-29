## Description

Please include a summary of the change and which issue is fixed.

## Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Areas touched

- [ ] `backend/` (Go API, OIDC, migrations)
- [ ] `frontend/` (React SPA)
- [ ] `api/` (canonical OpenAPI for SDKs)
- [ ] `sdk/` (Go / TypeScript clients)
- [ ] Root tooling (Makefile, Docker, CI, deployments)

## How Has This Been Tested?

Describe the tests that you ran to verify your changes. Include commands and relevant details.

## Checklist

Follow DoD: [`.cursor/rules/quality-bar.mdc`](../.cursor/rules/quality-bar.mdc).

- [ ] Backend: `make -C backend lint && make -C backend tests` (if `backend/` changed; ≥ 90% on changed packages)
- [ ] Frontend: `make -C frontend check` (if `frontend/` changed); manual auth/OIDC/MFA checklist if those paths changed
- [ ] Security practices followed; no secrets / `.env` / private keys in the diff
- [ ] `api/openapi.yaml` + `make sdk-generate` when the public API changed
- [ ] Prod binary / `make security-fs` when embed/Docker/deploy changed
- [ ] Docs updated for behavior changes

