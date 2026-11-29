---
name: code-review
description: >-
  Review backend code for correctness, security, tests, and stack idioms.
  Use before PRs, after features, for security audits, or when claiming done.
---

# Code review (backend)

Follow **`.cursor/rules/code-review.mdc`** (priority checklist + IAM checks).  
DoD gates: repo-root **`.cursor/rules/quality-bar.mdc`**.

## Output
- File + issue + why + fix
- Critical / High / Medium / Low
- **Block** if lint/tests fail, new behavior lacks tests, security gaps, or unjustified new deps
