# Run 45 — 2027-01-01 — fresh cross-repository source and CI evidence

**Scope:** Phase 5 — trusted operator identity and MCP/HTTP authorization.
**Disposition:** current public repository state rechecked; authorization gap remains; no privileged route enabled.

## Repository and PR state

- Canonical Studio repository: `soueilouay-creator/uneXpected-ai-studio`; default branch remains `main`.
- Studio PR #13 is open, draft, unmerged. Head: `63077b627afa1f0e3a097fe9ae0c1f18ffa91d36`; feature branch: `upgrade/v8-foundation`.
- Studio compare `main...upgrade/v8-foundation`: 164 commits ahead, 0 behind; 58 changed paths, no removed paths.
- Core repository `soueilouay-creator/uneXxxx` exists and its default branch is `main`.
- Core PR #19 is open, draft, unmerged. Head: `f4232730a90c2a32268e417a650314768c975ad4`; feature branch: `upgrade/v8-recovery-inspection-20261126`.

## Fresh exact-head CI lookup

- Studio push event on head `63077b627afa1f0e3a097fe9ae0c1f18ffa91d36`: Mobile Integration run 52884430550 and TAAFT run 52884430652; both completed with conclusion `success`.
- Studio pull_request event on the same head: Mobile Integration run 52884435974 and TAAFT run 52884435940; both completed with conclusion `success`.
- This connector read returned run-level conclusions, not step-level test totals. Do not infer counts from the prior commit's CI.
- Core PR #19 exact-head lookup returned run 51712930129, completed with conclusion `success`. This is the same 2026-12-25 run previously recorded; no newer exact-head run was returned.

## Core source revalidation

Fetched source at the exact core PR head SHA (branch-name fetch returned 404; the exact SHA read succeeded on one bounded retry):

- `unexpected_runtime/http_api.py` still defines shared bearer-token authorization. MCP POST is authorized through `authorize()`, which checks the runtime service token. The recovery inspection route has a separate read-only authorization path. The shown request context does not establish a named human operator principal.
- `unexpected_runtime/operator_identity.py` contains a credential/identity service with expiry, revocation, suspension, scope and audit mechanisms. This is not by itself a trusted HTTP/MCP actor context.
- `unexpected_runtime/mcp_server.py` exposes bounded runtime/task/sales workflow tools and states that privileged actions are disabled; it does not establish an individual human principal from the shared runtime token.

The security distinction remains: service authentication is not named human authorization. Do not accept JSON actor IDs or approver labels as proof. Keep privileged operator administration and reconciliation writes fail-closed until trusted principal propagation and required-scope checks are enforced at every relevant entry point.

## Current upstream compatibility facts checked 2027-01-01

- Official MCP TypeScript SDK documentation identifies v2 as the stable line; npm currently lists `@modelcontextprotocol/server` and `@modelcontextprotocol/client` 2.6.0. This does not replace the current Python MCP server.
- DBOS TypeScript requires PostgreSQL and Node.js 20 or later; its integration guide warns not to bundle DBOS workflows into JS/TS bundles.
- Mastra npm currently lists 1.44.1 under Apache-2.0; official runtime docs require Node.js 22.13.0 or later, and enterprise directories remain separately licensed.
- No dependencies, frameworks, services or provider routes were added or changed in this run.

## Preservation and cost

- Created rollback branch `backup/v8-foundation-pre-run45-audit-20270101` from the exact pre-change Studio head.
- This increment changes only additive V8 documentation on the Studio feature branch. No application source, existing tests, PWA, source archive, IndexedDB data, memories, settings, backups, TAAFT configuration, database, secrets, hosted settings or deployment changed.
- No files deleted; no provider calls, paid generation or infrastructure created.
- Direct incremental spend: $0. GitHub Actions account-level billing remains unverified.

## Blockers and next increment

1. Trusted human principal resolution and mandatory `operator:manage` enforcement at privileged HTTP/MCP entry points.
2. Negative tests proving missing, forged, expired, revoked, suspended and under-scoped principals are denied; caller-supplied actor/approver fields cannot override trusted context.
3. Action/resource/payload-bound approval and idempotency verification; audit persistence failure must prevent protected mutation.
4. Fresh core CI after source changes; the existing green run is dated 2026-12-25.
5. Other release gates remain: production durable recovery, authorized provider compatibility, observability/evaluation, constrained sandbox, live backup/restore rehearsal and production deployment guard.

Next: implement the trusted-principal adapter and fail-closed scope enforcement in the core feature branch, then run the denial matrix through HTTP and MCP. Keep both PRs draft and do not deploy.
