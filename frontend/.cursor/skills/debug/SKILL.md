---
name: debug
description: >-
  Debug systematically with root cause analysis before fixes. Use for bugs,
  build failures, unexpected behavior, or auth/OIDC/MFA issues.
---

# Debugging (frontend)

**Root cause before fixes.** Follow **`.cursor/rules/debugging-guide.mdc`**.

1. Reproduce (Network + Application tabs; note route)
2. Evidence: console, cookies/storage, Vite proxy, backend docs
3. Minimal fix at the right layer (auth/api/feature/route)
4. Verify: `make check` + manual auth flow if IAM-related

Never guess; check Vite proxy before blaming the backend.
