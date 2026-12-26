# Run 18 — operator authorization boundary review

**Date:** 2026-12-04  
**Studio head before this increment:** `16478fda7e9322c04d330e32d79d521a90e65894`  
**Core branch inspected:** `soueilouay-creator/uneXxxx:upgrade/v8-recovery-inspection-20261126`

## Finding

The Python core operator identity service is a credential and audit persistence primitive, not yet an authorization authority for operator administration.

The inspected `OperatorIdentityService` implementation has an `_actor()` helper that, when an `actor_operator_id` is supplied, checks only that the referenced operator exists and is active. The helper does not verify that the actor holds an `operator:manage` scope or any other administrative permission. Several provisioning methods accept `actor_operator_id=None`, which is appropriate only for trusted bootstrap code that is not reachable from an untrusted request.

The core's own `OPERATOR_IDENTITY_AND_AUDIT.md` explicitly documents this limitation: `actor_operator_id` is audit attribution, not proof of an `operator:manage` permission. This review treats that as an intentional boundary, not as a completed security control.

## Transport boundary

The inspected `unexpected_runtime/http_api.py` currently authenticates runtime requests using configured shared bearer tokens (`UNEXPECTED_RUNTIME_API_TOKEN` and optional `UNEXPECTED_RUNTIME_READONLY_API_TOKEN`). Its `authorize()` / `authorize_readonly()` helpers do not resolve a per-person operator identity.

The HTTP `/mcp` POST handler calls the existing shared-token authorization path before dispatch. The separate `unexpected_runtime/mcp_gateway.py` applies agent/capability permission policy to tool execution, but this is not the same as authenticated human operator identity and does not establish operator-management authority.

No evidence was found in these inspected files that the operator identity service is wired into HTTP or MCP authentication. Do not infer that it is.

## Security consequence

Exposing `create_operator`, credential issue/rotation/revoke, or operator status changes through HTTP/MCP before a trusted bootstrap and explicit management-scope check would create an administrative privilege-escalation path. A caller-supplied operator ID must never be accepted as identity proof.

## Required controls before integration

1. Keep provisioning methods internal; no public route or MCP tool may call them yet.
2. Introduce an authenticated actor context produced only by a verified credential lookup, not by request JSON or headers containing a claimed operator ID.
3. Require an explicit `operator:manage` permission for provisioning, rotation, revocation and suspension.
4. Define a one-time, out-of-band bootstrap path with a disabled-by-default state and no default operator/password.
5. Bind every operation to a server-generated request ID and authenticated actor subject; preserve the existing same-transaction audit guarantee.
6. Fail closed when identity lookup or audit persistence is unavailable.
7. Add tests for missing actor, forged actor ID, active-but-unprivileged actor, suspended actor, revoked/expired credential, missing scope, bootstrap replay, concurrent provisioning and audit-write failure.
8. Add HTTP and MCP contract tests proving legacy shared-token clients retain existing behavior while untrusted callers cannot reach privileged methods.
9. Do not deploy or enable this integration until live endpoint DNS/TLS/authentication and PostgreSQL backup/restore are independently verified.

## Verification performed

- Inspected `unexpected_runtime/operator_identity.py`, including actor validation and operator creation entry points.
- Inspected `unexpected_runtime/http_api.py` shared-token authorization and `/mcp` dispatch path.
- Inspected `unexpected_runtime/mcp_gateway.py` permission/capability boundary.
- Inspected core `docs/v8/OPERATOR_IDENTITY_AND_AUDIT.md` and `docs/v8/READ_ONLY_OPERATOR_SCOPE.md`.
- Confirmed the core's read-only recovery token is a service credential, not a named human identity.
- No application code, credentials, database, hosted configuration, user data, UI, IndexedDB, deployment or provider API was changed.
- No new tests were run in this documentation/investigation increment. No security control is marked implemented by this report.

## Decision

**Keep operator provisioning blocked from public surfaces.** The next implementation increment must add and test an authenticated actor context plus explicit management-scope enforcement in the core repository before Studio integration is considered.
