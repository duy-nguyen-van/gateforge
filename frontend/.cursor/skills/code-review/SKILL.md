---
name: code-review
description: >-
  Review frontend code for correctness, security, tests, and stack idioms.
  Use before PRs, after features, for security audits, or when claiming done.
---

# Code review (frontend)

Follow **`.cursor/rules/code-review.mdc`** (priority checklist + IAM checks).  
DoD gates: repo-root **`.cursor/rules/quality-bar.mdc`**.

## Output
- File + issue + why + fix
- Critical / High / Medium / Low
- **Block** if lint/build fail, new behavior lacks coverage (manual OK until a test runner exists), security gaps, or unjustified new deps
