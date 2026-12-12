# Core operator identity integration contract

**Date:** 2026-12-03  
**Studio branch:** `upgrade/v8-foundation`  
**Core implementation inspected:** `soueilouay-creator/uneXxxx`, branch `upgrade/v8-recovery-inspection-20261126`

## Verified ownership and provenance

The per-person operator identity foundation exists in the separate Python core repository, not in this Node/PWA Studio repository.

Inspected core paths:

- `unexpected_runtime/operator_identity.py`
- `migrations/009_operator_identity_access_audit.sql`
- `tests/test_operator_identity.py`
- `docs/v8/OPERATOR_IDENTITY_AND_AUDIT.md`

The core implementation hashes high-entropy credentials, enforces scopes and expiry, supports rotation/revocation and operator suspension, and writes authorization outcomes in the same transaction as append-only access audit records. Its documentation explicitly limits the current work to trusted internal provisioning primitives.

## CI evidence

GitHub Actions run [46799817267](https://github.com/soueilouay-creator/uneXxxx/actions/runs/46799817267), associated with the inspected core implementation commit `f99968df5df4e942c548e9bc5219e18ea791fea4`, completed with conclusion `success`.

The core documentation says PostgreSQL 16 full-suite and PostgreSQL 17 release-proof jobs exercise the parity tests. The exact test totals from the prior conversation are not treated as independently verified by this Studio audit; consult the workflow job records for authoritative counts.

## Safe integration boundary

The Studio must remain a client of the core control plane, not a second owner of operator identities or credentials.

1. Keep current Studio shared-token behavior unchanged until a separately reviewed cutover.
2. Do not copy credential hashes, raw credentials, or operator tables into the Studio repository or browser.
3. Do not expose core issue/rotate/revoke/create-operator methods through public HTTP or MCP routes.
4. Require a trusted bootstrap authority and explicit `operator:manage` authorization before any provisioning capability is reachable.
5. Authenticate Studio-to-core requests using a server-side service identity with the minimum required scope. Never place service credentials in PWA code, IndexedDB, exports, prompts, logs or client-visible responses.
6. Bind every delegated request to a request ID and authenticated operator subject; preserve the core's audit transaction boundary.
7. Fail closed if the core cannot persist an authorization audit event. Do not silently fall back to the shared bearer token for privileged operations.
8. Add a versioned integration route and contract tests before changing existing endpoints. Prove that legacy clients still work and unauthorized clients cannot invoke privileged methods.
9. Before hosted integration, verify the live core endpoint's DNS, TLS, authentication, database availability, backup/restore and credential revocation path.

## Current decision

**Accept the core implementation as an internal capability foundation; reject direct Studio exposure for now.** No dependency, endpoint, credential, database migration, provider call, deployment or production setting was changed in this increment.

## Open gates

- Trusted operator bootstrap and management authorization.
- Human identity/MFA/session design, if interactive human login is required.
- Authenticated Studio-to-core service identity and scoped client adapter.
- Live hosted endpoint and PostgreSQL recovery verification.
- End-to-end security tests covering prompt/tool injection, privilege boundaries, revocation propagation and audit failure.
- Backwards-compatible Studio route/UI integration and preservation tests.
