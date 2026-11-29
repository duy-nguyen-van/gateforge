---
name: quality-gates
description: >-
  Runs and verifies lint, tests, security, coverage, stack idioms, and
  performance gates before claiming work done. Use when finishing a feature or
  fix, before a PR, or when Definition of Done / quality bar / make lint /
  make tests is mentioned.
---

# Quality gates

Gates are defined in **`.cursor/rules/quality-bar.mdc`** (SoT). This skill is the runbook.

## Backend

1. Diff → covering `*_test.go` must exist
2. `make -C backend lint`
3. `go test -race -cover ./internal/<pkg>` (changed packages ≥ 90%)
4. `make -C backend tests`
5. Walk `backend/.cursor/rules/security-practices.mdc` on auth/OIDC/session/MFA paths
6. `/api/v1` → `make -C backend swagger-load`; public SDK → `api/openapi.yaml` + `make sdk-generate`
7. Deploy/Docker/security-sensitive → `make security-fs`

Tests skill: `backend/.cursor/skills/clean-architecture-testing/SKILL.md`

## Frontend

1. **No unit-test runner yet** — require short manual checklist for auth/OIDC/MFA when those paths change
2. `make -C frontend check` (lint + build)
3. Walk `frontend/.cursor/rules/security-practices.mdc`

## Both

- Stack-first + hot-path performance per quality-bar
- Context7 before inventing library APIs

## Report

```
## Gate Results
- Lint: pass/fail
- Tests/build: pass/fail (+ backend coverage %)
- Security / idioms / performance: pass/gaps
- Contracts (swagger/SDK): n/a / done / missing
- Missing coverage / recommended fixes
```

Never mark done with failing gates or security gaps.
