---
name: quality-gates
description: >-
  Frontend lint, build, security, and performance gates before claiming done.
  Use when finishing frontend work, before PRs, or when make check / Definition
  of Done is mentioned. No unit-test runner yet — manual auth checklist required.
---

# Frontend quality gates

Follow the monorepo runbook: [../../../.cursor/skills/quality-gates/SKILL.md](../../../.cursor/skills/quality-gates/SKILL.md)  
DoD SoT: [../../../.cursor/rules/quality-bar.mdc](../../../.cursor/rules/quality-bar.mdc)

```bash
make check
```

Auth/OIDC/MFA: short manual browser checklist with backend on `:3000`.
