# Bigger App Catalog + Third-Party Catalog Sources Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add 10 offline-capable apps to the Supply Depot, and let an admin add third-party catalog sources (a URL or an uploaded file of app definitions) that are validated by the custom-container guard, cached for offline use, and labelled third-party in the UI.

**Architecture:** New built-in apps are ordinary `ServiceSeeder.DEFAULT_SERVICES` entries. Third-party sources are rows in a new `catalog_sources` table that hold the last good copy of the source document. Importing a source runs three pure steps in `admin/app/utils/`: parse (`catalog_source_schema.ts`), guard (`catalog_source_guard.ts`, built on `custom_app_guard.ts`) and plan (`catalog_source_import.ts`). It then writes ordinary `services` rows tagged with `catalog_source_id`, so install, update, logs and auto-update work unchanged.

**Tech Stack:** AdonisJS 6, Lucid (MySQL), VineJS, `node:test` with ts-node, React + Inertia, dockerode.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md`, phase 5 (goal 5).

## Global Constraints

- Stack: AdonisJS 6 + TypeScript backend, React/Inertia frontend, Lucid migrations in `admin/database/migrations/`, settings in `KVStore`, background work on BullMQ queues.
- Tests: `node:test` unit specs in `admin/tests/unit/*.spec.ts`, run with `npm run test:unit` in `admin/`. Pure decision logic goes in `admin/app/utils/*`.
- Every behaviour change is opt-in or invisible to existing installs. Migrations are additive.
- Anti-goal: no feature may need internet at runtime after its content is downloaded. Every new app must work with the WAN unplugged, and a third-party source must keep working from its cached copy.
- Selection criteria for apps: "works offline, maintained, arm64 image available, fits the survival/education/household audience".
- Third-party sources use "a URL or file of app definitions in the existing service format" with "the same safety guard used for custom containers".
- The plan ends with docs updates under `admin/docs/` and a README/FAQ line.
- Phase 1 (auth), when it lands, must treat the new `/api/system/catalog-sources` POST/DELETE routes as admin-only mutating routes. This plan adds no auth of its own.

## Review Focus

1. **A URL source refreshed while the box is offline.** The fetch fails. The source keeps its cached document, no `services` row is deleted, and the UI shows "Last refresh failed … showing copy from <date>". Test: Task 7 `shouldApplyFetchedDocument refuses an empty document when the cache has apps`, and the Task 9 manual API check, step 5.3.
2. **A source is removed while one of its apps is installed.** The container keeps running and the row becomes a custom app (`is_custom=true`, `catalog_source_id=null`), so it can still be deleted. Test: Task 7 `planSourceRemoval converts installed rows to custom and deletes the rest`.
3. **A third-party app declares a host port that a built-in (installed or not) or another source already owns.** Example: 8400. The importer moves it into 8700–8990, and `ui_location` follows. Test: Task 7 `remaps a host port owned by a built-in and rewrites ui_location`.
4. **Path traversal through tokens.** Inputs such as `{{APP_DATA}}/../../vaultwarden:/x`, `{{NOMAD_STORAGE}}:/x` and `{{NOMAD_STORAGE}}/ollama:/x` are blocked. Test: Task 6 `blocks traversal out of APP_DATA`, `blocks the bare storage root`, `blocks another app's private folder`.
5. **A user edited an installed third-party app, then the source is refreshed.** The edit survives (`is_user_modified`). Test: Task 7 `leaves user-modified installed rows untouched`.

---

## App selection (decided)

The catalog has 16 visible apps today, more than the report's "12" (`reports/Offline knowledge server competitors.md:29`), because the report counts upstream. Calibre-Web and Kolibri, which IIAB ships, already exist here (`service_seeder.ts` CALIBREWEB, KOLIBRI_GEN2). Rejected: **Moodle, MediaWiki, WordPress, Sugarizer, Paperless-ngx, Immich, Mattermost/Matrix**, because each needs a separate DB/Redis/Mongo container and the catalog shape is one image per row with a single `depends_on`. **Navidrome, Memos, Open WebUI, LibreTranslate, draw.io** duplicate Jellyfin, FlatNotes, AI chat, Translate and Excalidraw. **Pi-hole/AdGuard** need port 53, which collides with phase 3's hotspot DNS.

Every image below was checked on 2026-12-06 against Docker Hub or the ghcr.io manifest for amd64 and arm64, except where marked **UNVERIFIED**.

| # | service_name const | Friendly / powered_by | Image (pinned) | Host→container ports | Binds (`${S}` = storage root) | Env | Category | ui_location | Rival / why |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `SYNCTHING` = `nomad_syncthing` | File Sync / Syncthing | `syncthing/syncthing:2.1.7` | 8510→8384/tcp, 22000→22000/tcp, 22000→22000/udp, 21027→21027/udp | `${S}/syncthing:/var/syncthing` | `PUID=1000`, `PGID=1000` | networking | `8510` | Umbrel/CasaOS staple. Syncs phones and laptops over the LAN; local discovery works without internet. |
| 2 | `DOKUWIKI` = `nomad_dokuwiki` | Community Wiki / DokuWiki | `dokuwiki/dokuwiki:2026-07-14c` | 8520→8080/tcp | `${S}/dokuwiki:/storage` | — | education | `8520` | Answers IIAB's MediaWiki. Flat-file, so no DB container. Official image. |
| 3 | `MEALIE` = `nomad_mealie` | Recipes & Meal Planner / Mealie | `ghcr.io/mealie-recipes/mealie:v3.32.0` | 8530→9000/tcp | `${S}/mealie:/app/data` | `ALLOW_SIGNUP=false`, `TZ=Etc/UTC` | household | `8530` | Umbrel top app. Food planning from stored supplies. URL import needs internet, but manual entry works offline. |
| 4 | `GROCY` = `nomad_grocy` | Pantry & Supplies / Grocy | `linuxserver/grocy:4.7.1` | 8540→80/tcp | `${S}/grocy:/config` | `PUID=1000`, `PGID=1000`, `TZ=Etc/UTC` | household | `8540` | Stock levels and best-before dates for a prepper pantry. Homebox tracks durable items, not consumables. LinuxServer image (precedent: Calibre-Web). |
| 5 | `AUDIOBOOKSHELF` = `nomad_audiobookshelf` | Audiobooks & Podcasts / Audiobookshelf | `ghcr.io/advplyr/audiobookshelf:2.38.0` | 8550→80/tcp | `${S}/audiobookshelf/config:/config`, `${S}/audiobookshelf/metadata:/metadata`, `${S}/media/Audiobooks:/audiobooks`, `${S}/media/Podcasts:/podcasts` | — | media | `8550` | CasaOS/Umbrel app. Jellyfin has no per-book progress or chapters. |
| 6 | `ACTUAL` = `nomad_actual` | Budget / Actual Budget | `actualbudget/actual-server:26.12.0` | 8560→5006/tcp | `${S}/actual:/data` | `ACTUAL_HTTPS_KEY=/data/certs/key.pem`, `ACTUAL_HTTPS_CERT=/data/certs/cert.pem` | household | `https:8560` | Local-first household budgeting. **Needs HTTPS off-localhost** (SharedArrayBuffer), so it uses the Vaultwarden self-signed cert pattern. **UNVERIFIED:** env names and the HTTPS requirement; confirm against the Actual docs before merging. |
| 7 | `JUPYTER` = `nomad_jupyter` | Coding Notebooks / JupyterLab | `quay.io/jupyter/scipy-notebook:<newest YYYY-MM-DD tag>` | 8570→8888/tcp | `${S}/jupyter:/home/jovyan/work` | `JUPYTER_TOKEN=nomad` | education | `8570` | Answers IIAB's JupyterHub; single-user. **UNVERIFIED:** quay.io was unreachable from the planning sandbox. The implementer resolves the newest multi-arch date tag with `docker manifest inspect` and pins it; Task 1's test rejects `latest`. Runs as uid 1000:100, so `dataDirOwner: '1000:100'`. |
| 8 | `ETHERPAD` = `nomad_etherpad` | Shared Docs / Etherpad | `etherpad/etherpad:3.3.22` | 8580→9001/tcp | `${S}/etherpad:/opt/etherpad-lite/var` | `DB_TYPE=sqlite`, `DB_FILENAME=var/etherpad.db` | education | `8580` | Classroom co-writing with no accounts. **UNVERIFIED:** sqlite env names and runtime uid (expected 5001:0 → `dataDirOwner: '5001:0'`). |
| 9 | `NEXTCLOUD` = `nomad_nextcloud` | Cloud Files & Calendar / Nextcloud | `nextcloud:34.0.6-apache` | 8590→80/tcp | `${S}/nextcloud:/var/www/html` | — (first-run wizard; choose SQLite) | productivity | `8590` | Ships in both IIAB and Umbrel. Calendar, contacts and phone sync that FileBrowser lacks. Pinned to the production major; Nextcloud cannot skip majors. `minMemoryMB: 1024, minDiskMB: 2048`. |
| 10 | `HOME_ASSISTANT` = `nomad_home_assistant` | Home & Power Monitor / Home Assistant | `ghcr.io/home-assistant/home-assistant:2026.11.3` | 8123→8123/tcp | `${S}/home-assistant:/config` | `TZ=Etc/UTC` | household | `8123` | Umbrel's #1 app. Off-grid solar, battery and sensor dashboards. Uses port 8123 because the HA companion apps assume it. Bridge networking means **no mDNS discovery or USB radios**; this goes in the docs. `minMemoryMB: 1024`. |

Display order is 40–49 in table order. Icons, each added to `inertia/lib/icons.ts`: `IconRefresh`, `IconNotebook`, `IconToolsKitchen2`, `IconBasket`, `IconHeadphones`, `IconPigMoney`, `IconBrandPython`, `IconWriting`, `IconCloud`, `IconSolarPanel`. Apps with seeded default logins get them in the docs: Mealie `changeme@example.com / MyPassword`, Grocy `admin / admin`, Jupyter token `nomad`.

## Third-party source format (decided)

The format reuses the seed-record field names from `service_seeder.ts`, with three differences. `container_config` is an object, not a JSON string. Host paths use tokens instead of absolute paths, because a source cannot know the box's storage path. `id` replaces `service_name`.

```json
{
  "version": 1,
  "name": "Example Community Apps",
  "homepage": "https://example.org/nomad-apps",
  "apps": [
    {
      "id": "kanboard",
      "friendly_name": "Kanboard",
      "powered_by": "Kanboard",
      "description": "Simple task boards",
      "icon": "IconLayoutKanban",
      "container_image": "kanboard/kanboard:v1.2.48",
      "source_repo": "https://github.com/kanboard/kanboard",
      "container_command": null,
      "container_config": {
        "HostConfig": {
          "PortBindings": { "80/tcp": [{ "HostPort": "8710" }] },
          "Binds": ["{{APP_DATA}}/data:/var/www/app/data", "{{NOMAD_STORAGE}}/books:/books:ro"]
        },
        "ExposedPorts": { "80/tcp": {} },
        "Env": ["PLUGIN_INSTALLER=false"]
      },
      "ui_location": "8710",
      "category": "productivity",
      "depends_on": null,
      "metadata": { "minMemoryMB": 256, "minDiskMB": 512, "dataDirOwner": "1000:1000" }
    }
  ]
}
```

Rules:

- **Versioning.** `version` is the format version and must be `1`. A higher number means "requires a newer NOMAD" and the whole document is rejected.
- **Limits.** The document is at most 1 MiB, with at most 100 apps and 20 sources.
- **Allowed config keys.** `container_config` may only contain `HostConfig`, `ExposedPorts` and `Env`. `HostConfig` may only contain `PortBindings`, `Binds`, `RestartPolicy`, `Memory` and `NanoCpus`. Anything else (`Privileged`, `CapAdd`, `Devices`, `NetworkMode`, `User`, `Labels`, …) is **blocked**.
- **Binds.**
  - Each bind must start with `{{APP_DATA}}` or `{{NOMAD_STORAGE}}/<books|media|zim|maps>`.
  - `{{APP_DATA}}` expands to `<storage>/ext/<sourceSlug>/<id>`.
  - After normalisation the path must stay inside one of those roots. It is then also run through `evaluateBindMounts`.
- **Ports.** Host ports must be 1024–65535. No `HostIp` is allowed. `ui_location` is `null`, `"<port>"` or `"https:<port>"`, and the port must be a declared host port.
- **Dependencies.** `depends_on` is `null` or a built-in service name.
- **Image.** The image goes through `evaluateImageReference`. A blocked image is blocked. A moving tag or untrusted registry is a **warning**, and the user must tick "install anyway", as for custom apps.
- **Naming.** Rows are named `nomad_ext_<sourceSlug>_<id>`, so they can never collide with a built-in name. An app whose image repository equals a built-in's is **skipped** ("duplicates built-in X").
- **Port collisions.** A host port already held by any `services` row, by 8080 (admin) or by 9999 (Dozzle) is moved to the next free port in 8700–8990 (step 10), and the move is noted in the import report.
- **Cache.** The last good document is stored on the source row. A failed refresh never deletes apps.
- **File sources.** These are uploaded through the browser (read as text client-side), which is the USB-stick / offline path. Refreshing one re-applies the cached copy, or a newly uploaded file.
- **Removing a source.** Uninstalled rows are deleted. Installed rows become custom apps.

---

## File structure

| File | Responsibility |
|---|---|
| `admin/database/seeders/service_seeder.ts` (modify) | 10 new entries; `DEFAULT_SERVICES` made non-private for tests |
| `admin/constants/service_names.ts` (modify) | 10 new names |
| `admin/constants/service_categories.ts` (create) | `SERVICE_CATEGORIES` shared by validator and schema |
| `admin/constants/supply_depot_docs.ts` (modify) | 10 doc anchors |
| `admin/app/utils/app_data_dirs.ts` (create) | Pure: which bind dirs to pre-create and with what owner |
| `admin/app/utils/port_allocation.ts` (create) | Pure: collect host ports, next free port, ranges |
| `admin/app/utils/catalog_source_schema.ts` (create) | Pure: parse and shape-validate a source document |
| `admin/app/utils/catalog_source_guard.ts` (create) | Pure: third-party safety rules, token expansion, bind parsing |
| `admin/app/utils/catalog_source_import.ts` (create) | Pure: names, collisions, create/update/remove plan, removal plan |
| `admin/database/migrations/1787000000001_create_catalog_sources_table.ts` (create) | `catalog_sources` table |
| `admin/database/migrations/1787000000002_add_catalog_source_id_to_services.ts` (create) | FK column on `services` |
| `admin/app/models/catalog_source.ts` (create), `admin/app/models/service.ts` (modify) | Models |
| `admin/app/services/catalog_source_service.ts` (create) | Fetch, cache, apply plan in a transaction, remove |
| `admin/app/controllers/catalog_sources_controller.ts` (create), `admin/app/validators/catalog_sources.ts` (create), `admin/start/routes.ts` (modify) | HTTP API |
| `admin/app/controllers/system_controller.ts` (modify) | Install/preflight guard re-check for third-party rows |
| `admin/app/services/docker_service.ts` (modify) | Owned-dir pre-create; Actual cert preinstall |
| `admin/app/services/system_service.ts`, `admin/types/services.ts` (modify) | Expose source id/name; port suggestion uses all rows |
| `admin/inertia/pages/supply-depot.tsx`, `admin/inertia/components/CatalogSourcesModal.tsx` (create), `admin/inertia/lib/api.ts`, `admin/inertia/lib/icons.ts` (modify) | UI |
| `admin/docs/supply-depot-apps.md`, `admin/docs/community-add-ons.md`, `README.md`, `FAQ.md` (modify) | Docs |

---

### Task 1: Catalog invariants test + shared categories (adds `household`)

**Files:**
- Modify: `admin/database/seeders/service_seeder.ts:37` (`private static DEFAULT_SERVICES` → `static DEFAULT_SERVICES`)
- Create: `admin/constants/service_categories.ts`
- Modify: `admin/app/validators/system.ts:89-91` (category enum)
- Modify: `admin/inertia/pages/supply-depot.tsx:55-78` (CATEGORIES, CATEGORY_COLORS)
- Test: `admin/tests/unit/supply_depot_catalog.spec.ts`

**Interfaces:**
- Produces: `export const SERVICE_CATEGORIES = ['productivity','media','security','networking','utility','ai','education','household','custom'] as const`; `export type ServiceCategory = (typeof SERVICE_CATEGORIES)[number]`; `ServiceSeeder.DEFAULT_SERVICES` readable from tests.

- [ ] **Step 1: Write the failing test** `tests/unit/supply_depot_catalog.spec.ts`:

```ts
import ServiceSeeder from '../../database/seeders/service_seeder.js'
import { SERVICE_CATEGORIES } from '../../constants/service_categories.js'
import { SERVICE_NAMES } from '../../constants/service_names.js'
const catalog = ServiceSeeder.DEFAULT_SERVICES
const hostPorts = (s) => Object.values(JSON.parse(s.container_config).HostConfig?.PortBindings ?? {})
  .flat().map((b: any) => `${b.HostPort}`)
// Same host port may appear twice only as tcp+udp of one service (Syncthing 22000).
test('no two services publish the same host port', ...)  // assert per-service Set, then global uniqueness across services
test('every image is pinned (no :latest, no missing tag)', ...) // reuse evaluateImageReference: no warning containing 'moving tag'
test('every category is a known SERVICE_CATEGORIES value or null', ...)
test('every service_name is a SERVICE_NAMES value', ...)
test('the household category exists', () => assert.ok(SERVICE_CATEGORIES.includes('household')))
```

- [ ] **Step 2: Run to verify it fails.** Run: `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/supply_depot_catalog.spec.ts`. Expected: FAIL (module `service_categories.js` not found).
- [ ] **Step 3: Implement.** Create `service_categories.ts`. Make `DEFAULT_SERVICES` public. In `customAppValidator`, replace the inline enum with `vine.enum(SERVICE_CATEGORIES)`. Add `{ id: 'household', label: 'Household' }` after `education` in `CATEGORIES`, and `household: 'border border-desert-olive-light bg-desert-tan-lighter text-desert-olive-dark'` to `CATEGORY_COLORS`.
- [ ] **Step 4: Run to verify it passes.** Same command. Expected: PASS. Then `npm run test:unit`. Expected: all PASS.
- [ ] **Step 5: Commit.** `git add admin/constants/service_categories.ts admin/database/seeders/service_seeder.ts admin/app/validators/system.ts admin/inertia/pages/supply-depot.tsx admin/tests/unit/supply_depot_catalog.spec.ts && git commit -m "test(catalog): pin catalog invariants; add household category"`

### Task 2: Pre-create app data dirs with the image's owner

Some images run as non-root (Jupyter 1000:100, Etherpad 5001:0). Docker creates missing bind sources as root, so these apps would crash. Third-party apps also need this.

**Files:**
- Create: `admin/app/utils/app_data_dirs.ts`
- Modify: `admin/app/services/docker_service.ts` (`_createContainer`, after the image pull at ~line 694, before `_runPreinstallActions__*`)
- Test: `admin/tests/unit/app_data_dirs.spec.ts`

**Interfaces:**
- Produces:
  - `parseDataDirOwner(metadata: unknown): { uid: number; gid: number } | null`. It accepts a string or an object `metadata` (the MySQL JSON column may arrive parsed), reads `dataDirOwner` matching `/^\d+:\d+$/`, and returns null otherwise.
  - `storageRelativeBindSources(binds: string[] | undefined, storageRoot: string): string[]`. It returns the host side of each bind relative to `storageRoot`, deduplicated. It excludes the root itself and anything outside it.

- [ ] **Step 1: Write failing tests:**
  - `parseDataDirOwner('{"dataDirOwner":"1000:100"}')` → `{uid:1000,gid:100}`; same for the object form.
  - `parseDataDirOwner({dataDirOwner:'root'})` → null; `parseDataDirOwner(null)` → null.
  - `storageRelativeBindSources(['/s/jupyter:/home/jovyan/work','/s/books:/books:ro','/etc/x:/x','/s:/all'], '/s')` → `['jupyter','books']`.
  - `storageRelativeBindSources(['/s/a/../b:/x'], '/s')` → `['b']` (normalised).
- [ ] **Step 2: Run to verify they fail.** Run: `node --import ts-node-maintained/register/esm --test tests/unit/app_data_dirs.spec.ts`. Expected: FAIL (module not found).
- [ ] **Step 3: Implement** both functions. In `DockerService` add `private async _prepareOwnedDataDirs(service: Service, containerConfig: any): Promise<void>`. When `parseDataDirOwner(service.metadata)` is non-null, then for each relative path under `join(process.cwd(), 'storage', rel)` that does **not yet exist**: `mkdir(recursive)` then `chown(uid, gid)`. Never chown an existing directory, so shared folders like `books` and user data are left alone. Call it in `_createContainer` with `storageRoot = await this._resolveHostStorageRoot()`; `_applyHostStorageRoot` has already rewritten binds to that root.
- [ ] **Step 4: Run to verify they pass.** Same command. Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(docker): pre-create bind dirs owned by the image's runtime user"`

### Task 3: Add the 10 built-in apps

**Files:**
- Modify: `admin/constants/service_names.ts` (10 constants, after `TRANSLATE`; update the range comment to "ports 8400–8599, plus 8123 for Home Assistant")
- Modify: `admin/database/seeders/service_seeder.ts` (10 entries after TRANSLATE, in the table order above)
- Modify: `admin/inertia/lib/icons.ts` (10 icons from the table)
- Modify: `admin/constants/supply_depot_docs.ts` (anchors `syncthing`, `dokuwiki`, `mealie`, `grocy`, `audiobookshelf`, `actual-budget`, `jupyterlab`, `etherpad`, `nextcloud`, `home-assistant`)
- Modify: `admin/app/services/docker_service.ts` (`_runPreinstallActions__Actual`, mirroring Vaultwarden: `_ensureSelfSignedCert(join(process.cwd(), '/storage/actual/certs'), 'Project NOMAD Actual Budget')`, plus a branch in `_createContainer` next to the Vaultwarden one)
- Modify: `admin/app/utils/fs.ts` (`ACTUAL_STORAGE_PATH = '/storage/actual'`)
- Modify: `admin/docs/supply-depot-apps.md` (10 sections, each `## <Name> {% #<anchor> %}`: what it's for, first login, offline caveats from the table)
- Test: `admin/tests/unit/supply_depot_catalog.spec.ts`

**Interfaces:**
- Consumes: Task 1 categories; Task 2 `metadata.dataDirOwner`.
- Produces: `SERVICE_NAMES.{SYNCTHING,DOKUWIKI,MEALIE,GROCY,AUDIOBOOKSHELF,ACTUAL,JUPYTER,ETHERPAD,NEXTCLOUD,HOME_ASSISTANT}`.

Each entry follows the existing shape:
- `RestartPolicy unless-stopped`
- `ExposedPorts` matching the `PortBindings`
- `installed: false`, `installation_status: 'idle'`, `is_dependency_service: false`, `is_custom: false`, `depends_on: null`
- metadata: Jupyter `{ minMemoryMB: 1024, minDiskMB: 4096, dataDirOwner: '1000:100' }`, Etherpad `{ minMemoryMB: 256, minDiskMB: 512, dataDirOwner: '5001:0' }`, Nextcloud `{ minMemoryMB: 1024, minDiskMB: 2048 }`, Home Assistant `{ minMemoryMB: 1024, minDiskMB: 2048 }`; others omit it.

- [ ] **Step 1: Write the failing tests** (append to the spec):

```ts
const NEW = ['SYNCTHING','DOKUWIKI','MEALIE','GROCY','AUDIOBOOKSHELF','ACTUAL','JUPYTER','ETHERPAD','NEXTCLOUD','HOME_ASSISTANT']
test('all 10 new apps are in the catalog with a doc anchor', () => {
  for (const k of NEW) {
    const name = (SERVICE_NAMES as any)[k]
    assert.ok(catalog.find((s) => s.service_name === name), k)
    assert.ok(getSupplyDepotDocLink(name), `${k} doc anchor`)
  }
})
test('Actual Budget is served over https on 8560', () => assert.equal(byName(SERVICE_NAMES.ACTUAL).ui_location, 'https:8560'))
test('Syncthing publishes 22000 tcp+udp and 21027 udp', ...) // keys '22000/tcp','22000/udp','21027/udp'
test('every new app binds only under the storage root', ...) // each Binds host side startsWith the storage env default
```

- [ ] **Step 2: Run to verify they fail.** Run: `node --import ts-node-maintained/register/esm --test tests/unit/supply_depot_catalog.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Resolve the UNVERIFIED rows before writing them.** From a networked box:
  - Run `docker manifest inspect quay.io/jupyter/scipy-notebook:<tag>` and pin the newest date tag that lists amd64 and arm64.
  - Confirm the Etherpad and Actual env names and uids with `docker run --rm --entrypoint id <image>` and the upstream docs.
  - If any of these fails verification, drop that app from the catalog rather than ship it broken, and note it in the commit message.
- [ ] **Step 4: Implement** the entries, constants, icons, anchors, the Actual preinstall and the doc sections.
- [ ] **Step 5: Run to verify they pass.** `npm run test:unit && npm run typecheck`. Expected: PASS, no type errors.
- [ ] **Step 6: Smoke-install each app on x86 and, if available, a Pi 5.** Unplug the WAN after the image pull. Run `node ace db:seed` then install from the Supply Depot UI. Expected: each Open link loads and the app survives a container restart. Record any failure in `admin/docs/supply-depot-apps.md` or drop the app.
- [ ] **Step 7: Commit.** `git commit -m "feat(supply-depot): add 10 offline apps (Syncthing, DokuWiki, Mealie, Grocy, Audiobookshelf, Actual, JupyterLab, Etherpad, Nextcloud, Home Assistant)"`

### Task 4: Port allocation helper (shared by custom suggestions and third-party import)

Today `getNextSuggestedCustomPort` (`system_service.ts:1147`) only counts custom rows and running containers. It would hand out a port owned by an uninstalled built-in or third-party row.

**Files:**
- Create: `admin/app/utils/port_allocation.ts`
- Modify: `admin/app/services/system_service.ts:1147-1177`
- Test: `admin/tests/unit/port_allocation.spec.ts`

**Interfaces:**
- Produces:
  - `collectHostPorts(containerConfig: string | Record<string, any> | null | undefined): number[]`. It handles both string and parsed JSON-column forms, like `service_catalog_merge.ts`.
  - `nextFreePort(taken: ReadonlySet<number>, range: PortRange): number | null`
  - `interface PortRange { start: number; step: number; max: number }`
  - `RESERVED_HOST_PORTS: readonly number[] = [8080, 9999]`
  - `CUSTOM_PORT_RANGE = { start: 8600, step: 10, max: 8690 }`
  - `THIRD_PARTY_PORT_RANGE = { start: 8700, step: 10, max: 8990 }`

- [ ] **Step 1: Write failing tests:**
  - `collectHostPorts` reads both string and object configs, including multi-port and udp.
  - `nextFreePort(new Set([8700,8710]), THIRD_PARTY_PORT_RANGE) === 8720`.
  - Returns `null` when the range is full.
  - `CUSTOM_PORT_RANGE.max < THIRD_PARTY_PORT_RANGE.start`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/port_allocation.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.** Rewrite `getNextSuggestedCustomPort` to build `taken` from **all** `services` rows via `collectHostPorts`, plus `RESERVED_HOST_PORTS`, plus running container public ports. Use `nextFreePort(taken, CUSTOM_PORT_RANGE) ?? nextFreePort(taken, { start: 9000, step: 10, max: 65530 })`, so ten-plus custom apps still get a suggestion past the third-party range.
- [ ] **Step 4: Run to verify they pass.** Same command, then `npm run test:unit`. Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "fix(supply-depot): port suggestions account for every catalog row"`

### Task 5: Catalog document parser

**Files:**
- Create: `admin/app/utils/catalog_source_schema.ts`
- Test: `admin/tests/unit/catalog_source_schema.spec.ts`

**Interfaces:**
- Consumes: `SERVICE_CATEGORIES` (Task 1).
- Produces:

```ts
export const CATALOG_FORMAT_VERSION = 1
export const CATALOG_LIMITS = { maxBytes: 1_048_576, maxApps: 100, maxSources: 20, maxPortsPerApp: 20, maxBindsPerApp: 20, maxEnvPerApp: 100 }
export interface CatalogAppDefinition {
  id: string; friendly_name: string; powered_by: string | null; description: string | null; icon: string | null
  container_image: string; source_repo: string | null; container_command: string | null
  container_config: { HostConfig?: Record<string, unknown>; ExposedPorts?: Record<string, object>; Env?: string[]; [k: string]: unknown }
  ui_location: string | null; category: ServiceCategory; depends_on: string | null
  metadata: { minMemoryMB?: number; minDiskMB?: number; dataDirOwner?: string } | null
}
export interface CatalogDocument { version: 1; name: string; homepage: string | null; apps: CatalogAppDefinition[] }
export interface SkippedApp { id: string; reasons: string[] }
export type ParseCatalogResult = { ok: true; document: CatalogDocument; skipped: SkippedApp[] } | { ok: false; error: string }
export function parseCatalogDocument(raw: string): ParseCatalogResult
```

Document-level failures return `ok:false`: not JSON, over `maxBytes` (UTF-8 bytes), `version` missing or not an integer, `version > 1` (message contains `newer version of NOMAD`), `apps` not an array, and more than `maxApps` apps.

App-level shape failures go into `skipped` and do not reject the document:
- `id` not matching `/^[a-z0-9][a-z0-9_]{0,39}$/`, or a duplicate id (the second one is skipped)
- `friendly_name` empty or longer than 100
- `description` longer than 255 (the `services.description` column size)
- `container_command` longer than 255
- `container_image` missing
- `container_config` not an object
- `Env` not a string array
- port, bind or env counts over the limits

Normalisation: an unknown or missing `category` becomes `'custom'`. An `icon` not matching `/^Icon[A-Za-z0-9]+$/` becomes `null`. Optional strings become `null`. Unknown metadata keys are dropped, as are non-numeric `minMemoryMB`/`minDiskMB`.

- [ ] **Step 1: Write failing tests**, one per rule above. Include the format example in this plan as a fixture that parses to one app with `category 'productivity'`, and `parseCatalogDocument('{"version":2,"apps":[]}')` → `{ ok:false }` with `/newer version of NOMAD/`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_schema.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** `parseCatalogDocument` with hand-written checks (no VineJS, so the util stays dependency-free).
- [ ] **Step 4: Run to verify they pass.** Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(catalog-sources): parse and shape-validate third-party catalog documents"`

### Task 6: Third-party safety guard

**Files:**
- Create: `admin/app/utils/catalog_source_guard.ts`
- Test: `admin/tests/unit/catalog_source_guard.spec.ts`

**Interfaces:**
- Consumes: `evaluateBindMounts`, `evaluateImageReference`, `GuardEvaluation` from `#services/custom_app_guard`; `CatalogAppDefinition` (Task 5).
- Produces:

```ts
export const SHARED_CONTENT_DIRS = ['books', 'media', 'zim', 'maps'] as const
export interface ThirdPartyContext { storageRoot: string; sourceSlug: string; builtInServiceNames: ReadonlySet<string> }
export interface ThirdPartyEvaluation extends GuardEvaluation { expandedBinds: string[] }
export function appDataDir(ctx: ThirdPartyContext, appId: string): string   // `${storageRoot}/ext/${sourceSlug}/${appId}`
export function parseBind(bind: string): { host_path: string; container_path: string; mode: 'ro' | 'rw' | null } | null
export function evaluateThirdPartyApp(app: CatalogAppDefinition, ctx: ThirdPartyContext): ThirdPartyEvaluation
```

Blocked, with messages naming the offending key or path:
- non-allowlisted top-level or `HostConfig` keys (see format rules)
- a bind without a token prefix
- a bind with more than 3 colon-separated parts, or a mode other than `ro`/`rw`
- an expanded and normalised host path outside `appDataDir` and outside `${storageRoot}/<SHARED_CONTENT_DIRS>`. This includes the bare storage root and other apps' folders such as `vaultwarden` and `ollama`.
- anything `evaluateBindMounts` blocks
- a `PortBindings` key not matching `/^\d{1,5}\/(tcp|udp)$/`, an entry that is not exactly one `{ HostPort: "<digits>" }`, a host port outside 1024–65535, or any `HostIp`
- `Env` entries not matching `/^[A-Za-z_][A-Za-z0-9_]*=/`
- a `ui_location` not matching `/^(https:)?\d+$/` or not among the declared host ports
- `depends_on` not in `builtInServiceNames`
- a `dataDirOwner` not matching `/^\d+:\d+$/`
- `evaluateImageReference` blocks

Warnings: whatever `evaluateImageReference` warns on.

- [ ] **Step 1: Write failing tests:**
  - `blocks traversal out of APP_DATA`: `{{APP_DATA}}/../../vaultwarden:/x`
  - `blocks the bare storage root`: `{{NOMAD_STORAGE}}:/x`
  - `blocks another app's private folder`: `{{NOMAD_STORAGE}}/ollama:/x`
  - `blocks an absolute host path`: `/home/user:/x`
  - `allows read-only books`: `{{NOMAD_STORAGE}}/books:/books:ro` → `expandedBinds` contains `/s/books:/books:ro`
  - `expands APP_DATA`: `{{APP_DATA}}/data:/data` → `/s/ext/src/app1/data:/data`
  - `blocks Privileged` (`HostConfig.Privileged: true`), `blocks NetworkMode host`, `blocks top-level User`, `blocks Labels`
  - `blocks host port 80`, `blocks HostIp`
  - `blocks ui_location pointing at an undeclared port`, `blocks a path ui_location like /chat`
  - `blocks depends_on an unknown service`
  - `warns (does not block) on :latest`
  - `blocks the docker socket even via shared dir` (`{{NOMAD_STORAGE}}/media/../../../var/run/docker.sock:/s`)
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_guard.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.** Expand tokens by string replace of the leading token only, then `path.posix.normalize`, then the containment check with the same `isWithin` semantics as `custom_app_guard.ts:37`. Then call `evaluateBindMounts` on `{host_path, container_path}`.
- [ ] **Step 4: Run to verify they pass.** Expected: PASS. Also run `custom_app_guard.spec.ts`. Expected: unchanged PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(catalog-sources): guard third-party app definitions"`

### Task 7: Import planner and removal planner

**Files:**
- Create: `admin/app/utils/catalog_source_import.ts`
- Test: `admin/tests/unit/catalog_source_import.spec.ts`

**Interfaces:**
- Consumes: Tasks 4, 5, 6; `mergeContainerConfigPreservingHostPorts`, `mergeUiLocationPreservingHostPort` from `service_catalog_merge.ts`; `DEFAULT_MEMORY_MB`, `DEFAULT_CPUS` from `custom_app_guard.ts`.
- Produces:

```ts
export function sourceSlugFromName(name: string, existingSlugs: ReadonlySet<string>): string // [a-z0-9_]{1,24}; '_2','_3'… on clash; 'source' if empty
export function thirdPartyServiceName(sourceSlug: string, appId: string): string            // `nomad_ext_${sourceSlug}_${appId}`
export function imageRepository(image: string): string // strips tag/digest; 'nginx' → 'docker.io/library/nginx'; 'lscr.io/x/y:1' → 'lscr.io/x/y'
export interface ExistingThirdPartyRow { service_name: string; installed: boolean; is_user_modified: boolean; container_config: string | Record<string, any> | null; ui_location: string | null }
export interface BuiltInRef { service_name: string; friendly_name: string | null; container_image: string }
export interface ImportInput { sourceSlug: string; storageRoot: string; apps: CatalogAppDefinition[]; existingRows: ExistingThirdPartyRow[]; takenHostPorts: ReadonlySet<number>; builtIns: BuiltInRef[] }
export interface ServiceRowFields { service_name: string; friendly_name: string; powered_by: string | null; description: string | null; icon: string | null; container_image: string; source_repo: string | null; container_command: string | null; container_config: string; ui_location: string | null; category: string; depends_on: string | null; metadata: string; display_order: number }
export interface ImportPlan { create: ServiceRowFields[]; update: ServiceRowFields[]; remove: string[]; retained: string[]; skipped: SkippedApp[]; notes: { id: string; message: string }[] }
export function planCatalogImport(input: ImportInput): ImportPlan
export function planSourceRemoval(rows: { service_name: string; installed: boolean }[]): { deleteRows: string[]; convertToCustom: string[] }
export function shouldApplyFetchedDocument(fresh: ParseCatalogResult, cachedAppCount: number): boolean
```

`shouldApplyFetchedDocument` returns false when `!fresh.ok`, or when `fresh.document.apps.length === 0 && cachedAppCount > 0`. In the second case the caller keeps the cache and records an error; an empty upstream file must not wipe installed listings.

`planCatalogImport` rules, applied per app in document order:
1. Run `evaluateThirdPartyApp`. If anything is blocked, skip the app with those reasons.
2. If `imageRepository` equals a built-in's, skip it with "duplicates built-in <friendly_name>".
3. Build `container_config`: allowlisted fields, `expandedBinds`, `RestartPolicy {Name:'unless-stopped'}`, `Memory` defaulted to `DEFAULT_MEMORY_MB` MiB in bytes, and `NanoCpus` defaulted to `DEFAULT_CPUS × 1e9`.
4. Build `metadata`: the app's metadata plus `thirdPartyWarnings: string[]` (the guard warnings).
5. Ports:
   - If the existing row is installed and not user-modified, update it through the two merge helpers, which keep the live host ports.
   - If the existing row is installed and user-modified, add it to `retained` and do not update it.
   - Otherwise, for each host port: if it is in `takenHostPorts` or already assigned earlier in this plan, take `nextFreePort(THIRD_PARTY_PORT_RANGE)`, rewrite the same port in `ui_location`, and add the note "port X is used by another app; using Y". If no port is free, skip the app.
6. Set `display_order` to `1000 + index`.
7. Existing rows of this source that are absent from the document: uninstalled rows go to `remove`, installed rows go to `retained`.

- [ ] **Step 1: Write failing tests:**
  - `names are namespaced`: `thirdPartyServiceName('acme','wiki') === 'nomad_ext_acme_wiki'`
  - `slug clash appends suffix`
  - `imageRepository normalises docker hub`
  - `skips an app duplicating a built-in image` (built-in `ghcr.io/kiwix/kiwix-serve:3.8.1` vs app `ghcr.io/kiwix/kiwix-serve:3.9.0`)
  - `remaps a host port owned by a built-in and rewrites ui_location` (taken 8400; app declares 8400 with `ui_location 'https:8400'` → 8700 / `'https:8700'`, and a note)
  - `two apps in one document asking for the same port get distinct ports`
  - `keeps live host ports on an installed, unmodified row`
  - `leaves user-modified installed rows untouched` (row not in `update`; in `retained`)
  - `removes uninstalled rows missing from the document; retains installed ones`
  - `blocked apps are skipped with guard reasons and do not stop others`
  - `defaults memory and cpu caps`
  - `planSourceRemoval converts installed rows to custom and deletes the rest`
  - `shouldApplyFetchedDocument refuses an empty document when the cache has apps`
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_import.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass.** Expected: PASS; `npm run test:unit` all PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(catalog-sources): plan imports, collisions and source removal"`

### Task 8: Schema and models

**Files:**
- Create: `admin/database/migrations/1787000000001_create_catalog_sources_table.ts`
- Create: `admin/database/migrations/1787000000002_add_catalog_source_id_to_services.ts`
- Create: `admin/app/models/catalog_source.ts`
- Modify: `admin/app/models/service.ts`
- Modify: `admin/database/seeders/service_seeder.ts:12-29` (omit `catalog_source_id` from `ServiceSeedRecord`)

**Interfaces:**
- Produces: the `catalog_sources` table with these columns:
  - `id` increments
  - `name` string(100) not null
  - `slug` string(24) unique not null
  - `kind` enum('url','file') not null
  - `url` string(2048) nullable
  - `cached_document` longText nullable
  - `document_sha256` string(64) nullable
  - `fetched_at` timestamp nullable
  - `last_error` text nullable
  - `last_report` json nullable (`{ created, updated, removed, retained, skipped: SkippedApp[], notes }`)
  - `created_at` / `updated_at`

  Also `services.catalog_source_id`: integer unsigned, nullable, references `catalog_sources.id`, `onDelete('SET NULL')`. Models: `CatalogSource` (snake-case naming strategy, as in `custom_library_source.ts`) and `Service.catalog_source_id: number | null`.

- [ ] **Step 1: Write both migrations** with `down()` dropping what `up()` adds. Additive only: existing rows get `null`.
- [ ] **Step 2: Run** `node ace migration:run` against the dev DB, then `node ace migration:rollback --batch=0`, then `node ace migration:run`. Expected: all succeed, and `services` rows are unchanged (`SELECT COUNT(*) FROM services WHERE catalog_source_id IS NOT NULL` → 0).
- [ ] **Step 3: Add the models.** Run `npm run typecheck`. Expected: no errors.
- [ ] **Step 4: Commit.** `git commit -m "feat(catalog-sources): add catalog_sources table and services.catalog_source_id"`

### Task 9: Catalog source service, API and install-time guard re-check

**Files:**
- Create: `admin/app/services/catalog_source_service.ts`
- Create: `admin/app/validators/catalog_sources.ts`
- Create: `admin/app/controllers/catalog_sources_controller.ts`
- Modify: `admin/start/routes.ts` (inside the `/api/system` group at ~line 640, using `documented(...)` like its neighbours)
- Modify: `admin/app/controllers/system_controller.ts:64-73` (installService), `:296-339` (preflightCheck)
- Modify: `admin/app/validators/system.ts:4-8` (`installServiceValidator` gets `force: vine.boolean().optional()`)
- Modify: `admin/app/services/system_service.ts:290-362`, `admin/types/services.ts` (ServiceSlim)
- Test: `admin/tests/unit/catalog_source_fetch.spec.ts`

**Interfaces:**
- Consumes: Tasks 4–8; `assertNotPrivateUrl` from `#validators/common`; `getStorageRoot` from `#services/custom_app_guard`.
- Produces:

```ts
export interface RefreshReport { ok: boolean; usedCache: boolean; error: string | null; created: number; updated: number; removed: number; retained: number; skipped: SkippedApp[]; notes: { id: string; message: string }[] }
export interface CatalogSourceView { id: number; name: string; slug: string; kind: 'url' | 'file'; url: string | null; fetched_at: string | null; last_error: string | null; app_count: number; installed_count: number; last_report: RefreshReport | null }
class CatalogSourceService {
  list(): Promise<CatalogSourceView[]>
  addFromUrl(name: string, url: string): Promise<{ source: CatalogSourceView; report: RefreshReport }>
  addFromFile(name: string, content: string): Promise<{ source: CatalogSourceView; report: RefreshReport }>
  refresh(id: number, content?: string): Promise<RefreshReport>
  remove(id: number): Promise<{ deleted: string[]; convertedToCustom: string[] }>
}
export async function readCatalogResponse(res: Response, maxBytes: number): Promise<string> // streams, throws 'Catalog is larger than 1 MiB' past the limit
```

- Routes: `GET /catalog-sources`, `POST /catalog-sources` (body `{ name, url? , content? }`, exactly one of url/content, else 422), `POST /catalog-sources/:id/refresh` (body `{ content? }`), `DELETE /catalog-sources/:id`.
- `ServiceSlim` gains `catalog_source_id: number | null` and `catalog_source_name: string | null`.

Behaviour:
- **Adding a source.**
  - Return 409 at `CATALOG_LIMITS.maxSources`.
  - Validate the URL as http(s), run `assertNotPrivateUrl`, and fetch with `AbortSignal.timeout(15000)`, `redirect: 'error'`, and `readCatalogResponse(res, CATALOG_LIMITS.maxBytes)`.
  - If the fetch or parse fails on add, save nothing and return 502/422 with the message. The UI suggests a file import when offline.
- **Applying a document** (one Lucid transaction):
  1. Parse it. Check `shouldApplyFetchedDocument`.
  2. Load this source's rows, `takenHostPorts` (all other rows' `collectHostPorts` plus `RESERVED_HOST_PORTS`) and `builtIns` (rows with `is_custom=false AND catalog_source_id IS NULL`).
  3. Run `planCatalogImport` with `storageRoot = env NOMAD_STORAGE_PATH default` (the same prefix the seeder writes; `_applyHostStorageRoot` rewrites it at create time).
  4. Write the create/update/delete rows with `catalog_source_id`, `is_custom=false`, `installed=false` and `installation_status='idle'` for creates.
  5. Store `cached_document`, `document_sha256`, `fetched_at`, `last_report`, and `last_error=null`.
- **Refresh failure** (fetch or `shouldApplyFetchedDocument` false): leave the rows and cache alone, set `last_error`, and return `{ ok:false, usedCache:true }`. File sources: refresh re-applies `content` if given, otherwise the cache.
- **Row state:** a row with `installation_status === 'installing'` is passed to the planner as `installed: true`.
- **Removal** (transaction): `planSourceRemoval`, then update `convertToCustom` rows to `is_custom=true, catalog_source_id=null, category='custom'`, delete the rest, and delete the source.
- **installService:** when `service.catalog_source_id` is set:
  - Re-run `evaluateCustomApp({ image, volumes: binds.map(parseBind) })` on the stored row. If anything is blocked, return 422 `{ blocked }`.
  - If `metadata.thirdPartyWarnings` is non-empty and `!payload.force`, return 409 `{ warnings }`.
- **preflightCheck:** appends `metadata.thirdPartyWarnings` to `resourceWarnings`, so the existing "install anyway" checkbox covers them.

- [ ] **Step 1: Write failing tests** for `readCatalogResponse`: it returns the body under the limit, and rejects `/larger than 1 MiB/` for a `new Response(new ReadableStream(...))` that streams 1 MiB + 1 byte.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_fetch.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** the service, validators (`name` 1–100 chars trimmed, `url` ≤2048, `content` ≤1 048 576), controller, routes, the installService/preflight changes and the ServiceSlim fields.
- [ ] **Step 4: Run** `npm run test:unit && npm run typecheck`. Expected: PASS.
- [ ] **Step 5: Manual API check** against the dev server, serving the format example from `python3 -m http.server 8765` on the LAN IP:
  1. `curl -XPOST /api/system/catalog-sources -d '{"name":"Test","url":"http://<lan-ip>:8765/cat.json"}'` → 200, report `created: 1`.
  2. `GET /api/system/services` shows `nomad_ext_test_kanboard` with `catalog_source_name: "Test"`.
  3. Stop the http server and call refresh → `{ ok:false, usedCache:true }`, and the app row still exists (Review Focus 1).
  4. Install the app, then DELETE the source → `convertedToCustom` contains it, and the container is still running (Review Focus 2).
  5. `url: "http://127.0.0.1/x"` → 422.
- [ ] **Step 6: Commit.** `git commit -m "feat(catalog-sources): source service, API and install-time guard"`

### Task 10: Supply Depot UI

**Files:**
- Create: `admin/inertia/components/CatalogSourcesModal.tsx`
- Modify: `admin/inertia/lib/api.ts` (`listCatalogSources()`, `addCatalogSource(p: { name: string; url?: string; content?: string })`, `refreshCatalogSource(id: number, content?: string)`, `removeCatalogSource(id: number)`, and `installService(service_name: string, force = false)`)
- Modify: `admin/inertia/pages/supply-depot.tsx`

**Interfaces:**
- Consumes: Task 9 routes and `ServiceSlim.catalog_source_id/catalog_source_name`.

Decisions:
- **Toolbar.** A `Catalog Sources` button (icon `IconDatabase`) next to "Add Custom App" opens the modal.
- **Category chip.** A `{ id: 'third-party', label: 'Third-party' }` chip goes after `custom`. It filters `s.catalog_source_id != null`.
- **Card badge.** Third-party cards get a `third-party` badge (same style as `custom`) with `title={`From "${catalog_source_name}". Not reviewed by the Project NOMAD team.`}`.
- **Card icon.** When `service.icon` is not a key of `icons`, the card renders `IconBrandDocker`.
- **Install modal.** For a third-party app, the modal always shows `<Alert type="warning" title="Third-party app" message={`This app comes from the "${name}" catalog source, not the Project NOMAD team. Only install apps from sources you trust.`} />`. It passes `forceInstall` to `api.installService`.
- **Sources modal.**
  - Lists each source with: name, `URL` or `File`, "Updated <fetched_at>", app and installed counts, `last_error` in red as "Last refresh failed: <error>. Showing the copy from <fetched_at>.", and skipped apps with reasons from `last_report`.
  - Each source has **Refresh** and **Remove** actions. File sources get **Replace file…** instead of Refresh.
  - Remove confirms with "Apps from this source that are installed (<n>) will keep running as custom apps. Apps not installed will disappear from the Supply Depot."
  - The add form takes a name plus either URL or file (`<input type="file" accept="application/json,.json">`, read with `file.text()`).
  - After any change, call `router.reload()`.

- [ ] **Step 1: Implement** the API methods, the modal and the page changes.
- [ ] **Step 2: Typecheck.** `npx tsc --noEmit -p inertia/tsconfig.json`. Expected: no errors.
- [ ] **Step 3: Manual UI check** in the browser, using the Task 9 fixture:
  1. Add a source by file → a card with the `third-party` badge appears, and the Third-party chip shows only it.
  2. The install modal shows the third-party alert. With a `:latest` image in the fixture, Install stays disabled until "I understand" is ticked.
  3. Remove the source → the card disappears, or turns `custom` if it was installed.
- [ ] **Step 4: Commit.** `git commit -m "feat(supply-depot): manage third-party catalog sources in the UI"`

### Task 11: Docs, README and FAQ

**Files:**
- Modify: `admin/docs/supply-depot-apps.md` (new section `## Third-party catalog sources {% #third-party-sources %}` after "Bringing your own app": what a source is, add/refresh/remove, offline caching, the full format spec and example from this plan, token rules, port remapping, the removal behaviour, and "NOMAD does not review or support third-party apps")
- Modify: `admin/docs/community-add-ons.md` (short "App catalogs" section pointing to the anchor above and inviting catalog authors)
- Modify: `README.md:51` and `:68` ("…plus third-party catalog sources and your own custom Docker containers")
- Modify: `FAQ.md` (Q: "Can I add apps that aren't in the Supply Depot?" A: a custom container or a third-party catalog source, with the link)

- [ ] **Step 1: Write the docs.** Check that every new anchor in `supply_depot_docs.ts` resolves: `npm run test:unit` (`docs_markdoc.spec.ts` must still pass). Then open `/docs/supply-depot-apps#third-party-sources` in the dev server and confirm it renders.
- [ ] **Step 2: Commit.** `git commit -m "docs(supply-depot): document new apps and third-party catalog sources"`
