# Bigger App Catalog + Third-Party Catalog Sources Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add 10 offline-capable apps to the Supply Depot. Let a signed-in admin add third-party catalog sources (an HTTPS URL or an uploaded file of app definitions). Those apps are validated by a stricter form of the custom-container guard, isolated from NOMAD's own network, cached for offline use, never silently changed after install, and labelled third-party in the UI.

**Architecture:**
- New built-in apps are ordinary `ServiceSeeder.DEFAULT_SERVICES` entries.
- Third-party sources are rows in a new `catalog_sources` table that hold the last good copy of the source document.
- Importing a source runs three pure steps in `admin/app/utils/`: parse (`catalog_source_schema.ts`), guard (`catalog_source_guard.ts`, built on `custom_app_guard.ts`, where every finding blocks) and plan (`catalog_source_import.ts`). It then writes `services` rows tagged with `catalog_source_id` and `network_isolated=true`.
- Isolated rows run on their own Docker network (`nomad_thirdparty`). They are installable only while Phase 1 sign-in is on. They cannot use registry updates or auto-update. A source change to an installed app is held as a pending definition until the admin approves a diff.
- A request-origin middleware stops isolated containers, and pages they serve, from driving the admin API.

**Tech Stack:** AdonisJS 6, Lucid (MySQL), VineJS, `node:test` with ts-node, React + Inertia, dockerode.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md`, phase 5 (goal 5).

**Dependencies:**
- **Phase 0** (fork distribution) is a prerequisite for every phase. This plan builds no images of its own, so it only needs Phase 0 for the admin image it ships in.
- **Phase 1** (auth) is a **hard prerequisite of Tasks 10–13**: they call `authState`/`effectiveAuthEnabled` from `admin/app/services/auth_state_service.ts` and Phase 1's `auth_controller.ts`.
- Tasks 1–9 (the 10 apps, all pure third-party logic and the schema) do not depend on Phase 1 and can merge first.
- **Phase 2:** this plan adds `SERVICE_PLATFORMS` entries if Phase 2 has merged; otherwise Phase 2 adds them.
- **Phase 4:** Phase 4's Valhalla seeds host port 8470, which Homebox owns. Task 1's port-uniqueness test will fail when Phase 4 merges until Phase 4 moves Valhalla. Use 8600 or above, outside this plan's 8510–8590 and 8700–8990.

## Global Constraints

- Stack: AdonisJS 6 + TypeScript backend, React/Inertia frontend, Lucid migrations in `admin/database/migrations/`, settings in `KVStore`, background work on BullMQ queues.
- Tests: `node:test` unit specs in `admin/tests/unit/*.spec.ts`, run with `npm run test:unit` in `admin/`. Pure decision logic goes in `admin/app/utils/*`.
- Every behaviour change is opt-in or invisible to existing installs. Migrations are additive.
- Anti-goal: no feature may need internet at runtime after its content is downloaded. Every new app must work with the WAN unplugged, and a third-party source must keep working from its cached copy.
- Spec: "Any feature that widens who can reach the admin UI … must not hand admin rights to unauthenticated clients". A third-party app is such a client (review C1).
- Selection criteria for apps: "works offline, maintained, arm64 image available, fits the survival/education/household audience".
- Third-party sources use "a URL or file of app definitions in the existing service format" with "the same safety guard used for custom containers". This plan uses that guard, plus stricter rules, and turns its warnings into blocks for third-party apps.
- The plan ends with docs updates under `admin/docs/` and a README/FAQ line.

## Review Focus

1. **A malicious third-party app tries to drive the admin API.** It might call `http://<host>:8080/api/…` from inside its container, replay a session cookie the browser sent to its own port, or POST cross-port from its page in the admin's browser. Each attempt gets 403. Tests: Task 8 `denies requests from the third-party subnet` and `denies a cross-port Origin`; the Task 11 manual check, step 6.
2. **A source changes the image or binds of an installed app.** Nothing changes on the box until the admin approves the diff. Test: Task 7 `installed rows get a pending definition, never an in-place change`.
3. **A URL source is refreshed while the box is offline, or returns garbage.** The source keeps its cached document, no row is deleted, and the UI shows "Last refresh failed … showing the copy from <date>". Test: Task 7 `refuses a document whose apps are all skipped when the cache has apps`.
4. **Path tricks.** `{{APP_DATA}}/../../vaultwarden:/x`, `{{NOMAD_STORAGE}}:/x`, `{{NOMAD_STORAGE}}/ollama:/x`, nested APP_DATA binds and an existing symlink inside APP_DATA are all refused. Tests: Task 6 traversal/nesting cases; Task 2 `refuses to create through a symlink`.
5. **Port clash with a built-in, another source or this source's own installed rows.** The importer moves the new app into 8700–8990, and `ui_location` follows. Tests: Task 7 `remaps a host port owned by a built-in…` and `does not hand out a retained row's port`.

---

## App selection (decided)

The catalog has 16 visible apps today, more than the report's "12" (`reports/Offline knowledge server competitors.md:29`), because the report counts upstream. Calibre-Web and Kolibri, which IIAB ships, already exist here (`service_seeder.ts` CALIBREWEB, KOLIBRI_GEN2).

Rejected:
- **Moodle, MediaWiki, WordPress, Sugarizer, Paperless-ngx, Immich, Mattermost/Matrix**: each needs a separate DB/Redis/Mongo container, and the catalog shape is one image per row with a single `depends_on`.
- **Nextcloud** (dropped after review C10): Calendar and Contacts are App Store downloads, not bundled, so the advertised value fails offline.
- **Navidrome, Memos, Open WebUI, LibreTranslate, draw.io**: these duplicate Jellyfin, FlatNotes, AI chat, Translate and Excalidraw.
- **Pi-hole/AdGuard**: port 53 collides with phase 3's hotspot DNS.

Images were checked on 2026-12-06 (Docker Hub tag API or ghcr.io index manifest) for amd64 and arm64, except where marked **VERIFY**. A VERIFY row is dropped if Task 3 Step 3 cannot confirm it.

| # | service_name const | Friendly / powered_by | Image (pinned) | Host→container ports | Binds (`${S}` = storage root) | Env | Category | ui_location | Rival / why |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `SYNCTHING` = `nomad_syncthing` | File Sync / Syncthing | `syncthing/syncthing:2.1.7` | 8510→8384/tcp, 22000→22000/tcp, 22000→22000/udp | `${S}/syncthing:/var/syncthing` | `PUID=1000`, `PGID=1000` | networking | `8510` | Umbrel/CasaOS staple. LAN sync between phones and laptops. On bridge networking, **local discovery does not reach the LAN** (C11), so the docs tell users to add devices by `tcp://<nomad-ip>:22000`. Port 21027 is therefore not published. The GUI starts with no password, so the docs make setting one step 1. |
| 2 | `DOKUWIKI` = `nomad_dokuwiki` | Community Wiki / DokuWiki | `dokuwiki/dokuwiki:2026-07-14c` | 8520→8080/tcp | `${S}/dokuwiki:/storage` | — | education | `8520` | Answers IIAB's MediaWiki. Flat-file, so no DB container. Official image. |
| 3 | `MEALIE` = `nomad_mealie` | Recipes & Meal Planner / Mealie | `ghcr.io/mealie-recipes/mealie:v3.32.0` | 8530→9000/tcp | `${S}/mealie:/app/data` | `ALLOW_SIGNUP=false`, `TZ=Etc/UTC` | household | `8530` | Umbrel top app. Food planning from stored supplies. URL import needs internet; manual entry works offline. |
| 4 | `GROCY` = `nomad_grocy` | Pantry & Supplies / Grocy | `linuxserver/grocy:v4.7.1-ls354` (immutable build tag, C13) | 8540→80/tcp | `${S}/grocy:/config` | `PUID=1000`, `PGID=1000`, `TZ=Etc/UTC` | household | `8540` | Stock levels and best-before dates for a prepper pantry. Homebox tracks durable items. |
| 5 | `AUDIOBOOKSHELF` = `nomad_audiobookshelf` | Audiobooks & Podcasts / Audiobookshelf | `ghcr.io/advplyr/audiobookshelf:2.38.0` | 8550→80/tcp | `${S}/audiobookshelf/config:/config`, `${S}/audiobookshelf/metadata:/metadata`, `${S}/media/Audiobooks:/audiobooks`, `${S}/media/Podcasts:/podcasts` | — | media | `8550` | CasaOS/Umbrel app. Jellyfin has no per-book progress or chapters. |
| 6 | `ACTUAL` = `nomad_actual` | Budget / Actual Budget | `actualbudget/actual-server:26.12.0` (runs as root, verified) | 8560→5006/tcp | `${S}/actual:/data` | `ACTUAL_HTTPS_KEY=/data/certs/key.pem`, `ACTUAL_HTTPS_CERT=/data/certs/cert.pem` | household | `https:8560` | Local-first budgeting. **VERIFY** the env names and the HTTPS-off-localhost requirement against the Actual docs. |
| 7 | `JUPYTER` = `nomad_jupyter` | Coding Notebooks / JupyterLab | `quay.io/jupyter/scipy-notebook:<newest YYYY-MM-DD tag>` | 8570→8888/tcp | `${S}/jupyter:/home/jovyan/work` | token injected at create (C9; see Task 3) | education | `8570` | Answers IIAB's JupyterHub; single-user. **VERIFY:** quay.io was unreachable from both planning sandboxes. Resolve the tag, the arm64 manifest and the uid (expected 1000:100). Otherwise drop. |
| 8 | `ETHERPAD` = `nomad_etherpad` | Shared Docs / Etherpad | `etherpad/etherpad:3.3.22` (`User: etherpad`, verified) | 8580→9001/tcp | `${S}/etherpad:/opt/etherpad-lite/var` | `DB_TYPE=sqlite`, `DB_FILENAME=var/etherpad.db` | education | `8580` | Classroom co-writing with no accounts. **VERIFY** the numeric uid (`docker run --rm --entrypoint id`) for `dataDirOwner`, and the sqlite env names. |
| 9 | `KANBOARD` = `nomad_kanboard` | Task Boards / Kanboard | `kanboard/kanboard:v1.2.58` | 8590→80/tcp | `${S}/kanboard/data:/var/www/app/data`, `${S}/kanboard/plugins:/var/www/app/plugins` | `PLUGIN_INSTALLER=false` | household | `8590` | Replaces Nextcloud. Chore, supply-run and community task boards; SQLite, single container, official multi-arch image. Default login `admin / admin` (docs say change it). |
| 10 | `HOME_ASSISTANT` = `nomad_home_assistant` | Home & Power Monitor / Home Assistant | `ghcr.io/home-assistant/home-assistant:2026.11.3` | 8123→8123/tcp | `${S}/home-assistant:/config` | `TZ=Etc/UTC` | household | `8123` | Umbrel's #1 app. Port 8123 because companion apps assume it. Bridge mode with no devices (C12): the docs list what works (MQTT, Modbus TCP, REST/HTTP, ESPHome by IP, Victron GX over Modbus TCP) and what does not (USB/RS485 serial, Bluetooth BMS, mDNS/SSDP discovery). `minMemoryMB: 1024`. |

Display order is 40–49 in table order. Icons:
- Syncthing reuses the existing `IconRefresh` (already in `inertia/lib/icons.ts:39,118`, C18).
- New icons to add: `IconNotebook`, `IconToolsKitchen2`, `IconBasket`, `IconHeadphones`, `IconPigMoney`, `IconBrandPython`, `IconWriting`, `IconLayoutKanban`, `IconSolarPanel`.

All 10 rows get `supported_platforms: 'amd64,arm64'` in Phase 2's `SERVICE_PLATFORMS` map (C21).

## Third-party trust model (decided, review C1/C2)

The custom-app guard (`custom_app_guard.ts`) assumes the person typing the config is the trusted admin, which is why it only *warns* on host paths outside storage (`:100-105`) and `force` overrides warnings (`system_controller.ts:411`). A catalog source moves authorship to a remote party.

Today an installed container:
- joins `project-nomad_default`, next to admin, MySQL and password-less Redis (`docker_service.ts:890-897`);
- can POST `/api/system/services/custom` with a `/usr/local/sbin` bind and `force:true`, which is host root.

Cookies are not port-scoped, so the admin's session cookie and the readable `XSRF-TOKEN` cookie are also sent to, and readable by, a third-party app served on another port of the same host. Five measures, all required:

1. **Sign-in required.** A third-party source can be added, refreshed or applied, and a third-party app installed, started or reinstalled, only while `effectiveAuthEnabled(await authState.get())` is true (Phase 1).
   - Turning sign-in off stops every `network_isolated` container. A hook goes into Phase 1's disable path, and stopped `unless-stopped` containers stay stopped across reboots.
   - Rejected alternative: "source-IP filter alone with auth optional". With auth off, any LAN client is already admin, so the source becomes as trusted as root and the guard is theatre.
2. **Separate network.** `network_isolated` rows attach to `nomad_thirdparty`, a user-defined bridge NOMAD creates, never to `project-nomad_default`. This removes the route to MySQL, Redis and the admin container name; those two are not published (`install/management_compose.yaml`). The container can still reach the host's published ports like any LAN client.
3. **Request-origin guard** on every non-GET request (and every `/api/*` request), active while any `network_isolated` row exists:
   - deny if the client IP is inside a `nomad_thirdparty` subnet (gateway included), which blocks cookie replay from the container;
   - deny if an `Origin` header is present and its `host:port` differs from the request `Host`, which blocks cross-port CSRF from a third-party page in the admin's browser.

   Both are needed: the first stops server-side replay, the second stops in-browser forgery. Rejected alternative: Origin-only, which does not stop a replayed cookie sent from the container with no Origin header.
4. **No overrides.** Every guard warning blocks for third-party apps, and `force` is ignored for them. On top of the custom-app guard:
   - images must come from the trusted registries (`docker.io`, `ghcr.io`, `lscr.io`, `quay.io`; this also closes C22) and be pinned as `repo:tag@sha256:<64 hex>`;
   - shared folders are read-only;
   - `Memory` must be 64–8192 MiB and `NanoCpus` 0.1–4 CPUs;
   - a friendly name matching a built-in friendly name or `powered_by` is refused (C6).
5. **No silent change after install (C2).**
   - On refresh, an installed row's effective definition (`container_image`, `container_command`, `container_config`, `depends_on`) is never written. A differing definition is stored as `pending_definition`.
   - The UI offers "Source update available". It shows the diff, re-runs the guard and recreates the container only after the admin approves.
   - At install, `installed_definition` records the definition plus the image `RepoDigests` from `docker inspect`.
   - Registry update checks and auto-update skip third-party rows; their updates come only through the source.
   - URL sources must be `https:`. `http:` is accepted only with an `expected_sha256` of the document (for LAN mirrors).

Residual risks for the docs:
- A third-party app can reach other apps' published ports exactly as a LAN device can. FileBrowser's default `admin/nomad` matters here.
- Dozzle on 9999 shows every container's logs without auth (existing, out of scope).

## Third-party source format (decided)

The format reuses the seed-record field names from `service_seeder.ts`, with these differences: `container_config` is an object, host paths use tokens, `id` replaces `service_name`, and `platforms` is required.

```json
{
  "version": 1,
  "name": "Example Community Apps",
  "homepage": "https://example.org/nomad-apps",
  "apps": [
    {
      "id": "static_site",
      "friendly_name": "Family Web Page",
      "powered_by": "nginx",
      "description": "Serves a folder of HTML pages",
      "icon": "IconWorldWww",
      "container_image": "docker.io/library/nginx:1.27.3@sha256:0000000000000000000000000000000000000000000000000000000000000000",
      "source_repo": "https://github.com/nginx/nginx",
      "container_command": null,
      "platforms": ["amd64", "arm64"],
      "container_config": {
        "HostConfig": {
          "PortBindings": { "80/tcp": [{ "HostPort": "8710" }] },
          "Binds": ["{{APP_DATA}}/html:/usr/share/nginx/html", "{{NOMAD_STORAGE}}/books:/books:ro"],
          "Memory": 268435456
        },
        "ExposedPorts": { "80/tcp": {} },
        "Env": []
      },
      "ui_location": "8710",
      "category": "productivity",
      "depends_on": null,
      "metadata": { "minMemoryMB": 128, "minDiskMB": 128, "dataDirOwner": "101:101" }
    }
  ]
}
```

Rules (all violations **block** the app; document-level violations reject the document):
- **Version.** `version` is the format version and must be `1`. Higher values mean "requires a newer version of NOMAD".
- **Limits.** The document is at most 1 MiB, with at most 100 apps and 20 sources. Every string field is at most 255 chars (the `services` column sizes, C19).
- **Config keys.**
  - Top-level `container_config` keys: only `HostConfig`, `ExposedPorts` and `Env`.
  - `HostConfig` keys: only `PortBindings`, `Binds`, `RestartPolicy` (overwritten to `unless-stopped`), `Memory` (64–8192 MiB in bytes, default `DEFAULT_MEMORY_MB`) and `NanoCpus` (0.1–4 CPUs, default `DEFAULT_CPUS`).
  - Anything else (`Privileged`, `CapAdd`, `Devices`, `NetworkMode`, `User`, `Labels`, `WorkingDir`, …) blocks the app. `buildCreateOptions` would otherwise forward `User`, `Labels` and `WorkingDir` (`docker_service.ts:877-887`).
- **Binds.**
  - Each bind is `{{APP_DATA}}[/sub]:<abs container path>[:rw|:ro]`, or `{{NOMAD_STORAGE}}/<books|media|zim|maps>[/sub]:<abs>:ro`. Shared folders **must** be `:ro` (C5).
  - `{{APP_DATA}}` expands to `<storage>/ext/<sourceSlug>/<id>`.
  - After normalisation the path must stay within its root.
  - No two APP_DATA binds of one app may be ancestor and descendant of each other (C3).
  - Each bind is then run through `evaluateBindMounts`.
- **Ports.** Keys match `/^\d{1,5}\/(tcp|udp)$/`. Exactly one `{ "HostPort": "<1024–65535>" }` per key, and no `HostIp`.
- **`ui_location`.** `null`, `"<port>"` or `"https:<port>"`, and the port must be a declared host port.
- **`depends_on`.** `null` or a built-in service name. The dependency is installed on its normal network.
- **Image.** From a trusted registry and digest-pinned. `evaluateImageReference` must return no blocks and no warnings.
- **Identity.**
  - Rows are named `nomad_ext_<slug>_<id>`. Source slugs are `[a-z0-9]{1,20}` with no underscore, so the first `_` after `nomad_ext_` always ends the slug (C4).
  - An import never writes a row whose `service_name` exists with a different `catalog_source_id`.
  - An app whose image repository equals a built-in's, or whose `friendly_name` equals (case-insensitive, trimmed) a built-in `friendly_name` or `powered_by`, is skipped.
- **Port collisions.** A host port that is already held, or is 8080 (admin) or 9999 (Dozzle), is moved to the next free port in 8700–8990 (step 10). "Held" means used by any `services` row (this source's installed and retained rows included) or by any running container. The move is noted.
- **Cache.**
  - The last good document is stored on the source.
  - A failed fetch, a parse failure, or a document with zero valid apps while the cache has some never touches rows.
  - File sources are uploaded through the browser (the USB-stick / offline path). Refresh re-applies the cache or a newly uploaded file.
- **Removing a source.** Refused (409) while any of its rows is `installing`. Uninstalled rows are deleted. Installed rows become custom apps (`is_custom=true`, `catalog_source_id=null`) and **keep `network_isolated=true`**.

---

## File structure

| File | Responsibility |
|---|---|
| `admin/database/seeders/service_seeder.ts` (modify) | 10 new entries; `DEFAULT_SERVICES` made non-private for tests |
| `admin/constants/service_names.ts`, `admin/constants/supply_depot_docs.ts` (modify) | 10 names, 10 doc anchors |
| `admin/constants/service_categories.ts` (create) | `SERVICE_CATEGORIES` shared by validator and schema |
| `admin/app/services/custom_app_guard.ts` (modify) | `evaluateBindMounts(volumes, storageRoot = getStorageRoot())`; export `TRUSTED_REGISTRIES` |
| `admin/app/utils/app_data_dirs.ts` (create) | Pure: which bind dirs to pre-create, with what owner, and the symlink-safe plan |
| `admin/app/utils/port_allocation.ts` (create) | Pure: collect host ports, next free port, ranges |
| `admin/app/utils/catalog_source_schema.ts` (create) | Pure: parse and shape-validate a source document |
| `admin/app/utils/catalog_source_guard.ts` (create) | Pure: third-party safety rules, token expansion, bind parsing |
| `admin/app/utils/catalog_source_import.ts` (create) | Pure: names, collisions, create/update/pending/remove plan, definition diff, removal plan |
| `admin/app/utils/request_origin_guard.ts` (create), `admin/app/middleware/third_party_origin_middleware.ts` (create), `admin/start/kernel.ts` (modify) | Block isolated containers and cross-port pages from the admin API |
| `admin/database/migrations/1787500000001_create_catalog_sources_table.ts`, `…1787500000002_add_third_party_columns_to_services.ts` (create) | Schema |
| `admin/app/models/catalog_source.ts` (create), `admin/app/models/service.ts` (modify) | Models |
| `admin/app/services/docker_service.ts` (modify) | Owned dirs; Actual cert; Jupyter token; isolated network; install/reinstall/start guard; installed-definition record |
| `admin/app/jobs/check_service_updates_job.ts`, `admin/app/services/app_auto_update_service.ts` (modify) | Skip third-party rows |
| `admin/app/services/catalog_source_service.ts`, `admin/app/controllers/catalog_sources_controller.ts`, `admin/app/validators/catalog_sources.ts` (create); `admin/start/routes.ts`, `admin/config/bodyparser.ts`, `admin/app/controllers/system_controller.ts`, Phase 1's `admin/app/controllers/auth_controller.ts` (modify) | Source lifecycle, API, gates |
| `admin/app/services/system_service.ts`, `admin/types/services.ts` (modify) | Expose source fields; port suggestion uses all rows |
| `admin/inertia/pages/supply-depot.tsx`, `admin/inertia/components/CatalogSourcesModal.tsx`, `admin/inertia/components/SourceUpdateModal.tsx` (create), `admin/inertia/lib/api.ts`, `admin/inertia/lib/icons.ts` (modify) | UI |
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
- Produces:
  - `export const SERVICE_CATEGORIES = ['productivity','media','security','networking','utility','ai','education','household','custom'] as const`
  - `export type ServiceCategory = (typeof SERVICE_CATEGORIES)[number]`
  - `ServiceSeeder.DEFAULT_SERVICES` readable from tests.

- [ ] **Step 1: Write the failing tests** in `tests/unit/supply_depot_catalog.spec.ts` (import `ServiceSeeder`, `SERVICE_CATEGORIES`, `SERVICE_NAMES`, `SUPPLY_DEPOT_DOC_ANCHORS`; read `admin/docs/supply-depot-apps.md` with `readFileSync`):

```ts
test('no two services publish the same host port') // per service a Set (tcp+udp of one port allowed), then global uniqueness
test('every image is pinned to a full version or digest') // tag matches /\d+\.\d+\.\d+|\d{4}-\d{2}-\d{2}|^sha-/ or ref has @sha256:;
  // linuxserver/* tags must also match /-ls\d+$/;
  // KNOWN_FLOATING = new Set(['filebrowser/filebrowser:v2', 'qdrant/qdrant:v1.16']) is exempt with a comment (pre-existing, C14)
test('every category is a SERVICE_CATEGORIES value or null')
test('every service_name is a SERVICE_NAMES value')
test('every doc anchor has a matching heading', () => {
  for (const a of new Set(Object.values(SUPPLY_DEPOT_DOC_ANCHORS))) assert.ok(md.includes(`{% #${a} %}`), a)
}) // C15
```

- [ ] **Step 2: Run to verify they fail.** Run: `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/supply_depot_catalog.spec.ts`. Expected: FAIL (module `service_categories.js` not found). If the pin test flags another existing entry, add it to `KNOWN_FLOATING` with a comment; do not repin existing apps here.
- [ ] **Step 3: Implement.**
  - Create `service_categories.ts` and make `DEFAULT_SERVICES` public.
  - Use `vine.enum(SERVICE_CATEGORIES)` in `customAppValidator`.
  - Add `{ id: 'household', label: 'Household' }` after `education` in `CATEGORIES`, and `household: 'border border-desert-olive-light bg-desert-tan-lighter text-desert-olive-dark'` to `CATEGORY_COLORS`.
- [ ] **Step 4: Run to verify they pass.** Same command, then `npm run test:unit`. Expected: all PASS.
- [ ] **Step 5: Commit.** `git commit -m "test(catalog): pin catalog invariants; add household category"`

### Task 2: Pre-create app data dirs with the image's owner, symlink-safe

Some images run as non-root (Jupyter, Etherpad, nginx in the example). Docker creates missing bind sources as root.

**Files:**
- Create: `admin/app/utils/app_data_dirs.ts`
- Modify: `admin/app/services/docker_service.ts` (`_createContainer`, after the image pull at ~line 694, before `_runPreinstallActions__*`)
- Test: `admin/tests/unit/app_data_dirs.spec.ts`

**Interfaces:**
- Produces:
  - `parseDataDirOwner(metadata: unknown): { uid: number; gid: number } | null`. Accepts a string or an object, and `dataDirOwner` matching `/^\d+:\d+$/`.
  - `storageRelativeBindSources(binds: string[] | undefined, storageRoot: string): string[]`. Normalised and deduplicated. Excludes the root itself and anything outside it.
  - `planDirCreation(rel: string, existing: (relPrefix: string) => 'missing' | 'dir' | 'symlink' | 'other'): { create: string[] } | { refuse: string }`. Walks each path component from the storage root. Refuses as soon as a component is a symlink or a non-directory. Otherwise returns the missing components to create, top-down.

- [ ] **Step 1: Write failing tests:**
  - `parseDataDirOwner('{"dataDirOwner":"1000:100"}')` → `{uid:1000,gid:100}`. The object form gives the same. `'root'` → null, and `null` → null.
  - `storageRelativeBindSources(['/s/jupyter:/home/jovyan/work','/s/books:/books:ro','/etc/x:/x','/s:/all'], '/s')` → `['jupyter','books']`.
  - `/s/a/../b:/x` → `['b']`.
  - `planDirCreation('ext/src/app/data', fake({'ext':'dir'}))` → `{ create: ['ext/src','ext/src/app','ext/src/app/data'] }`.
  - `refuses to create through a symlink`: `fake({'ext':'dir','ext/src':'symlink'})` → `{ refuse: 'ext/src' }`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/app_data_dirs.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.** Add `private async _prepareOwnedDataDirs(service, containerConfig)` to `DockerService`:
  - Classify components with `lstat` under `join(process.cwd(), 'storage')`.
  - On `refuse`, throw `Pre-install action failed: <path> is a symbolic link`.
  - Create each missing component with a non-recursive `mkdir`. Run `lchown(uid, gid)` only on components it created, and only when `parseDataDirOwner` is non-null.
  - Never chown existing directories.
  - Run the `planDirCreation` symlink check for every bind of a `network_isolated` row even without an owner (C3).
- [ ] **Step 4: Run to verify they pass.** Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(docker): pre-create bind dirs owned by the image user, refusing symlinks"`

### Task 3: Add the 10 built-in apps

**Files:**
- Modify: `admin/constants/service_names.ts`. Add 10 constants after `TRANSLATE`. Change the range comment to "ports 8400–8599, plus 8123 for Home Assistant".
- Modify: `admin/database/seeders/service_seeder.ts`. Add 10 entries after TRANSLATE, in table order.
- Modify: `admin/inertia/lib/icons.ts`. Add the 9 new icons.
- Modify: `admin/constants/supply_depot_docs.ts`. Add the anchors `syncthing`, `dokuwiki`, `mealie`, `grocy`, `audiobookshelf`, `actual-budget`, `jupyterlab`, `etherpad`, `kanboard`, `home-assistant`.
- Modify: `admin/app/services/docker_service.ts`. Two changes:
  - `_runPreinstallActions__Actual`: mirror Vaultwarden with `_ensureSelfSignedCert(join(process.cwd(), ACTUAL_STORAGE_PATH, 'certs'), 'Project NOMAD Actual Budget')`.
  - `_resolveJupyterToken()`: mirror `_resolveHomeboxPepper` (`:1614`). Generate 32 random hex chars once, persist them in KVStore key `jupyter.token`, and push `JUPYTER_TOKEN=<token>` into `appEnv` at `:861-865`. Users read the tokenised URL from Manage → Logs (C9).
- Modify: `admin/app/utils/fs.ts`. Add `ACTUAL_STORAGE_PATH = '/storage/actual'`.
- Modify: Phase 2's `SERVICE_PLATFORMS` map, if merged. Add `'amd64,arm64'` for all 10.
- Modify: `admin/docs/supply-depot-apps.md`. Add 10 sections `## <Name> {% #<anchor> %}` covering what it's for, the first login, and the offline caveats from the table (Syncthing manual device addresses and GUI password; Home Assistant integration classes; Mealie URL import needs internet).
- Test: `admin/tests/unit/supply_depot_catalog.spec.ts`

**Interfaces:**
- Consumes: Task 1 categories; Task 2 `metadata.dataDirOwner`.
- Produces: `SERVICE_NAMES.{SYNCTHING,DOKUWIKI,MEALIE,GROCY,AUDIOBOOKSHELF,ACTUAL,JUPYTER,ETHERPAD,KANBOARD,HOME_ASSISTANT}`.

Entries follow the existing shape:
- `RestartPolicy unless-stopped`
- `ExposedPorts` matching `PortBindings`
- `installed: false`, `installation_status: 'idle'`, `is_dependency_service: false`, `is_custom: false`, `depends_on: null`

Metadata:
- Jupyter: `{ minMemoryMB: 1024, minDiskMB: 4096, dataDirOwner: '<verified uid:gid>' }`
- Etherpad: `{ minMemoryMB: 256, minDiskMB: 512, dataDirOwner: '<verified uid:gid>' }`
- Home Assistant: `{ minMemoryMB: 1024, minDiskMB: 2048 }`
- Others omit it.

- [ ] **Step 1: Write the failing tests** (append):

```ts
const NEW = ['SYNCTHING','DOKUWIKI','MEALIE','GROCY','AUDIOBOOKSHELF','ACTUAL','JUPYTER','ETHERPAD','KANBOARD','HOME_ASSISTANT']
test('every new app is in the catalog with a doc link') // getSupplyDepotDocLink(name) non-null; the heading check from Task 1 covers the .md
test('Actual Budget is served over https on 8560')
test('Syncthing publishes 22000 tcp+udp and does not publish 21027')
test('Jupyter carries no fixed token in its catalog Env') // no Env entry starts with 'JUPYTER_TOKEN='
test('every new app binds only under the storage root')
```

- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/supply_depot_catalog.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Resolve every VERIFY row from a networked box with Docker.**
  - Jupyter: `docker manifest inspect quay.io/jupyter/scipy-notebook:<tag>` lists amd64 and arm64.
  - Uids: `docker run --rm --entrypoint id <image>` for Jupyter and Etherpad.
  - Actual and Etherpad env names: upstream docs.
  - Anything that cannot be confirmed: remove that row from the seeder, `NEW` and the docs, and name it in the commit message.
- [ ] **Step 4: Implement** the entries, constants, icons, anchors, Actual preinstall, Jupyter token and doc sections.
- [ ] **Step 5: Run to verify they pass.** `npm run test:unit && npm run typecheck`. Expected: PASS.
- [ ] **Step 6: Smoke-install each app on x86 and, if available, a Pi 5.**
  - Unplug the WAN after the image pull.
  - Run `node ace db:seed`, then install from the UI.
  - Expected: each Open link loads, the app survives a restart, and Jupyter's log line shows `?token=<32 hex>`.
  - Any failure: drop the app or document it.
- [ ] **Step 7: Commit.** `git commit -m "feat(supply-depot): add offline apps (Syncthing, DokuWiki, Mealie, Grocy, Audiobookshelf, Actual, JupyterLab, Etherpad, Kanboard, Home Assistant)"`

### Task 4: Port allocation helper

`getNextSuggestedCustomPort` (`system_service.ts:1147-1177`) counts only custom rows, and `JSON.parse`s a JSON column that arrives already parsed. It throws inside its try/catch, so custom rows are silently ignored.

**Files:**
- Create: `admin/app/utils/port_allocation.ts`
- Modify: `admin/app/services/system_service.ts:1147-1177`
- Test: `admin/tests/unit/port_allocation.spec.ts`

**Interfaces:**
- Produces:
  - `collectHostPorts(containerConfig: string | Record<string, any> | null | undefined): number[]`
  - `nextFreePort(taken: ReadonlySet<number>, range: PortRange): number | null`
  - `interface PortRange { start: number; step: number; max: number }`
  - `RESERVED_HOST_PORTS = [8080, 8600, 9999] as const` (8600 is reserved for Phase 4's loopback-only Valhalla; coordinator cross-plan fix, since `CUSTOM_PORT_RANGE` starts at 8600)
  - `CUSTOM_PORT_RANGE = { start: 8600, step: 10, max: 8690 }`
  - `THIRD_PARTY_PORT_RANGE = { start: 8700, step: 10, max: 8990 }`

- [ ] **Step 1: Write failing tests:**
  - `collectHostPorts` reads both string and object forms, including multi-port and udp.
  - `nextFreePort(new Set([8700,8710]), THIRD_PARTY_PORT_RANGE) === 8720`.
  - A full range returns `null`.
  - `CUSTOM_PORT_RANGE.max < THIRD_PARTY_PORT_RANGE.start`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/port_allocation.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.** Rewrite `getNextSuggestedCustomPort`:
  - Build `taken` from **all** rows via `collectHostPorts`, plus `RESERVED_HOST_PORTS`, plus running containers' public ports.
  - Return `nextFreePort(taken, CUSTOM_PORT_RANGE) ?? nextFreePort(taken, { start: 9000, step: 10, max: 65530 })`.
- [ ] **Step 4: Run to verify they pass.** Then `npm run test:unit`. Expected: PASS.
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
export const CATALOG_LIMITS = { maxBytes: 1_048_576, maxApps: 100, maxSources: 20, maxPortsPerApp: 20, maxBindsPerApp: 20, maxEnvPerApp: 100, maxString: 255 }
export type Platform = 'amd64' | 'arm64'
export interface CatalogAppDefinition {
  id: string; friendly_name: string; powered_by: string | null; description: string | null; icon: string | null
  container_image: string; source_repo: string | null; container_command: string | null; platforms: Platform[]
  container_config: { HostConfig?: Record<string, unknown>; ExposedPorts?: Record<string, object>; Env?: string[]; [k: string]: unknown }
  ui_location: string | null; category: ServiceCategory; depends_on: string | null
  metadata: { minMemoryMB?: number; minDiskMB?: number; dataDirOwner?: string } | null
}
export interface CatalogDocument { version: 1; name: string; homepage: string | null; apps: CatalogAppDefinition[] }
export interface SkippedApp { id: string; reasons: string[] }
export type ParseCatalogResult = { ok: true; document: CatalogDocument; skipped: SkippedApp[] } | { ok: false; error: string }
export function parseCatalogDocument(raw: string): ParseCatalogResult
```

The whole document is rejected (`ok:false`) when it:
- is not JSON;
- is over `maxBytes` (UTF-8 bytes);
- has a `version` that is missing or not an integer, or is greater than 1 (the error contains `newer version of NOMAD`);
- has an `apps` field that is not an array;
- has more than `maxApps` apps.

A single app is skipped (into `skipped`) when it has:
- an `id` that does not match `/^[a-z0-9][a-z0-9_]{0,39}$/`, or duplicates an earlier one;
- any string field (`friendly_name`, `powered_by`, `description`, `icon`, `container_image`, `source_repo`, `container_command`, `ui_location`, `depends_on`) longer than 255 chars;
- an empty `friendly_name` or a missing `container_image`;
- `platforms` that is empty or not a subset of `amd64`/`arm64`;
- a `container_config` that is not an object, or `Env` that is not a string array;
- more ports, binds or env entries than the limits allow.

Normalisation:
- An unknown `category` becomes `'custom'`.
- An invalid `icon` becomes `null`.
- Unknown metadata keys are dropped.

- [ ] **Step 1: Write failing tests**, one per rule. Include the format example as a fixture that parses to one app. Also include `parseCatalogDocument('{"version":2,"apps":[]}')` → `ok:false` matching `/newer version of NOMAD/`, and `a 256-char powered_by skips only that app`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_schema.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** with hand-written checks (no VineJS).
- [ ] **Step 4: Run to verify they pass.** Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(catalog-sources): parse and shape-validate third-party catalog documents"`

### Task 6: Third-party safety guard

**Files:**
- Modify: `admin/app/services/custom_app_guard.ts`:
  - `evaluateBindMounts(volumes, storageRoot: string = getStorageRoot())` (C16);
  - export `TRUSTED_REGISTRIES`.
- Create: `admin/app/utils/catalog_source_guard.ts`
- Test: `admin/tests/unit/catalog_source_guard.spec.ts`; `custom_app_guard.spec.ts` must still pass unchanged.

**Interfaces:**
- Consumes: `evaluateBindMounts`, `evaluateImageReference`, `TRUSTED_REGISTRIES`, `GuardEvaluation`; `CatalogAppDefinition` (Task 5).
- Produces:

```ts
export const SHARED_CONTENT_DIRS = ['books', 'media', 'zim', 'maps'] as const
export const THIRD_PARTY_LIMITS = { minMemoryMiB: 64, maxMemoryMiB: 8192, minCpus: 0.1, maxCpus: 4 }
export interface ThirdPartyContext { storageRoot: string; sourceSlug: string; builtIns: { service_name: string; friendly_name: string | null; powered_by: string | null }[] }
export interface ThirdPartyEvaluation { blocked: string[]; expandedBinds: string[] }   // no warnings: every finding blocks
export function appDataDir(ctx: ThirdPartyContext, appId: string): string            // `${storageRoot}/ext/${sourceSlug}/${appId}`
export function parseBind(bind: string): { host_path: string; container_path: string; mode: 'ro' | 'rw' | null } | null
export function evaluateThirdPartyApp(app: CatalogAppDefinition, ctx: ThirdPartyContext): ThirdPartyEvaluation
export function evaluateStoredThirdPartyRow(row: { container_image: string; container_config: string | Record<string, any> | null }, storageRoot: string): string[] // blocked reasons; a null parseBind is a reason "malformed stored bind" (C17)
```

`evaluateThirdPartyApp` blocks every rule in the format section. Every `blocked` **and** every `warnings` entry from `evaluateBindMounts(…, ctx.storageRoot)` and `evaluateImageReference` becomes a block. On top of that, it blocks:
- an image without `@sha256:`;
- a registry outside `TRUSTED_REGISTRIES`;
- a friendly name matching a built-in;
- out-of-range `Memory`/`NanoCpus`, including `0`.

- [ ] **Step 1: Write failing tests** (ctx `storageRoot: '/s'`, slug `src`, app id `app1`):
  - Binds:
    - `blocks traversal out of APP_DATA` (`{{APP_DATA}}/../../vaultwarden:/x`)
    - `blocks the bare storage root` (`{{NOMAD_STORAGE}}:/x`)
    - `blocks another app's private folder` (`{{NOMAD_STORAGE}}/ollama:/x`)
    - `blocks an absolute host path` (`/home/user:/x`)
    - `blocks rw on a shared folder` (`{{NOMAD_STORAGE}}/books:/books` and `…:rw`)
    - `allows ro books` → `expandedBinds` has `/s/books:/books:ro`
    - `expands APP_DATA` → `/s/ext/src/app1/data:/data`
    - `blocks nested APP_DATA binds` (`{{APP_DATA}}:/a` plus `{{APP_DATA}}/x:/b`)
    - `blocks a docker.sock inside APP_DATA` (`{{APP_DATA}}/docker.sock:/var/run/docker.sock`, decided by `evaluateBindMounts`)
  - Config keys: `blocks Privileged`, `blocks NetworkMode host`, `blocks top-level User`, `blocks Labels`, `blocks WorkingDir`.
  - Ports: `blocks host port 80`, `blocks HostIp`.
  - `ui_location`: `blocks ui_location on an undeclared port`, `blocks /chat ui_location`.
  - `depends_on`: `blocks depends_on an unknown service`.
  - Image:
    - `blocks :latest`
    - `blocks a tag without digest`
    - `blocks an untrusted registry` (`10.0.0.5:443/x:1@sha256:…`)
    - `accepts docker.io pinned by digest with no reasons`
  - Resources and identity:
    - `blocks Memory 0 and 16 GiB`
    - `blocks friendly_name "AI Assistant"` (built-in friendly name)
    - `blocks friendly_name "kiwix"` (built-in powered_by, case-insensitive)
  - Stored rows: `evaluateStoredThirdPartyRow flags a malformed bind instead of throwing`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_guard.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.** Order of operations:
  1. Replace only the leading token.
  2. `path.posix.normalize`.
  3. Run the containment check with `isWithin` semantics (`custom_app_guard.ts:37`).
  4. Call `evaluateBindMounts([{host_path, container_path}], ctx.storageRoot)` and merge all its output into `blocked`.
- [ ] **Step 4: Run to verify they pass.** Also run `custom_app_guard.spec.ts`. Expected: PASS for both.
- [ ] **Step 5: Commit.** `git commit -m "feat(catalog-sources): guard third-party app definitions (all findings block)"`

### Task 7: Import planner, definition diff and removal planner

**Files:**
- Create: `admin/app/utils/catalog_source_import.ts`
- Test: `admin/tests/unit/catalog_source_import.spec.ts`

**Interfaces:**
- Consumes: Tasks 4, 5, 6; `DEFAULT_MEMORY_MB`, `DEFAULT_CPUS`.
- Produces:

```ts
export function sourceSlugFromName(name: string, existingSlugs: ReadonlySet<string>): string // [a-z0-9]{1,20}; on clash append 2,3…; 'source' if empty
export function thirdPartyServiceName(sourceSlug: string, appId: string): string            // `nomad_ext_${sourceSlug}_${appId}`
export function imageRepository(image: string): string // strips tag and digest; 'nginx' → 'docker.io/library/nginx'
export interface EffectiveDefinition { container_image: string; container_command: string | null; container_config: Record<string, any>; depends_on: string | null }
export interface DefinitionChange { field: string; before: string; after: string } // flattened: 'container_image', 'Env', 'Binds[1]', 'PortBindings.80/tcp', 'Memory', …
export function diffDefinitions(installed: EffectiveDefinition, pending: EffectiveDefinition): DefinitionChange[]
export interface ExistingThirdPartyRow { service_name: string; catalog_source_id: number | null; installed: boolean; installation_status: 'idle' | 'installing' | 'error'; is_user_modified: boolean; container_config: string | Record<string, any> | null; ui_location: string | null; effective: EffectiveDefinition }
export interface ImportInput { sourceId: number; sourceSlug: string; storageRoot: string; apps: CatalogAppDefinition[]; thisSourceRows: ExistingThirdPartyRow[]; allServiceNames: ReadonlyMap<string, number | null>; takenHostPorts: ReadonlySet<number>; builtIns: ThirdPartyContext['builtIns'] & { container_image: string }[] }
export interface ServiceRowFields { service_name: string; friendly_name: string; powered_by: string | null; description: string | null; icon: string | null; category: string; display_order: number; supported_platforms: string; effective: EffectiveDefinition; ui_location: string | null; metadata: string }
export interface ImportPlan { create: ServiceRowFields[]; updateUninstalled: ServiceRowFields[]; updateCosmetic: Pick<ServiceRowFields, 'service_name'|'friendly_name'|'powered_by'|'description'|'icon'|'category'|'display_order'>[]; setPending: { service_name: string; pending: EffectiveDefinition; ui_location: string | null; changes: DefinitionChange[] }[]; clearPending: string[]; remove: string[]; retained: string[]; skipped: SkippedApp[]; notes: { id: string; message: string }[] }
export function planCatalogImport(input: ImportInput): ImportPlan
export function shouldApplyDocument(parsed: ParseCatalogResult, plan: ImportPlan | null, cachedAppCount: number): { apply: boolean; reason: string | null }
export function planSourceRemoval(rows: { service_name: string; installed: boolean; installation_status: string }[]): { refuse: string[] } | { deleteRows: string[]; convertToCustom: string[] }
```

`planCatalogImport` rules:

1. **Seed `assigned`.** Start from `takenHostPorts` plus the live host ports of every installed or retained row of this source, before looking at any app (C8).
2. **Guard and identity checks, per app in document order.**
   - Run `evaluateThirdPartyApp`; if anything is blocked, skip the app.
   - Skip duplicates of a built-in image repository ("duplicates built-in X").
   - Skip the app if its `service_name` exists in `allServiceNames` with another `catalog_source_id` (C4).
3. **Build the effective definition:**
   - allowlisted config;
   - `expandedBinds`;
   - `RestartPolicy {Name:'unless-stopped'}`;
   - `Memory` and `NanoCpus` defaulted to `DEFAULT_MEMORY_MB` and `DEFAULT_CPUS`;
   - `metadata` set to the app's metadata;
   - `supported_platforms` set to `platforms.join(',')`.
4. **Ports**, applied to new and uninstalled rows only:
   - Each host port that is in `assigned` is replaced with `nextFreePort(assigned, THIRD_PARTY_PORT_RANGE)`. The same port in `ui_location` is rewritten, and the note "port X is used by another app; using Y" is added.
   - Every chosen port is added to `assigned`.
   - If no port is free, skip the app.
5. **Write the row according to its state.** Installed means `installed` or `installation_status==='installing'` (C23).
   - **New:** `create`.
   - **Uninstalled:** `updateUninstalled`.
   - **Installed, not user-modified:**
     - Cosmetic fields go to `updateCosmetic`.
     - If `diffDefinitions(row.effective, new)` is non-empty, add to `setPending`, keeping the live host ports via `mergeContainerConfigPreservingHostPorts` / `mergeUiLocationPreservingHostPort`.
     - Otherwise add to `clearPending`.
     - **Never** write the effective fields (C2).
   - **Installed, user-modified:** `retained`.
6. **Display order** is `1000 + index`.
7. **Rows of this source not in the document:** uninstalled → `remove`; installed → `retained`.

`shouldApplyDocument`:
- `apply:false` when `!parsed.ok`.
- `apply:false` when the plan produced zero valid apps (create + uninstalled + cosmetic + pending + clear count is 0) **and** `cachedAppCount > 0`, whether the document was empty or every app was skipped (C20).

`planSourceRemoval`: `refuse` lists `installing` rows. Otherwise installed rows go to `convertToCustom` and the rest to `deleteRows`.

- [ ] **Step 1: Write failing tests:**
  - Naming:
    - `names are namespaced`: `thirdPartyServiceName('acme','wiki') === 'nomad_ext_acme_wiki'`
    - `slugs never contain underscores`
    - `slug clash appends a digit`
    - `cannot overwrite another source's row`: `allServiceNames` maps `nomad_ext_acme_2_wiki` → 7, input sourceId 9 → skipped
  - Duplicates: `imageRepository normalises docker hub`; `skips an app duplicating a built-in image`.
  - Ports:
    - `remaps a host port owned by a built-in and rewrites ui_location` (taken 8400, `ui_location 'https:8400'` → `'https:8700'`, plus a note)
    - `two apps in one document get distinct ports`
    - `does not hand out a retained row's port` (installed row holds 8710; new app asks 8710 → 8700)
  - Installed rows:
    - `installed rows get a pending definition, never an in-place change` (image changed → `setPending` has a `container_image` change; not in `updateUninstalled`)
    - `an installing row is treated as installed`
    - `leaves user-modified installed rows untouched`
  - Removal and refusal:
    - `removes uninstalled rows missing from the document; retains installed ones`
    - `refuses a document whose apps are all skipped when the cache has apps`
    - `planSourceRemoval refuses while a row is installing`
    - `planSourceRemoval converts installed rows to custom and deletes the rest`
  - Diff: `diffDefinitions reports Env and Binds changes by index`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_import.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass.** Then `npm run test:unit`. Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(catalog-sources): plan imports, pending updates and source removal"`

### Task 8: Request-origin guard (C1)

**Files:**
- Create: `admin/app/utils/request_origin_guard.ts`
- Create: `admin/app/middleware/third_party_origin_middleware.ts`
- Modify: `admin/start/kernel.ts`. Register it as router middleware, before Phase 1's access-control middleware if present.
- Test: `admin/tests/unit/request_origin_guard.spec.ts`

**Interfaces:**
- Produces:
  - `decideRequestOrigin(input: { method: string; path: string; ip: string; origin: string | undefined; host: string | undefined; blockedCidrs: string[]; active: boolean }): 'allow' | 'deny_container' | 'deny_origin'`
  - `ThirdPartyOriginState` (in the middleware file): `{ active: boolean; cidrs: string[] }`, held in a module singleton with `refresh(): Promise<void>`.
    - `active` = any `services.network_isolated` row exists.
    - `cidrs` = the IPAM subnets of `docker.getNetwork('nomad_thirdparty').inspect()`.
    - Refreshed at boot, after every import or removal, and after the network is created.

Rules:
- `active:false` → `allow`. Nothing changes for installs without third-party apps.
- When the IP is inside any CIDR (use `ipaddr.js`, already a dependency of `validators/common.ts`) → `deny_container` for every method and path except `GET /api/health`.
- When the method is not GET/HEAD/OPTIONS and `origin` is present and `new URL(origin).host !== host` → `deny_origin`.
- The middleware answers both denials with 403 `{ error: 'Request blocked: third-party app isolation' }`.

- [ ] **Step 1: Write failing tests:**
  - `allows everything while inactive`
  - `denies requests from the third-party subnet` (`172.31.0.5` in `172.31.0.0/16`, a GET too)
  - `denies the subnet gateway`
  - `allows a LAN client`
  - `denies a cross-port Origin` (`origin http://nomad:8710`, host `nomad:8080`, POST)
  - `allows a same-origin POST`
  - `allows a POST with no Origin` (curl)
  - `allows a cross-port GET`
  - `IPv4-mapped IPv6 client in the subnet is denied` (`::ffff:172.31.0.5`)
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/request_origin_guard.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** the pure decision, the state singleton (with `active:false` until Task 10 wires `refresh()` to the Task 9 `network_isolated` column) and the middleware (`ctx.request.ip()`, `header('origin')`, `header('host')`). Leave `trustProxy` as configured: NOMAD is not behind a proxy by default, and a forged `X-Forwarded-For` must not unblock a container.
- [ ] **Step 4: Run to verify they pass.** Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(security): block third-party containers and cross-port pages from the admin API"`

### Task 9: Schema and models

**Files:**
- Create: `admin/database/migrations/1787500000001_create_catalog_sources_table.ts`. The prefix avoids Phase 1's `1787000000001` (C21).
- Create: `admin/database/migrations/1787500000002_add_third_party_columns_to_services.ts`
- Create: `admin/app/models/catalog_source.ts`
- Modify: `admin/app/models/service.ts`
- Modify: `admin/database/seeders/service_seeder.ts:12-29` (omit the new columns from `ServiceSeedRecord`)

**Interfaces:**
- Produces: the `catalog_sources` table, with columns:
  - `id`
  - `name` string(100)
  - `slug` string(20) unique
  - `kind` enum('url','file')
  - `url` string(2048) null
  - `expected_sha256` string(64) null
  - `cached_document` longText null
  - `document_sha256` string(64) null
  - `fetched_at` timestamp null
  - `last_error` text null
  - `last_report` json null
  - timestamps
- Produces: `services` columns (all additive, nullable or defaulted):
  - `catalog_source_id` int unsigned null, FK `onDelete('SET NULL')`
  - `network_isolated` boolean not null default false
  - `pending_definition` json null
  - `installed_definition` json null (`EffectiveDefinition & { repo_digests: string[]; installed_at: string }`)
- Models: `CatalogSource`; `Service` fields with matching types.

- [ ] **Step 1: Write both migrations** with `down()` dropping exactly what `up()` adds.
- [ ] **Step 2: Run** `node ace migration:run`, then `node ace migration:rollback`, then `node ace migration:run` against the dev DB. Expected: all succeed. `SELECT COUNT(*) FROM services WHERE network_isolated OR catalog_source_id IS NOT NULL` → 0.
- [ ] **Step 3: Add the models.** `npm run typecheck`. Expected: no errors.
- [ ] **Step 4: Commit.** `git commit -m "feat(catalog-sources): schema for sources, isolation and pending updates"`

### Task 10: Docker integration — isolation, gates on every lifecycle path, no registry updates

**Files:**
- Modify: `admin/app/services/docker_service.ts`. All changes listed below.
- Modify: `admin/app/jobs/check_service_updates_job.ts`. Add `whereNull('catalog_source_id').where('network_isolated', false)` to its service query.
- Modify: `admin/app/services/app_auto_update_service.ts:182,343`. Same filter.
- Modify: `admin/app/controllers/system_controller.ts`:
  - `updateService` and `setServiceAutoUpdate` return 403 for isolated rows;
  - `installService` (`:64-73`) passes through the docker-level result;
  - `preflightCheck` (`:296-339`) adds `blocked: string[]` from `evaluateStoredThirdPartyRow` for isolated rows.
- Test: `admin/tests/unit/third_party_lifecycle.spec.ts`

**Interfaces:**
- Consumes: Task 6 `evaluateStoredThirdPartyRow`; Task 8 `ThirdPartyOriginState.refresh`; Phase 1 `authState`, `effectiveAuthEnabled`.
- Produces:
  - `THIRD_PARTY_NETWORK = 'nomad_thirdparty'`
  - `networkFor(service: { network_isolated: boolean }, nodeEnv: string | undefined): string | null` (pure, in `app/utils/catalog_source_guard.ts`). Returns `'nomad_thirdparty'` for isolated rows in any env, `project-nomad_default` for others in production, and `null` otherwise.
  - `canRunThirdParty(input: { authEnabled: boolean; blocked: string[] }): { ok: true } | { ok: false; status: 403 | 422; message: string }` (pure, same file):
    - auth off → 403 `'Third-party apps require sign-in to be turned on (Settings → Security).'`;
    - blocks present → 422 with the blocks joined.
  - `DockerService.stopIsolatedApps(): Promise<string[]>`
  - `DockerService.applyPendingDefinition(serviceName: string): Promise<{ success: boolean; message: string }>`

Changes:
- `buildCreateOptions` (`:877-897`) uses `networkFor(service, process.env.NODE_ENV)`. `_ensureThirdPartyNetwork()` creates the bridge if missing, then calls `ThirdPartyOriginState.refresh()`.
- `createContainerPreflight` (`:287`), `forceReinstall` (`:362`), `affectContainer` with action `start`/`restart` (`:94`) and `recreateCustomAppContainer` (`:2357`) each run `canRunThirdParty` first for isolated rows (C7). This covers install, Force Reinstall, start and recreate.
- After a successful create of an isolated row, `_createContainer` stores `installed_definition`: the effective fields plus `(await image.inspect()).RepoDigests`.
- `applyPendingDefinition`:
  1. Re-run the gate on the pending definition.
  2. Write it to the row and clear `pending_definition`.
  3. `recreateCustomAppContainer(serviceName, { forcePull: true })`, which has rename and rollback.
  4. Record `installed_definition`.

  The resource caps survive because recreate builds from the row config, not from `updateContainer`'s fixed key list (`:1925-1932`).

- [ ] **Step 1: Write failing tests** for the pure helpers:
  - `isolated rows always use nomad_thirdparty`
  - `built-ins keep project-nomad_default in production`
  - `canRunThirdParty refuses with 403 when sign-in is off`
  - `canRunThirdParty returns 422 with blocks`
  - `canRunThirdParty allows a clean row with sign-in on`
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/third_party_lifecycle.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** the helpers and wire them into the paths above.
- [ ] **Step 4: Run** `npm run test:unit && npm run typecheck`. Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "feat(catalog-sources): isolate third-party containers and gate every lifecycle path"`

### Task 11: Catalog source service, API and sign-in hook

**Files:**
- Create: `admin/app/services/catalog_source_service.ts`
- Create: `admin/app/validators/catalog_sources.ts`
- Create: `admin/app/controllers/catalog_sources_controller.ts`
- Modify: `admin/start/routes.ts` (inside the `/api/system` group, `documented(...)` style)
- Modify: `admin/config/bodyparser.ts:22`. Set `json.limit: '2mb'`; a 1 MiB file JSON-escaped in a body exceeds the default (C24).
- Modify: Phase 1's `admin/app/controllers/auth_controller.ts`. Where `auth.enabled` is set false, call `dockerService.stopIsolatedApps()` and include the stopped names in the response.
- Modify: `admin/app/services/system_service.ts:290-362`, `admin/types/services.ts`. `ServiceSlim` gains `catalog_source_id`, `catalog_source_name`, `network_isolated` and `has_pending_definition`.
- Test: `admin/tests/unit/catalog_source_fetch.spec.ts`

**Interfaces:**
- Consumes: Tasks 4–10; `assertNotPrivateUrl`; Phase 1 `authState`/`effectiveAuthEnabled`.
- Produces:

```ts
export interface RefreshReport { ok: boolean; usedCache: boolean; error: string | null; created: number; updated: number; pending: number; removed: number; retained: number; skipped: SkippedApp[]; notes: { id: string; message: string }[] }
export interface CatalogSourceView { id: number; name: string; slug: string; kind: 'url' | 'file'; url: string | null; fetched_at: string | null; last_error: string | null; app_count: number; installed_count: number; last_report: RefreshReport | null }
class CatalogSourceService {
  list(): Promise<CatalogSourceView[]>
  addFromUrl(name: string, url: string, expectedSha256?: string): Promise<{ source: CatalogSourceView; report: RefreshReport }>
  addFromFile(name: string, content: string): Promise<{ source: CatalogSourceView; report: RefreshReport }>
  refresh(id: number, opts?: { content?: string; expectedSha256?: string }): Promise<RefreshReport>
  remove(id: number): Promise<{ deleted: string[]; convertedToCustom: string[] }>
  pendingDiff(serviceName: string): Promise<DefinitionChange[]>
}
export function validateSourceUrl(url: string, expectedSha256: string | undefined): string | null // error or null: https only; http only with a 64-hex sha; assertNotPrivateUrl
export async function readCatalogResponse(res: Response, maxBytes: number): Promise<string>
export function sha256Hex(text: string): string
```

Routes:
- `GET /catalog-sources`
- `POST /catalog-sources` (`{ name, url?, expected_sha256?, content? }`, exactly one of url or content, else 422)
- `POST /catalog-sources/:id/refresh` (`{ content?, expected_sha256? }`)
- `DELETE /catalog-sources/:id`
- `GET /catalog-sources/apps/:service_name/pending`
- `POST /catalog-sources/apps/:service_name/apply` → `DockerService.applyPendingDefinition`

Every route except GETs returns 403 with the Task 10 message while sign-in is off. Phase 1's policy treats unlisted routes as admin-only.

Behaviour:
- **Fetch:**
  - `AbortSignal.timeout(15000)`, `redirect: 'error'`, `readCatalogResponse(res, CATALOG_LIMITS.maxBytes)`.
  - When `expected_sha256` is set, the body hash must match.
  - On add, nothing is saved on failure (502 or 422; the UI suggests file import when offline).
- **Apply** (one Lucid transaction):
  1. Parse.
  2. Load inputs: this source's rows; `allServiceNames`; `takenHostPorts` (all other rows plus `RESERVED_HOST_PORTS` plus running containers' public ports); `builtIns` (rows with `catalog_source_id IS NULL AND is_custom=false`).
  3. Run `planCatalogImport` with `storageRoot = env NOMAD_STORAGE_PATH default`.
  4. Check `shouldApplyDocument`.
  5. Write the plan:
     - creates with `catalog_source_id`, `network_isolated=true`, `is_custom=false`, `installed=false`, `installation_status='idle'`;
     - uninstalled updates;
     - cosmetic updates;
     - `pending_definition` set and cleared;
     - deletes.
  6. Store the cache fields and `last_report`, and clear `last_error`.
  7. Call `ThirdPartyOriginState.refresh()`.
- **Refresh failure:** rows and cache are untouched; `last_error` is set; returns `{ ok:false, usedCache:true }`.
- **Remove** (transaction):
  - `planSourceRemoval`; `refuse` → 409 naming the rows.
  - Convert installed rows: `is_custom=true`, `catalog_source_id=null`, `category='custom'`, `network_isolated` unchanged.
  - Delete the rest, delete the source, then `ThirdPartyOriginState.refresh()`.

- [ ] **Step 1: Write failing tests:**
  - `readCatalogResponse` returns the body under the limit.
  - It rejects `/larger than 1 MiB/` for a stream of 1 MiB + 1 byte.
  - `validateSourceUrl` rejects `http://` without a sha.
  - It accepts `http://` with a 64-hex sha.
  - It rejects `ftp:` and `http://127.0.0.1/x`.
  - `sha256Hex('abc')` equals the known digest `ba7816bf…15ad`.
- [ ] **Step 2: Run to verify they fail.** `node --import ts-node-maintained/register/esm --test tests/unit/catalog_source_fetch.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** the service, validators (`name` 1–100 trimmed; `url` ≤2048; `content` ≤1 048 576; `expected_sha256` `/^[a-f0-9]{64}$/`), controller, routes, bodyparser limit, auth hook and ServiceSlim fields.
- [ ] **Step 4: Run** `npm run test:unit && npm run typecheck`. Expected: PASS.
- [ ] **Step 5: Manual API check (dev stack, production `NODE_ENV`, sign-in on, logged in as admin).** Serve the format example with a real nginx digest from `python3 -m http.server 8765`.
  1. Add `url: http://<lan-ip>:8765/cat.json` with no sha → 422. Add it again with `expected_sha256` → 200, `created: 1`.
  2. Install the app. `docker inspect nomad_ext_examplecommunityapps_static_site` shows only the `nomad_thirdparty` network. `installed_definition.repo_digests` is non-empty.
  3. Edit the served file to change `Env`, update the sha and refresh → `pending: 1`. The running container's env is unchanged. `GET …/pending` lists the `Env` change. `POST …/apply` → the container is recreated with the new env.
  4. Stop the http server and refresh → `{ ok:false, usedCache:true }`. The row still exists.
  5. Turn sign-in off → the response lists the app as stopped, and installing it returns 403.
  6. **Isolation check (Review Focus 1).** Run `docker exec <app> wget -qO- http://<host-lan-ip>:8080/api/system/services` → 403. `curl -X POST -H 'Origin: http://<host>:8710' http://<host>:8080/api/system/services/install` → 403. If the first call is *not* 403, the daemon's hairpin NAT rewrites the source address; log `request.ip()` and add that address to the CIDR set before continuing.
  7. Delete the source → `convertedToCustom` lists the app, the container keeps running, and `network_isolated` is still true.
- [ ] **Step 6: Verify the C3 hypothesis.** On the dev stack, replace a directory inside an installed app's APP_DATA with a symlink to `/tmp/outside`, then Force Reinstall. Expected: the install fails with "is a symbolic link" (Task 2 check). Record in the commit whether Docker would have followed it (`docker inspect` Mounts source).
- [ ] **Step 7: Commit.** `git commit -m "feat(catalog-sources): source service, API, sign-in gate and pending updates"`

### Task 12: Supply Depot UI

**Files:**
- Create: `admin/inertia/components/CatalogSourcesModal.tsx`
- Create: `admin/inertia/components/SourceUpdateModal.tsx`
- Modify: `admin/inertia/lib/api.ts`. Add:
  - `listCatalogSources()`
  - `addCatalogSource(p: { name: string; url?: string; expected_sha256?: string; content?: string })`
  - `refreshCatalogSource(id: number, p?: { content?: string; expected_sha256?: string })`
  - `removeCatalogSource(id: number)`
  - `getPendingDefinition(service_name: string)`
  - `applyPendingDefinition(service_name: string)`
- Modify: `admin/inertia/pages/supply-depot.tsx`

**Interfaces:**
- Consumes: Task 11 routes and the `ServiceSlim` fields.

Decisions:
- **Toolbar:** a `Catalog Sources` button (`IconDatabase`).
- **Category chip:** `{ id: 'third-party', label: 'Third-party' }` filters `s.catalog_source_id != null`.
- **Third-party cards (C6):**
  - an always-visible second line under the name: `From <catalog_source_name> · third-party`;
  - the update badge and the Auto-update toggle are hidden for isolated rows (`:1000`, `:1088`);
  - an unknown `icon` falls back to `IconBrandDocker`;
  - `has_pending_definition` shows a `Source update` badge and a Manage item `Review source update…` that opens `SourceUpdateModal` (a table of `field / before / after` from `getPendingDefinition`, with Approve → `applyPendingDefinition`).
- **Install modal** for a third-party app:
  - a fixed warning `<Alert type="warning" title="Third-party app" message={`This app comes from the "${name}" catalog source, not the Project NOMAD team. It runs on an isolated network, but only install apps from sources you trust.`} />`;
  - preflight `blocked` entries render as errors and disable Install;
  - no "install anyway" checkbox for these blocks.
- **Sources modal:**
  - per source: name, URL/File, "Updated <fetched_at>", app and installed counts, `last_error` as "Last refresh failed: <error>. Showing the copy from <fetched_at>.", and skipped apps with reasons;
  - actions: Refresh (or Replace file… for file sources) and Remove (confirm text: "Installed apps from this source (<n>) will keep running as custom apps on the isolated network. Apps not installed will disappear.");
  - add form: name, plus URL (with an optional SHA-256 field, required when the URL starts with `http:`) or a file (`<input type="file" accept="application/json,.json">`, `file.text()`);
  - while sign-in is off, the modal shows "Turn on sign-in in Settings to use third-party catalogs", and the form is disabled;
  - after any change, `router.reload()`.

- [ ] **Step 1: Implement** the API methods, both modals and the page changes.
- [ ] **Step 2: Typecheck.** `npx tsc --noEmit -p inertia/tsconfig.json`. Expected: no errors.
- [ ] **Step 3: Manual UI check** with the Task 11 fixture:
  - Add a source by file → the card shows "From … · third-party", and the chip filters to it.
  - The install modal shows the third-party alert.
  - Change the file and replace it → a `Source update` badge appears. The review modal lists the change, and Approve recreates the app.
  - Remove the source → the card disappears, or turns `custom` if it was installed.
- [ ] **Step 4: Commit.** `git commit -m "feat(supply-depot): manage third-party catalog sources and source updates in the UI"`

### Task 13: Docs, README and FAQ

**Files:**
- Modify: `admin/docs/supply-depot-apps.md`. Add `## Third-party catalog sources {% #third-party-sources %}` after "Bringing your own app", covering:
  - the sign-in requirement;
  - HTTPS or SHA-256 for sources;
  - offline caching;
  - the full format and example from this plan, including token, read-only and digest rules;
  - port remapping;
  - source updates needing approval;
  - removal behaviour;
  - the isolation model and its residual risks (published ports reachable like any LAN device; Dozzle);
  - "NOMAD does not review or support third-party apps".

  Add the anchor to `SUPPLY_DEPOT_DOC_ANCHORS` only if a service uses it; otherwise link it from the modal.
- Modify: `admin/docs/community-add-ons.md`. Add an "App catalogs" section pointing to the anchor and inviting catalog authors.
- Modify: `README.md:51,68`. Wording: "…plus third-party catalog sources and your own custom Docker containers".
- Modify: `FAQ.md`. Q: "Can I add apps that aren't in the Supply Depot?" A: a custom container, or a third-party catalog source (requires sign-in). Link to the section.

- [ ] **Step 1: Write the docs.** Run `npm run test:unit`; the Task 1 anchor test must pass. Open `/docs/supply-depot-apps#third-party-sources` on the dev server and confirm it renders.
- [ ] **Step 2: Commit.** `git commit -m "docs(supply-depot): document new apps and third-party catalog sources"`

---

## Review disposition

Review: `docs/superpowers/reviews/2026-12-06-5-app-catalog-review.md`. Every cited file:line was re-opened on 2026-12-06.

| ID | Disposition | Why / where |
|---|---|---|
| C1 | Accepted | Verified `docker_service.ts:890-897`, `system_controller.ts:411`, `custom_app_guard.ts:100-105`. Trust model measures 1–4; Tasks 6, 8, 10, 11. Chosen: sign-in required **and** isolated network **and** origin/source-IP guard. Each alone leaves a path: cookies are not port-scoped, and published ports are reachable from any bridge. Redis/BullMQ injection is closed by the network split, since MySQL and Redis are not published. |
| C2 | Accepted | Verified `docker_service.ts:298`, `:480-483`, `:1778-1781`; `app_auto_update_service.ts:226`; `service_seeder.ts:644-650`. Measure 5; Tasks 7, 10, 11, 12. HTTPS or SHA-256 sources; digest-pinned images; registry updates disabled for third-party rows. |
| C3 | Accepted as test + verification | Lexical-only containment confirmed. Nested APP_DATA binds blocked (Task 6). Symlink-refusing dir creation and a pre-create symlink check for isolated rows (Task 2). The daemon-follows-symlinks hypothesis is checked in Task 11 Step 6. |
| C4 | Accepted | Ambiguity confirmed. Slugs have no `_`; cross-source overwrite skipped (Task 7). |
| C5 | Accepted | Shared folders forced `:ro` (Task 6). |
| C6 | Accepted | Built-in friendly name/powered_by refused (Task 6); source name always visible on the card (Task 12). |
| C7 | Accepted | Verified `docker_service.ts:362-483`, `:1925-1932`. Gate on install, reinstall, start and recreate. Registry update path disabled. Approved updates go through `recreateCustomAppContainer`, which keeps the caps. Memory/CPU bounds (Task 6). |
| C8 | Accepted | Planner seeds `assigned` with this source's installed and retained ports plus running containers (Tasks 7, 11). |
| C9 | Accepted | Per-install random token, mirroring the Homebox pepper (Task 3). JupyterLab stays VERIFY-or-drop. |
| C10 | Accepted | Nextcloud dropped for Kanboard (verified `kanboard/kanboard:v1.2.58`, amd64+arm64). The 34 vs 35 point is moot. |
| C11 | Accepted | The discovery claim is removed; manual addresses and a GUI password in the docs; 21027 not published. |
| C12 | Accepted (docs) | App kept. The docs list the integration classes that work and those that don't. Off-grid monitoring over Modbus TCP/MQTT is still a real use. |
| C13 | Accepted | `linuxserver/grocy:v4.7.1-ls354`. Registry update checks will not parse `-ls` tags (same as Calibre-Web). |
| C14 | Accepted | Real pin test with an explicit `KNOWN_FLOATING` list for pre-existing `v2`/`v1.16` (Task 1). |
| C15 | Accepted | Anchor-to-heading test (Task 1). Verified `docs_markdoc.spec.ts` has no anchor checks. |
| C16 | Accepted | `evaluateBindMounts` takes a `storageRoot` parameter; socket test moved inside APP_DATA (Task 6). |
| C17 | Accepted | `evaluateStoredThirdPartyRow` turns a malformed bind into a block (Task 6). |
| C18 | Accepted | `IconRefresh` reused, not re-added (verified `icons.ts:39,118`). |
| C19 | Accepted | 255-char limit on every string field, with per-app skip (Task 5). |
| C20 | Accepted | `shouldApplyDocument` counts valid apps after the guard (Task 7). |
| C21 | Accepted | Migration prefix `17875…`; `SERVICE_PLATFORMS` entries and the required `platforms` field; Phase 4's 8470 clash called out in Dependencies (verified phase 4 plan :540). |
| C22 | Accepted | Third-party images limited to `TRUSTED_REGISTRIES`, and registry checks skip third-party rows. Custom apps are unchanged (out of scope). |
| C23 | Accepted | `installing` counts as installed in the planner; source removal refused while installing (Task 7). |
| C24 | Accepted with verification | `config/bodyparser.ts` sets no JSON limit (verified). Set an explicit `2mb` (Task 11). |

None rejected.
