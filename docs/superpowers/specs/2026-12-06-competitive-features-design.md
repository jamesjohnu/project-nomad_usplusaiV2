# Competitive features roadmap — design

**Date:** 2026-12-06
**Source:** `reports/Offline knowledge server competitors.md` (competitive benchmark)
**Status:** User chose "just dive in, use the report's priority order; don't worry about divergence from upstream." Every decision below not stated by the user is the planner's call, marked as such.

## Intent

Close the gaps the benchmark found between this NOMAD fork and its strongest rivals, in the report's priority order, while keeping what NOMAD already leads on: library-wired, evaluated RAG; curated content; managed auto-updates.

## Phases (priority order, from the report)

| # | Feature | Rival it answers | Plan file |
|---|---|---|---|
| 0 | Fork distribution: CI, installer, compose and updater publish/pull this fork's own images and files (added after review finding B1, verified: every one points at upstream Crosstalk today) | prerequisite for all | `plans/2026-12-06-0-fork-distribution.md` |
| 1 | Optional authentication | Umbrel 2.0 accounts, Cosmos MFA/OIDC, Open WebUI RBAC | `plans/2026-12-06-1-optional-auth.md` |
| 2 | Official ARM64 / Raspberry Pi 5 support + no-AI "Library mode" install profile | IIAB, Kiwix Hotspot, Prepper Disk, PREPD | `plans/2026-12-06-2-arm64-library-mode.md` |
| 3 | Wi-Fi hotspot mode | IIAB, Kiwix Hotspot, RACHEL, Prepper Disk | `plans/2026-12-06-3-wifi-hotspot.md` |
| 4 | Non-US map presets, offline place-name search, offline routing | IIAB maps, Off-Grid AI routing | `plans/2026-12-06-4-maps-search-routing.md` |
| 5 | Bigger app catalog + third-party catalog sources | IIAB 30+ apps, Umbrel 300+, CasaOS, Runtipi custom stores | `plans/2026-12-06-5-app-catalog.md` |
| 6 | Hybrid BM25 + dense retrieval and cross-encoder reranking | Open WebUI | `plans/2026-12-06-6-rag-hybrid-rerank.md` |

Each plan must produce working, tested software on its own. Dependencies (updated after review): every phase depends on Phase 0; Phase 3 (hotspot) depends on Phase 1 (auth), because a hotspot without sign-in hands admin rights to any Wi-Fi guest (finding H2); Phase 3 defines the host agent that later phases may reuse.

## Goals

1. **Auth (planner's call on shape):** opt-in, **off by default** so existing installs and NOMAD's "open on a trusted LAN" model are unchanged. When on: one admin account created in a first-run flow, optional extra accounts with role `admin` or `user`; admin-only for settings, installs, deletions, updates, custom containers and any mutating API; a toggle for whether unauthenticated visitors may read the library, maps and chat (default: may read). Built on `@adonisjs/auth` (already a dependency, not configured) with the session guard (session middleware currently commented out in `admin/start/kernel.ts`). Password reset via an `ace` CLI command run on the host. Rate-limit login.
2. **ARM64 + Library mode:** multi-arch (`linux/amd64,linux/arm64`) images for the admin app and every sidecar built in this repo; installer accepts `aarch64`; target hardware Raspberry Pi 5 (8 GB) with NVMe or USB SSD. "Library mode" is an install/settings profile with no Ollama/Qdrant: AI surfaces hidden, RAG jobs not scheduled, Supply Depot hides apps whose images lack arm64. x86 behaviour must not regress.
3. **Wi-Fi hotspot:** opt-in from Settings; the host's spare Wi-Fi interface becomes an access point (SSID/password set by the user), clients get DHCP and resolve a local name (e.g. `nomad.lan`) to the server; never touches the interface carrying the host's current default route.
4. **Maps:** (a) curated non-US region presets using the existing country-extract machinery (no new hosting); (b) offline place-name search over installed regions, built from data already on disk (place/POI labels inside the installed PMTiles) into a local full-text index; (c) offline routing as an optional, separately installed component, sized per region.
5. **App catalog:** add roughly 10 offline-capable apps that rivals ship (selection criteria: works offline, maintained, arm64 image available, fits the survival/education/household audience); support adding third-party catalog sources (a URL or file of app definitions in the existing service format) with the same safety guard used for custom containers.
6. **RAG:** add sparse BM25-style retrieval fused with dense results and an optional local cross-encoder reranker. **Ship only if** the existing eval harness (`node ace eval:retrieval`, 99-question golden set; current default recall@5 0.991, precision@5 0.524) shows no recall loss and a precision gain; keep the current pipeline as the fallback and a setting to switch.

## Non-goals

- Protecting bundled third-party apps that listen on their own ports (Kiwix, Kolibri, Jellyfin...) behind NOMAD auth. Document the limitation; network controls remain the answer there.
- Selling hardware, hosting new content mirrors, or a translated UI (not in the report's top six).
- Internet-facing hardening beyond what auth gives; NOMAD remains a LAN appliance.

## Anti-goals (fail even if it "works")

- Any feature that needs internet at runtime after its content is downloaded.
- Locking out an existing install on upgrade (auth must default off; migrations must be additive).
- Making the x86 + GPU AI path slower or less accurate.

## Global constraints

- Stack: AdonisJS 6 + TypeScript backend, React/Inertia frontend, Lucid migrations in `admin/database/migrations/`, settings in `KVStore`, background work on BullMQ queues.
- Tests: `node:test` unit specs in `admin/tests/unit/*.spec.ts` (run with `npm run test:unit` in `admin/`); pure decision logic goes in `admin/app/utils/*` so it is unit-testable without Docker/DB, as the codebase already does (e.g. `kb_ingest_decision.ts`).
- Every behaviour change is opt-in or invisible to existing installs.
- Host-level actions from the containerised admin app go through an explicit, narrow mechanism with an allowlisted request contract validated on the host side. (Correction from planning: existing containers already mount more than this implies — the disk collector mounts `/:/host:ro` and the admin app has `docker.sock` — so no new mechanism may assume the admin app is trusted; Phase 3 uses a host systemd agent for this reason.)
- Any feature that widens who can reach the admin UI (e.g. the hotspot) must not hand admin rights to unauthenticated clients (review finding H2, verified: custom apps can mount paths outside storage with only a warning, `custom_app_guard.ts:100-104`).
- Each plan ends with docs updates under `admin/docs/` and a README/FAQ line where user-visible.

## What is left to each planner

Exact files, names, signatures, tests and task order within each phase, following existing code patterns.

## Review outcome (2026-12-06)

Each plan was adversarially reviewed against the code by an independent reviewer (`docs/superpowers/reviews/`). The coordinator re-checked every blocker and the top major findings in the code before sending them back. Planners re-opened the evidence for every other finding, and each plan ends with a "Review disposition" table.

| Phase | Plan tasks | Findings (blocker / major / minor) | Rejected or partly rejected | Blockers that changed the plan |
|---|---|---|---|---|
| 0 Fork distribution | 7 | 17 (1 / 9 / 7) | none | Fork could never offer an update: releases URL is upstream-only and the fork has no tags. Now routed through the distribution module, with the version line seeded from v1.35.2. |
| 1 Optional auth | 9 | 18 (1 / 8 / 9) | none | Production cookies are `secure`, so login broke over plain-HTTP LAN. All cookies are now explicitly non-secure, with a test. |
| 2 ARM64 + Library mode | 11 | 12 (1 / 5 / 6) | none | Images only published upstream; this became Phase 0. |
| 3 Wi-Fi hotspot | 8 | 12 (0 / 4 / 8) | H10 in part | Hotspot without sign-in gave admin to Wi-Fi guests. It now requires Phase 1, and the guard hard-blocks the agent's paths. |
| 4 Maps | 15 | 28 (2 / 10 / 16) | none | Valhalla needed internet to build; Valhalla port clashed with Homebox. Speed downloads are off with a `--network none` test, and the port moved to 8600 (reserved in Phase 5 too). |
| 5 App catalog | 13 | 24 (2 / 10 / 12) | none | Third-party apps could reach the admin API and force past the guard; refresh silently swapped images. Now: own network, sign-in required, no `force`, digest pins and reviewable diffs. |
| 6 Hybrid RAG | 10 | 24 (2 / 13 / 9) | R12, R21 in part | Gate could be passed by tuning on the gate set; migration could lose in-flight writes. Now: seeded 5-fold CV on held-out folds, dual-write from start, two-way reconcile, resume. |
| Cross-plan | — | 2 (0 / 1 / 1) | — | — |

Totals: 137 findings, 9 blockers, all resolved in the plans. Build order: 0 → 1 → (2, 4, 5, 6 in any order) → 3 (needs 1). Items the reviews could not verify from this environment (Pi hardware behaviour, some registry tags, libzim arm64 layout, symlink-following in bind mounts) are explicit verification steps in their plans, not assumptions.
