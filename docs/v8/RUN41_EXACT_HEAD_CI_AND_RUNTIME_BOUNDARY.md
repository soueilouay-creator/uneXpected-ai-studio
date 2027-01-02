# Run 41 — 2026-12-28 — exact-head CI and runtime boundary revalidation

## Scope

A bounded revalidation of the current Studio integration head, the separate Python core recovery PR, and the upstream framework compatibility assumptions. This increment is documentation-only. No application code, workflow behavior, dependency, schema, secret, service, or user data was changed.

## Fresh repository state

- Studio default branch: `main`, observed at `6f5bc823e1ffd9284abae7dbbb6c1dae97ebf90b`.
- Studio PR #13: open, draft, unmerged; head `upgrade/v8-foundation` at `2ad386a2192355e24baf3d43162c5a4840a2365a`.
- Studio compare against main: 156 commits ahead, 0 behind; 49 changed paths; no path has status `removed`. The compare includes in-file edits (including Dockerfile/workflow edits), not file deletions.
- Core PR #19: open, draft, unmerged; head `upgrade/v8-recovery-inspection-20261126` at `f4232730a90c2a32268e417a650314768c975ad4`.
- A pre-run rollback branch was created from the exact Studio head before updating the existing run log: `backup/v8-foundation-pre-run41-log-20261228`.

## Completed and verified — Studio exact-head CI

Both workflow runs were fetched from GitHub and their job step conclusions inspected. They are attached to Studio head `2ad386a2192355e24baf3d43162c5a4840a2365a`.

- Mobile Integration push run [52045583079](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/52045583079): job `mobile-integration` completed successfully. All 17 reported steps succeeded, including source archive restoration, syntax checks, authenticated HTTP tests, real Chromium IndexedDB backup/restore and Docker image build. Its log reports 40/40 Node tests, 1/1 Chromium test, 0 failures and 0 skips. Chrome was 159.0.8154.58.
- TAAFT push run [52045583107](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/52045583107): job `checks` completed successfully. All 11 reported steps succeeded; its log reports 3/3 tests, 0 failures and 0 skips.

These tests use the synthetic isolated browser fixture. They do not prove preservation of the owner's live browser profile or authorize a live import/restore.

## Core operator boundary reinspection

Core PR #19 remains open/draft. The current PR branch's `unexpected_runtime/http_api.py` has a dedicated `GET /v1/operator/workflows/{id}/recovery-inspection` route guarded by the separate read-only token policy. The route only calls the read-only inspection helper. The helper reports that inspection is not authorization and never permits automatic replay.

The same HTTP file continues to use the existing shared runtime bearer token for the established POST lifecycle and MCP routes. The PR's operator identity service remains an internal credential/audit foundation; it is not a verified human session system and is not wired to privileged operator provisioning. The current negative-test plan explicitly requires trusted actor resolution and `operator:manage` before any remote create/issue/rotate/revoke/suspend/status operation.

Do not mislabel this as a demonstrated HTTP/MCP actor authorization boundary. No new privileged operator route was exposed in this run. Keep operator provisioning and ambiguous in-flight reconciliation blocked until the full actor/scope/approval/audit boundary and its negative tests exist at every actual entry point.

Core PR #19's previously inspected exact-head Actions run [51712930129](https://github.com/soueilouay-creator/uneXxxx/actions/runs/51712930129) remains green across `runtime-tests`, `renderer-e2e` and `postgres17-release-proof`; Run 40 recorded 471 runtime tests (3 skipped) and 26 PostgreSQL 17 proof tests. This revalidation did not treat those unit/integration results as proof that operator authorization is wired into the HTTP/MCP lifecycle.

## Framework compatibility decision — no new package

Current upstream references were rechecked on 2026-12-28:

- [Mastra repository and license](https://github.com/mastra-ai/mastra): core is Apache-2.0, while directories named `ee/` are governed by a separate enterprise license. Current deployment documentation lists Node.js 22.13+ support. This does not change ADR-001: uneXpected's existing Python Coordinator already owns the canonical specialist registry, policies, approvals, provider routing and MCP gateway. A second Mastra coordinator would duplicate control-plane ownership.
- [DBOS Transact TypeScript](https://github.com/dbos-inc/dbos-transact-ts) is MIT-licensed and [requires PostgreSQL for durable workflows](https://docs.dbos.dev/typescript/programming-guide); the integration guide requires Node.js 20+ and warns that DBOS workflows must not be bundled by common JS/TS bundlers. Node compatibility alone is not a reason to add it. The existing Python runtime and PostgresStateStore remain the chosen workflow owner; the remaining gap is safe human-directed reconciliation of ambiguous interrupted side effects, not a missing TypeScript framework.

Decision: no dependency or service is installed. Retain ADR-001's single-runtime/single-workflow-engine direction. Reconsider only against a measured unmet requirement and a compatible zero-cost deployment plan.

## Preservation and costs

- No files deleted; no existing application source modified in this increment.
- No user IndexedDB, browser profile, Neon/hosted database, memory, settings, backup, provider secret, or TAAFT allowlist was read or changed.
- No migrations, provider calls, paid generation, production settings, deployment, DNS, or public release.
- New packages/infrastructure: none.
- Direct incremental spend: $0. GitHub Actions account-level billing remains unverified.

## Remaining release gates

- Trusted operator actor resolution and mandatory `operator:manage` at every remote privileged operation, with omitted/forged/revoked/suspended/under-scoped denial tests.
- Hosted runtime endpoint, TLS/auth handshake, current database backup/export and independent restore/read-back.
- In-flight workflow reconciliation with explicit human review, idempotency and durable audit; ambiguous external side effects must not auto-replay.
- Authorized OpenAI, Anthropic and one additional provider compatibility tests without unapproved spend.
- MCP tool permission/prompt-injection/approval/audit security tests and end-to-end trace/cost coverage.
- Engineering sandbox isolation, dependency/license/security audit, rollback rehearsal and release candidate.
- Independently verify Studio Render Auto-Deploy protection before any merge or deployment.

Both Studio PR #13 and core PR #19 remain draft/unmerged. No production rollout is authorized by this evidence.
