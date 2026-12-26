# Run 35 — 2026-12-22 — cross-repository operator authorization revalidation

## Scope and current refs

- Canonical Studio repository: `soueilouay-creator/uneXpected-ai-studio`; default branch `main` at `6f5bc823e1ffd9284abae7dbbb6c1dae97ebf90b`.
- Studio feature branch: `upgrade/v8-foundation`, pre-run head `28678fe9a49b2ad272b94750342bb9ad27645c93`.
- Studio PR #13 remains open, draft, unmerged and mergeable: https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13.
- Rollback ref created before this documentation change: `backup/v8-foundation-pre-run35-core-auth-recheck-20261222` at `28678fe9a49b2ad272b94750342bb9ad27645c93`.
- Separate core repository default branch remains `main` at `2828fe281b60ea0a343b24973b411bbad650e93e`. Its recovery-inspection PR #19 is still open/draft/unmerged; current head is `f7b972c152b672741957316fb369b2580f8c38a2`: https://github.com/soueilouay-creator/uneXxxx/pull/19.

## Revalidation result

The current core PR #19 adds a read-only recovery-inspection helper. Its own PR description explicitly states that the helper is not wired to HTTP, UI, scheduler or worker and that it never authorizes automatic replay. This is useful recovery visibility, not operator authentication or authorization.

Re-read of `unexpected_runtime/operator_identity.py` on the current PR head confirms:
- `_actor(connection, actor_operator_id)` returns successfully when actor ID is omitted.
- When an ID is supplied, the guard checks only that the operator exists and is active.
- The privileged lifecycle methods still accept optional caller-supplied actor IDs; the supplied ID is therefore not proof of authenticated identity.
- No mandatory `operator:manage` check is enforced by that lifecycle guard.
- Existing `authorize()` is a separate credential-scope check and is not bound as a non-forgeable actor capability to those lifecycle calls.

The existing SQLite tests cover credential hashing, scoped authorization, expiry/revocation/suspension, rotation, concurrency, audit-failure rollback, and additive legacy-row preservation. They do not establish rejection of omitted, forged, or active-but-underprivileged actors at each privileged lifecycle method. The current PR #19 does not claim to fix this.

## Integration decision

**Keep the operator lifecycle API unexposed from Studio, HTTP and MCP.** Do not copy or adapt the service into Studio yet. The minimum prerequisite is a core-owned, non-forgeable authenticated actor context enforced inside every privileged lifecycle method, with explicit `operator:manage` scope, trusted bootstrap separated from ordinary calls, transaction-bound audit, and negative tests for omitted/forged/revoked/under-scoped actors. Require SQLite and PostgreSQL parity before reconsidering integration.

## Exact Studio CI evidence on the pre-run head

For Studio commit `28678fe9a49b2ad272b94750342bb9ad27645c93`, both existing workflow families completed successfully on push and pull_request:
- Phone Integration push: https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50711950815
- Phone Integration PR: https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50711957756
- TAAFT push: https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50711950698
- TAAFT PR: https://github.com/soueilouay-creator/uneXpected-ai-studio/actions/runs/50711957784

The TAAFT PR job record confirms all steps succeeded, including JavaScript syntax and TAAFT integration tests. The run summaries do not expose numeric test counts. This is limited CI evidence; it is not evidence of the V8 completion gate.

## Preservation and cost

- Documentation-only addition. No existing source, test, workflow, schema, database, live IndexedDB, memory, settings, backup, secret, TAAFT allowlist, hosted setting or deployment was changed.
- No file was removed; no dependency or infrastructure was added.
- No provider/API call or billable generation was made. Direct new spend: $0. GitHub Actions account-level billing remains unverified.
- No production deploy, merge, external publication or customer-facing action was performed.

## Open release blockers

- Authenticated operator identity and mandatory service-boundary `operator:manage`.
- Trusted bootstrap and HTTP/MCP identity integration.
- Production durable execution and independently verified PostgreSQL backup/restore.
- Authorized OpenAI, Anthropic and third-provider compatibility tests without unapproved spend.
- MCP allowlist/scope/approval/audit and prompt-injection security tests.
- Model/tool trajectory, latency, error and cost observability plus reproducible Promptfoo-equivalent evaluation.
- Constrained engineering sandbox, complete regression/license/security audit, rollback rehearsal and release candidate.
- Render Auto-Deploy safety remains unverified; keep PR #13 draft and do not merge/deploy.

## Next

Implement and test the core-owned authenticated actor capability with negative tests and SQLite/PostgreSQL parity. Reconsider Studio integration only after that gate passes.
