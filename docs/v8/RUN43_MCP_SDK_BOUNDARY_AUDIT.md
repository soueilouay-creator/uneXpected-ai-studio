# Run 43 — MCP SDK boundary and authorization compatibility audit

**Date:** 2026-12-30  
**Scope:** Phase 5 — MCP security / cross-runtime compatibility. This is a bounded architecture and source-compatibility audit; no runtime migration is proposed.

## Fresh repository state

- Studio repository: `soueilouay-creator/uneXpected-ai-studio`.
- Default branch observed through repository commit search: `main` at `6f5bc823e1ffd9284abae7dbbb6c1dae97ebf90b`.
- Existing V8 feature branch: `upgrade/v8-foundation`; draft PR #13 remains open and unmerged.
- Created rollback branch `backup/v8-foundation-pre-run43-mcp-sdk-audit-20261230` from the current feature-branch head before this additive documentation write.
- Core repository: `soueilouay-creator/uneXxxx`; PR #19 remains open and draft. Its known tested head is `f4232730a90c2a32268e417a650314768c975ad4`.

## Current source facts

- The Python core's `requirements.txt` pins `mcp==2.3.0`; its MCP server is implemented in `unexpected_runtime/mcp_server.py` using the Python MCP server API.
- The Python HTTP facade's `/mcp` transport is additionally gated by the existing shared runtime bearer token. That token authenticates the runtime service boundary; it does not resolve a named human operator or prove `operator:manage`.
- The Node Studio and Python core are separate runtimes. The official MCP TypeScript SDK is not a drop-in replacement for the Python server package and should not be introduced as a second server implementation merely to satisfy a language preference.
- The current Python MCP tools are bounded and the sales workflow explicitly constrains output to internal draft work; that is not equivalent to per-person identity, tool-level human approval, or complete audit enforcement.

## Current upstream SDK finding

The official MCP TypeScript SDK repository identifies v2 as its stable release line implementing the 2026-07-28 MCP specification; v1.x remains a maintenance line for the earlier 2025-11-25 specification. Its v2 authorization guidance describes a resource-server pattern that verifies access tokens issued by a separate authorization server and enforces required scopes. The SDK does not itself establish the uneXpected human identity or approval authority.

References:
- https://github.com/modelcontextprotocol/typescript-sdk
- https://ts.sdk.modelcontextprotocol.io/v2/serving/authorization
- https://github.com/modelcontextprotocol/python-sdk

## Decision

1. Keep the current Python MCP server and its pinned dependency in place for this increment; do not migrate or duplicate the core MCP server.
2. If a Node-native MCP server/client is later required, evaluate the official TypeScript SDK v2 packages as a separate adapter, pinned to a reviewed release and covered by protocol/authorization compatibility tests.
3. Regardless of SDK, bind every privileged request to a verified operator principal from a trusted authentication context. Never accept a request-body actor ID or approver string as proof of identity or approval.
4. Enforce scope at each protected operation, bind approval to action/resource/payload digest and idempotency key, and persist the authorization and execution audit atomically before exposing write-capable MCP tools.
5. Keep the current remote MCP surface restricted; no operator administration or reconciliation write tool is authorized by this audit.

## Verification and limits

- Read back the core `requirements.txt`, `unexpected_runtime/http_api.py`, `unexpected_runtime/mcp_server.py`, operator identity service and operator identity tests through GitHub.
- Rechecked the core PR #19 workflow run `51712930129`: completed successfully; it remains the last cited core PR-head CI evidence. Its successful runtime, renderer and PostgreSQL jobs do not prove the missing trusted HTTP/MCP actor boundary.
- No dependency installation, test run, source edit, schema change, provider request, database access, production setting change or deployment occurred in this audit.
- No user data, IndexedDB records, memories, settings, backups, source archive or existing integration was changed. No files were deleted.
- Direct incremental spend: $0. GitHub Actions account-level billing remains unverified.

## Remaining security gate

Do not enable privileged MCP operations until tests prove denial for absent, malformed, forged, expired, revoked, suspended and under-scoped operator credentials at every privileged route/tool; prove caller-supplied actor/approver fields cannot override trusted context; and prove audit persistence failure prevents protected mutations.

## Next

Implement the trusted operator principal and mandatory scope boundary in the owning Python core repository, beginning with a fail-closed facade and deterministic negative tests. Do not wire it into production or expose new remote write tools until exact-head CI passes.
