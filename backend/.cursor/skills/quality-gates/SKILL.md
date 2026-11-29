---
name: quality-gates
description: >-
  Backend lint, tests, coverage ≥ 90%, security, and performance gates before
  claiming done. Use when finishing backend work, before PRs, or when make lint /
  make tests / Definition of Done is mentioned.
---

# Backend quality gates

Follow the monorepo runbook: [../../../.cursor/skills/quality-gates/SKILL.md](../../../.cursor/skills/quality-gates/SKILL.md)  
DoD SoT: [../../../.cursor/rules/quality-bar.mdc](../../../.cursor/rules/quality-bar.mdc)

```bash
make lint && make tests
go test -race -cover ./internal/<pkg>
```
