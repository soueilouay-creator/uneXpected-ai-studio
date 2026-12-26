# Run 37 — 2026-12-24 — agent and durable-workflow framework selection

## Decision

**Do not install Mastra or DBOS Transact TypeScript in the Studio repository at this stage.** Keep the existing Python V8 Coordinator as the single primary agent runtime and its existing PostgreSQL-backed state/checkpoint/reconciliation implementation as the operational source of truth. Keep the Node Studio/PWA as a compatibility facade and client.

This is an explicit architecture decision, not a claim that either upstream project is unsuitable in general.

## Fresh upstream review (2026-12-24)

### Mastra

- The upstream repository describes Mastra as a TypeScript agent framework with agents, workflows and provider integrations: https://github.com/mastra-ai/mastra
- npm currently reports `@mastra/core` version **1.91.0** (published six days before this review): https://www.npmjs.com/package/@mastra/core
- Mastra's current deployment documentation lists Node.js **22.13.0 or later** as supported: https://mastra.ai/docs/deployment/overview
- The upstream repository documents Apache-2.0 for core but a separate Mastra Enterprise License for directories named `ee/`. Any future dependency review must inspect the exact package contents and transitive licenses; the package-level Apache-2.0 label alone is not sufficient to approve enterprise-path code.
- Compatibility assessment: the Studio uses Node 22, so the broad runtime family is compatible, but the owning V8 agent runtime is Python. Installing Mastra now would create a second primary agent lifecycle, registry and policy surface, contrary to the one-runtime rule and the existing architecture.

**Disposition:** rejected for current integration; retain as an option only if an approved architecture change makes Node the owning agent runtime or a narrowly scoped, non-orchestrating adapter is justified by a concrete measured gap.

### DBOS Transact TypeScript

- The official TypeScript repository describes Postgres-backed durable workflows, queues, scheduling, checkpointing and recovery: https://github.com/dbos-inc/dbos-transact-ts
- Its package metadata identifies `@dbos-inc/dbos-sdk`, MIT licensing, Node.js >=20, and a `pg` dependency: https://github.com/dbos-inc/dbos-transact-ts/blob/main/package.json
- The official integration guide requires a PostgreSQL system database and Node.js 20 or later: https://docs.dbos.dev/typescript/integrating-dbos
- The repository was updated on 2026-12-18 according to the upstream organization listing. The release page and current package metadata should be checked again before any future pin; this review does not invent a version number.
- Compatibility assessment: Node runtime support is not the obstacle. The obstacle is ownership and recovery semantics. uneXpected's current V8 Python core already owns tasks, workflow events, checkpoints, approvals, idempotency and PostgreSQL storage. The current documented gap is in-flight stage recovery and authenticated operator control. Adding DBOS TS would introduce a second durable workflow ledger in the Node facade and would not fix the Python core's existing lifecycle/security boundary.

**Disposition:** rejected for current integration. Reconsider only if a measured migration plan assigns one authoritative workflow store and proves DBOS closes a recovery gap without duplicating or abandoning existing records. No DBOS system database or service is authorized by this decision.

## Existing architecture evidence

The Studio's current `docs/v8/ARCHITECTURE.md` identifies the Python V8 Coordinator as the single primary runtime and the existing ProviderRouter/MCP gateway as the control-plane-owned components. It also records the outstanding in-flight recovery, operator identity and hosted-storage verification gaps.

The core repository's open draft PR #19 adds a read-only recovery inspection helper. It explicitly does not authorize reconciliation, is not wired to the HTTP/UI/scheduler/worker, and does not establish a fail-closed authenticated actor capability. The operator lifecycle boundary remains a security blocker. Do not expose credential or operator lifecycle management through Studio.

## Adoption gates before any future package installation

1. Confirm the exact owning runtime and prove no duplicate agent/workflow source of truth is created.
2. Inspect the exact tagged package version, package license mapping, peer/dependency tree, Node engine, security advisories and transitive licenses.
3. Verify PostgreSQL ownership, zero-cost availability, backup/export and restore/read-back before schema or workflow writes.
4. Define an additive adapter and migration/rollback plan that preserves all existing task, event, checkpoint, approval, idempotency and memory records.
5. Add deterministic restart/replay and idempotency tests against a disposable database before any production configuration.
6. Keep provider calls disabled in offline acceptance tests.

## Verification boundary

This run performed source, package metadata and official documentation review only. No dependency was installed, no lockfile or application source was changed, no database was accessed or migrated, and no provider API was called. No test or build is claimed as run.

## Costs

- New dependencies: none.
- New infrastructure: none.
- Provider/API usage: none.
- Direct incremental spend: **$0**. GitHub Actions account-level billing is not verified.

## Next

The next engineering increment should address the actual release-blocking core issue: bind privileged operator lifecycle methods to an authenticated, non-forgeable actor capability and mandatory `operator:manage`, with omitted/forged/revoked/under-scoped negative tests and SQLite/PostgreSQL parity. Keep Studio PR #13 draft and do not deploy.
