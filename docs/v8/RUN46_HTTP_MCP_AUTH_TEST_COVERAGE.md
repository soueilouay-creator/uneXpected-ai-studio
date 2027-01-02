# Run 46 — 2027-01-02 — HTTP/MCP operator authorization test-coverage audit

## Scope

Bounded source and CI audit of the separate Python core PR #19 and the Studio integration branch. No runtime behavior was changed.

## Live repository state

- Studio repository: `soueilouay-creator/uneXpected-ai-studio`; default branch `main`.
- Studio PR #13: open, draft, unmerged; head `6478fad9dc4c6fa950beb9f18bb3817a6717aa3e`.
- Core repository: `soueilouay-creator/uneXxxx`; default branch `main`.
- Core PR #19: open, draft, unmerged; head `f4232730a90c2a32268e417a650314768c975ad4`.
- Core PR #19 is specifically a read-only recovery-inspection increment; its description says privileged actions remain disabled and the helper is not wired to HTTP, UI, scheduler or worker.

## Source evidence

At the exact core PR head:

- `unexpected_runtime/operator_identity.py` contains per-person credential issuance, hashed token storage, expiry, revocation, suspension, scope checks and append-only access-attempt auditing. Its service methods accept optional `actor_operator_id`; this optional value is not a trusted HTTP principal.
- `unexpected_runtime/http_api.py` authenticates requests using shared runtime/read-only bearer tokens. The read-only recovery-inspection route is separately gated by `authorize_readonly()`. The inspected health response reports privileged actions as fail-closed.
- `unexpected_runtime/mcp_server.py` reports privileged actions as disabled and refuses remote invocation of roles whose permissions intersect the privileged set. Remote task submission still uses the shared MCP service boundary; it does not establish a named human operator principal.

## Existing test coverage

The CI workflow `.github/workflows/ci.yml` runs `tests.test_operator_identity` in the PostgreSQL 17 release proof and the PostgreSQL 16 runtime test job.

The inspected operator-identity tests cover:
- token hashing and scoped allow/deny decisions;
- invalid credential, expiry, revocation and operator suspension;
- credential rotation;
- concurrent authorization audit records;
- audit persistence failure rollback;
- additive SQLite schema preservation.

This is meaningful service-level coverage, but it is not evidence of trusted identity propagation through the HTTP or MCP transport.

## Missing transport-level security evidence

Before enabling any privileged remote operation, add deterministic tests proving:

1. No identity header, malformed identity, or caller-supplied actor ID cannot create a principal.
2. Only an identity produced by a verified authentication adapter can become the request principal.
3. Credential expiry, revocation and operator suspension are rechecked at the privileged boundary.
4. Missing `operator:manage` is denied before any mutation.
5. An approval label or approver string in request JSON cannot authorize a protected operation.
6. A verified approval is bound to the exact action, resource, actor and idempotency key.
7. Audit persistence failure prevents the protected mutation.
8. HTTP and MCP use the same principal/scope policy, while the existing service-token and read-only compatibility paths remain intact.
9. Existing health, read-only recovery inspection and non-privileged task behavior remain backward compatible.

## Safe implementation sequence

- Add a small internal trusted-principal value object and verifier adapter; do not accept arbitrary request fields as trusted context.
- Keep the current service-token path for existing non-privileged and read-only operations.
- Fail closed for privileged operations when no verified principal is present.
- Add transport-level tests using synthetic credentials and temporary SQLite/PostgreSQL fixtures only.
- Do not add public provisioning routes or enable reconciliation writes in this increment.
- Run the exact-head core CI after source changes. The current core head has only the older successful workflow run `51712930129` (2026-12-25); this run found no newer core run for the exact head.

## Preservation and cost

- No core source or tests changed.
- No Studio application source or tests changed.
- No database, migration, user data, IndexedDB, memories, settings, backups, secrets, deployment, or provider configuration changed.
- No files deleted; no dependencies or infrastructure added.
- No provider/API requests or billable generation used.
- Direct incremental spend: $0. GitHub Actions account-level billing remains unverified.

## Result

**Status: investigation complete; implementation blocked pending a safe transport-level adapter and test harness.** Do not treat existing operator service tests as proof of HTTP/MCP human authentication. Keep PR #13 and PR #19 draft and do not deploy.

## Next increment

Implement the trusted-principal adapter and fail-closed `operator:manage` enforcement in the core feature branch, add HTTP/MCP negative tests, then run fresh exact-head CI.
