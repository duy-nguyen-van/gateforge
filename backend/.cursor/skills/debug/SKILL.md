---
name: debug
description: >-
  Debug systematically with root cause analysis before fixes. Use for bugs,
  test failures, unexpected behavior, performance issues, log analysis, CI/CD
  failures, or database diagnostics.
---

# Debugging (backend)

**Root cause before fixes.** Follow **`.cursor/rules/debugging-guide.mdc`**.

1. Reproduce (correct path: root OIDC vs `/api/v1`)
2. Evidence: logs, `go test -race`, DB/Redis, flow docs
3. Minimal fix at the right layer + regression test
4. Verify: `make tests` (quality-bar gates)

Never guess; never ship a fix without a covering test when behavior changed.
