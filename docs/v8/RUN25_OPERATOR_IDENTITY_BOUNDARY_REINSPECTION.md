# Run 25 — operator identity boundary reinspection

**Date:** 2026-12-11  
**Studio repository:** `soueilouay-creator/uneXpected-ai-studio`  
**Studio branch:** `upgrade/v8-foundation`  
**Studio PR:** [#13](https://github.com/soueilouay-creator/uneXpected-ai-studio/pull/13)  
**Core repository:** `soueilouay-creator/uneXxxx`  
**Core PR:** [#19](https://github.com/soueilouay-creator/uneXxxx/pull/19)

## Scope and result

Rechecked the current core operator identity implementation rather than treating the prior audit as current. The service is a useful additive credential/audit foundation, but it is not yet a secure human-operator authorization boundary.

## Evidence from current core feature branch

Inspected on `upgrade/v8-recovery-inspection-20261126`, PR #19 head `f99968df5df4e942c548e9bc5219e18ea791fea4`:

- `unexpected_runtime/operator_identity.py` defines per-operator credentials, hashed token storage, explicit scopes, expiry/revocation, append-only access-attempt audit and transactional audit failure behavior.
- Its private `_actor(connection, actor_operator_id)` returns successfully when the actor ID is omitted. When supplied, it checks only that the named operator exists and is active.
- The privileged lifecycle methods `create_operator`, `issue_credential`, `rotate_credential`, `revoke_credential` and `set_operator_status` accept optional `actor_operator_id`; the inspected methods call this attribution check, not a capability object or an enforced `operator:manage` authorization decision.
- `docs/v8/OPERATOR_IDENTITY_AND_AUDIT.md` explicitly describes actor ID as audit attribution and says the service is not wired into HTTP/MCP or a human login flow.
- `unexpected_runtime/http_api.py` still does not resolve an authenticated human actor and bind that actor to the lifecycle service. A client-provided actor ID must therefore not be trusted as proof of identity.

## Security decision

Do not expose operator provisioning or credential lifecycle methods through HTTP, MCP, Studio UI, or agents. Keep the current service as a trusted local bootstrap foundation only. The remediation must be implemented in the core repository as one cohesive change: an unforgeable server-created actor context derived from verified authentication, mandatory `operator:manage` checks at the service boundary, and negative tests proving omitted, forged, suspended and under-scoped actors fail closed. Bootstrap must be a private one-time trusted path, not a public route or caller-supplied actor ID.

## Preservation and cost

- Reconfirmed Studio default branch `main`, V8 branch `upgrade/v8-foundation`, and PR #13 open/draft/unmerged.
- Created rollback branch `backup/v8-foundation-pre-run25-identity-review-20261211` at the exact pre-run Studio head `f0d6a9caada7de70d32c82cfff498d9e0b06f1ad`.
- No application/core source, tests, schemas, databases, user data, IndexedDB, memories, settings, backups, credentials, TAAFT allowlist, hosted settings or deployments changed.
- No tests were run because this increment is a read-only security reinspection and documentation record; no remediation or test pass is claimed.
- No dependencies, infrastructure or provider API calls. New spend: $0. GitHub Actions account-level billing remains unverified.

## Remaining blockers

Authenticated actor capability and service-boundary `operator:manage`; trusted bootstrap; HTTP/MCP identity integration; hosted DNS/TLS/auth and verified PostgreSQL backup/restore; authorized OpenAI, Anthropic and third-provider compatibility; MCP permission/prompt-injection/secret-isolation tests; observability/evaluation; sandbox; full regression, dependency/license/security audit, tested rollback and release candidate. Studio Auto-Deploy must be rechecked before any merge/deployment; PR #13 remains draft.

## Next increment

Implement the actor capability and mandatory scope checks in a dedicated core feature branch, preserve the existing provisioning/storage API only behind that trusted capability, and add fail-closed tests for omitted/forged/underprivileged actors before any Studio integration.
