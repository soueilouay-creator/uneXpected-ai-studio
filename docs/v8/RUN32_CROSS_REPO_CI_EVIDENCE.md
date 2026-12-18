# Run 32 — 2026-12-18 — cross-repository PR and CI evidence

## Scope

Re-check the existing Studio integration foundation and the separate Python core recovery-inspection pull request. This increment is an evidence audit only; it does not authorize merging, service wiring, migrations, or deployment.

## Canonical repository state

### Studio

- Repository: `soueilouay-creator/uneXpected-ai-studio`
- Default branch: `main`
- Existing V8 branch: `upgrade/v8-foundation`
- Existing draft PR: [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13)
- PR head: `7298e4beedac1c328225f16863a0869848c69699`
- Base: `main`, base SHA reported by GitHub: `6f5bc823e1ffd9284abae7dbbb6c1dae97ebf90b`
- PR remains open, draft, and mergeable according to current PR metadata. No merge performed.

Exact-head GitHub Actions workflow runs for the pull_request event:
- Phone integration: run [49958550574](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49958550574), completed, conclusion success.
- TAAFT integration: run [49958550570](https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/49958550570), completed, conclusion success.

The combined commit-status endpoint returned an empty statuses array; the two successful workflow-run records above are the available CI evidence. Detailed job/test counts were not retrieved and are not inferred.

### Python core

- Repository: `soueilouay-creator/uneXxxx`
- Default branch: `main`
- Existing branch: `upgrade/v8-recovery-inspection-20261126`
- Existing draft PR: [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19)
- PR head: `f99968df5df4e942c548e9bc5219e18ea791fea4`
- PR remains open and draft; no merge performed.

Exact-head GitHub Actions workflow run for the pull_request event:
- V8 command center CI: run [46799817267](https://github.com/soueilouay-creator/uneXxxx/actions/runs/46799817267), completed, conclusion success.

The PR proposes a read-only sanitized recovery-inspection helper. Source inspection confirms it explicitly reports that automatic replay is not permitted and that inspection is not authorization. It reads workflow checkpoints/stages and linked task/approval evidence; it is not wired to the HTTP API, UI, scheduler or worker. The PR's claimed full CI success is verified at the workflow-run level only; exact test counts were not retrieved in this increment.

## Integration decision

The two repositories remain separate products with no verified shared authenticated transport contract. The core's operator identity document explicitly says its identity/credential foundation is not wired to the HTTP API, MCP, Studio UI or shared-token authorization path, and that actor attribution is not itself operator authorization.

Therefore:
- Do not connect Studio to the core's administrative or recovery operations yet.
- Do not expose core operator provisioning methods through Studio or MCP.
- Do not merge either draft PR as a release step.
- Preserve Studio's existing Node gateway, PWA, IndexedDB data, archive, TAAFT allowlist and routes.
- Keep recovery inspection diagnostic-only; no retry, replay, release, SQL repair or external side effect may be inferred from its output.

## Preservation and cost

- A rollback branch was created before this documentation addition: `backup/v8-foundation-pre-run32-cross-repo-ci-20261218`, anchored at the pre-change Studio V8 head above.
- No existing source file was modified; this is a new additive document.
- No user data, IndexedDB, database, secrets, hosted configuration, deployment or integration was changed.
- No dependency, infrastructure, provider request or billable generation was used.
- Direct new spend: $0. GitHub Actions account-level billing remains unverified.

## Remaining blockers

- Trusted operator bootstrap, authenticated actor context and enforced `operator:manage` scope at every privileged service boundary.
- Shared versioned Studio/core API contract with service identity and compatibility tests.
- Active authorized PostgreSQL, backup and independent restore evidence.
- Authorized live provider compatibility tests.
- MCP identity/scopes, prompt-injection defenses, approval enforcement and audit security tests.
- End-to-end observability/evaluation and constrained engineering sandbox.
- Full release/rollback gate, including production Auto-Deploy guard verification.

## Next increment

Inspect the exact CI job steps/log summaries for both PR heads, then choose one isolated security or compatibility test gap that can be closed without connecting production services. Do not merge or deploy while the existing production Auto-Deploy guard remains unverified/active.
