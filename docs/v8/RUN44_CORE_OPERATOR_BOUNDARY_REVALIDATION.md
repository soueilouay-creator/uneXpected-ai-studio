# Run 44 — cross-repository operator boundary revalidation

**Date:** 2026-12-31  
**Scope:** Phase 5 — trusted operator identity at HTTP/MCP boundaries.  
**Disposition:** security gap confirmed; no unsafe privileged endpoint was enabled.

## Fresh repository state

- Studio repository default branch: `main`.
- Studio feature branch: `upgrade/v8-foundation`, exact head `493ed796febf40585be312fea017ee611b060f88`.
- Studio draft PR #13 remains open and unmerged: https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13.
- Core repository: `soueilouay-creator/uneXxxx`.
- Core draft PR #19 remains open and unmerged, head `f4232730a90c2a32268e417a650314768c975ad4`: https://github.com/soueilouay-creator/uneXxxx/pull/19.
- A rollback branch was created from the exact Studio head before this documentation increment: `backup/v8-foundation-pre-run44-core-boundary-20261231`.

## Core source revalidation

Inspected the PR #19 source at `upgrade/v8-recovery-inspection-20261126`:

- `unexpected_runtime/operator_identity.py`: `_actor()` permits `actor_operator_id=None`; service methods accept that optional argument. It validates an asserted actor is active, but does not authenticate the caller or establish `operator:manage`.
- `OperatorIdentityService.authorize()` validates credential hash, expiry, revocation, operator status and required scope, and writes an access-attempt audit row. This is a useful credential service foundation.
- `unexpected_runtime/http_api.py`: the HTTP facade's `authorize()` validates the shared runtime bearer token. `authorize_readonly()` permits the separate read-only token for the bounded recovery-inspection path. The inspected route code does not resolve a named operator principal from a trusted request context.
- `unexpected_runtime/mcp_server.py`: MCP transport remains behind the runtime service token; no verified per-human principal is established by that transport.
- The invocation payload parser accepts an `ApprovalContext` shape including an `approver` label. The coordinator also has a configured `ApprovalVerifier` and bound approval path. Therefore the label must never be treated as proof by itself; the actual verifier and execution binding remain authoritative and need dedicated HTTP-level negative tests.
- No remote operator provisioning endpoint was found in the inspected HTTP route map. Do not add one until a trusted identity provider/session contract exists.

## Security decision

Do not retrofit identity by trusting a JSON actor field, the shared runtime token, or the `approver` display string. The next source-code change must define an immutable trusted principal supplied by host authentication middleware (or another verified host context), then enforce `operator:manage` at each privileged operation. Provisioning methods must reject missing actor context when called from a remote boundary, while retaining an explicitly isolated local bootstrap path if required.

Required regression coverage before enabling any such route:

1. Missing, malformed, forged, expired, revoked and suspended credentials are denied.
2. A valid operator without `operator:manage` is denied.
3. Caller-supplied actor/approver fields cannot override the trusted principal or verifier result.
4. Approval is bound to exact action, resource, payload digest, execution binding and idempotency key.
5. Audit persistence failure prevents the protected mutation.
6. The same denial rules hold through both HTTP and MCP entry points.
7. Existing shared-token read-only and ordinary task behavior remains backwards compatible.

## CI evidence rechecked

- Studio exact-head push run `52660585316` (head `493ed796febf40585be312fea017ee611b060f88`): mobile integration job completed successfully. Steps included archived asset restoration, syntax checks, authenticated gateway tests, real Chromium IndexedDB backup/restore and Docker image build.
- Studio exact-head PR run `52660592581`: same mobile integration job completed successfully.
- Studio exact-head TAAFT push `52660585352` and PR run `52660592548`: both completed successfully, including syntax and TAAFT integration test steps.
- Core PR #19 run `51712930129` is still the latest workflow run found for exact head `f4232730a90c2a32268e417a650314768c975ad4`. All three jobs completed successfully: runtime tests, renderer E2E and PostgreSQL 17 release proof. This is 2026-12-25 evidence, not a fresh run against a newer core commit. The workflow step metadata did not expose exact test totals in this read-back.

## Preservation and cost

- No runtime source, test, dependency, database, migration, user data, IndexedDB, memory, settings, backup, secret, TAAFT configuration or deployment changed.
- No files deleted. No provider calls, paid generation or new infrastructure.
- Direct incremental spend: $0. GitHub Actions account-level billing remains unverified.
- No live operator credentials or private records were accessed.

## Remaining blockers

Trusted actor resolution is not integrated into the core HTTP/MCP boundary. Approval verification and action binding need explicit HTTP/MCP negative tests. Core CI evidence is dated 2026-12-25. Production durability, live provider compatibility, full observability/evaluation, sandbox and deployment/rollback gates remain open.

## Next increment

Implement the trusted-principal adapter and fail-closed scope enforcement in the core feature branch, with HTTP-level denial tests. Do not enable remote operator administration or reconciliation writes until those tests pass on the exact head.
