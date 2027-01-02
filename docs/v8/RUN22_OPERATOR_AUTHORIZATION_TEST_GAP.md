# Run 22 — operator authorization negative-test gap

**Date:** 2026-12-08  
**Studio branch:** `upgrade/v8-foundation`  
**Core repository:** `soueilouay-creator/uneXxxx`  
**Inspected core branch:** `upgrade/v8-recovery-inspection-20261126`

## Fresh repository evidence

- Studio default branch remains `main`; V8 work remains on the existing `upgrade/v8-foundation` branch and draft PR #13 remains open.
- Run 21 documentation commit: `e22814d5a85c74de4b55c1120286eba42d0d2f01`.
- GitHub compare of that commit against `main`: 122 commits ahead, 0 behind; 35 changed paths, no deleted paths.
- The commit-status API returned no status records. This is not evidence of a green CI run.
- Rollback branch created before editing the run log: `backup/v8-foundation-pre-run22-operator-test-gap-20261208`, based on the Run 21 commit.

## Core test coverage inspected

The existing `tests/test_operator_identity.py` contains coverage for:

- credential hashing and raw-token non-disclosure;
- scoped authorization allow/deny and invalid credentials;
- expiry, revocation and suspended operators;
- credential rotation and concurrent authorization;
- audit-write failure rollback;
- append-only guards and preservation of legacy task and memory rows.

The existing test setup creates an operator and issues credentials using administrative methods without an authenticated actor. The implementation's administrative methods still accept optional `actor_operator_id`; `_actor()` accepts omission and, when supplied, checks only active status. The separate `authorize()` result is not required as a capability by those administrative methods.

## Missing security acceptance tests

No test was found proving that administrative methods reject:

1. an omitted actor;
2. an actor ID forged in untrusted caller data;
3. an active operator without `operator:manage`;
4. an authorization result or capability reused across a different service/store.

A future positive test must prove that a verified `operator:manage` capability succeeds and that its verified subject is bound to the same transaction as the append-only audit record. Audit failure must roll back the protected change. One-time bootstrap must remain private and separately gated.

## Decision

Keep the Studio integration blocked. Do not add a Studio-side actor-ID field or route around the core authorization boundary. Implement the capability and tests together in the core repository, preserving the existing trusted bootstrap path only as a private internal mechanism. Run the focused Python suite and PostgreSQL 16/17 parity CI before exposing any administrative operation.

## Run outcome and preservation

This was a source-and-test audit plus additive documentation. No core source/tests, Studio application code, user data, PWA/IndexedDB, database/schema, credentials, provider settings, TAAFT allowlist, hosted configuration or deployment changed. No dependency, infrastructure, provider request or billable generation was used. No tests/CI were run by this documentation-only increment; GitHub Actions account billing remains unverified.
