# Run 21 — operator authorization implementation audit

**Date:** 2026-12-07  
**Studio branch:** `upgrade/v8-foundation`  
**Core repository:** `soueilouay-creator/uneXxxx`  
**Inspected core branch/head:** `upgrade/v8-recovery-inspection-20261126` / `f99968df5df4e942c548e9bc5219e18ea791fea4`

## Scope and provenance

Rechecked the canonical Studio repository metadata: default branch `main`; existing V8 draft PR #13 remains open; V8 branch head remains `d00e13795bb70288d89fe9299b108c363620b2cd`. The only V8 branch returned by the branch search is the existing `upgrade/v8-foundation`.

Inspected the separate core repository's current metadata and PR #19. PR #19 is an open draft titled **feat(recovery): add read-only workflow recovery inspection**. Its purpose is not to deliver operator login or administrative authorization. The operator identity service and tests are present on the inspected core branch, but their presence must not be conflated with a completed operator authorization boundary.

## Verified code findings

Inspected:
- `unexpected_runtime/operator_identity.py`
- `tests/test_operator_identity.py`
- `docs/v8/OPERATOR_IDENTITY_AND_AUDIT.md`
- `unexpected_runtime/http_api.py`

The identity service provides credential hashing, scope/expiry/revocation checks, rotation, suspension and transaction-bound audit writes. However:

1. `_actor(connection, actor_operator_id)` accepts `None`; when an ID is supplied it checks only that the operator exists and is active. It does not prove who supplied the ID and does not enforce `operator:manage`.
2. `create_operator`, `issue_credential`, `rotate_credential`, `revoke_credential` and `set_operator_status` accept an optional `actor_operator_id`. Omitting it bypasses even the active-operator check.
3. `authorize(token, required_scope=...)` validates a credential and returns an authorization result, but the administrative methods do not require a capability/context produced by that authorization. A caller-controlled actor ID is therefore audit attribution, not authentication.
4. The HTTP API still authorizes its existing routes using shared bearer tokens. The inspected `http_api.py` does not resolve an authenticated human actor or connect operator-scope authorization to administrative service calls.
5. The core documentation itself labels these methods trusted internal provisioning primitives and says no public bootstrap or human login flow is installed.

**Security conclusion:** do not expose the administrative service methods to HTTP, MCP, Studio UI or agents. This is a privilege-escalation risk if a future route accepts an actor ID from request JSON.

## Required implementation and deterministic acceptance tests

The next core-code increment must:
- Introduce a non-forgeable in-process authenticated-actor capability created only after validating an operator credential and required scope; never accept an actor subject ID from untrusted request payloads as proof.
- Require `operator:manage` for operator creation, credential issue/rotation/revocation and status changes, enforced inside the service boundary.
- Keep first-operator bootstrap separate, private and one-time; it must not be reachable from ordinary HTTP/MCP requests or agent tools.
- Bind the verified actor subject, action, resource, request ID and audit insert to the same transaction; fail closed on audit failure.
- Preserve internal compatibility only where the caller is explicitly trusted and identified; avoid silently treating omitted actor as an authorized administrator.

Minimum negative/positive tests:
- omitted actor rejected for every administrative operation;
- forged actor ID in caller data rejected;
- active operator without `operator:manage` rejected;
- suspended, expired, revoked and invalid credentials rejected;
- valid `operator:manage` capability succeeds and records the verified subject;
- capability cannot be constructed by ordinary callers or reused across a different service/store;
- audit-write failure rolls back the protected operation;
- bootstrap can run only once through the private trusted path;
- existing task/memory rows and migration compatibility remain intact.

## Run outcome

- Created rollback branch `backup/v8-foundation-pre-run21-operator-audit-20261207` at the pre-run Studio V8 head.
- This increment is an evidence-backed security audit and acceptance contract. No core source code was changed because the current task is to establish the safe service boundary; an untested remote edit would risk weakening authorization.
- No Studio application code, user data, PWA/IndexedDB records, database/schema, credentials, provider settings, integrations, hosted configuration or deployment changed.
- No dependencies, infrastructure, provider calls or billable generation credits used. GitHub Actions account-level billing remains unverified.
- No tests or CI were run in this documentation-only audit.

## Remaining blockers

- Core authenticated-actor capability and `operator:manage` enforcement are not implemented.
- Trusted bootstrap and human login/MFA/session policy are not established.
- Existing HTTP shared-token routes and MCP dispatch are not connected to per-person authorization.
- Hosted DNS/TLS/authentication, active authorized PostgreSQL and independent backup/restore remain unverified.
- Provider compatibility, full MCP security, observability/evaluation, sandbox, full regression and release/rollback gates remain open.

**Next:** implement the service-boundary authorization capability and negative tests in a dedicated core feature branch; keep Studio integration blocked until exact-head tests pass.
