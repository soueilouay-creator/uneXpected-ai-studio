# Run 17 — evidence reconciliation and preservation audit

**Date:** 2026-12-03  
**Branch:** `upgrade/v8-foundation`  
**Rollback branch:** `backup/v8-foundation-pre-run17-reconciliation-20261203`

## Purpose

Reconcile the previous conversation report claiming that per-person operator identity, credential lifecycle and migration 009 had been implemented and tested. This audit checks the canonical Studio repository directly rather than treating the previous report as evidence.

## Findings

- The canonical Studio branch exists and is 110 commits ahead of `main`, 0 behind at this inspection.
- The repository contains the earlier V8 architecture, preservation, IndexedDB, hosted-environment and run-log documentation.
- The expected paths `docs/v8/OPERATOR_IDENTITY_AND_AUDIT.md` and `migrations/009_operator_identity_access_audit.sql` do not exist on the inspected branch (GitHub contents API returned 404 for both).
- Repository code search for `operator_identity`, `009_operator_identity_access_audit` and `access_attempt` returned no matching code results.
- The existing `docs/v8/RUN_LOG.md` and `docs/v8/UPGRADE_STATUS.md` still state that named operator identity, credential rotation/revocation and durable access-attempt auditing are incomplete.
- The prior Run 21 report's claimed commit `f99968df5df4e942c548e9bc5219e18ea791fea4`, PR #19 association, 471-test/26-test results and migration 009 are therefore **not independently substantiated in this canonical repository**. They must not be used as release evidence. The prior report appears to have conflated a separate repository/core workstream with this Studio repository; exact provenance remains unverified.
- The actual branch comparison is 110 ahead / 0 behind, with 30 paths in the compare response and no removed paths in that response. This is not a complete proof of user-data preservation or of the contents of every commit.

## Preservation and actions

- Created rollback branch `backup/v8-foundation-pre-run17-reconciliation-20261203` from the existing feature branch before editing.
- This increment changes documentation only. No source, database, IndexedDB, PWA, archive, settings, integrations, secrets, deployments or user records were modified.
- No dependency, hosted resource, provider call, paid service or generation credit was added or consumed.
- No CI was triggered by this documentation-only audit; therefore no new test pass is claimed.

## Corrected status

Per-person operator identity, credential rotation/revocation, scoped enforcement and durable access-attempt auditing remain **unimplemented/unverified in this canonical Studio repository** until their source files, tests and CI run are present and inspected here. The hosted PostgreSQL, production backup/restore, live DNS/TLS/authentication, live provider compatibility, MCP security, observability/evaluation and sandbox gates remain open as previously documented.

## Next increment

Inspect the actual owner repository `soueilouay-creator/uneXxxx` and its current V8 branch/PR to establish whether the reported operator implementation exists there. If it does, document a safe integration contract for the Studio client; do not copy or deploy it until provenance, tests, API boundary and backward compatibility are verified.
