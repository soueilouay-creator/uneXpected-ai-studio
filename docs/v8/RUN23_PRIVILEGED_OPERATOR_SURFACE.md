# Run 23 — privileged operator service surface inventory

**Date:** 2026-12-09  
**Studio branch:** `upgrade/v8-foundation`  
**Core repository/branch inspected:** `soueilouay-creator/uneXxxx` / `upgrade/v8-recovery-inspection-20261126`  
**Core PR:** [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19), open draft

## Repository and branch checkpoint

- Studio default branch: `main`.
- Studio V8 head before this run: `164de1946a39b0bbb861bbba649ecf78fa7e85f5`.
- Studio compare: 125 commits ahead / 0 behind; 35 file entries in compare response; no file entries with status `removed`.
- Studio PR #13 remains open, draft, unmerged.
- Created rollback branch `backup/v8-foundation-pre-run23-auth-surface-20261209` at the exact pre-run head before editing the run log.

## Core service surface inspected

The core `OperatorIdentityService` exposes five privileged lifecycle methods:

| Method | Actor argument | Calls active-operator guard | Enforces `operator:manage` | Writes audit |
|---|---:|---:|---:|---:|
| `create_operator` | yes | yes | no | yes |
| `issue_credential` | yes | yes | no | yes |
| `rotate_credential` | yes | yes | no | yes |
| `revoke_credential` | yes | yes | no | yes |
| `set_operator_status` | yes | yes | no | yes |

The shared guard `_actor(connection, actor_operator_id)` returns without error when the actor is omitted. When supplied, it checks only that the referenced operator exists and is active. It does not validate possession of a credential, verify an authenticated request context, or enforce `operator:manage`.

The methods do append audit rows, but actor attribution is therefore not authentication. An audit row containing a caller-supplied operator ID cannot establish who actually authorized the operation.

## HTTP integration boundary

The inspected `unexpected_runtime/http_api.py` contains no reference to `OperatorIdentityService`, `actor_operator_id`, or its lifecycle methods. The service is not wired to HTTP routes in this branch. This is a useful containment boundary: do not expose it by simply adding an operator-ID request field.

## Remediation contract and safe sequence

1. Keep the existing internal bootstrap path private and explicitly separate from request-facing service methods.
2. Introduce an authenticated actor context derived only after validating a credential/session; never derive identity from an untrusted JSON field.
3. Bind that context to the same service/store instance and transaction that performs the operation.
4. Require `operator:manage` for all five lifecycle operations; do not accept a bare actor ID as authorization.
5. Audit the verified subject, credential/session identifier, action, resource, request ID, outcome and required scope in the same transaction.
6. Add negative tests for omitted context, forged actor ID, wrong service/store context, expired/revoked/suspended credential and missing scope; add positive tests for a valid capability.
7. Prove audit failure rolls back each protected mutation. Run SQLite focused tests and PostgreSQL parity tests before any HTTP/MCP wiring.
8. Keep old HTTP contracts and current shared bearer behavior unchanged until a separately reviewed versioned authentication cutover is ready.

## Evidence limits

- This is a read-only source/API-surface inventory plus additive Studio documentation.
- No core code, tests, schema or database were modified.
- No Studio application code, PWA, IndexedDB, user data, memory, settings, TAAFT allowlist, credentials, hosted configuration or deployment changed.
- No tests/CI were run by this documentation-only increment. No CI success is inferred from the absence of a run record.
- No dependencies, infrastructure, provider API calls or billable generation were used. GitHub Actions account-level billing remains unverified.

## Next increment

Implement the authenticated actor context and service-boundary scope enforcement together in a dedicated core feature branch. Keep Studio integration blocked until focused SQLite and PostgreSQL parity tests reject every untrusted/missing actor case.
