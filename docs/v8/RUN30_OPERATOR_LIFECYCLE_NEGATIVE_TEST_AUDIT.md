# Run 30 — 2026-12-16 — operator lifecycle negative-test audit

## Scope and decision
A bounded cross-repository security review of the core operator identity service and its existing tests. The intended remediation is **not safe to implement as a Studio-only change**: the privileged service is owned by the separate Python core repository, and the current API accepts caller-provided actor IDs. No application code, identity service, database schema, credential, workflow, deployment, or user data was changed.

## Live repository state
- Studio default branch: `main`.
- V8 branch: `upgrade/v8-foundation`.
- Draft PR [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13) remains open and unmerged.
- Exact current PR head at start of this run: `6ef1eaf7f468330d440b95f4bc9a24d491daadf5`.
- Created rollback reference before documentation change: `backup/v8-foundation-pre-run30-operator-negative-test-audit-20261216`, pointing to that exact head.

## Core authorization evidence
Repository: [soueilouay-creator/uneXxxx](https://github.com/soueilouay-creator/uneXxxx), draft PR [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19), head `f99968df5df4e942c548e9bc5219e18ea791fea4`.

Inspected `unexpected_runtime/operator_identity.py` and `tests/test_operator_identity.py` at `upgrade/v8-recovery-inspection-20261126`:
- `_actor(connection, actor_operator_id)` returns successfully when `actor_operator_id is None`.
- For a supplied ID, it checks only that the operator row exists and is active. It does not validate a credential or an authenticated request context.
- `create_operator`, `issue_credential`, `rotate_credential`, `revoke_credential`, and `set_operator_status` all accept optional `actor_operator_id=None` and call this permissive guard.
- The existing SQLite tests create the initial operator without an actor, issue credentials without an actor, and exercise revoke/status/rotation without a verified authenticated actor. These tests demonstrate that omitted actor context is currently accepted; they are not negative tests for authorization.
- Credential `authorize()` is a separate operation. Its existence does not prove lifecycle methods enforce `operator:manage`.
- The draft PR #19 is still open/unmerged; the read-only recovery inspection change does not close this lifecycle authorization gap.

## Required remediation and acceptance tests
Before any Studio, HTTP, MCP, scheduler, or agent exposure:
1. Introduce an unforgeable authenticated actor context created only by trusted credential authentication; do not accept a raw caller-supplied operator ID as proof.
2. Require `operator:manage` within every privileged lifecycle method (not merely in an outer route).
3. Make missing actor context fail closed.
4. Add tests proving omitted, forged, suspended, expired, revoked, and under-scoped actors cannot perform each privileged operation.
5. Add positive tests for a valid scoped actor and audit failure rollback.
6. Run the same behavioral contract against SQLite and PostgreSQL 16/17; keep migrations additive and preserve legacy rows.
7. Keep bootstrap isolated and one-time; do not allow self-issued privilege escalation.
8. Keep the service unexposed until the above tests pass and HTTP/MCP identity wiring is separately reviewed.

## Preservation, verification and cost
- No files or records deleted or migrated. No browser IndexedDB, memories, settings, backups, production databases, provider secrets, TAAFT configuration, hosted settings or deployments were accessed or changed.
- No test suite was run in this documentation-only increment. No new test pass is claimed.
- No dependency, infrastructure, provider API call or billable generation was added. Direct new spend: $0; GitHub Actions account-level billing remains unverified.
- Studio PR #13 remains draft. Do not merge or deploy while operator authorization, production durability, provider compatibility, MCP security, observability, sandbox and release/rollback gates remain open.

## Next increment
Implement the actor capability and service-boundary scope enforcement in the core repository's dedicated feature branch, with failing-first negative tests. Only after SQLite and PostgreSQL parity passes should the Studio integration be considered.
