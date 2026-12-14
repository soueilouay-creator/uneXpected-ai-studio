# Run 28 — exact-head CI reconciliation

Date: 2026-12-14 (Africa/Tunis)

## Repository checkpoint
- Default branch: `main`.
- Active V8 branch: `upgrade/v8-foundation`.
- Draft PR: [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13), open and unmerged.
- Exact pre-run PR head: `63acd910de4bef7aac1c60548d92ace420ac1101`.
- Rollback branch created before this documentation update: `backup/v8-foundation-pre-run28-exact-ci-20261214`, pointing to the exact pre-run head above.

## Exact-head workflow evidence
All four runs for the exact head completed successfully:
- Push Phone Integration: [49055369077](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49055369077) — job and every reported step succeeded. Archive restoration, syntax checks, mobile/authenticated gateway tests, real Chromium IndexedDB backup/restore, and Docker build succeeded.
- Push TAAFT: [49055369133](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49055369133) — syntax and TAAFT integration test steps succeeded.
- PR Phone Integration: [49055375802](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49055375802) — job and every reported step succeeded, including real Chromium IndexedDB backup/restore and Docker build.
- PR TAAFT: [49055375848](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49055375848) — syntax and TAAFT integration test steps succeeded.

The workflow job API exposed step conclusions but not numeric test counts or raw test output; no numeric counts are claimed. The evidence applies to the exact code/documentation head `63acd910de4bef7aac1c60548d92ace420ac1101`, not to later commits.

## Preservation and scope
- This increment changes documentation only; no application source, test source, schema, database, browser profile, live IndexedDB, user data, settings, backups, credentials, TAAFT allowlist, hosted configuration or deployment was changed.
- Existing source archive and PWA behavior were exercised by the CI workflow; this is not a live-user-data migration or production backup rehearsal.
- No dependency, infrastructure or provider API call was added or used. New spend: $0 for this increment; GitHub Actions account-level billing remains unverified.

## Blockers remain
- Authenticated non-forgeable operator actor capability and mandatory `operator:manage` enforcement in the separate core service.
- Private bootstrap and HTTP/MCP identity wiring.
- Hosted TLS/auth and independently verified PostgreSQL backup/restore.
- Authorized OpenAI, Anthropic and third-provider compatibility tests.
- Complete MCP security, approval and audit tests.
- End-to-end observability/evaluation and constrained sandbox verification.
- Full regression, dependency/license/security audit, rollback rehearsal and release candidate.
- Studio PR #13 remains draft. Do not merge/deploy while Render Auto-Deploy safety is not independently verified.

## Next increment
Implement and test the core operator authorization boundary (including negative forged/omitted-actor cases and SQLite/PostgreSQL parity) before exposing those methods to Studio.
