Run the frontend quality gates and analyze results.

## Steps
1. Diff check: confirm new/changed logic has automated tests when a runner exists; else require a short manual checklist
2. `make lint`
3. `make build` (TypeScript + Vite production build)
4. Or combined: `make check`
5. Security: spot-check touched paths against `security-practices.mdc`
6. Performance: flag duplicate fetches / unstable query keys in the diff
7. For each failure: root cause + suggested fix
8. If auth-related changes: list manual browser test steps
9. Report via repo-root `.cursor/skills/quality-gates/SKILL.md` format
