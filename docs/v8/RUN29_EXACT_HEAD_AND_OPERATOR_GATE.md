# Run 29 — 2026-12-15 — exact-head CI and cross-repository authorization gate

## Scope
A bounded evidence reconciliation. No application code, runtime adapter, schema, dependency, workflow, or deployment setting was changed.

## Canonical Studio state
- Repository default branch: `main`.
- V8 branch: `upgrade/v8-foundation`.
- Draft PR: [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13), open, unmerged, base `main`.
- Pre-run PR head: `f98814b82c346506356d4784243e85a36f357739`.
- Compared with `main`: 136 commits ahead, 0 behind; 42 changed paths; no deleted paths (the seven reported line deletions are edits inside existing files).
- Rollback reference created before this documentation increment: `backup/v8-foundation-pre-run29-core-auth-recheck-20261215`, pointing at the exact pre-run head.

## Exact-head Studio CI
For commit `f98814b82c346506356d4784243e85a36f357739`:
- Pull-request event: Phone Integration run [49197950907](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49197950907) and TAAFT run [49197950921](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49197950921): both completed with conclusion `success`.
- Push event: Phone Integration run [49197948948](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49197948948) and TAAFT run [49197948946](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49197948946): both completed with conclusion `success`.
- These workflow-level results do not expose numeric test counts in the retrieved response. No test count is claimed. They are not proof of full V8 acceptance.

## Cross-repository operator authorization gate
- Core repository `soueilouay-creator/uneXxxx` still has draft PR [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19), head `f99968df5df4e942c548e9bc5219e18ea791fea4`, open and unmerged.
- Exact-head PR workflow run [46799817267](https://github.com/soueilouay-creator/uneXxxx/actions/runs/46799817267) completed successfully. This is CI evidence for the read-only recovery-inspection PR, not proof that the operator identity boundary is secure.
- Reinspection of `unexpected_runtime/operator_identity.py` on `upgrade/v8-recovery-inspection-20261126` confirms `_actor()` accepts an omitted actor ID and otherwise only checks that the supplied operator is active. Lifecycle methods including `create_operator`, `issue_credential`, `rotate_credential`, `revoke_credential` and `set_operator_status` accept optional caller-supplied `actor_operator_id`; they do not enforce `operator:manage` through a non-forgeable authenticated actor capability.
- `authorize()` exists as a separate credential/scope check, but the inspected lifecycle methods do not require its result. The service documentation and current HTTP API boundary remain separate; do not expose these lifecycle methods through Studio, HTTP or MCP.
- Therefore the operator-authorization remediation is still **not implemented/verified**. The successful core CI run does not close this security gate.

## Preservation and side effects
- No files or user data were deleted or migrated. No live browser profile, IndexedDB, memories, settings, backup, database, provider secret, TAAFT allowlist, hosted setting or deployment was accessed or changed.
- No package, infrastructure, provider API call, or billable generation was added or used. New direct spend for this increment: $0. GitHub Actions account-level billing remains unverified.
- Studio PR #13 remains draft. Do not merge or deploy while Render Auto-Deploy safety and the remaining release gates are unverified.

## Remaining blockers
Authenticated non-forgeable actor context and mandatory `operator:manage`; trusted bootstrap; HTTP/MCP identity wiring; authorized hosted TLS/auth and PostgreSQL backup/restore proof; authorized provider compatibility; complete MCP security tests; observability/evaluation; constrained sandbox; full regression, dependency/license/security audit, and tested rollback/release candidate.

## Next increment
Implement the authenticated actor capability and fail-closed lifecycle authorization with omitted/forged/underprivileged actor negative tests in the core feature branch. Then run SQLite/PostgreSQL parity CI before considering Studio integration.
