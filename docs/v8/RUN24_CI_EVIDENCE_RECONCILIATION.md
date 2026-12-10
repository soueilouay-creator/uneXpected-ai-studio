# Run 24 — exact-head CI evidence reconciliation

**Date:** 2026-12-10  
**Studio repository:** `soueilouay-creator/uneXpected-ai-studio`  
**Studio branch:** `upgrade/v8-foundation`  
**Studio PR:** [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13)

## Purpose

Reconcile the current Studio feature-head CI and the separate core runtime PR CI against exact commit identifiers. This is a read-only verification increment; it does not claim that CI proves production readiness.

## Verified repository state

- Studio default branch: `main`.
- Studio PR #13: open, draft, unmerged; head `5f14d01b1811319bc9a897b88132ad515faa1c53`.
- Studio repository is public and connected GitHub permissions report push/admin access.
- Core repository: `soueilouay-creator/uneXxxx`; PR #19 remains open, draft, unmerged at `f99968df5df4e942c548e9bc5219e18ea791fea4`.

## Exact-head CI evidence

### Studio commit `5f14d01b1811319bc9a897b88132ad515faa1c53`

Push-event workflow runs were retrieved:

- Mobile integration run [48215740045](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48215740045): completed, conclusion success. Its completed steps include restoration of original static/mobile assets, syntax checks, mobile and authenticated gateway HTTP tests, real Chromium IndexedDB backup/restore, and production Docker image build.
- TAAFT integration run [48215740167](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48215740167): completed, conclusion success. Its completed steps include JavaScript syntax and TAAFT integration tests.

The job API reports every listed step as completed/success. The workflow summaries do not expose test counts in this retrieval, so no numeric test count is asserted. These are push-event results for the exact Studio head; a corresponding PR-event run was not independently retrieved in this increment.

### Core commit `f99968df5df4e942c548e9bc5219e18ea791fea4`

PR-event workflow run [46799817267](https://github.com/soueilouay-creator/uneXxxx/actions/runs/46799817267) completed successfully with three successful jobs:

- `runtime-tests`: compile, syntax/workflow validation, resource/quality contracts, PostgreSQL additive migration preservation, source integrity, regression/security suite, Docker build/boot and CLI smoke steps all completed successfully.
- `postgres17-release-proof`: additive migrations, PostgreSQL logical backup tooling and concurrency/process-recovery/pause-resume/backup-restore proof steps completed successfully.
- `renderer-e2e`: immutable worker build and vertical MP4 rendering with worker networking disabled completed successfully.

The run metadata does not expose test counts in this retrieval. The CI evidence applies to the core PR head and its CI fixtures; it does not prove that a live hosted database, production DNS/TLS, per-human operator login, or Studio-to-core authorization is deployed.

## Security boundary remains open

Read-only inspection of the core operator service still shows five privileged lifecycle methods accepting optional `actor_operator_id`; the active-operator guard does not itself authenticate a caller or enforce `operator:manage`. The operator identity service remains intentionally unwired to HTTP/MCP. The separate GitHub pull-request approval verifier is a distinct approval mechanism and does not solve operator identity provisioning.

No operator security remediation is claimed in this run.

## Preservation, changes and cost

- This report is additive documentation only.
- No application/core source, tests, database, schema, user data, IndexedDB, memories, settings, backups, credentials, TAAFT allowlist, hosted settings or deployment changed.
- No provider API calls, package additions, infrastructure or billable generation used.
- New spend: $0. GitHub Actions account-level billing remains unverified.
- No tests were triggered by this report commit.

## Remaining blockers

- Authenticated actor capability and service-boundary `operator:manage` enforcement, including private trusted bootstrap.
- HTTP/MCP identity integration and end-to-end authorization tests.
- Live hosted DNS/TLS/authentication and active authorized PostgreSQL with independent backup/restore.
- Authorized provider compatibility tests for OpenAI, Anthropic and at least one additional provider.
- Full MCP permission/prompt-injection/secret-isolation tests.
- Observability/evaluation, sandbox, full regression, dependency/license/security audit, and tested rollback/release candidate.
- Studio Render Auto-Deploy is still recorded in PR #13's history as enabled; its current setting was not rechecked in this run. Do not merge or deploy until independently verified safe.

## Next increment

Implement the authenticated actor capability and `operator:manage` checks in a dedicated core feature branch, with deterministic negative tests for missing/forged/underprivileged actors. Run focused SQLite tests and PostgreSQL parity CI before considering any Studio integration.
