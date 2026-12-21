# Run 34 — 2026-12-21 — exact-head CI and preservation reconciliation

## Repository state
- Default branch: `main`, HEAD `6f5bc823e1ffd9284abae7dbbb6c1dae97ebf90b`.
- V8 feature branch: `upgrade/v8-foundation`, HEAD `e3630b7cce9ab4104848fd64cf41c3475131a721`.
- PR [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13) remains open, draft, unmerged, based on `main`; GitHub reports mergeable.
- Compare: 144 commits ahead / 0 behind; 45 changed paths, no removed paths. The diff contains additive documentation/tests/runtime-client work and edits to existing workflow, Dockerfile and server files. Zero deleted paths is verified; compatibility of every edited path is not inferred from that fact.
- Created rollback ref `backup/v8-foundation-pre-run34-ci-reconcile-20261221` at the exact pre-run head.

## Exact-head CI evidence
For exact head `e3630b7cce9ab4104848fd64cf41c3475131a721`:
- Phone Integration push run [50431518726](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50431518726) and PR run [50431521986](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50431521986): completed, conclusion `success`; job `mobile-integration` succeeded.
- TAAFT push run [50431518733](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50431518733) and PR run [50431521981](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50431521981): completed, conclusion `success`; job `checks` succeeded.
- The retrieved Actions summaries do not expose test counts or step-level output. No numeric counts are claimed. These two workflow families are not a full V8 regression/security audit.

## Preservation and scope
- No production deployment, merge, DNS or hosted-setting change.
- No source, schema, live IndexedDB, user record, memory, settings, backup, Neon row, secret, provider configuration or TAAFT allowlist was changed in this run.
- No provider API call, dependency installation or infrastructure provisioning.
- Existing source archive and PWA remain present in the branch diff; no path deletion is present. This is repository-level evidence, not a live-user-data export/restore rehearsal.

## Open release gates
- Core operator lifecycle still requires a non-forgeable authenticated actor and mandatory `operator:manage`; previous inspection found optional caller-supplied actor IDs and no enforcement of the separate authorization result.
- Durable crash-during-stage recovery, active hosted PostgreSQL backup/restore, and safe database connectivity remain unverified.
- Authorized non-billable/approved API compatibility tests for OpenAI, Anthropic and a third provider remain absent.
- MCP permission, secret isolation, prompt-injection, approval and audit security tests remain incomplete.
- Cross-service observability/cost accounting, Promptfoo-equivalent regression, constrained engineering sandbox, complete dependency/license/security audit and tested rollback/release candidate remain open.
- Render Studio Auto-Deploy safety has not been independently verified off. Keep PR #13 draft; do not merge or deploy.

## Next increment
Re-inspect the separate core repository's current branch/PR and operator identity implementation. Implement or test the fail-closed actor capability there first, with omitted, forged, revoked and under-scoped actor denial plus SQLite/PostgreSQL parity. Do not expose that core surface through Studio until those tests and the trusted HTTP/MCP identity boundary pass.
