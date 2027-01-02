# Run 42 — privileged entry-point boundary map

Date: 2026-12-29
Repository: `soueilouay-creator/uneXxxx`
Inspected branch: `upgrade/v8-recovery-inspection-20261126`
Core PR: [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19)

## Scope

Read-only security inspection of the current core PR branch. No runtime code, tests, schema, data, credentials, deployments or production settings were changed.

## Evidence from the inspected branch

### 1. Operator identity is not yet an authorization boundary

In `unexpected_runtime/operator_identity.py`:

- `OperatorIdentityService._actor(connection, actor_operator_id)` accepts `None` and returns without establishing an authenticated actor.
- When an ID is supplied, it checks only that the named operator exists and is active.
- The administrative methods accept `actor_operator_id` as an optional keyword argument. This value is therefore caller-asserted unless a trusted boundary is added above the service.
- The credential `authorize()` path validates an operator credential and its requested scope, but the inspected administrative methods do not require a verified `operator:manage` authorization context.

The service's credential hashing, expiry, revocation, suspension checks and append-only audit behavior are useful foundations. They do not prove that the actor performing an administrative mutation is authenticated and authorized.

### 2. HTTP lifecycle and approval inputs

In `unexpected_runtime/http_api.py`:

- `create_server()` establishes a shared runtime bearer-token gate. This is service-level authentication, not a per-human operator identity context.
- The POST route allowlist includes `/v1/lifecycle` and `/v1/approval-intents`.
- Lifecycle request parsing accepts structured stage-approval fields including caller-supplied `approver`, `approved_permissions`, `rationale` and `action_digest`, then constructs `ApprovalContext` from those values.
- The inspected handler does not resolve a human actor from a trusted session or require `operator:manage` for these lifecycle requests.
- `GET /v1/operator/workflows/{id}/recovery-inspection` is separately token-gated and calls a read-only inspection helper. It is not a reconciliation authorization path.
- `GET /v1/status` reports privileged actions disabled and approval authority/replay protection unverified.

### 3. MCP boundary

In `unexpected_runtime/mcp_server.py`:

- The HTTP adapter authenticates MCP POST requests with the same shared runtime bearer token before dispatch.
- The exposed MCP tools include task submission and draft-only sales workflow execution.
- Remote task invocation rejects roles carrying permissions in the `PRIVILEGED` set and requires a configured, verified live provider.
- No operator-management or reconciliation tool is exposed in the inspected module.
- These controls reduce remote tool capability, but do not create per-person actor identity or `operator:manage` enforcement for HTTP lifecycle/approval inputs.

## Security decision

Keep remote operator provisioning, credential administration, privileged reconciliation and any write-capable recovery operation unavailable.

Do not treat a shared service bearer token, a request-body `approver` string, or an optional `actor_operator_id` as proof of a human operator identity.

## Required remediation before enabling privileged actions

1. Establish a trusted authentication context at the service boundary. Never derive actor identity from request JSON, query parameters, MCP arguments or model output.
2. Require a verified `operator:manage` capability for each remote operator create, issue, rotate, revoke, suspend and status operation.
3. Keep first-operator bootstrap private, one-time, deployment-controlled and unavailable through public HTTP/MCP.
4. Bind actor, target, action, request/idempotency ID, approval evidence and outcome to an append-only audit event in the same transaction as the mutation.
5. Fail closed on missing/forged/revoked/suspended/expired/under-scoped identity, authorization failure or audit persistence failure.
6. Replace caller-asserted approval identity with an approval verifier that authenticates the approver and binds approval to the exact action digest and permitted scopes.
7. Add negative tests at every actual HTTP/MCP lifecycle entry point, not only unit tests of the identity service.

Required test cases include missing actor context, forged body actor, shared-token-only access, wrong/missing scope, revoked and expired credentials, suspended operator, approval forgery/replay, audit failure rollback, bootstrap race, and preservation of legacy tasks/memories/workflows. Use disposable SQLite/PostgreSQL fixtures only.

## Current verification boundary

The latest previously recorded core PR CI run is [51712930129](https://github.com/soueilouay-creator/uneXxxx/actions/runs/51712930129), which completed successfully on commit `f4232730a90c2a32268e417a650314768c975ad4`. That prior test result does not prove the missing trusted HTTP/MCP actor boundary described above. No new core CI run or test execution was performed in this inspection.

The Studio integration PR #13 remains draft and unmerged. Its existing PWA, source archive, IndexedDB stores, TAAFT behavior and current user data were not changed in this run.

## Cost and side effects

- New dependencies/infrastructure: none.
- Provider calls or paid generation: none.
- Direct incremental spend: $0; GitHub Actions account-level billing remains unverified.
- Production, DNS, hosted database, secrets, deployments and user data: untouched.
- Files deleted: none.

## Next increment

Implement trusted actor resolution and `operator:manage` enforcement in the owning core service and actual privileged entry points, then add deterministic negative tests and verify exact-head CI before any Studio integration.
