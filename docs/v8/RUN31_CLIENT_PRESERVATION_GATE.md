# Run 31 — 2026-12-17 — cross-repository client preservation gate

## Finding

A fresh read of the owned core repository `soueilouay-creator/uneXxxx` on its default branch confirms that its README explicitly excludes the previous phone/PWA app, mobile routes, service workers, install prompts, mobile workspace and phone-specific tests, and excludes the separate Node.js AI Studio server and gateway bridge.

That is an architectural conflict with the V8 owner's non-negotiable preservation requirement for the existing Studio UI, endpoints, mobile PWA, local projects, conversations, memories, settings, backups and integrations. The Studio repository itself still contains the preserved Node.js 22 gateway, Docker/Render configuration, source bundle, TAAFT integration and PWA client. The V8 feature branch has a separate draft PR #13; the core and Studio repositories are not yet proven to share an authenticated, backwards-compatible API boundary.

## Decision

Do not replace, retire, rebind or redirect the Studio/PWA to the core command center. Do not merge the core's exclusion decision into the product architecture. The core may remain the orchestration/control-plane candidate only after a versioned client contract, identity boundary, feature parity plan, data-preservation proof and rollback path are independently verified.

No client integration, endpoint change, deployment, database mutation, IndexedDB migration or user-data operation is authorized by this audit. Existing clients and their data remain authoritative until a safe additive bridge is proven.

## Verification performed

- Re-read Studio README, Dockerfile, server.js and render.yaml on the current V8 feature branch.
- Re-read core README on its current default branch.
- Confirmed the Studio Docker build still reconstructs the preserved `source.tar.gz.b64` archive, overlays tracked gateway files and includes `mobile-release/`.
- Confirmed the core README's explicit exclusions conflict with the owner's client-preservation gate.
- This is a source/documentation audit only. No application tests or live API/provider calls were run.

## Release impact

This is a release blocker, not a completed integration. Required before any cutover: documented versioned API contract; authenticated service-to-service identity; client compatibility tests; PWA parity; export/restore and IndexedDB read-back evidence; production backup/restore; staged rollback; and explicit proof that existing routes remain functional.

## Preservation and cost

No existing source, user data, browser storage, database, secrets, deployment, integration or branch was deleted or modified. No dependencies or infrastructure were added. No provider calls or billable generation occurred. Direct new spend: $0; account-level GitHub Actions billing remains unverified.

## Next increment

Inspect the current Studio PR #13 and core PR #19 exact heads and CI status, then define a minimal versioned read-only client contract without changing either production service.