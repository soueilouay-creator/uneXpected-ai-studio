# Run 26 — exact-head CI reconciliation

**Date:** 2026-12-12  
**Studio repository:** `soueilouay-creator/uneXpected-ai-studio`  
**Studio PR:** [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13)  
**Studio head:** `22b4c4d3389a51638e1d2d6ebc2420aba51be5c4`  
**Core repository:** `soueilouay-creator/uneXxxx`  
**Core PR:** [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19)  
**Core head:** `f99968df5df4e942c548e9bc5219e18ea791fea4`

## Purpose

Reconcile the exact current feature-branch CI evidence before any further security or integration work. This is a verification increment, not an application-code change.

## Studio exact-head evidence

GitHub Actions returned completed/success for both push and pull-request events on the exact Studio PR head:

- Mobile push [48695537800](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48695537800): the `mobile-integration` job succeeded. Its steps include archive/mobile asset restoration, syntax checks, authenticated gateway HTTP tests, real Chromium IndexedDB backup/restore, and production Docker image build.
- Mobile PR [48695542261](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48695542261): the same `mobile-integration` job and all listed steps succeeded.
- TAAFT push [48695537725](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48695537725): the `checks` job succeeded, including JavaScript syntax and TAAFT integration tests.
- TAAFT PR [48695542275](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48695542275): the same `checks` job and all listed steps succeeded.

The jobs endpoint exposes successful step conclusions but not test-count summaries in this response. No numeric test count is inferred.

## Core exact-head evidence

Core PR #19's exact head has one completed/success Actions run: [46799817267](https://github.com/soueilouay-creator/uneXxxx/actions/runs/46799817267). This confirms the workflow conclusion only; its individual job logs were not re-read in this increment. The core identity service remains explicitly documented as not wired to HTTP/MCP and its caller-supplied actor ID is attribution, not authenticated authority. Therefore this green workflow is not evidence that the operator authorization gap is fixed.

## Repository and preservation check

- Studio default branch remains `main`; PR #13 is open, draft and unmerged.
- Compare `main...upgrade/v8-foundation`: 130 commits ahead, 0 behind. The compare response listed 35 paths, all `added` or `modified`; no path had status `removed`.
- Created rollback branch `backup/v8-foundation-pre-run26-ci-status-20261212` at the pre-run PR head before appending this record.
- No application source, PWA behavior, IndexedDB records, memories, settings, backups, database, secrets, TAAFT configuration, hosted settings or deployment changed.
- No package, infrastructure, provider API call or billable generation was used. GitHub Actions account-level billing remains unverified.

## Remaining release blockers

The operator service still needs a non-forgeable server-created actor context and mandatory `operator:manage` enforcement at each privileged service boundary, with missing/forged/suspended/under-scoped negative tests. Private bootstrap, HTTP/MCP identity binding, hosted TLS/auth and independently verified PostgreSQL backup/restore, authorized provider compatibility, complete MCP security, observability/evaluation, sandbox, full security/license audit and tested release rollback remain open.

Do not merge or deploy PR #13 while Studio Auto-Deploy is enabled or its safety cannot be independently verified. PR #13 remains a draft.

## Next increment

Implement the authenticated actor capability and fail-closed lifecycle authorization in the core repository on a dedicated feature branch; run the focused SQLite and PostgreSQL parity tests and inspect exact-head CI before considering Studio integration.
