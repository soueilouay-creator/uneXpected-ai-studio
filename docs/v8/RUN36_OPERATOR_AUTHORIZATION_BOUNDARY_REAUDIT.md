# Run 36 — 2026-12-23 — operator authorization boundary re-audit

## Scope and evidence

- Studio repository default branch: `main`; V8 branch: `upgrade/v8-foundation`.
- Studio compare: `main...upgrade/v8-foundation` is **148 commits ahead / 0 behind** at inspection. The branch contains prior preservation fixtures, architecture records and run logs. Existing PR #13 is documented as draft; no merge/deploy was performed in this run.
- Re-read the current core feature-branch files:
  - [operator_identity.py](https://github.com/soueilouay-creator/uneXxxx/blob/upgrade/v8-recovery-inspection-20261126/unexpected_runtime/operator_identity.py)
  - [test_operator_identity.py](https://github.com/soueilouay-creator/uneXxxx/blob/upgrade/v8-recovery-inspection-20261126/tests/test_operator_identity.py)

## Finding — still a release-blocking security defect

The core service still permits privileged lifecycle calls without an authenticated actor:

- `_actor(connection, actor_operator_id)` returns successfully when the actor ID is omitted.
- When supplied, the ID is accepted based only on the operator's active status.
- `create_operator`, `issue_credential`, `rotate_credential`, `revoke_credential` and `set_operator_status` accept optional caller-supplied actor IDs.
- The separately implemented bearer-token `authorize()` method validates credential scope, but its result is not bound to a non-forgeable actor capability enforced inside those lifecycle methods.
- Existing tests cover credential hashing, scope, expiry, revocation, suspension, concurrency, audit failure and additive legacy-row preservation. They do not prove denial of omitted, forged or under-scoped actors at each privileged lifecycle boundary.

**Decision:** do not expose operator lifecycle management through Studio HTTP, MCP, UI or worker routes. No operator provisioning or credential-management call is safe to integrate yet.

## Verification limits

This was a source/test inspection through the GitHub connector. No local checkout or executable test environment was exposed, so no tests are claimed as run. The PostgreSQL DSN-backed tests are conditional and cannot be treated as passing without an actual authorized database run.

## Preservation and cost

- Documentation-only addition to the existing V8 feature branch; no existing source, test, schema, database, PWA/IndexedDB, memory, settings, backup, secret, TAAFT allowlist, hosted setting or deployment was changed.
- No files deleted, no dependencies or infrastructure added, no provider calls, no paid API credits or production actions.
- Direct new spend: $0. GitHub Actions account-level billing remains unverified.

## Remaining blockers

- Non-forgeable authenticated actor context, mandatory `operator:manage`, and trusted bootstrap.
- Negative tests for omitted, forged, revoked and under-scoped actor context at every lifecycle operation.
- SQLite/PostgreSQL parity and verified PostgreSQL migration/restore evidence.
- Hosted endpoint TLS/auth, authorized provider compatibility, MCP security, observability/evaluation, sandbox, complete regression/license/security audit and rollback/release candidate.

## Next increment

Implement the actor capability in the owning core repository, require it in every privileged lifecycle method, and add denial tests before reconsidering Studio integration. Keep Studio PR #13 draft and do not deploy.
