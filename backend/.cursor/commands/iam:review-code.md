Review recent code changes systematically for backend.

## Steps
1. Identify changed files (`git diff` or `git diff --cached`)
2. Per file, check priority list in `.cursor/rules/code-review.mdc`:
   - Correctness, security (OIDC/session/MFA), errors, concurrency, performance, stack idioms, tests, OpenAPI
3. Scout IAM edge cases: token expiry, CSRF on `/oidc/login`, session/`iam_session` cookie, MFA replay
4. Verify route namespace: root OIDC vs `/api/v1`; Echo/FX/GORM idioms; no unjustified new deps
5. Confirm lint/tests/coverage gates would pass (or note failures)
6. Report Critical / High / Medium / Low with fix suggestions
7. Flag missing `make swagger-load` (`/api/v1`) or manual OIDC doc updates (root routes)
