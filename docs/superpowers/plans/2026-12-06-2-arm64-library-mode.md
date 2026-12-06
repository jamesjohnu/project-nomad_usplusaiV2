# ARM64 / Raspberry Pi 5 support + Library mode Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship official `linux/arm64` images and an installer that accepts `aarch64` (target: Raspberry Pi 5, 8 GB, NVMe/USB SSD), plus an opt-in no-AI "Library mode" install profile, without changing anything on existing x86 installs.

**Architecture:** Two pure decision modules in `admin/app/utils/` (install profile; per-service platform support) hold every rule and are unit-tested. A new `services.supported_platforms` column (seeded from one constants map) lets `SystemService.getServices` hide catalog apps that have no image for the host's architecture, and `DockerService` refuses to install them. Library mode is one KVStore key (`system.installProfile`), seeded from an installer-written marker file, read by `InstallProfileService`; it gates AI at the few choke points that already exist (`DockerService.getServiceURL`, the install preflight, remote-Ollama config, benchmark start). CI builds the admin image natively on amd64 + arm64 runners and merges the digests; the alpine sidecars build multi-arch under QEMU.

**Tech Stack:** AdonisJS 6, Lucid, VineJS, React/Inertia, `node:test`, bash, GitHub Actions (`docker/build-push-action@v7`, `docker/setup-buildx-action@v3`, `docker/setup-qemu-action@v3`), `ubuntu-24.04-arm` runners.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Goal 2)

**Depends on:** `docs/superpowers/plans/2026-12-06-0-fork-distribution.md` (Phase 0). Phase 0 owns image namespaces, the installer's URL constants (`NOMAD_GITHUB_REPO`, `NOMAD_RAW_BASE_URL`, `NOMAD_IMAGE_PREFIX`), compose image lines, the updater's tag rewrite, workflow tags/build-args/authorization, and `release.yml`. This plan only adds platforms, the arm64 build path and arm64/profile logic on top; it never writes a `ghcr.io/crosstalk-solutions` or upstream raw URL. Merge order for `install/install_nomad.sh`: Phase 0 → Phase 2 → Phase 3.

## Global Constraints

- Platforms: `linux/amd64,linux/arm64` for the admin app and every sidecar built in this repo **that can run on arm64**. `nomad-translate` stays `linux/amd64` (Bergamot's intgemm is x86-only; see `install/nomad-translate/Dockerfile:3-7`). This is a deliberate deviation from the spec.
- Target hardware: Raspberry Pi 5 (8 GB) with NVMe or USB SSD, 64-bit Raspberry Pi OS (Debian 12/13 based) or Ubuntu 24.04+/26.04 arm64.
- "Library mode": no Ollama/Qdrant; AI surfaces hidden; RAG jobs never run; Supply Depot hides apps whose images lack arm64. x86 behaviour must not regress.
- Every behaviour change is opt-in or invisible to existing installs: unset `system.installProfile` with no marker file resolves to `'full'`; on amd64 nothing is hidden.
- Migrations are additive (new nullable column only).
- Pure decision logic lives in `admin/app/utils/*.ts` with `node:test` specs in `admin/tests/unit/*.spec.ts`, run with `npm run test:unit` from `admin/`.
- Every new `/api` route must be wrapped in `documented(...)` (enforced by `admin/tests/functional/openapi.spec.ts`).
- Host-level actions go through existing narrow mechanisms (marker files in the storage volume, as `.nomad-gpu-type` already does); no new host mounts. Phase 2 introduces **no** host-access mechanism beyond this read-only, installer-written marker, so the spec's "Phase 3 depends on the host-access mechanism chosen in phase 2" (spec line 22) resolves to: Phase 3 defines its own.
- Naming: the existing code already uses "library mode" for Kiwix's library-XML config (`DockerService.migrateKiwixToLibraryMode`, `kiwix_library_service.ts`). In code, call the new concept the **install profile** (`InstallProfile = 'full' | 'library'`); "Library mode" is user-facing copy only.
- Ends with docs under `admin/docs/` and README/FAQ lines.

## Review Focus

1. **Existing x86 install upgrades** (no KV row, no marker): must resolve to `'full'`, show the same Supply Depot list, and wizard/benchmark/chat unchanged. Pinned in Task 1 (`resolveInstallProfile(null, null) === 'full'`) and Task 2 (`isCatalogEntryVisible` amd64 cases).
2. **An already-installed app the host cannot run** (e.g. `nomad_translate` on a disk moved from x86 to a Pi, or AI installed before switching): must stay visible so the user can uninstall it. Pinned in Task 2 (`installed: true` cases).
3. **Custom apps and catalog rows with unknown platforms** (`supported_platforms` null) and **Docker daemon unreachable** (host arch null): must stay visible, never silently hidden. Pinned in Task 2.
4. **Switching to Library mode while AI is installed or a remote Ollama URL is set**: must be refused with a message naming what to remove; switching back to Full is always allowed. Pinned in Task 1 (`checkProfileSwitch`).
5. **Malformed marker file / KV value** (`" Library\n"`, `"lite"`, empty): must parse case/whitespace-insensitively or be ignored, and KV must win over the marker. Pinned in Task 1 (`parseInstallProfile`, `resolveInstallProfile`).

---

## File Structure

| File | Responsibility |
|---|---|
| `admin/app/utils/install_profile.ts` (new) | `InstallProfile` type; parse/resolve/recommend; switch guard; allowed benchmark types; AI service list |
| `admin/app/utils/service_platforms.ts` (new) | parse `supported_platforms`; arch check; catalog visibility; registry-manifest → platform list |
| `admin/constants/service_platforms.ts` (new) | `SERVICE_PLATFORMS` map: curated service_name → `'amd64,arm64'` / `'amd64'` (single source for seeder) |
| `admin/database/migrations/1786100000001_add_supported_platforms_to_services.ts` (new) | nullable `supported_platforms` string column |
| `admin/app/models/service.ts` | `supported_platforms` column |
| `admin/database/seeders/service_seeder.ts` | seed + sync `supported_platforms` from `SERVICE_PLATFORMS` |
| `admin/commands/catalog/check_platforms.ts` (new) | `node ace catalog:check-platforms`: compare declared vs registry manifests (needs internet; dev/release tool) |
| `admin/app/services/install_profile_service.ts` (new) | read KV → marker → `'full'`; guarded `set` |
| `admin/app/services/docker_service.ts` | `getHostArch()`; install-preflight guard; `getServiceURL` AI gate |
| `admin/app/services/system_service.ts` | `getServices` arch/profile filter |
| `admin/app/controllers/system_controller.ts`, `admin/app/validators/system.ts`, `admin/start/routes.ts` | `GET/PUT /api/system/install-profile` |
| `admin/config/inertia.ts` | shared `installProfile` prop |
| `admin/app/controllers/{ollama,chats,settings,benchmark,easy_setup}_controller.ts`, `admin/commands/benchmark/run.ts` | Library-mode gates |
| `admin/inertia/pages/easy-setup/index.tsx`, `admin/inertia/pages/settings/system.tsx`, `admin/inertia/pages/settings/benchmark.tsx`, `admin/inertia/lib/api.ts` | profile step, profile card, system-only benchmark |
| `Dockerfile` | arm64 libzim fix (conditional) + native-module smoke check |
| `.github/workflows/build-admin-on-pr.yml`, `build-primary-image.yml`, `build-disk-collector.yml`, `build-sidecar-updater.yml` | arm64 PR build; multi-arch publish |
| `install/install_nomad.sh`, `install/tests/install_nomad_arch_test.sh` (new), `install/tests/install_nomad_preflight_test.sh` | arch/page-size/SD checks, `--profile`, marker |
| `install/tests/pi5_hardware_checklist.md` (new), `admin/docs/raspberry-pi.md` (new), `admin/docs/faq.md`, `FAQ.md`, `README.md`, `admin/docs/release-notes.md` | docs + manual hardware verification |

---

### Task 1: Install-profile decision module

**Files:**
- Create: `admin/app/utils/install_profile.ts`
- Test: `admin/tests/unit/install_profile.spec.ts`

**Interfaces:**
- Consumes: `SERVICE_NAMES` from `admin/constants/service_names.ts`; `BenchmarkType` from `admin/types/benchmark.ts`.
- Produces:
  - `export type InstallProfile = 'full' | 'library'`
  - `export const AI_SERVICE_NAMES: readonly string[]` = `[SERVICE_NAMES.OLLAMA, SERVICE_NAMES.QDRANT]`
  - `export function parseInstallProfile(raw: string | null | undefined): InstallProfile | null`
  - `export function resolveInstallProfile(kvValue: string | null, markerValue: string | null): InstallProfile`
  - `export function recommendInstallProfile(input: { hostArch: string | null; gpuType: string | null }): InstallProfile`
  - `export type ProfileSwitchInput = { ollamaInstalled: boolean; qdrantInstalled: boolean; remoteOllamaUrl: string | null }`
  - `export type ProfileSwitchResult = { ok: true } | { ok: false; reason: string }`
  - `export function checkProfileSwitch(target: InstallProfile, state: ProfileSwitchInput): ProfileSwitchResult` — checks `remoteOllamaUrl` **first** (configuring a remote server also sets the Ollama row `installed = true`, `ollama_controller.ts:462-464`), then local installs.
  - `export function resolveOllamaBaseUrl(input: { profile: InstallProfile; remoteUrl: string | null; localUrl: string | null }): string | null` — `null` in Library mode regardless of either URL; else trimmed remote (trailing `/` removed) if non-blank, else `localUrl`.
  - `export function checkSettingWrite(key: string, value: unknown, profile: InstallProfile): ProfileSwitchResult` — in Library mode refuses a non-blank `ai.remoteOllamaUrl` (reason: `"AI features are off in Library mode. Switch to the Full profile in Settings > System first."`); every other key/value, and clearing the URL, is `{ ok: true }`.
  - `export function allowedBenchmarkTypes(profile: InstallProfile): BenchmarkType[]`
  - `export function isAiServiceName(serviceName: string): boolean`

- [ ] **Step 1: Write the failing tests**

```ts
import * as assert from 'node:assert/strict'
import { test } from 'node:test'
import {
  parseInstallProfile, resolveInstallProfile, recommendInstallProfile,
  checkProfileSwitch, allowedBenchmarkTypes, isAiServiceName,
  resolveOllamaBaseUrl, checkSettingWrite,
} from '../../app/utils/install_profile.js'

const none = { ollamaInstalled: false, qdrantInstalled: false, remoteOllamaUrl: null }

test('parseInstallProfile is case/whitespace-insensitive and rejects junk', () => {
  assert.equal(parseInstallProfile(' Library\n'), 'library')
  assert.equal(parseInstallProfile('FULL'), 'full')
  for (const bad of ['lite', '', '   ', null, undefined]) assert.equal(parseInstallProfile(bad), null)
})

test('resolveInstallProfile: KV wins, then marker, then full', () => {
  assert.equal(resolveInstallProfile(null, null), 'full')            // existing installs
  assert.equal(resolveInstallProfile(null, 'library'), 'library')
  assert.equal(resolveInstallProfile('full', 'library'), 'full')
  assert.equal(resolveInstallProfile('garbage', 'library'), 'library')
  assert.equal(resolveInstallProfile(null, 'garbage'), 'full')
})

test('recommendInstallProfile: arm64 without a GPU -> library, everything else -> full', () => {
  assert.equal(recommendInstallProfile({ hostArch: 'arm64', gpuType: null }), 'library')
  assert.equal(recommendInstallProfile({ hostArch: 'arm64', gpuType: 'nvidia' }), 'full')
  assert.equal(recommendInstallProfile({ hostArch: 'amd64', gpuType: null }), 'full')
  assert.equal(recommendInstallProfile({ hostArch: null, gpuType: null }), 'full')
})

test('checkProfileSwitch refuses library while local AI or remote Ollama is configured', () => {
  assert.deepEqual(checkProfileSwitch('library', none), { ok: true })
  const a = checkProfileSwitch('library', { ...none, ollamaInstalled: true })
  assert.equal(a.ok, false); assert.match((a as any).reason, /Uninstall .*AI Assistant/)
  const q = checkProfileSwitch('library', { ...none, qdrantInstalled: true })
  assert.equal(q.ok, false)
  const r = checkProfileSwitch('library', { ...none, remoteOllamaUrl: 'http://10.0.0.5:11434' })
  assert.equal(r.ok, false); assert.match((r as any).reason, /remote/i)
  // Production shape: a remote URL also marks the Ollama row installed (ollama_controller.ts:462-464)
  const rp = checkProfileSwitch('library', { ollamaInstalled: true, qdrantInstalled: false, remoteOllamaUrl: 'http://10.0.0.5:11434' })
  assert.match((rp as any).reason, /remote/i)
})

test('resolveOllamaBaseUrl: Library mode yields no AI endpoint even with a remote URL', () => {
  assert.equal(resolveOllamaBaseUrl({ profile: 'library', remoteUrl: 'http://x:11434', localUrl: 'http://nomad_ollama:11434' }), null)
  assert.equal(resolveOllamaBaseUrl({ profile: 'full', remoteUrl: ' http://x:11434/ ', localUrl: 'http://l' }), 'http://x:11434')
  assert.equal(resolveOllamaBaseUrl({ profile: 'full', remoteUrl: '  ', localUrl: 'http://l' }), 'http://l')
  assert.equal(resolveOllamaBaseUrl({ profile: 'full', remoteUrl: null, localUrl: null }), null)
})

test('checkSettingWrite blocks setting a remote AI server in Library mode only', () => {
  assert.equal(checkSettingWrite('ai.remoteOllamaUrl', 'http://x:11434', 'library').ok, false)
  assert.equal(checkSettingWrite('ai.remoteOllamaUrl', '', 'library').ok, true)
  assert.equal(checkSettingWrite('ai.remoteOllamaUrl', 'http://x:11434', 'full').ok, true)
  assert.equal(checkSettingWrite('ui.theme', 'dark', 'library').ok, true)
})

test('checkProfileSwitch always allows full', () => {
  assert.deepEqual(checkProfileSwitch('full', { ollamaInstalled: true, qdrantInstalled: true, remoteOllamaUrl: 'x' }), { ok: true })
})

test('allowedBenchmarkTypes', () => {
  assert.deepEqual(allowedBenchmarkTypes('full'), ['full', 'system', 'ai'])
  assert.deepEqual(allowedBenchmarkTypes('library'), ['system'])
})

test('isAiServiceName', () => {
  assert.equal(isAiServiceName('nomad_ollama'), true)
  assert.equal(isAiServiceName('nomad_qdrant'), true)
  assert.equal(isAiServiceName('nomad_kiwix_server'), false)
})
```

- [ ] **Step 2: Run to verify it fails**

Run: `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/install_profile.spec.ts`
Expected: FAIL, cannot find module `install_profile.js`.

- [ ] **Step 3: Implement `admin/app/utils/install_profile.ts`** with the signatures above. Reason copy (exact): ollama/qdrant installed → `"Uninstall the AI Assistant from Supply Depot before switching to Library mode."`; remote URL set → `"Clear the remote AI server in Settings > Models before switching to Library mode."` (check local install first).

- [ ] **Step 4: Run to verify it passes** — same command, Expected: PASS (9 tests).

- [ ] **Step 5: Commit**

```bash
git add admin/app/utils/install_profile.ts admin/tests/unit/install_profile.spec.ts
git commit -m "feat(profile): add install-profile decision module"
```

---

### Task 2: Service-platform decision module + platform map

**Files:**
- Create: `admin/app/utils/service_platforms.ts`
- Create: `admin/constants/service_platforms.ts`
- Test: `admin/tests/unit/service_platforms.spec.ts`

**Interfaces:**
- Consumes: `InstallProfile`, `isAiServiceName` (Task 1); `SERVICE_NAMES`.
- Produces:
  - `export function parsePlatforms(raw: string | null | undefined): string[] | null` — `'amd64, arm64'` → `['amd64','arm64']` (trimmed, lower-cased, de-duplicated, sorted); null/blank → `null` (unknown).
  - `export function isAvailableOnArch(raw: string | null, hostArch: string | null): boolean` — unknown platforms or unknown arch → `true`.
  - `export type CatalogEntry = { service_name: string; supported_platforms: string | null; installed: boolean }`
  - `export function isCatalogEntryVisible(entry: CatalogEntry, ctx: { hostArch: string | null; profile: InstallProfile | null }): boolean` — installed → always true; else hidden if `!isAvailableOnArch` or (`ctx.profile === 'library'` and `isAiServiceName`). `profile: null` means "do not apply profile" (used by the wizard).
  - `export function platformsFromManifestIndex(manifest: unknown): string[] | null` — OCI index / Docker manifest list → sorted unique `architecture` of entries with `platform.os === 'linux'` (drop `unknown`, i.e. attestation manifests); a single-image manifest or junk → `null`.
  - `export const SERVICE_PLATFORMS: Readonly<Record<string, string | null>>` in `admin/constants/service_platforms.ts`.

`SERVICE_PLATFORMS` initial values (from image knowledge; **Task 3 Step 6 verifies every one against the registry and corrects this file**):

| service | image | value | confidence |
|---|---|---|---|
| KIWIX | ghcr.io/kiwix/kiwix-serve:3.8.1 | `amd64,arm64` | high |
| QDRANT | qdrant/qdrant:v1.16 | `amd64,arm64` | high |
| OLLAMA | ollama/ollama:0.33.3 | `amd64,arm64` | high |
| CYBERCHEF | ghcr.io/gchq/cyberchef:10.24.0 | `null` | verify |
| FLATNOTES | dullage/flatnotes:v5.5.4 | `amd64,arm64` | verify |
| KOLIBRI_GEN2 | learningequality/kolibri:0.19.4 | `null` | verify |
| STIRLING_PDF | ghcr.io/stirling-tools/s-pdf:2.13.1 | `amd64,arm64` | high |
| FILEBROWSER | filebrowser/filebrowser:v2 | `amd64,arm64` | high |
| CALIBREWEB | linuxserver/calibre-web:0.6.26-ls386 | `amd64,arm64` | high |
| IT_TOOLS | ghcr.io/corentinth/it-tools:2024.10.22-7ca5933 | `null` | verify |
| EXCALIDRAW | excalidraw/excalidraw:sha-4bfc5bb | `null` | verify (suspected amd64-only) |
| MESHTASTIC_WEB | ghcr.io/meshtastic/web:2.7.1 | `null` | verify |
| MESHCORE_WEB | ghcr.io/axistem-dev/meshcore-web:v1.45.0 | `null` | verify |
| HOMEBOX | ghcr.io/sysadminsmedia/homebox:0.26.2 | `amd64,arm64` | high |
| VAULTWARDEN | vaultwarden/server:1.36.0 | `amd64,arm64` | high |
| JELLYFIN | jellyfin/jellyfin:10.11.11 | `amd64,arm64` | high |
| TRANSLATE | `<NOMAD_IMAGE_PREFIX>`/project-nomad-translate:0.1.2 (Phase 0) | `amd64` | certain (by design) |

Store only `amd64`/`arm64` (ignore `arm`, `386`, etc.): NOMAD targets only those two.

- [ ] **Step 1: Write the failing tests**

```ts
import * as assert from 'node:assert/strict'
import { test } from 'node:test'
import { parsePlatforms, isAvailableOnArch, isCatalogEntryVisible, platformsFromManifestIndex } from '../../app/utils/service_platforms.js'
import { SERVICE_PLATFORMS } from '../../constants/service_platforms.js'
import { SERVICE_NAMES } from '../../constants/service_names.js'

const e = (o: Partial<{ service_name: string; supported_platforms: string | null; installed: boolean }>) =>
  ({ service_name: 'nomad_x', supported_platforms: null, installed: false, ...o })

test('parsePlatforms normalises and treats blank as unknown', () => {
  assert.deepEqual(parsePlatforms(' ARM64, amd64 ,amd64'), ['amd64', 'arm64'])
  assert.equal(parsePlatforms(''), null); assert.equal(parsePlatforms(null), null)
})

test('isAvailableOnArch: unknown platforms or unknown arch are available', () => {
  assert.equal(isAvailableOnArch('amd64', 'arm64'), false)
  assert.equal(isAvailableOnArch('amd64,arm64', 'arm64'), true)
  assert.equal(isAvailableOnArch(null, 'arm64'), true)
  assert.equal(isAvailableOnArch('amd64', null), true)
})

test('amd64 host with full profile sees every curated entry (no x86 regression)', () => {
  for (const [name, platforms] of Object.entries(SERVICE_PLATFORMS))
    assert.equal(isCatalogEntryVisible(e({ service_name: name, supported_platforms: platforms }), { hostArch: 'amd64', profile: 'full' }), true, name)
})

test('arm64 hides amd64-only apps unless installed', () => {
  const t = e({ service_name: SERVICE_NAMES.TRANSLATE, supported_platforms: 'amd64' })
  assert.equal(isCatalogEntryVisible(t, { hostArch: 'arm64', profile: 'full' }), false)
  assert.equal(isCatalogEntryVisible({ ...t, installed: true }, { hostArch: 'arm64', profile: 'full' }), true)
})

test('custom apps / unknown platforms stay visible on arm64', () => {
  assert.equal(isCatalogEntryVisible(e({ service_name: 'custom_foo' }), { hostArch: 'arm64', profile: 'library' }), true)
})

test('library profile hides AI unless installed; null profile does not filter', () => {
  const o = e({ service_name: SERVICE_NAMES.OLLAMA, supported_platforms: 'amd64,arm64' })
  assert.equal(isCatalogEntryVisible(o, { hostArch: 'arm64', profile: 'library' }), false)
  assert.equal(isCatalogEntryVisible({ ...o, installed: true }, { hostArch: 'arm64', profile: 'library' }), true)
  assert.equal(isCatalogEntryVisible(o, { hostArch: 'arm64', profile: null }), true)
})

test('platformsFromManifestIndex reads linux platforms and drops attestations', () => {
  const idx = { manifests: [
    { platform: { os: 'linux', architecture: 'arm64', variant: 'v8' } },
    { platform: { os: 'linux', architecture: 'amd64' } },
    { platform: { os: 'unknown', architecture: 'unknown' } },
    { platform: { os: 'windows', architecture: 'amd64' } },
  ] }
  assert.deepEqual(platformsFromManifestIndex(idx), ['amd64', 'arm64'])
  assert.equal(platformsFromManifestIndex({ layers: [] }), null)
  assert.equal(platformsFromManifestIndex('nope'), null)
})

test('SERVICE_PLATFORMS covers every curated service and parses', () => {
  const sunset = new Set([SERVICE_NAMES.KOLIBRI, SERVICE_NAMES.MESHTASTICD])
  for (const name of Object.values(SERVICE_NAMES)) {
    if (sunset.has(name)) continue
    assert.ok(name in SERVICE_PLATFORMS, `missing ${name}`)
  }
  assert.equal(SERVICE_PLATFORMS[SERVICE_NAMES.TRANSLATE], 'amd64')
  for (const v of Object.values(SERVICE_PLATFORMS)) if (v !== null) assert.ok(parsePlatforms(v)!.length > 0)
})
```

- [ ] **Step 2: Run to verify it fails** — `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/service_platforms.spec.ts` → FAIL (module not found).
- [ ] **Step 3: Implement** both files with the signatures and the table above.
- [ ] **Step 4: Run to verify it passes** — same command → PASS (8 tests).
- [ ] **Step 5: Commit**

```bash
git add admin/app/utils/service_platforms.ts admin/constants/service_platforms.ts admin/tests/unit/service_platforms.spec.ts
git commit -m "feat(catalog): add per-service platform rules and platform map"
```

---

### Task 3: `supported_platforms` column, seeding, and registry check command

**Files:**
- Create: `admin/database/migrations/1786100000001_add_supported_platforms_to_services.ts`
- Modify: `admin/app/models/service.ts` (add column after `category`)
- Modify: `admin/database/seeders/service_seeder.ts:37-588` (each record), `:592-652` (select + sync update)
- Create: `admin/commands/catalog/check_platforms.ts`
- Modify (only if Step 6 finds differences): `admin/constants/service_platforms.ts`

**Interfaces:**
- Consumes: `SERVICE_PLATFORMS`, `parsePlatforms`, `platformsFromManifestIndex` (Task 2); `ContainerRegistryService` (`admin/app/services/container_registry_service.ts`: `parseImageReference`, `getToken`, `fetchWithRetry` — make the latter two non-private if needed, or add `async getManifestIndex(parsed: ParsedImageReference, tag: string): Promise<unknown | null>` there).
- Produces: `Service.supported_platforms: string | null` (comma list, e.g. `'amd64,arm64'`; null = unknown). Command `node ace catalog:check-platforms` exits 0 when every non-custom row's declared value equals the registry, 1 otherwise, printing `service  image  declared  registry` per row.

- [ ] **Step 1: Write the migration** — `alterTable('services')`, `table.string('supported_platforms', 64).nullable()`; `down` drops it. Follow `1786000000001_add_is_link_tile_to_services.ts`. Comment: null means unknown and is treated as available on every architecture (custom apps, link tiles).
- [ ] **Step 2: Add `@column() declare supported_platforms: string | null` to the model.**
- [ ] **Step 3: Seeder** — add `supported_platforms: SERVICE_PLATFORMS[SERVICE_NAMES.X] ?? null` to every record (the `ServiceSeedRecord` type then requires it) and, after the existing sync loop, a **separate** update per catalog entry: `Service.query().where('service_name', name).where('is_custom', false).update({ supported_platforms })` with no `is_user_modified` condition (the existing loop skips user-modified rows at `service_seeder.ts:619`, which would leave an edited amd64-only app as `NULL` = visible on arm64). It is catalog data, not user data.
- [ ] **Step 4: Write the command** `commands/catalog/check_platforms.ts` (`commandName = 'catalog:check-platforms'`, `options = { startApp: true }`), iterating `Service.query().where('is_custom', false).where('is_link_tile', false)`, splitting `container_image` into repo + tag, fetching the index, and comparing `parsePlatforms(row.supported_platforms)` with `platformsFromManifestIndex(...)?.filter(a => a === 'amd64' || a === 'arm64')`. A `null` from the registry (single-arch manifest) prints `single-arch (inspect config)` and counts as a mismatch unless declared is exactly `amd64`.
- [ ] **Step 5: Verify migration + seed + typecheck**

Run: `cd admin && npm run typecheck && node ace migration:run && node ace db:seed --files database/seeders/service_seeder.ts && node ace repl` then `(await import('#models/service')).default.query().select('service_name','supported_platforms')`
Expected: typecheck clean; every curated row has the value from `SERVICE_PLATFORMS`.

- [ ] **Step 6: Verify every image against the registry (needs internet)**

Run: `cd admin && node ace catalog:check-platforms`
Expected: exit 0. For each mismatch, set the registry value in `admin/constants/service_platforms.ts` (replace every `null` "verify" row with a concrete value), re-run seed, re-run until exit 0. Also run `docker buildx imagetools inspect` for the management-compose images `mysql:8.0`, `redis:7-alpine`, `amir20/dozzle:v10.0` and the sysbench digest in `benchmark_service.ts:127` and confirm each lists `linux/arm64`; record the output in the PR description.

- [ ] **Step 7: Run unit tests** — `cd admin && npm run test:unit` → PASS (Task 2's coverage test still passes after edits).
- [ ] **Step 8: Commit**

```bash
git add admin/database/migrations/1786100000001_add_supported_platforms_to_services.ts admin/app/models/service.ts admin/database/seeders/service_seeder.ts admin/commands/catalog/check_platforms.ts admin/constants/service_platforms.ts admin/app/services/container_registry_service.ts
git commit -m "feat(catalog): record supported platforms per service and add registry check"
```

---

### Task 4: Host arch, InstallProfileService, profile API, shared prop

**Files:**
- Modify: `admin/types/kv_store.ts` (add `'system.installProfile': 'string'` next to `system.*` keys; do **not** add it to `admin/constants/kv_store.ts` `SETTINGS_KEYS`, so the generic PATCH cannot bypass the switch guard)
- Create: `admin/app/services/install_profile_service.ts`
- Modify: `admin/app/services/docker_service.ts` (add `getHostArch`)
- Modify: `admin/app/controllers/system_controller.ts`, `admin/app/validators/system.ts`, `admin/start/routes.ts` (inside the `/api/system` group ending at `:691`)
- Modify: `admin/config/inertia.ts`
- Modify: `admin/inertia/lib/api.ts`

**Interfaces:**
- Consumes: Task 1 (`resolveInstallProfile`, `parseInstallProfile`, `checkProfileSwitch`, `recommendInstallProfile`); `normalizeArchitecture` from `admin/app/utils/platform_metadata.ts`.
- Produces:
  - `DockerService.getHostArch(): Promise<string | null>` — `normalizeArchitecture(info.Architecture)`, memoised for the process on success, `null` on error (not memoised). Do not refactor the four existing private `getHostArch` copies (system_controller, check_service_updates_job, app_auto_update_service, auto_update_service) in this phase.
  - `InstallProfileService` (static, no DI):
    - `static markerPath(): string` → `app.makePath('storage', '.nomad-install-profile')` (= `/app/storage/...` in the image, the dev app's `storage/` locally; the existing GPU marker's hard-coded `/app/storage` at `docker_service.ts:1497` is not copied).
    - `static async get(): Promise<InstallProfile>` — `resolveInstallProfile(KV system.installProfile, marker)`; the marker is read only when KV is unset (ENOENT → null) and is never copied into KV, so `source` below keeps meaning who chose. No in-memory cache (queue workers run in separate processes).
    - `static async getSource(): Promise<'user' | 'installer' | 'default'>` — `'user'` when the KV row is set (only `set()` writes it), `'installer'` when only a valid marker exists, else `'default'`.
    - `static async set(target: InstallProfile): Promise<ProfileSwitchResult>` — builds `ProfileSwitchInput` from `Service` rows for OLLAMA/QDRANT (`installed`) and KV `ai.remoteOllamaUrl`; on `ok` writes KV and calls `invalidateInstallProfileCache()`.
    - `static async isAiDisabled(): Promise<boolean>` — `(await get()) === 'library'`.
  - `GET /api/system/install-profile` → `{ profile: InstallProfile, source: 'user' | 'installer' | 'default', recommended: InstallProfile, hostArch: string | null }` (recommended uses `KVStore 'gpu.type'`).
  - `PUT /api/system/install-profile` body `{ profile: 'full' | 'library' }` (validator `setInstallProfileValidator = vine.compile(vine.object({ profile: vine.enum(['full','library']) }))`) → 200 `{ success: true, profile }` or 409 `{ success: false, message: reason }`. Both wrapped in `documented(...)`, tag `system`.
  - Inertia shared prop `installProfile: InstallProfile` (60 s cache like `aiAssistantName`) and exported `invalidateInstallProfileCache()`.
  - `api.getInstallProfile()` / `api.setInstallProfile(profile)` in `inertia/lib/api.ts` using `catchInternal`.

- [ ] **Step 1: Implement KV key, `getHostArch`, `InstallProfileService`, routes, validator, shared prop, api client** per the interfaces.
- [ ] **Step 2: Typecheck + OpenAPI functional test**

Run: `cd admin && npm run typecheck && node ace test functional`
Expected: clean; `OpenAPI docs` group passes (new routes documented).

- [ ] **Step 3: Manual API check on a dev instance**

Run: `curl -s localhost:8080/api/system/install-profile` → `{"profile":"full","source":"default",...}`; `echo library > storage/.nomad-install-profile` (dev storage path) then repeat → `"profile":"library","source":"installer"`; with AI installed `curl -s -X PUT -H 'content-type: application/json' -d '{"profile":"library"}' localhost:8080/api/system/install-profile` → 409 with the Task 1 reason.

- [ ] **Step 4: Commit**

```bash
git add admin/types/kv_store.ts admin/app/services/install_profile_service.ts admin/app/services/docker_service.ts admin/app/controllers/system_controller.ts admin/app/validators/system.ts admin/start/routes.ts admin/config/inertia.ts admin/inertia/lib/api.ts
git commit -m "feat(profile): persist install profile and expose host arch"
```

---

### Task 5: Arch- and profile-aware catalog + install guard

**Files:**
- Modify: `admin/app/services/system_service.ts:290-365` (`getServices`), `admin/types/services.ts` (no change to `ServiceSlim` needed)
- Modify: `admin/app/services/docker_service.ts:287-345` (`createContainerPreflight`)
- Modify: `admin/app/controllers/easy_setup_controller.ts:15-26`

**Interfaces:**
- Consumes: `isCatalogEntryVisible` (Task 2); `DockerService.getHostArch`, `InstallProfileService.get` (Task 4).
- Produces: `SystemService.getServices({ installedOnly?: boolean; applyProfile?: boolean })` — `applyProfile` defaults `true`; select adds `'supported_platforms'`; after the query, drop rows where `!isCatalogEntryVisible(row, { hostArch, profile: applyProfile ? profile : null })`. `createContainerPreflight` refuses (before marking `installing`) with `success: false` and exact messages:
  - arch: `` `${friendly_name} has no ${hostArch} image, so it cannot run on this device.` ``
  - profile: `"AI features are off in Library mode. Switch to the Full profile in Settings > System to install the AI Assistant."`
  Use `isCatalogEntryVisible({ ...service, installed: false }, ...)` so a dependency (Qdrant) installed via Ollama is caught by the same rule.
  `EasySetupController.index` passes `getServices({ installedOnly: false, applyProfile: false })` and adds props `installProfile: { profile, source, recommended, hostArch }` and `hasVisitedEasySetup: boolean` (same shape as `GET /api/system/install-profile`; share a `SystemController`/service helper rather than duplicating).

- [ ] **Step 1: Implement** the filter, guard, and wizard props.
- [ ] **Step 2: Typecheck + unit tests** — `cd admin && npm run typecheck && npm run test:unit` → PASS.
- [ ] **Step 3: Manual check (x86 dev box, simulating arm64)** — temporarily set `supported_platforms='arm64'` on CyberChef in the DB: Supply Depot hides it; `POST /api/system/services/install {"service_name":"nomad_cyberchef"}` → 400 with the arch message; restore the value. With `system.installProfile=library`, Supply Depot hides AI Assistant and installing `nomad_ollama` → 400 with the profile message; with `full`, list is identical to before this branch (compare `GET /supply-depot` service names).
- [ ] **Step 4: Commit**

```bash
git add admin/app/services/system_service.ts admin/app/services/docker_service.ts admin/app/controllers/easy_setup_controller.ts
git commit -m "feat(catalog): hide and refuse apps the host arch or profile cannot run"
```

---

### Task 6: Library-mode AI gates (backend)

**Files:**
- Modify: `admin/app/services/docker_service.ts:235-243` (`getServiceURL`)
- Modify: `admin/app/controllers/ollama_controller.ts:409` (`configureRemote`)
- Modify: `admin/app/controllers/chats_controller.ts:14` (`inertia`), `admin/app/controllers/settings_controller.ts:67` (`models`)
- Modify: `admin/app/controllers/benchmark_controller.ts:17,85,111`, `admin/commands/benchmark/run.ts:21`
- Modify: `admin/app/services/ollama_service.ts:224-240` (`_initialize`), `admin/app/services/system_service.ts:254`
- Modify: `admin/app/controllers/settings_controller.ts:181` (`updateSetting`)
- Create: `admin/app/middleware/full_profile_middleware.ts`; Modify: `admin/start/kernel.ts` (named middleware `fullProfile`), `admin/start/routes.ts:419-524` (`/api/rag` group)

**Interfaces:**
- Consumes: `InstallProfileService.isAiDisabled/get` (Task 4), `isAiServiceName`, `allowedBenchmarkTypes` (Task 1).
- Produces:
  - **The gate lives where AI calls are made.** `ai.remoteOllamaUrl` is a generic setting (`constants/kv_store.ts:12`) and two callers read it directly, bypassing `getServiceURL`: `OllamaService._initialize` (`ollama_service.ts:229-231`) and `SystemService` (`system_service.ts:254`). Both compute their base URL with `resolveOllamaBaseUrl({ profile: await InstallProfileService.get(), remoteUrl, localUrl })` (Task 1); when it returns `null`, `OllamaService` behaves exactly as it does today with no Ollama installed. `_initialize` memoises `initPromise` per instance; when the resolved URL is `null`, clear `initPromise` so a later call re-resolves (a profile switch in the web process cannot reach other processes' memo).
  - `SettingsController.updateSetting`: after `validateSettingValue`, `checkSettingWrite(key, value, await InstallProfileService.get())`; not ok → 409 `{ success: false, message: reason }`.
  - `getServiceURL(name)` returns `null` for `isAiServiceName(name)` when Library mode is on, **before** the remote-URL branch. Together with the above, this turns off every RAG path that already handles "AI not installed": `EmbedFileJob` (`embed_file_job.ts:86`, UnrecoverableError, no retries), the post-download embed (`run_download_job.ts:242`), sideloaded-ZIM embed (`zim_service.ts:724`), `discoverNomadDocs`, and the AI benchmark stage. No repeatable BullMQ scheduler is AI-related. Dispatch sites that do not check first (`rag_controller.ts:36-41` upload; `rag_service.ts:2066,2122,2247,2668` via sync / re-embed / reset / file embed) are blocked at the route: `full_profile_middleware` returns 409 `{ success: false, message: 'The knowledge base is off in Library mode.' }` and is applied to every mutating `/api/rag` route (`upload`, `files/embed`, `sync`, `re-embed-all`, `reset-and-rebuild`, `estimate-batch`, `update-collection`, `files/active`, `rename-collection`, `delete-collection`, `collection-active`, and the `DELETE`s); `GET`s stay open so shared components (`ActiveEmbedJobs`) do not error. Named middleware in `kernel.ts` also changes in Phase 1 (auth): add the entry, do not reorder.
  - `configureRemote` with a non-empty URL in Library mode → 409 `{ success: false, message: 'AI features are off in Library mode. Switch to the Full profile in Settings > System first.' }` (clearing a URL stays allowed).
  - `/chat` and `/settings/models` page handlers → `response.redirect('/home')` in Library mode.
  - Benchmark: `run` (with requested type), `runAI` (`'ai'`), and the CLI check `allowedBenchmarkTypes(await InstallProfileService.get()).includes(type)`; if not → 409 `{ success: false, message: 'Library mode runs the System Benchmark only (CPU, memory, disk). AI and Full benchmarks need the Full profile.' }` / CLI `this.logger.error(...)` + `exitCode = 1`. `runSystem` is unaffected. Leaderboard submission stays Full-only (unchanged `benchmark_service.ts:309`): Library-mode results are local-only, by design, to keep the board comparable.

- [ ] **Step 1: Implement** the gates.
- [ ] **Step 2: Typecheck + unit + functional** — `cd admin && npm run typecheck && npm run test:unit && node ace test functional` → PASS (Task 1's `resolveOllamaBaseUrl` / `checkSettingWrite` tests pin the gate).
- [ ] **Step 3: Manual check in Library mode** — `GET /chat` → 302 `/home`; upload a ZIM via Settings > ZIM: no `EmbedFileJob` appears in `/api/rag/jobs` / Redis; `POST /api/benchmark/run {"benchmark_type":"full"}` → 409; `POST /api/benchmark/run/system` (`routes.ts:794`) → 202; `PATCH /api/system/settings {"key":"ai.remoteOllamaUrl","value":"http://10.0.0.5:11434"}` → 409; `POST /api/rag/upload` with a text file → 409 and no file lands in the uploads dir; `POST /api/ollama/chat` → the same error as with no AI installed. Switch to Full: every one behaves exactly as on `main`.
- [ ] **Step 4: Commit**

```bash
git add admin/app/services/ollama_service.ts admin/app/services/system_service.ts admin/app/middleware/full_profile_middleware.ts admin/start/kernel.ts admin/start/routes.ts admin/app/services/docker_service.ts admin/app/controllers/ollama_controller.ts admin/app/controllers/chats_controller.ts admin/app/controllers/settings_controller.ts admin/app/controllers/benchmark_controller.ts admin/commands/benchmark/run.ts
git commit -m "feat(profile): gate AI, RAG and AI benchmarks in Library mode"
```

---

### Task 7: Library-mode UI (wizard step, settings card, benchmark page)

**Files:**
- Modify: `admin/inertia/pages/easy-setup/index.tsx` (`WizardStep` at `:94`, `STEP_LABELS` `:96-103`, `activeSteps` `:213-221`, `buildCoreCapabilities` `:38-83`, finish handler `:395-430`)
- Modify: `admin/inertia/pages/settings/system.tsx`
- Modify: `admin/inertia/pages/settings/benchmark.tsx` (`:92`, `:192`, `:296`, `:326`, `:473`)

**Interfaces:**
- Consumes: wizard prop `installProfile` (Task 5); shared prop `installProfile`; `api.getInstallProfile/setInstallProfile` (Task 4).
- Produces: UI only.

Decisions:
- **Wizard:** new step id `0` labelled `'Profile'`, first in `activeSteps` iff `installProfile.source !== 'user' && !hasVisitedEasySetup` (add `hasVisitedEasySetup: boolean` from KV `ui.hasVisitedEasySetup` to the Task 5 wizard props). Existing installs have visited the wizard, so their step list is unchanged. Two cards: **Full** ("Library, maps, apps and the local AI Assistant. Best on a PC with 16 GB+ RAM or a GPU.") and **Library** ("Library, maps, education and apps, with no AI. Best for Raspberry Pi and low-power devices. You can switch later in Settings > System."). Preselect `source === 'default' ? recommended : profile` (an installer `--profile` choice wins over the recommendation); show a "Recommended for this device" badge on `recommended`. While Library is chosen: the `ai` capability is removed from Step 1, any selected `nomad_ollama` is deselected, remote-Ollama controls are hidden, so `isAiInSetup` is false and Step 5 drops out. On finish, call `api.setInstallProfile(choice)` **before** the install calls; on failure show the returned message and stop (go to step 0).
- **Settings > System:** an "Install profile" card showing current profile + host arch, a two-option radio and Save; on 409 render `message` inline. Switching to Full shows "AI Assistant is now available in Supply Depot."
- **Benchmark page:** when `installProfile === 'library'` the primary button runs `'system'`, the Full/AI buttons are hidden, and the share panel's ineligible message reads "Library mode results stay on this device. The community leaderboard needs a Full benchmark with the AI Assistant."
- Chat button, Models nav item and AI home tile need no change: they already key off `useServiceInstalledStatus(SERVICE_NAMES.OLLAMA)` (`AppLayout.tsx:24`, `SettingsLayout.tsx:27-37`), which is false in Library mode.

- [ ] **Step 1: Implement** the three pages.
- [ ] **Step 2: Build** — `cd admin && npm run typecheck && npm run build` → success.
- [ ] **Step 3: Manual UI check** (fresh DB, `ui.hasVisitedEasySetup` unset): wizard opens on Profile with Full preselected on amd64; choosing Library removes the AI card and AI step; finishing sets `system.installProfile=library`. Settings > System switch to Full with nothing installed → success; install AI Assistant; switch to Library → inline refusal naming the AI Assistant. Existing-install check: with `ui.hasVisitedEasySetup=true` and no profile row, the wizard has no Profile step and the step list is identical to `main`.
- [ ] **Step 4: Commit**

```bash
git add admin/inertia/pages/easy-setup/index.tsx admin/inertia/pages/settings/system.tsx admin/inertia/pages/settings/benchmark.tsx
git commit -m "feat(profile): add profile step, settings card and Library-mode benchmark UI"
```

---

### Task 8: arm64-ready admin image + PR arm64 build check

**Files:**
- Modify: `Dockerfile`
- Modify: `.github/workflows/build-admin-on-pr.yml`

Findings that drive this task: the base image digest is already a multi-arch index (`Dockerfile:1-4`) and go-pmtiles is already arch-aware with pinned per-arch SHA256s (`Dockerfile:50-75`); `package-lock.json` carries arm64 optional binaries for sharp, esbuild, rollup, swc, lightningcss, tailwind oxide, msgpackr and napi canvas. **The real risk is `@openzim/libzim@4.0.0`** (used by `kiwix_library_service.ts`, `zim_extraction_service.ts`, `utils/fs.ts`, i.e. the core of Library mode): its `download-libzim.js` fetches `libzim_linux-aarch64-manylinux-9.4.0.tar.gz` but `binding.gyp` and `bundle-libzim.js` look for `download/lib/aarch64-rpi3-linux-gnu/libzim.so.9`, and download errors are swallowed. If the tarball's lib dir differs, `npm ci` on arm64 fails at `node-gyp rebuild` or the addon fails to load.

- [ ] **Step 1: Add a native-module smoke check as the last `RUN` of the production stage**

`RUN node -e "require('sharp'); require('@openzim/libzim')" && pmtiles version` (not `better-sqlite3`: the app uses `mysql2`, `admin/config/database.ts:8`, and nothing imports it) (run from `/app`; use `import()` if the packages are ESM-only — check with `node -e` locally first).

- [ ] **Step 2: Add an arm64 job to `build-admin-on-pr.yml`**

```yaml
  docker-arm64:
    runs-on: ubuntu-24.04-arm   # repo is public (verified via `gh api repos/jamesjohnu/project-nomad_usplusaiV2 --jq .visibility`), so standard arm64 runners are available
    steps:
      - uses: actions/checkout@v6
      - uses: docker/setup-buildx-action@v3
      - name: Build arm64 image (no push)
        uses: docker/build-push-action@v7
        with:
          context: .
          platforms: linux/arm64
          push: false
          load: true
          tags: nomad-admin:pr-arm64
      - name: Smoke test
        run: docker run --rm --entrypoint node nomad-admin:pr-arm64 -e "console.log(process.arch)" | grep -x arm64
```

- [ ] **Step 3: Run the arm64 build** (push the branch / open a draft PR, or locally `docker buildx build --platform linux/arm64 .` on an arm64 host).
Expected: PASS. **Risk, unverified:** the layout of `libzim_linux-aarch64-manylinux-9.4.0.tar.gz` could not be fetched here; `download-libzim.js:36` fetches it while `binding.gyp:37-38` / `bundle-libzim.js:22` expect `download/lib/aarch64-rpi3-linux-gnu/`. First record the real layout (`tar tzf` on the tarball, from the arm64 job log or locally). Only if the build fails, change the `deps` and `production-deps` stages to branch on `ARG TARGETARCH`:
  - `amd64`: plain `npm ci` / `npm ci --omit=dev`, **unchanged**.
  - `arm64`: `npm ci --ignore-scripts`, then stage libzim (`cd node_modules/@openzim/libzim && npm run download`, then symlink/copy the tarball's actual lib dir to `download/lib/aarch64-rpi3-linux-gnu`), then a plain `npm rebuild` with no package list, so every scripted package (`@openzim/libzim`, `sharp`, `@swc/core`, `esbuild`, `protobufjs`, `msgpackr-extract`, `ssh2`, `cpu-features`, `tesseract.js`, `better-sqlite3`) runs its install script as it would under `npm ci`. `download-libzim.js` skips the download when the file already exists, so the rebuild reuses the staged copy.
Re-run until green; file the layout bug at openzim/node-libzim. Confirm the amd64 build is byte-for-byte the same command path (`docker buildx build --platform linux/amd64 .` passes).

- [ ] **Step 4: Commit**

```bash
git add Dockerfile .github/workflows/build-admin-on-pr.yml
git commit -m "ci: build and smoke-test the admin image on arm64 for every PR"
```

---

### Task 9: Multi-arch image publishing

**Files:**
- Modify: `.github/workflows/build-primary-image.yml`
- Modify: `.github/workflows/build-disk-collector.yml`, `.github/workflows/build-sidecar-updater.yml`
- Leave: `.github/workflows/build-translate-proxy.yml` (`platforms: linux/amd64` stays; add a comment pointing at `install/nomad-translate/Dockerfile:3-7`), `.github/workflows/release.yml` (Phase 0 owns it)

Image names, the `steps.dist.outputs.prefix` step, build-args and `check_authorization` come from Phase 0 Task 4; this task only changes how many platforms are built and how they are merged.

Decisions:
- **Admin image:** native runners, no QEMU (the `npm ci` + vite build under emulation is slow and the libzim/node-gyp compile is the thing we want exercised natively). Use Docker's "distribute build across multiple runners" pattern: a `build` matrix job (`{ runner: ubuntu-24.04, platform: linux/amd64 }`, `{ runner: ubuntu-24.04-arm, platform: linux/arm64 }`) that logs in (`docker/login-action@v4`) and pushes by digest (`outputs: type=image,name=${{ steps.dist.outputs.prefix }}/project-nomad,push-by-digest=true,name-canonical=true,push=true`, same `build-args` as Phase 0) and uploads the digest as an artifact `digests-${{ matrix.platform == 'linux/amd64' && 'amd64' || 'arm64' }}`; then a `merge` job (`needs: build`) that: (1) runs the Phase 0 `dist` step and `docker/login-action@v4` (ghcr.io, `github.actor`, `GITHUB_TOKEN`; `packages: write`) and `docker/setup-buildx-action@v3`; (2) downloads `digests-*`; (3) `docker buildx imagetools create` with `:${version}` and `:v${version}` only; (4) verifies before `:latest` moves:

```bash
out=$(docker buildx imagetools inspect "$PREFIX/project-nomad:${VERSION}")
grep -q 'linux/arm64' <<<"$out" && grep -q 'linux/amd64' <<<"$out" || { echo "$out"; exit 1; }
```

(5) only then, when `tag_latest`, `docker buildx imagetools create -t "$PREFIX/project-nomad:latest" "$PREFIX/project-nomad:${VERSION}"`. Both jobs stay gated on `check_authorization`. The repo is public, so `ubuntu-24.04-arm` is available; no QEMU fallback.
- **Disk-collector and updater (alpine):** add `docker/setup-qemu-action@v3` and `docker/setup-buildx-action@v3` steps and `platforms: linux/amd64,linux/arm64`. Bump the updater's `docker/login-action@v2` → `@v4` and `docker/build-push-action@v5` → `@v7` to match the others.

- [ ] **Step 1: Edit the three workflows.**
- [ ] **Step 2: Lint** — `actionlint .github/workflows/*.yml` (install via `go install github.com/rhysd/actionlint/cmd/actionlint@latest` or the release binary) → no errors.
- [ ] **Step 3: Dry run** — dispatch each workflow on the fork with a throwaway version (e.g. `0.0.0-arm64test.1`, `tag_latest=false`); then `docker buildx imagetools inspect ghcr.io/jamesjohnu/project-nomad:0.0.0-arm64test.1` (Phase 0 namespace) lists both `linux/amd64` and `linux/arm64`; same for `-disk-collector` and `-sidecar-updater`. Delete the test tags afterwards.
- [ ] **Step 4: Commit**

```bash
git add .github/workflows/build-primary-image.yml .github/workflows/build-disk-collector.yml .github/workflows/build-sidecar-updater.yml .github/workflows/build-translate-proxy.yml
git commit -m "ci: publish admin and sidecar images for linux/amd64 and linux/arm64"
```

---

### Task 10: Installer accepts aarch64 and writes the profile marker

**Files:**
- Modify: `install/install_nomad.sh` (`check_is_x86_64` `:106-119`, `create_nomad_directory` `:408-425`, `main` `:756-788`; URL/image constants belong to Phase 0 and are not touched here)
- Modify: `install/tests/install_nomad_preflight_test.sh:59` (fix stale sentinel)
- Create: `install/tests/install_nomad_arch_test.sh`

Note: `install_nomad_preflight_test.sh` **fails on main today**: line 59 greps for `[[ "${BASH_SOURCE[0]}" == "$0" ]]` but the installer's guard at `install_nomad.sh:790` is `[ "${BASH_SOURCE:-$0}" = "$0" ]`. Change the test's grep string to the installer's actual guard (keep the installer guard; `${BASH_SOURCE:-$0}` is what makes `curl | bash` work).

**Interfaces (bash functions):**
- `normalize_host_arch <uname -m output>` → prints `amd64` | `arm64`, returns 1 for anything else.
- `check_supported_arch` (replaces `check_is_x86_64`; update the call in `main`) → sets global `host_arch`; on unsupported (`armv7l`, `i686`, ...) prints `NOMAD needs a 64-bit OS (x86_64 or arm64). Detected '<arch>'. On a Raspberry Pi, install 64-bit Raspberry Pi OS.` and `exit 1` (previously warned and continued).
- `check_page_size` (arm64 only; uses `getconf PAGESIZE`; runs before any directory, container or download is created) → if not `4096` and `allow_large_pages` is not `true`: print `This kernel uses <n>-byte memory pages. NOMAD's bundled Redis may not start on it, and a half-finished install cannot simply be re-run. On a Raspberry Pi 5 add 'kernel=kernel8.img' to /boot/firmware/config.txt, reboot, and run the installer again. (Advanced: --allow-large-pages skips this check.)` and `exit 1`. Rationale: a failed `docker compose up` exits at `install_nomad.sh:499-501`, a re-run then fails the port preflight (`:601-609`), and bypassing it wipes MySQL (`:453-456`). Whether Redis/MySQL/Qdrant really fail on 16K pages is an **unverified hypothesis** (widely reported jemalloc `Unsupported system page size`); checklist item 3 tests it with `--allow-large-pages`, and only a passing result may relax this to a warning.
- `is_sd_card_source <findmnt SOURCE>` → 0 when it matches `^/dev/mmcblk`; `check_storage_media` warns `NOMAD storage is on an SD card. Use an NVMe or USB SSD: SD cards are slow and wear out under NOMAD's database and downloads.` using `findmnt -no SOURCE -T` on the nearest existing ancestor of `$NOMAD_DIR`. Warning only.
- `parse_install_args "$@"` → flags only, no defaults: `--profile=full|library` (also `--profile full`) sets `requested_profile`; `--allow-large-pages` sets `allow_large_pages=true`; anything else → `exit 1` with usage.
- `resolve_install_profile` (needs `host_arch`) → `install_profile=${requested_profile}` if set, else `library` when `host_arch=arm64`, else empty (no marker on amd64).
- `run_platform_preflight "$@"` → exactly `parse_install_args "$@"; check_supported_arch; check_page_size; resolve_install_profile`. `main` calls it right after `check_is_debian_based`, so the ordering lives in one testable function.
- `write_install_profile_marker` (called after `create_nomad_directory`) → writes `${install_profile}` to `${NOMAD_DIR}/storage/.nomad-install-profile` via `sudo tee` when non-empty; never overwrites an existing marker (re-runs must not flip a user's choice; the KV row wins anyway).
- `main`: `check_is_debian_based`, `run_platform_preflight "$@"`, then the existing checks …, and `check_storage_media` + `write_install_profile_marker` right after `create_nomad_directory`. `setup_nvidia_container_toolkit` and `verify_gpu_setup` are unchanged (both are detection-based and no-ops on a Pi).

- [ ] **Step 1: Write the failing test** `install/tests/install_nomad_arch_test.sh`, same harness style as the preflight test (source the installer, stub `uname`/`getconf`/`findmnt`/`sleep`/`sudo`), asserting:
  - `normalize_host_arch x86_64` → `amd64`; `aarch64` → `arm64`; `arm64` → `arm64`; `armv7l` → status 1.
  - `check_supported_arch` with `uname -m` stubbed to `armv7l` fails with `needs a 64-bit OS`; with `aarch64` sets `host_arch=arm64`.
  - `check_page_size` with `getconf` → `16384` exits 1 printing `kernel=kernel8.img`; with `allow_large_pages=true` it returns 0; with `4096` returns 0 and prints nothing about pages.
  - `is_sd_card_source /dev/mmcblk0p2` → 0; `/dev/nvme0n1p2` → 1; `/dev/sda1` → 1.
  - `parse_install_args --profile=library` → `requested_profile=library`; `--profile lite` → fails with `--profile`; `--allow-large-pages` → `allow_large_pages=true`.
  - **Real ordering:** with `uname -m` → `aarch64`, `getconf` → `4096`, a fresh subshell running `run_platform_preflight` (no args) ends with `install_profile=library`; with `uname -m` → `x86_64` it ends with `install_profile` empty; `run_platform_preflight --profile=full` on `aarch64` → `full`; on `aarch64` with `getconf` → `16384` it exits 1 before `resolve_install_profile`.
  - `write_install_profile_marker` with `NOMAD_DIR` set to a `mktemp -d` and `sudo` stubbed to run the command: writes `library`; a second call with `install_profile=full` leaves `library`.
- [ ] **Step 2: Run to verify it fails** — `bash install/tests/install_nomad_arch_test.sh` → `not ok` lines, exit 1.
- [ ] **Step 3: Implement** the functions and `main` changes; fix the preflight test sentinel.
- [ ] **Step 4: Run both installer tests** — `bash install/tests/install_nomad_arch_test.sh && bash install/tests/install_nomad_preflight_test.sh && shellcheck install/install_nomad.sh` → all `ok`, exit 0, no new shellcheck findings.
- [ ] **Step 5: Commit**

```bash
git add install/install_nomad.sh install/tests/install_nomad_arch_test.sh install/tests/install_nomad_preflight_test.sh
git commit -m "feat(install): support arm64 hosts and write the install profile marker"
```

---

### Task 11: Docs and Raspberry Pi 5 hardware verification

**Files:**
- Create: `admin/docs/raspberry-pi.md` (add slug to `DocsService.DOC_ORDER` in `admin/app/services/docs_service.ts` after `getting-started`)
- Create: `install/tests/pi5_hardware_checklist.md`
- Modify: `FAQ.md:35-40`, `admin/docs/faq.md` (same entry), `README.md:17-35` (one line + link), `admin/docs/release-notes.md` (unreleased section)

`admin/docs/raspberry-pi.md` covers: supported hardware (Pi 5 8 GB+, active cooler, official 27 W PSU, NVMe HAT or USB 3 SSD; SD card only for the OS); 64-bit OS; the 4K-page kernel line; the install command (the Phase 0 fork installer URL) with `--profile=library` (default on arm64) or `--profile=full`; the `--allow-large-pages` escape hatch and why it exists; what Library mode turns off and how to switch (Settings > System; uninstall AI first to switch back to Library); which Supply Depot apps are hidden on arm64 (generate the list from the final `SERVICE_PLATFORMS`); Translated Library is x86-only; benchmark is System-only in Library mode and not shared to the leaderboard. FAQ replaces "designed to run on x86-64" with "x86-64 and 64-bit ARM (Raspberry Pi 5) are supported; see Raspberry Pi guide".

`install/tests/pi5_hardware_checklist.md` (run on every release that touches Dockerfile, installer, compose or catalog; paste results into the PR):

1. Fresh 64-bit Raspberry Pi OS (Bookworm or newer), Pi 5 8 GB, NVMe boot. Record `uname -m`, `getconf PAGESIZE`, `cat /proc/device-tree/model`.
2. Run the Phase 0 fork installer URL (after the 4K kernel switch from item 3) with no flags → arch check passes, marker `/opt/project-nomad/storage/.nomad-install-profile` contains `library`.
3. **16K-page kernel (tests the B3 hypothesis):** on the default kernel the installer stops with the `kernel=kernel8.img` message and creates nothing (`/opt/project-nomad` absent). On a throwaway SD card, re-run with `--allow-large-pages`: record whether `nomad_mysql`, `nomad_redis`, `nomad_admin` reach healthy and whether `docker logs nomad_redis` shows `Unsupported system page size`; also `docker run --rm qdrant/qdrant:v1.16` for 30 s. Then set `kernel=kernel8.img`, reboot, install normally: all six management containers healthy. Relax the check to a warning only if every 16K run was healthy.
4. `docker image inspect ghcr.io/jamesjohnu/project-nomad:<ver> --format '{{.Architecture}}'` → `arm64` for every NOMAD image (admin, updater, disk-collector).
5. Easy setup: Profile step preselects Library with the Recommended badge; no AI card/step; finish installs Kiwix + Kolibri + a map region.
6. Information Library: download Wikipedia mini (`wikipedia_en_100_mini`), open articles in Kiwix; ZIM extraction/preview in the admin works (exercises `@openzim/libzim`); no `EmbedFileJob` created.
7. Maps: download one state/region extract (exercises arm64 `pmtiles extract`); map renders.
8. Supply Depot: Translated Library and every app marked amd64-only are absent; install each remaining app once and open it; record any that fail to start (fix `SERVICE_PLATFORMS`).
9. Settings > System shows Architecture arm64 and profile Library; switch to Full; install AI Assistant; pull a 1-3B model; one chat reply works (CPU); try switching back to Library → refused until AI is uninstalled.
10. Benchmark in Library mode: System benchmark completes; record CPU/mem/disk scores, `vcgencmd measure_temp` before/after, and `vcgencmd get_throttled` (should be `0x0` with the active cooler).
11. Update path: Settings > Update to a newer test tag via the sidecar; admin comes back on arm64.
12. Reboot: everything restarts; profile still Library.
13. Regression on x86: on an existing x86 install, update to the new image; Supply Depot list, wizard steps, chat, and Full benchmark are unchanged; no `.nomad-install-profile` marker exists.

- [ ] **Step 1: Write the docs and checklist.**
- [ ] **Step 2: Verify docs render** — `cd admin && npm run test:unit` (docs_markdoc spec) and open `/docs/raspberry-pi` on a dev instance → page renders, appears after Getting Started in the docs nav.
- [ ] **Step 3: Run the checklist on real Pi 5 hardware** and record results in the PR description; any failure becomes a fix in the owning task before merge.
- [ ] **Step 4: Commit**

```bash
git add admin/docs/raspberry-pi.md admin/app/services/docs_service.ts install/tests/pi5_hardware_checklist.md FAQ.md admin/docs/faq.md README.md admin/docs/release-notes.md
git commit -m "docs: add Raspberry Pi 5 guide, Library mode docs and hardware checklist"
```

---

## Review disposition

Source: `docs/superpowers/reviews/2026-12-06-2-3-arm64-hotspot-review.md`. Each cited file:line was re-opened before deciding.

- **B1** accepted: confirmed at `build-primary-image.yml:48-50`, `install_nomad.sh:33-36`, `management_compose.yaml:21,128,140` and `update-watcher.sh:46`. The fix is fork-wide, so it lives in the new Phase 0 plan (`2026-12-06-0-fork-distribution.md`). This plan now depends on Phase 0, and Task 9 only adds platforms on top of it.
- **B2** accepted: confirmed at `constants/kv_store.ts:12`, `ollama_service.ts:229-231` and `system_service.ts:254`. The gate now sits at the AI call sites through `resolveOllamaBaseUrl`, plus `checkSettingWrite` in `updateSetting`. Both are unit-tested in Task 1; the PATCH check is in Task 6 Step 3.
- **B3** accepted as a risk, not a fact: the page-size check is now fatal before any resources are created, with an `--allow-large-pages` override. Whether Redis fails on 16K pages stays an unverified hypothesis, tested by checklist item 3.
- **B4** accepted: flag parsing and default resolution are now separate steps, called through `run_platform_preflight`. A test runs the real ordering with `uname` stubbed to `aarch64`.
- **B5** accepted: amd64 keeps plain `npm ci`. On arm64 the fallback runs a full `npm rebuild` with no package list. The libzim tarball layout is recorded as an unverified risk with a step to check it first.
- **B6** accepted: the verify step now captures output once, runs before `:latest` is tagged, and the merge job has a login step.
- **B7** accepted: verified at `rag_controller.ts:36-41` and `rag_service.ts:2066/2122/2247/2668`. Mutating `/api/rag` routes now return 409 through `full_profile_middleware`; GET routes stay open.
- **B8** accepted: verified at `ollama_controller.ts:462-464`. The remote URL is now checked first, with a test using the production state shape.
- **B9** accepted: the route is `/api/benchmark/run/system` (`routes.ts:794`).
- **B10** accepted: `service_seeder.ts:619` skips user-modified rows. `supported_platforms` is now written in a separate update with no `is_user_modified` condition.
- **B11** accepted: the marker path now uses `app.makePath('storage', …)`.
- **B12a**, arm64 runner availability: converted to a verified fact. The repo is public (`gh api … --jq .visibility` returns `public`), so standard `ubuntu-24.04-arm` runners apply and the QEMU fallback was removed.
- **B12b** accepted: `better-sqlite3` was dropped from the smoke test, since the app uses `mysql2` (`config/database.ts:8`).
- **X1** accepted: Phase 0 owns the installer constants, including the `NOMAD_RAW_BASE_URL` name that Phase 3 already uses. The merge order for `install_nomad.sh` is Phase 0 → Phase 2 → Phase 3. Because B3 now fails before any resources are created, Phase 3's hostctl step is never reached on a half-finished install.
- **X2** accepted: Global Constraints now records that Phase 2 adds no host-access mechanism beyond the read-only marker.
