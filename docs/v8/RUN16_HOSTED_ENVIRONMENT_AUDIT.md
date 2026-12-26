# Run 16 — hosted runtime, PostgreSQL and release evidence

**Date:** 2026-12-01  
**Scope:** Read-only revalidation of the V8 Studio/core repositories, GitHub Actions, Render, Neon and the public hosted endpoint.  
**Outcome:** The existing CI foundation remains green, but the hosted runtime and production PostgreSQL prerequisites are not verified. No production action was taken.

## Repository and CI evidence

- Studio default branch main: 6f5bc823e1ffd9284abae7dbbb6c1dae97ebf90b.
- Studio feature branch before this documentation increment: 53886cf8d5f8bcffe883157cef47a087061f2765.
- Compare main...upgrade/v8-foundation: 104 commits ahead, 0 behind, 29 changed paths, 0 removed paths.
- Studio PR [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13) remains open and draft.
- Exact Studio-head CI: [mobile integration run 45536029645](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/45536029645) completed successfully with 40/40 Node tests, 1/1 real Chromium IndexedDB round-trip, syntax checks and Docker image build; [TAAFT run 45536029689](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/45536029689) completed with 3/3 tests passed.
- Core repository uneXxxx/main: 2828fe281b60ea0a343b24973b411bbad650e93e.
- Core PR [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19) is open and draft at f557ff86d5bad3ecf2018e7f469d0ce42df26d5b. Its exact-head CI [run 46341575599](https://github.com/soueilouay-creator/uneXxxx/actions/runs/46341575599) completed successfully: 463 runtime/regression tests passed, 3 skipped; PostgreSQL 17 release proof ran 18 tests successfully; renderer E2E rendered a vertical MP4 with worker network disabled and verified image identity.
- Core PR #19 adds a sanitized, read-only workflow recovery-inspection endpoint and a separate shared read-only token. It does not yet provide per-person operator identities, credential lifecycle/revocation, or durable access-attempt auditing. The route is not deployed.
- Core PR #18's schema-version-7 startup guard remains a separate draft change; it is not part of core main.

## Render hosted-runtime audit

- V8 command-center service srv-dbk8217b9u1s73ftauig points to uneXxxx/main, Free plan, Frankfurt, auto-deploy off, health path /health, and public IP allowlist 0.0.0.0/0.
- Latest listed live deployment: dep-dbnjm095efls73bhjikg, commit 8a67c823292901305cad670a60c2f24f0a047267, deployed 2026-11-07. The latest listed service event is the 2026-11-07 restart. No later deployment or service event was returned.
- Render application/request logs queried from 2026-11-03 through 2026-12-01 returned no records. Empty logs do not prove the service is down.
- Read-only public fetches of /health, /v1/status and /mcp were inaccessible; the available network could not resolve/reach the Render hostname. Therefore DNS, TLS certificate/hostname, live HTTP behavior and authentication responses remain unverified. No authenticated request was attempted and no secret was read.
- Existing Studio service srv-dbhoagu1egvs73838b60 still points to uneXpected-ai-studio/main, Free plan, with auto-deploy enabled. Its latest listed deployment is commit 6f5bc823e1ffd9284abae7dbbb6c1dae97ebf90b from 2026-11-01; no recent service events were returned. Do not merge PR #13 or trigger a deployment while this guard remains enabled.
- Render returned no managed PostgreSQL instances. Render environment-variable values are not exposed by the available read-only inventory; the actual deployed DATABASE_URL and storage backend are not verified.

## Neon PostgreSQL audit

- Project unexpected-v8-unified, id tiny-glade-03545028, PostgreSQL 17.
- All 10 listed branches, including default main, are archived; all seven listed endpoints are idle.
- The default branch endpoint reports passwordless access enabled. The project settings show an empty IP allowlist and block_public_connections=false. The only listed database role is neondb_owner, not protected.
- The two scoped credentials listed are the default AI-gateway and object-storage credentials; their secret values were not requested or exposed.
- The default branch has no automatic snapshot schedule. The only listed manual snapshot is uneXpected-pre-cutover-main-2026-11-07, created 2026-11-07 from the default branch. This is not a current, independently restored production backup.
- No active authorized production PostgreSQL environment, current backup/export destination or independent restore/read-back path is verified. Do not reactivate, migrate or write to this project as a substitute for a separately authorized production environment.

## Preservation, security and cost

- A rollback branch was created before this documentation update: backup/v8-foundation-pre-run16-hosted-audit-20261201, pointing to the pre-run Studio feature head.
- The repository comparison showed 0 removed paths. The source archive, current PWA, TAAFT integration, existing user-facing routes and IndexedDB stores were not changed or accessed.
- No database rows, schema, branches, snapshots, secrets, Render settings, DNS, provider credentials, provider API endpoints, deployments or user data were changed.
- No new dependency, infrastructure, paid trial, subscription or provider credit was used. GitHub Actions account-level billing and exact Neon/Render quota impact are not exposed by these read-only tools.

## Release blockers and next increment

1. Verify the hosted command-center hostname and TLS from a network that can resolve Render, then verify unauthenticated rejection and a safe authenticated health/status response using the host secret manager without exposing the token.
2. Establish an explicitly authorized active PostgreSQL environment and current backup/export plus independent restore/read-back before any production migration or service binding.
3. Implement named operator identities and least-privilege scopes, credential issue/rotation/revocation procedure, and append-only access-attempt auditing in both SQLite and PostgreSQL. Test missing, invalid, expired, revoked and valid credentials; ensure audit-write failure fails closed and no token/IP/payload is stored.
4. Continue MCP security, observability/evaluation, sandbox isolation and release-preservation checks only on disposable fixtures and feature branches.

**Release decision:** Not ready. No merge, production deployment, database migration, credential change or provider request was performed.


## Final documentation-head verification — 2026-12-01

The documentation update produced Studio branch head b244c949c3f3ee0c54940f9d76b997abecc5668f. GitHub Actions ran on that exact SHA:

- [Mobile integration run 46563891633](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/46563891633): completed successfully; **40/40 Node tests**, **1/1 real Chromium IndexedDB test**, syntax checks and Docker image build all passed.
- [TAAFT run 46563891283](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/46563891283): completed successfully; **3/3 tests passed**.
- Final comparison against main: **107 commits ahead / 0 behind**, 30 changed paths, **0 removed paths**.
- PR #13 remains open and draft. No merge or deployment was attempted.
