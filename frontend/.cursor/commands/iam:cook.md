Implement the described feature end-to-end.

Principles: **YAGNI, KISS, DRY** — minimal code, match existing patterns.

## Workflow

### Step 1: Understand
- Clarify requirements; note auth/OIDC/MFA impact

### Step 2: Scout
- Read `AGENTS.md` layer table and `.cursor/rules/frontend-layering.mdc`
- Find similar features in `src/features/`

### Step 3: Plan
- Pattern A (auth) or B (page): routes, pages, features, `api/client.ts`, `api/types.ts`, auth if needed
- Guards for new protected routes; `console-nav.ts` for new admin pages
- Env vars if needed

### Step 4: Implement
- Auth: feature + `AuthLayout` in routes (no page file unless needed)
- Console/settings: page composes features; admin hooks in `features/admin/`
- API client + types for new endpoints; match `react-patterns.mdc`
- Context7 for unfamiliar library APIs; stable query keys, no duplicate fetches
- `make build` after significant changes

### Step 5: Test + gates
- Add/update automated tests for new/changed logic when a runner exists
- `make lint` and `make build` (or `make check`) — both must pass
- Manual browser checklist for auth/OIDC/MFA flows; walk `security-practices.mdc`
- Follow `.cursor/skills/quality-gates/SKILL.md` (repo root) for the gate report
- Do not proceed if lint, build, security, or coverage gates fail

### Step 6: Docs
- Update README / `.env.example` if routes or env changed
- Note backend env alignment if OIDC/WebAuthn affected

### Step 7: Self-Review
- `.cursor/rules/code-review.mdc` + DoD SoT `.cursor/rules/quality-bar.mdc`
- Suggest commit message; do not commit unless asked

## Rules
- Update existing files; no duplicate "enhanced" modules
- Never ignore failing quality-bar gates; manual auth checklist required until a test runner exists
