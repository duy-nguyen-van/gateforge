Implement the described feature end-to-end.

Principles: **YAGNI, KISS, DRY** — minimal code, match existing patterns.

## Workflow

### Step 1: Understand
- Clarify requirements; note auth/session/OIDC impact

### Step 2: Scout
- Read `AGENTS.md` layer table and `.cursor/rules/go-layering.mdc`
- Find similar handlers, services, repos in the same domain

### Step 3: Plan
- Files to touch: FX wiring (`main.go`), `router.go` (pick root vs `/api/v1`), handler, service, repo, DTO, constants
- CSRF skip list if new browser/cookie paths
- Migrations and swag (`/api/v1` only) if needed

### Step 4: Implement
- Handler → service → repo flow; match `golang-patterns.mdc` (Echo/FX/GORM/Zap)
- Wire in `cmd/server/main.go` and `cmd/server/routes/router.go`
- Context7 for unfamiliar library APIs; avoid N+1 / unbounded goroutines
- `go build ./...` after significant changes

### Step 5: Test + gates
- Add/update colocated `*_test.go` covering new/changed behavior (success + errors)
- Run scoped `go test -race -cover ./internal/<pkg>` then `make tests` and `make lint`
- Changed packages ≥ 90% coverage; walk `security-practices.mdc` on touched paths
- Follow `.cursor/skills/quality-gates/SKILL.md` (repo root) for the gate report
- Do not proceed if lint, tests, security, coverage, or performance gates fail

### Step 6: HTTP / Schema
- swag annotations + `make swagger-load` for `/api/v1` API changes
- Manual flow docs for root OIDC routes ([docs/features/](../../docs/features/), [docs/testing/](../../docs/testing/))
- Atlas SQL + `make migrate-hash` if schema changed

### Step 7: Self-Review
- `.cursor/rules/code-review.mdc` + DoD SoT `.cursor/rules/quality-bar.mdc`
- Suggest commit message; do not commit unless asked

## Rules
- Update existing files; no duplicate "enhanced" modules
- Never ignore failing quality-bar gates or ship new code without covering tests
