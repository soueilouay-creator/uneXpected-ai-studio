# Run 19 — operator authorization remediation specification

**Date:** 2026-12-05  
**Repositories inspected:** `uneXpected-ai-studio` (`upgrade/v8-foundation`) and `uneXxxx` (`upgrade/v8-recovery-inspection-20261126`)  
**Scope:** read-only source audit and additive integration specification. No runtime code or data changed.

## Verified source facts

The inspected `unexpected_runtime/operator_identity.py` exposes the following administrative methods:

- `create_operator(..., actor_operator_id=None)`
- `issue_credential(..., actor_operator_id=None)`
- `rotate_credential(..., actor_operator_id=None)`
- `revoke_credential(..., actor_operator_id=None)`
- `set_operator_status(..., actor_operator_id=None)`

When an actor ID is supplied, `_actor()` verifies only that the operator row exists and is active. It does not verify a credential, scope, role, approval, or authenticated request context. When the actor ID is omitted, that check is skipped. The actor ID is therefore audit attribution, not proof of authorization.

The existing `authorize()` method verifies a presented `uxop_` credential, expiry, revocation, operator status and a required scope, and records the decision transactionally. Existing tests cover credential hashing, scope denial, expiry, rotation, revocation, suspension, audit failure and legacy SQLite task/memory preservation. Those tests do not prove that the administrative methods require a verified `operator:manage` actor.

## Required remediation before any HTTP/MCP exposure

1. Introduce an immutable authenticated-actor context produced only by successful credential authorization. It must carry operator ID, credential ID, granted scopes, request ID and authentication time; callers must not be able to construct a trusted context from an arbitrary operator ID.
2. Require `operator:manage` for operator creation, credential issue/rotation/revocation and status changes. Enforce the scope at the service boundary, not only in HTTP or MCP wrappers.
3. Separate first-operator bootstrap into a private, explicitly invoked deployment/bootstrap path. It must not be reachable through ordinary HTTP routes, MCP tools, user input or model-generated tool calls. Bootstrap should be disabled after initialization and produce a durable audit event.
4. Bind the authenticated actor context and mutation to the same transaction. Do not accept a caller-supplied actor ID as a substitute for context.
5. Fail closed if the credential check, approval check (where required), or audit write fails. Do not return raw credentials except once at issuance/rotation, and never include them in logs or audit rows.
6. Preserve the existing shared Studio bearer-token path during a separately reviewed compatibility period. Do not silently treat the shared token as a per-person operator identity.
7. Expose only narrowly scoped read and management operations. No generic operator database query, unrestricted credential listing, token retrieval, or bootstrap MCP tool.

## Required deterministic regression tests

- Active operator with only `workflow:inspect` cannot create an operator, issue/rotate/revoke credentials, or change operator status.
- Active operator with `operator:manage` can perform only the explicitly permitted management operation.
- Suspended, expired, revoked, malformed and unknown credentials cannot obtain an authenticated-actor context.
- A forged operator ID or caller-constructed context cannot authorize a management mutation.
- A model/tool call cannot invoke bootstrap, even when it claims that a human approved it.
- Bootstrap succeeds only through the private one-time path; a second invocation is rejected and audited.
- Audit persistence failure rolls back the administrative mutation and returns no success.
- Concurrent credential rotation has one winner; the losing request cannot create a second valid credential.
- Legacy SQLite task and memory rows remain readable; existing shared-token HTTP behavior remains unchanged.
- HTTP and MCP adapters reject missing identity, missing scope, invalid approval and replayed idempotency keys before side effects.

## Safe implementation order

1. Add the actor-context and authorization primitives with unit tests on a dedicated core feature branch.
2. Keep existing methods private/internal until their signatures and all call sites are migrated.
3. Run SQLite tests and ephemeral PostgreSQL parity tests; inspect additive migration behavior before considering any hosted database.
4. Add read-only HTTP identity introspection only after authentication tests pass.
5. Add management HTTP/MCP operations only after scope, approval, audit and replay tests pass.
6. Connect Studio using a server-to-server credential held only in its existing secret manager/environment; never expose it to browser JavaScript.

## Status

**Finding confirmed from source.** This document is a remediation contract, not an implementation or test pass. No provider calls, hosted database writes, schema migrations, secret access, deployments or package installations were performed. The production identity integration remains blocked.
