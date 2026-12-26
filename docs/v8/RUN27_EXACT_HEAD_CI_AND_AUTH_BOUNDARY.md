# Run 27 — exact-head CI and preservation reconciliation

**Date:** 2026-12-13  
**Studio PR:** [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13)  
**Verified PR head:** `28e0eeae5aad7ca5fbfa246a65419c2e8583b4c0`  
**Default branch:** `main`  
**V8 branch:** `upgrade/v8-foundation`  
**Rollback point:** `backup/v8-foundation-pre-run27-exact-ci-20261213`

## Repository and PR state

- Repository metadata confirms the default branch is still `main`.
- PR #13 is open, draft, unmerged and mergeable; its head is the SHA above.
- Compare API reports the V8 branch 132 commits ahead and 0 behind `main`. It reports 40 changed paths in the PR diff; none is marked removed. There are 7 line deletions within modified files, not file removals.
- The PR remains a reviewable integration foundation, not a production release.

## Exact-head workflow evidence

The four workflow runs below all identify the exact PR head SHA above and completed with conclusion `success`:

| Event | Workflow | Run |
|---|---|---:|
| push | uneXpected Phone Integration | [48917203713](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48917203713) |
| push | TAAFT integration checks | [48917203837](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48917203837) |
| pull_request | uneXpected Phone Integration | [48917210796](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48917210796) |
| pull_request | TAAFT integration checks | [48917211041](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/48917211041) |

Job-level records confirm successful completion of archive/mobile asset restoration, JavaScript syntax checks, mobile and authenticated gateway HTTP tests, real Chromium IndexedDB backup/restore, Docker image build, and TAAFT syntax/integration tests on both push and PR events. The job API did not expose numeric test counts or raw test output in this run; no counts are claimed.

## Security boundary re-check in the separate core repository

Re-inspected `unexpected_runtime/operator_identity.py`, `tests/test_operator_identity.py`, `unexpected_runtime/http_api.py`, and `docs/v8/OPERATOR_IDENTITY_AND_AUDIT.md` on `uneXxxx/upgrade/v8-recovery-inspection-20261126`.

- Operator credentials are hashed at rest and scoped authorization decisions are audited; existing tests cover expiry, revocation, suspension, scope denial, audit failure and transactional behavior.
- The administrative lifecycle methods still accept an optional caller-supplied `actor_operator_id`; `_actor()` permits omission and checks active status only. It does not establish a non-forgeable authenticated actor or enforce `operator:manage`.
- The inspected HTTP API still uses shared bearer-token authorization and does not wire the operator identity service into HTTP or MCP. The core documentation itself states that the service is not a human login system and is not wired to these surfaces.
- Therefore this is **not** a verified security remediation. Do not expose operator provisioning or connect the Studio to those methods until authenticated actor context, mandatory service-boundary scope enforcement, private bootstrap, and negative SQLite/PostgreSQL parity tests exist.

## Preservation, cost and limits

- No application source, user data, PWA/IndexedDB records, memories, settings, backups, database, credentials, provider settings, TAAFT allowlist, hosted configuration or deployment was changed.
- Existing archive and browser data were not accessed in a live user profile. CI's browser test is synthetic-fixture coverage, not proof of the owner's live records.
- No dependency, infrastructure or provider API call was added. No provider credits or paid generation were used. GitHub Actions account-level billing is not visible here and remains unverified.
- No full V8 suite, live provider compatibility, production Postgres recovery, hosted TLS/auth, full MCP security, end-to-end observability, sandbox isolation or rollback rehearsal was completed.

## Next

Implement the non-forgeable operator actor capability and mandatory `operator:manage` enforcement in the separate core feature branch, with fail-closed tests for omitted/forged actors and active-but-unprivileged operators. Run focused SQLite and PostgreSQL parity tests before any Studio integration. Keep PR #13 draft and do not merge/deploy while production Auto-Deploy safety and release prerequisites remain unverified.
