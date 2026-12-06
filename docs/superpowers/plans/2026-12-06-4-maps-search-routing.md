# Maps: non-US presets, offline place search, offline directions — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let a non-US user install a sensible region in one click, search installed maps by place/POI name with no internet, and (optionally, on hardware that can take it) get turn-by-turn directions offline.

**Architecture:** (a) Curated country-group presets are a constant list fed into the existing `pmtiles extract` flow (`MapService.extractRegion` + `CountryPickerModal`), selected explicitly by `presetId`, so no new hosting. (b) A BullMQ job streams the tiles of each installed `.pmtiles` archive with the `pmtiles` JS reader, decodes the `places` and `pois` MVT layers with `@mapbox/vector-tile`, and writes one SQLite file per region (FTS5 word index + trigram index for scripts without word spaces) under `storage/map-search/`; a search API fans out over the indexes of installed regions and the map gets a search box that flies to results. (c) Routing is an optional Supply Depot app (`nomad_valhalla`, Valhalla's own multi-arch image, configured to build fully offline) that builds a graph from one Geofabrik `.osm.pbf` region; the admin proxies `/route`, and a Directions panel falls back to great-circle distance + bearing when routing is absent.

**Tech Stack:** AdonisJS 6, BullMQ, `better-sqlite3` 12.6.2 (already in `admin/package.json:106`; bundled SQLite 3.51.2 with FTS5 and the `trigram` tokenizer), `pmtiles` 4.4.0 (already a dependency), new deps `@mapbox/vector-tile` ^3 + `pbf` ^5 (prod), `vt-pbf` + `geojson-vt` (dev, test fixtures), React/Inertia + react-map-gl 8 / MapLibre 4, `ghcr.io/valhalla/valhalla-scripted:3.9.3` (manifest verified: linux/amd64 + linux/arm64).

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Phase 4 = goal 4a/4b/4c). Phase 0 (fork distribution: CI, installer, compose and updater pull this fork's images/files) is a prerequisite for all phases; nothing here depends on it beyond shipping, and this plan adds no image of its own (Valhalla is upstream's published image).

## Global Constraints

- Stack: AdonisJS 6 + TypeScript backend, React/Inertia frontend, Lucid migrations in `admin/database/migrations/`, settings in `KVStore`, background work on BullMQ queues.
- Tests: `node:test` unit specs in `admin/tests/unit/*.spec.ts` (run with `npm run test:unit` in `admin/`); pure decision logic goes in `admin/app/utils/*`. **Anything a `node:test` spec imports must not import `@adonisjs/*`, `#models/*`, `#services/*`, `#jobs/*` or `#start/*` at module scope** (see `tests/unit/zim_extraction_resume.spec.ts:2-5`). Services/jobs are thin wrappers over such utils and are verified manually.
- Every behaviour change is opt-in or invisible to existing installs.
- Anti-goal: no feature may need internet at runtime after its content is downloaded. The search index build and the Valhalla graph build must complete with no network once the `.pmtiles` / `.pbf` is on disk.
- Anti-goal: never lock out or break an existing install on upgrade. This plan adds no MySQL table and no migration.
- Each plan ends with docs updates under `admin/docs/` and a README/FAQ line where user-visible.
- Run one spec: `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/<name>.spec.ts`. Typecheck: `cd admin && npm run typecheck`.
- If Phase 1 (auth) has merged, every mutating route here (`POST`/`DELETE`) goes under its admin-only middleware; `GET` search and `POST /route` follow its "visitors may read maps" toggle.
- Host port reserved by this plan: **8600** (Valhalla, bound to 127.0.0.1 only). It is outside every range in use: built-ins 8090–8500 (`service_seeder.ts`, Homebox owns 8470 at `:466`), Phase 5's new apps 8510–8590 + 8123, and Phase 5's third-party remap range 8700–8990 (`docs/superpowers/plans/2026-12-06-5-app-catalog.md`). Phase 5's test `no two services publish the same host port` covers this entry once it is in the seeder; Phase 5's range comment ("ports 8400–8599, plus 8123") must not grow to include 8600. Phase 5's custom-app range starts at 8600 (`CUSTOM_PORT_RANGE`), so Phase 5 lists 8600 in `RESERVED_HOST_PORTS` (coordinator cross-plan fix).

## Decisions and evidence (read before Task 1)

1. **Presets already half-exist.** `CountriesService` builds six continent groups (`admin/app/services/countries_service.ts:30-73`) and `CountryPickerModal` shows them as chips (`admin/inertia/components/CountryPickerModal.tsx:240-264`). A continent at z15 is tens of GB, so the gap is *curated sub-continental presets with a sized max zoom and a mainland bounding box*, surfaced as cards. Presets are applied only when the request names `presetId`, so a plain single-country pick (`CA`) keeps its `ca_…` filename.
2. **Search data is in the tiles, spread across zooms** (protomaps/basemaps `main`: `layers/Places.java`, `layers/Pois.java`, `names/OsmNames.java`):
   - `places`: `name` (+ `name2`, `name3`, `name:<lang>`), `kind`, `kind_detail`, `population_rank`, stable OSM-derived id (`Places.java:287`). Bounded zoom ranges: country z5–8, region z8–11, locality min z7–14 → max z15. **Only US, CA, BR, IN, CN and AU states/provinces become `region` features** (`Places.java:74-75`); elsewhere states are not searchable.
   - `pois`: zoom range `min(minZoom,15)..15`, culled by a label grid at z≤14 (`Pois.java:565`), so **POIs are complete only at z15**.
   - So the index reads zooms 5/8/10 (countries, regions) and the deepest ≤15 (localities, POIs), with dedupe; archives extracted below z13 give a partial index, flagged in the UI.
   - Cost scales with z15 tile count (a US state ≈ 0.5 M tiles). A per-archive budget steps the detail zoom down, then drops POIs, then falls back to low zooms only; the full planet archive is never indexed automatically.
3. **Per-region SQLite, not MySQL.** The app DB is MySQL (`admin/config/database.ts:5-9`). A per-region SQLite file lives and dies with its region, needs no migration, and `better-sqlite3` is already a production dependency (unused today). Two FTS5 tables over one row table: `unicode61` with `categories 'L* N* Co M*'` + `remove_diacritics 2` (keeps Indic vowel signs inside tokens, folds Latin accents), and `trigram` for names in Han/Kana/Hangul/Thai/Lao/Khmer/Myanmar, which have no word spaces. Letters `remove_diacritics` cannot fold (ł ß æ ø đ þ œ ı) are folded by a small map into an extra alternate name. Files live in `storage/map-search/`, which is **not** under the statically served `storage/maps` (`providers/map_static_provider.ts:20`).
4. **Region identity** is one function, `regionIdForMapFile`, covering curated `<id>_YYYY-MM.pmtiles`, extract `<slug>_<YYYYMMDD>_z<n>.pmtiles`, legacy `<id>.pmtiles` and `world.pmtiles`. `CollectionManifestService.parseMapFilename` only knows the curated form (`collection_manifest_service.ts:416-421`), so it is not used for index identity. A re-extract keeps the same region id, so its new index replaces the old one; indexes whose region is no longer installed are ignored by search and swept after every build.
5. **Routing: Valhalla, one region at a time, offline build, honest size gate.** All engines need OSM PBF input that PMTiles lack. OSRM's extract is RAM-heavy and its ghcr tags are mostly amd64; GraphHopper is JVM-heap-hungry and one profile per graph. Valhalla serves car/bike/foot from one tiled graph with modest RAM. The scripted image (3.9.3) by default downloads `default_speeds.json` and builds time zones from the internet (`docker/Dockerfile-scripted:49,52-54`, `scripts/configure_valhalla.sh:215-222`, `helpers.sh:77-89` exits 1 on failure), so both are turned off. With an empty `/custom_files` it exits 1 (`configure_valhalla.sh:101-105`), so the container is started only once a PBF exists. On a Pi 5 (8 GB) a US state or small–medium country is realistic; large countries are gated; continents are out of scope. Thresholds are set from Task 9's measurements, not guessed.
6. **Marker routes (`route_id` / `route_order`)** exist in the schema (`admin/database/migrations/1771200000001_create_map_markers_table.ts:18-19`) but nothing uses them (`admin/app/models/map_marker.ts:21-31` "(future)"; validators at `admin/app/controllers/maps_controller.ts:200-260` don't accept them). Left alone; directions are ad-hoc from/to.

## Review Focus

1. **A region extracted at max zoom < 13 (or 15)** — search still returns cities and the UI says the index is partial. → Task 4 `planIndexZooms marks a maxZoom 12 archive partial with culled POIs`; Task 7 footer check.
2. **Non-English and punctuated queries** (`zurich`→Zürich, `lodz`→Łódź, `strasse`→Straße, `दिल्ली`, `京都`, `กรุงเทพ`, `"foo" OR *`, empty) — no FTS5 syntax error, no fragment false positives. → Task 6 tests.
3. **Re-extracting, deleting or replacing a region** — the old index stops being searched and is removed; a concurrent build never serves a half-written file. → Task 5 tests `regionIdForMapFile`, `orphanIndexes`, unique tmp names.
4. **Routing on a box that cannot build the chosen region, or offline** — refused up front with a reason; an offline build still completes. → Task 9 `--network none` spike on a fresh folder; Task 11 feasibility tests.
5. **Directions endpoints off-road, unconnected, or across the antimeridian** — plain message, and the straight-line fallback draws the short way. → Task 10 antimeridian tests; Task 11 `valhallaErrorMessage` tests.

---

## File Structure

Shared constants / pure logic (importable by `node:test` and, where noted, by React)
- Create `admin/constants/map_presets.ts` — presets + helpers (server + React).
- Modify `admin/constants/map_regions.ts` — search-index constants.
- Create `admin/app/utils/map_region_id.ts` — `regionIdForMapFile`, `isPlanetArchive`, `orphanIndexes`.
- Create `admin/app/utils/region_naming.ts` — extract slug/title resolution (moves `findExactGroupMatch`).
- Create `admin/app/utils/region_geometry.ts` — keep only polygon parts inside a preset bbox.
- Create `admin/app/utils/pmtiles_directory.ts`, `admin/app/utils/pmtiles_reader.ts` (fs + pmtiles only).
- Create `admin/app/utils/place_index_plan.ts`, `admin/app/utils/place_feature.ts`, `admin/app/utils/place_text.ts` (folding/script detection/query building), `admin/app/utils/place_index_store.ts` (better-sqlite3 + vector-tile; build, write, search).
- Create `admin/app/utils/place_search.ts` — merge/rank, fly-to zoom.
- Create `admin/app/utils/geo.ts`, `admin/app/utils/valhalla.ts`, `admin/app/utils/geofabrik.ts`, `admin/app/utils/routing_feasibility.ts`, `admin/app/utils/routing_state.ts`.
- Test fixture helper: `admin/tests/unit/helpers/pmtiles_fixture.ts`.

Server wrappers (manual verification)
- Create `admin/app/services/place_index_service.ts`, `admin/app/jobs/build_place_index_job.ts`, `admin/commands/maps/build_search_index.ts`, `admin/app/services/routing_service.ts`, `admin/app/controllers/map_search_controller.ts`, `admin/app/controllers/routing_controller.ts`.
- Modify `admin/app/services/map_service.ts`, `admin/app/services/countries_service.ts`, `admin/app/jobs/run_extract_pmtiles_job.ts`, `admin/app/jobs/run_download_job.ts`, `admin/commands/queue/work.ts`, `admin/app/utils/queue_stall_options.ts`, `admin/app/validators/common.ts`, `admin/start/routes.ts`, `admin/types/kv_store.ts`, `admin/constants/service_names.ts`, `admin/database/seeders/service_seeder.ts`.

Frontend
- Create `admin/inertia/components/maps/PlaceSearchBox.tsx`, `DirectionsPanel.tsx`, `RouteLayer.tsx`; `admin/inertia/components/RegionPresetsSection.tsx`, `RoutingSettingsSection.tsx`, `RoutingRegionModal.tsx`.
- Modify `admin/inertia/components/CountryPickerModal.tsx`, `admin/inertia/components/maps/MapComponent.tsx`, `admin/inertia/pages/maps.tsx`, `admin/inertia/pages/settings/maps.tsx`, `admin/inertia/lib/api.ts`, `admin/inertia/lib/icons.ts`.

Docs: `admin/docs/getting-started.md`, `faq.md`, `supply-depot-apps.md`, `api-reference.md`, `release-notes.md`, `README.md`.

---

### Task 1: Curated non-US region presets (data + helpers)

**Files:**
- Create: `admin/constants/map_presets.ts`
- Create: `admin/app/utils/region_geometry.ts`
- Test: `admin/tests/unit/map_presets.spec.ts`, `admin/tests/unit/region_geometry.spec.ts`

**Interfaces:**
- Produces:
  - `type Bbox = [minLon: number, minLat: number, maxLon: number, maxLat: number]`
  - `type MapRegionPreset = { id: string; name: string; description: string; countries: string[]; maxzoom: number; bbox: Bbox }`
  - `const MAP_REGION_PRESETS: readonly MapRegionPreset[]`; `findPreset(id: string): MapRegionPreset | null`
  - `presetInstalledFilename(presetId: string, filenames: string[]): string | null` — lexicographically greatest match of `^${presetId}_\d{8}_z\d+\.pmtiles$`.
  - `selectionMatchesPreset(preset: MapRegionPreset, countries: string[]): boolean` — same set, order-insensitive, case-insensitive.
  - `filterPolygonsToBbox(geometry: unknown, bbox: Bbox): unknown` (in `region_geometry.ts`) — for a MultiPolygon keep member polygons whose outer-ring bbox intersects `bbox`; Polygon kept if it intersects, otherwise returned as an empty MultiPolygon; other types unchanged.

Preset list (planner's call; ids are filename slugs and must never be renamed after release; `bbox` decides mainland vs overseas deliberately — overseas territories are excluded except where listed):

| id | name | countries | maxzoom | bbox (minLon, minLat, maxLon, maxLat) |
|---|---|---|---|---|
| `uk-ireland` | United Kingdom & Ireland | GB, IE | 15 | -11, 49.8, 2.1, 61 |
| `dach` | Germany, Austria & Switzerland | DE, AT, CH, LI | 15 | 5.8, 45.7, 17.2, 55.1 |
| `benelux` | Benelux | BE, NL, LU | 15 | 2.4, 49.4, 7.3, 53.7 |
| `france` | France & Monaco (mainland + Corsica) | FR, MC | 14 | -5.5, 41.2, 9.8, 51.2 |
| `iberia` | Spain & Portugal (incl. Balearics, Canaries, Azores, Madeira) | ES, PT, AD | 14 | -31.5, 27.5, 4.5, 44 |
| `italy` | Italy & Malta | IT, SM, VA, MT | 14 | 6.5, 35.4, 18.6, 47.1 |
| `nordics` | Nordic countries | DK, NO, SE, FI, IS | 13 | -24.6, 54.5, 31.6, 71.2 |
| `canada` | Canada | CA | 13 | -141.1, 41.6, -52.6, 83.2 |
| `mexico-central-america` | Mexico & Central America | MX, GT, BZ, SV, HN, NI, CR, PA | 13 | -118.5, 7.1, -77.1, 32.8 |
| `australia-nz` | Australia & New Zealand (main islands) | AU, NZ | 13 | 112.9, -47.4, 178.6, -10.6 |
| `japan` | Japan | JP | 14 | 122.9, 24, 146, 45.6 |
| `philippines` | Philippines | PH | 14 | 116.9, 4.5, 126.7, 21.2 |
| `southern-africa` | South Africa, Lesotho & Eswatini | ZA, LS, SZ | 13 | 16.4, -34.9, 33, -22.1 |
| `east-africa` | Kenya, Tanzania, Uganda & Rwanda | KE, TZ, UG, RW | 13 | 28.8, -11.8, 41.9, 5.1 |
| `brazil` | Brazil | BR | 12 | -74, -33.8, -34.7, 5.3 |
| `india` | India | IN | 12 | 68, 6.7, 97.5, 35.7 |

Descriptions: one sentence naming what is covered, e.g. "Street-level maps of Germany, Austria, Switzerland and Liechtenstein."

- [ ] **Step 1: Write the failing tests**

```ts
test('every preset id is a unique filename-safe slug', ...)  // /^[a-z0-9-]+$/, Set size
test('no preset id collides with a continent group id or a two-letter country slug', () => {
  for (const p of MAP_REGION_PRESETS) { assert.ok(!['north-america','south-america','europe','africa','asia','oceania'].includes(p.id)); assert.ok(!/^[a-z]{2}$/.test(p.id)) }
})
test('every preset maxzoom is within EXTRACT_MIN_ZOOM..EXTRACT_MAX_ZOOM', ...)
test('every preset country code exists in the Natural Earth file', ...)  // ISO_A2 or ISO_A2_EH, as countries_service.ts resolveIso2
test('every preset bbox is well-formed and does not cross the antimeridian', ...)  // minLon < maxLon, minLat < maxLat, within ±180/±90
test('no preset is US-only', ...)
test('presetInstalledFilename picks the newest build and ignores other names', () => {
  assert.equal(presetInstalledFilename('dach', ['dach_20251101_z15.pmtiles', 'dach_20260301_z15.pmtiles', 'dachshund.pmtiles', 'de_20260301_z15.pmtiles']), 'dach_20260301_z15.pmtiles')
  assert.equal(presetInstalledFilename('dach', ['de_20260301_z15.pmtiles']), null)
})
test('selectionMatchesPreset ignores order and case', ...)
// region_geometry.spec.ts — uses the real NE France feature
test('filterPolygonsToBbox drops French Guiana and Réunion from France', () => {
  const fr = neFeature('FR'); const out = filterPolygonsToBbox(fr.geometry, findPreset('france')!.bbox) as any
  const lons = out.coordinates.flat(2).map((c: number[]) => c[0]); assert.ok(Math.min(...lons) > -6 && Math.max(...lons) < 10)
})
test('filterPolygonsToBbox drops the Chatham Islands from New Zealand', ...)  // all lons > 0
test('filterPolygonsToBbox leaves non-polygon geometry unchanged', ...)
```
- [ ] **Step 2: Run** both specs → FAIL (modules missing).
- [ ] **Step 3: Implement** `map_presets.ts` (types imported with `import type` from `../types/maps.js`) and `region_geometry.ts`.
- [ ] **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): curated non-US region presets"`

---

### Task 2: Presets in extract naming and the Settings UI

**Files:**
- Create: `admin/app/utils/region_naming.ts` (move `findExactGroupMatch` from `admin/app/services/map_service.ts:1013-1024`)
- Modify: `admin/app/services/map_service.ts:791-866` (`extractRegion`: naming, `presetId`), `:867-880` (`buildRegionSlug`/`buildRegionTitle` move into the util)
- Modify: `admin/app/services/countries_service.ts` (`writeRegionFile(codes, bbox?)`)
- Modify: `admin/app/validators/common.ts:214-221` (`mapExtractValidator` and `mapExtractPreflightValidator` gain `presetId: vine.string().trim().maxLength(64).optional()`)
- Modify: `admin/inertia/components/CountryPickerModal.tsx`, `admin/inertia/lib/api.ts` (`extractMapRegion`/`extractMapPreflight` accept `presetId`)
- Create: `admin/inertia/components/RegionPresetsSection.tsx`; Modify: `admin/inertia/pages/settings/maps.tsx` (above "Download by country or region", near `:377`)
- Test: `admin/tests/unit/region_naming.spec.ts`

**Interfaces:**
- Consumes: Task 1 exports.
- Produces:
  - `findExactGroupMatch(countries: string[], groups: CountryGroup[]): CountryGroup | null` (unchanged behaviour).
  - `resolveExtractNaming(input: { countries: string[]; continentGroups: CountryGroup[]; preset: MapRegionPreset | null; label?: string }): { slug: string; title: string; bbox: Bbox | null }` — preset applies only if `selectionMatchesPreset(preset, countries)`: slug `preset.id`, title `label ?? preset.name`, bbox `preset.bbox`. Otherwise: continent match → its id/name; one country → lowercase code; else `custom-<sha1 8>`; title = continent name / code / joined list as today; **`label` is ignored when a preset was named but does not match** (stale preset label). `countries` arrives sorted (from `resolveCodes`).
  - `CountriesService.writeRegionFile(codes: string[], bbox?: Bbox): Promise<string>` — applies `filterPolygonsToBbox` before buffering; the cache-hash key includes the bbox.
  - `CountryPickerModal` new optional props `preset?: MapRegionPreset`; it seeds `selected` and `maxzoom` from it, and sends `presetId` + `label` only while `selectionMatchesPreset(preset, [...selected])` holds (both in preflight and extract, so the estimate uses the same geometry).

- [ ] **Step 1: Write failing tests**

```ts
test('a preset applies when the selection equals it', () =>
  assert.deepEqual(resolveExtractNaming({ countries: ['AT','CH','DE','LI'], continentGroups: [], preset: findPreset('dach') }).slug, 'dach'))
test('a single-country pick without presetId keeps its country slug', () =>
  assert.equal(resolveExtractNaming({ countries: ['CA'], continentGroups: [], preset: null }).slug, 'ca'))
test('a preset named but edited away is ignored, label included', () => {
  const r = resolveExtractNaming({ countries: ['BE','NL'], continentGroups: [], preset: findPreset('benelux'), label: 'Benelux' })
  assert.match(r.slug, /^custom-[0-9a-f]{8}$/); assert.notEqual(r.title, 'Benelux'); assert.equal(r.bbox, null)
})
test('continent groups still match without a preset', ...)
```
- [ ] **Step 2: Run** `tests/unit/region_naming.spec.ts` → FAIL.
- [ ] **Step 3: Implement** the util; `extractRegion` and `extractPreflight` resolve `findPreset(presetId)` (unknown id → 422 `Unknown preset`), call `resolveExtractNaming`, pass `bbox` to `writeRegionFile`. Delete the module-local `findExactGroupMatch` and the two private naming methods.
- [ ] **Step 4: Run** → PASS; `npm run typecheck` clean.
- [ ] **Step 5: UI.** `RegionPresetsSection`: `StyledSectionHeader` "Region presets (outside the US)", grid of cards (name, description, `Max zoom {n}`, country count, "Installed" badge when `presetInstalledFilename(...)` is non-null). "Choose" opens `CountryPickerModal` with `preset` via the same `openModal` pattern as `openCountryPickerModal` (`settings/maps.tsx:254-268`).
- [ ] **Step 6: Manual check** (needs internet): "Choose" on Benelux → BE/NL/LU ticked, max zoom 15, estimate shown; untick NL → the next extract would be `custom-…` (check the request payload has no `presetId`/`label`). Extract France → `france_<date>_z14.pmtiles`; open it with `pmtiles show` → bounds within the France bbox.
- [ ] **Step 7: Commit** — `git commit -m "feat(maps): one-click region presets on Map settings"`

---

### Task 3: PMTiles reader for Node, with a real fixture

**Files:**
- Modify: `admin/package.json` — dependencies `"@mapbox/vector-tile": "^3.0.0"`, `"pbf": "^5.2.1"`; devDependencies `"vt-pbf": "^3.1.3"`, `"geojson-vt": "^4.0.3"`. Run `npm install` in `admin/`.
- Create: `admin/app/utils/pmtiles_directory.ts`, `admin/app/utils/pmtiles_reader.ts`, `admin/tests/unit/helpers/pmtiles_fixture.ts`
- Test: `admin/tests/unit/pmtiles_reader.spec.ts`

**Interfaces:**
- Produces:
  - `type TileRef = { tileId: number; offset: number; length: number }` (offset relative to `header.tileDataOffset`); `type LeafRef = { offset: number; length: number; firstTileId: number; endTileId: number }` (offset relative to `header.leafDirectoryOffset`; `endTileId` = next entry's tileId, or `Infinity` for the last).
  - `expandDirectory(entries: { tileId: number; offset: number; length: number; runLength: number }[]): { tiles: TileRef[]; leaves: LeafRef[] }`.
  - `class NodeFileSource implements Source` (`getKey()`, `getBytes(offset, length)` via `fs/promises` FileHandle, `close()`).
  - `openArchive(path: string): Promise<Archive>` where `type Archive = { pm: PMTiles; header: Header; source: NodeFileSource }`; decompress with `zlib.gunzipSync` for Gzip, passthrough for None, throw otherwise.
  - `tilesAtZoom(archive: Archive, z: number): AsyncGenerator<{ z: number; x: number; y: number; ref: TileRef }>` — walks root then leaves via `pm.cache.getDirectory(...)`, descending into a leaf only if `[firstTileId, endTileId)` overlaps `[zxyToTileId(z,0,0), zxyToTileId(z+1,0,0))`; yields lazily (no full list in memory).
  - `countTilesByZoom(archive: Archive): Promise<Map<number, number>>` — counts without materialising tiles.
  - `readTile(archive: Archive, ref: TileRef): Promise<Uint8Array>`.
  - Fixture: `writePmtilesFixture(path: string, tiles: { z: number; x: number; y: number; data: Uint8Array }[], opts: { leafEvery?: number; runLengthDuplicates?: boolean }): Promise<void>` — writes a v3 archive (127-byte header, varint-encoded root directory, optional leaf directories every `leafEvery` entries, gzip tile data and directories, tileType MVT); identical tile bytes stored once with run-length when consecutive.

- [ ] **Step 1: Write failing tests**

```ts
test('expandDirectory: run-length entry expands to consecutive ids sharing one blob', ...)
test('expandDirectory: runLength 0 is a leaf pointer with its tile-id span', ...)
test('tilesAtZoom matches a brute-force list across leaf directories', async () => {
  // fixture: every tile of z0..z4 (341 tiles), leafEvery: 16, half of them identical bytes
  // expect sorted tilesAtZoom(z) === all (x,y) at z, for z in 0..4
})
test('countTilesByZoom returns 1,4,16,64,256 for the full z0-4 fixture', ...)
test('readTile returns the original (decompressed) bytes', ...)
test('tilesAtZoom on a zoom absent from the archive yields nothing', ...)
```
- [ ] **Step 2: Run** `tests/unit/pmtiles_reader.spec.ts` → FAIL.
- [ ] **Step 3: Implement** fixture helper, `pmtiles_directory.ts`, `pmtiles_reader.ts` per the interfaces.
- [ ] **Step 4: Run** → PASS; typecheck clean.
- [ ] **Step 5: Smoke** on a real archive (any `storage/maps/pmtiles/*.pmtiles` in dev): `node --import ts-node-maintained/register/esm -e "import('./app/utils/pmtiles_reader.ts').then(async m => { const a = await m.openArchive(process.argv[1]); console.log(a.header.maxZoom, Object.fromEntries(await m.countTilesByZoom(a))) })" <path>` prints the max zoom and per-zoom counts.
- [ ] **Step 6: Commit** — `git commit -m "feat(maps): stream PMTiles archives from disk on the server"`

---

### Task 4: Index planning and feature-to-row logic

**Files:**
- Modify: `admin/constants/map_regions.ts` — `SEARCH_INDEX_TILE_BUDGET = 1_500_000`, `SEARCH_INDEX_LOW_ZOOMS = [5, 8, 10]`, `SEARCH_INDEX_MAX_DETAIL_ZOOM = 15`, `SEARCH_INDEX_COMPLETE_PLACES_ZOOM = 13`, `SEARCH_INDEX_MIN_POI_ZOOM = 12`.
- Create: `admin/app/utils/place_index_plan.ts`, `admin/app/utils/place_feature.ts`
- Test: `admin/tests/unit/place_index_plan.spec.ts`, `admin/tests/unit/place_feature.spec.ts`

**Interfaces:**
- Produces:
  - `type IndexPlan = { lowZooms: number[]; detailZoom: number | null; poiZoom: number | null; partial: boolean; reason: 'max_zoom_low' | 'too_large' | 'basemap' | null }`
  - `planIndexZooms(header: { minZoom: number; maxZoom: number }, countAt: (z: number) => number, opts?: { budget?: number; basemap?: boolean }): IndexPlan | null` — algorithm:
    ```
    if basemap: return { lowZooms: [5,8,10] within range, detailZoom: null, poiZoom: null, partial: false, reason: 'basemap' }
    detail = min(maxZoom, 15)
    while detail > 13 and countAt(detail) > budget: detail -= 1
    if countAt(detail) > budget: detail = null            # hard ceiling: no detail pass at all
    poiZoom = detail != null and detail >= 12 ? detail : null
    lowZooms = [5, 8, 10] within [minZoom, maxZoom], below detail, and countAt(z) <= budget
    if detail == null and lowZooms is empty: return null   # nothing indexable within budget
    partial = detail == null or detail < 13 or poiZoom == null or poiZoom < 15
    reason = maxZoom < 13 ? 'max_zoom_low' : (stepped down or detail == null ? 'too_large' : null)
    ```
  - `type PlaceRow = { key: string; name: string; altNames: string; layer: 'places' | 'pois'; kind: string; kindDetail: string | null; lon: number; lat: number; importance: number }`
  - `toPlaceRow(layer, id: number | undefined, props: Record<string, unknown>, lon: number, lat: number): PlaceRow | null` — null when `name` blank. `altNames` = distinct non-empty `name:en`, `name2`, `name3` ≠ `name`, plus `foldLatin(name)` (Task 6's `place_text.ts`; this task creates `place_text.ts` with only `foldLatin`) when it differs, space-joined. `key` = `${layer}:${id}` when id > 0, else `${layer}:${kind}:${name}:${lon.toFixed(3)}:${lat.toFixed(3)}`. `importance`: country 100, region 90, locality `min(89, 50 + 3 * population_rank)`, macrohood 45, neighbourhood 40, POI 30.
  - `foldLatin(s: string): string` — maps ł→l, Ł→L, ß→ss, ẞ→SS, æ→ae, Æ→AE, ø→o, Ø→O, đ→d, Đ→D, þ→th, Þ→Th, œ→oe, Œ→OE, ı→i.
  - `isInsideTile(px: number, py: number, extent: number): boolean` — `0 <= p < extent`.

- [ ] **Step 1: Write failing tests**

```ts
test('small z15 archive: full plan', () => assert.deepEqual(planIndexZooms({ minZoom: 0, maxZoom: 15 }, () => 1000),
  { lowZooms: [5, 8, 10], detailZoom: 15, poiZoom: 15, partial: false, reason: null }))
test('steps down to z14 when z15 is over budget', ...)        // {15: 4e6, 14: 1e6} → detail 14, poi 14, partial, 'too_large'
test('hard ceiling: z13 over budget → low zooms only', () => {
  const p = planIndexZooms({ minZoom: 0, maxZoom: 15 }, (z) => (z >= 13 ? 9_000_000 : 50_000))!
  assert.deepEqual([p.detailZoom, p.poiZoom, p.lowZooms, p.reason], [null, null, [5, 8, 10], 'too_large'])
})
test('returns null when even the low zooms exceed the budget', ...)
test('planIndexZooms marks a maxZoom 12 archive partial with culled POIs', () => {
  const p = planIndexZooms({ minZoom: 0, maxZoom: 12 }, () => 10)!
  assert.deepEqual([p.detailZoom, p.poiZoom, p.partial, p.reason], [12, 12, true, 'max_zoom_low'])
})
test('world basemap is a basemap plan, not partial', () =>
  assert.deepEqual(planIndexZooms({ minZoom: 0, maxZoom: 5 }, () => 10, { basemap: true }), { lowZooms: [5], detailZoom: null, poiZoom: null, partial: false, reason: 'basemap' }))
test('toPlaceRow drops unnamed features', ...)
test('toPlaceRow collects alternate names without duplicating name', ...)   // München / Munich
test('toPlaceRow adds a folded alternate for Łódź and Straße', () => {
  assert.match(toPlaceRow('places', 1, { name: 'Łódź', kind: 'locality' }, 19.4, 51.7)!.altNames, /Lódź/)
  assert.match(toPlaceRow('pois', 2, { name: 'Neue Straße', kind: 'bus_stop' }, 0, 0)!.altNames, /Neue Strasse/)
})
test('toPlaceRow ranks a big city above a hamlet', ...)
test('toPlaceRow falls back to a coordinate key without id', ...)
test('isInsideTile rejects buffer coordinates', ...)
```
- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): plan which zooms feed the place index"`

---

### Task 5: Index store, region identity, build job and lifecycle

**Files:**
- Create: `admin/app/utils/map_region_id.ts`, `admin/app/utils/place_index_store.ts`
- Create: `admin/app/services/place_index_service.ts`, `admin/app/jobs/build_place_index_job.ts`, `admin/commands/maps/build_search_index.ts`
- Modify: `admin/commands/queue/work.ts:192-247` (handler, queue, concurrency 1), `admin/app/utils/queue_stall_options.ts:43-67` (new queue name → `{ lockDuration: LONG_LOCK_DURATION, maxStalledCount: 0 }`, a re-run would race on the same output)
- Modify: `admin/app/jobs/run_extract_pmtiles_job.ts:~170` (after `onComplete`), `admin/app/services/map_service.ts:203` (`downloadRemoteSuccessCallback`), `:466` (`_setupWorldBasemap` success), `:924` (`delete`)
- Test: `admin/tests/unit/map_region_id.spec.ts`, `admin/tests/unit/place_index_store.spec.ts`

**Interfaces:**
- Consumes: Task 3 (`openArchive`, `tilesAtZoom`, `countTilesByZoom`, `readTile`), Task 4.
- Produces (`map_region_id.ts`, pure):
  - `regionIdForMapFile(filename: string): string | null` — `world.pmtiles` → `world`; `/^(.+)_\d{8}_z\d+\.pmtiles$/` → group 1; `/^(.+)_\d{4}-\d{2}\.pmtiles$/` → group 1; `/^(.+)\.pmtiles$/` → group 1; anything else → null.
  - `isPlanetArchive(filename: string): boolean` — `/^\d{8}\.pmtiles$/` (the global map from `downloadGlobalMap`, `map_service.ts:664`).
  - `orphanIndexes(indexFiles: string[], installedMapFiles: string[]): string[]` — `<id>.sqlite` files whose id has no installed map file (ignores `*.tmp`).
- Produces (`place_index_store.ts`; imports only better-sqlite3, @mapbox/vector-tile, pbf, node builtins, and Task 3/4 utils):
  - `SEARCH_INDEX_DIR = join(process.cwd(), 'storage/map-search')`
  - Schema:
    ```sql
    CREATE TABLE rows(id INTEGER PRIMARY KEY, key TEXT UNIQUE, name TEXT, alt_names TEXT, layer TEXT, kind TEXT, kind_detail TEXT, lon REAL, lat REAL, importance INTEGER);
    CREATE INDEX rows_lat_lon ON rows(lat, lon);
    CREATE VIRTUAL TABLE words USING fts5(name, alt_names, content='rows', content_rowid='id', tokenize="unicode61 remove_diacritics 2 categories 'L* N* Co M*'");
    CREATE VIRTUAL TABLE grams USING fts5(name, alt_names, content='rows', content_rowid='id', tokenize='trigram remove_diacritics 1');
    CREATE TABLE meta(key TEXT PRIMARY KEY, value TEXT);
    ```
    Rows go into `grams` only when `needsTrigram(name + ' ' + altNames)` (Task 6's `place_text.ts`; implement it in this task with its test in Task 6).
  - `class PlaceIndexWriter { constructor(tmpPath: string); insertBatch(rows: PlaceRow[]): number /* inserted, INSERT OR IGNORE on key */; finish(meta: PlaceIndexMeta): void; abort(): void }`
  - `type PlaceIndexMeta = { source: string; builtAt: string; plan: IndexPlan; placeCount: number; poiCount: number }`; `readIndexMeta(dbPath: string): PlaceIndexMeta | null`
  - `extractRowsFromTile(bytes: Uint8Array, z: number, x: number, y: number, layers: ('places' | 'pois')[]): PlaceRow[]` — keeps points with `isInsideTile`; lon/lat from `feature.toGeoJSON(x, y, z)`.
  - `buildPlaceIndex(pmtilesPath: string, outDir: string, opts: { basemap?: boolean; onProgress?: (done: number, total: number) => void }): Promise<PlaceIndexMeta | null>` — plan via Task 4 (null plan → return null, nothing written); tmp path `<id>.<pid>.<random hex 6>.sqlite.tmp`; low-zoom pass reads `places`, detail pass reads `places` (+`pois` when `poiZoom === detailZoom`); dedupe is the `key UNIQUE` constraint (covers repeats across low zooms and between passes); `insertBatch` every 500 tiles so rows never accumulate; on success `rename` to `<id>.sqlite`; `finally` deletes only its own tmp.
- Produces (server wrappers):
  - `PlaceIndexService { enqueue(mapFilename: string): Promise<void>; deleteFor(mapFilename: string): Promise<void>; sweepOrphans(): Promise<string[]> }` — `deleteFor` removes `<id>.sqlite` only when no other installed map file has the same region id; `sweepOrphans` deletes `orphanIndexes(...)`.
  - `BuildPlaceIndexJob` — `queue = 'map-search-index'`, `key = 'build-place-index'`, jobId `place-index-<regionId>`, `attempts: 1`, `removeOnComplete: true`, `removeOnFail: 20`; handler calls `buildPlaceIndex` then `sweepOrphans`; progress `{ percent }`.
  - Ace `node ace maps:build-search-index [filename] [--all]` — in-process build; prints `places=<n> pois=<n> detailZoom=<z|none> partial=<bool> seconds=<s> peakRssMB=<n>`. `--all` skips `isPlanetArchive` files.
  - Hooks: dispatch after a successful extract and in `downloadRemoteSuccessCallback` (skip planet archives; wrap in try/catch + `logger.warn`); after the world basemap extract succeeds dispatch with `basemap: true`; `MapService.delete` calls `deleteFor`. The extract job's own prune of superseded files (`run_extract_pmtiles_job.ts:190-251`) keeps the same region id, so the new build overwrites and `sweepOrphans` cleans anything else.

- [ ] **Step 1: Write failing tests**

```ts
// map_region_id.spec.ts
test('regionIdForMapFile covers curated, extract, legacy and world names', () => {
  assert.equal(regionIdForMapFile('washington_2025-12.pmtiles'), 'washington')
  assert.equal(regionIdForMapFile('washington.pmtiles'), 'washington')
  assert.equal(regionIdForMapFile('dach_20251101_z15.pmtiles'), 'dach')
  assert.equal(regionIdForMapFile('dach_20260301_z14.pmtiles'), 'dach')
  assert.equal(regionIdForMapFile('custom-1a2b3c4d_20260301_z15.pmtiles'), 'custom-1a2b3c4d')
  assert.equal(regionIdForMapFile('world.pmtiles'), 'world')
  assert.equal(regionIdForMapFile('notes.txt'), null)
})
test('isPlanetArchive', () => { assert.equal(isPlanetArchive('20260301.pmtiles'), true); assert.equal(isPlanetArchive('dach_20260301_z15.pmtiles'), false) })
test('orphanIndexes flags an index whose region was deleted and ignores tmp files', () =>
  assert.deepEqual(orphanIndexes(['dach.sqlite', 'ca.sqlite', 'ca.1.ab12cd.sqlite.tmp'], ['dach_20260301_z15.pmtiles']), ['ca.sqlite']))
// place_index_store.spec.ts (fixtures from Task 3 helper + vt-pbf)
test('extractRowsFromTile keeps in-tile named points and drops buffer duplicates', ...)
test('buildPlaceIndex on a z0-15 fixture indexes places once across zooms and pois at z15', ...)  // same feature id at z8, z10, z15 → 1 row
test('re-extract replaces the index: dach_20251101 then dach_20260301 → one dach.sqlite with the new rows', ...)
test('two concurrent builds of one region use different tmp files and both leave a valid index', ...)
test('buildPlaceIndex returns null and writes nothing when the plan is null', ...)
test('writer + readIndexMeta round-trip the plan', ...)
```
- [ ] **Step 2: Run** both specs → FAIL.
- [ ] **Step 3: Implement** utils, then the service/job/command/hooks/queue registration.
- [ ] **Step 4: Run** → PASS; `npm run typecheck` clean.
- [ ] **Step 5: Measure** on real archives (dev box, then a Pi 5 if available): `node ace maps:build-search-index <file>.pmtiles`. Record tiles/s and `peakRssMB` per machine in the PR. If Pi tiles/s × budget > ~1 hour or peak RSS > 1 GB, lower `SEARCH_INDEX_TILE_BUDGET` / the batch size and re-run Task 4–5 tests. Check `sqlite3 storage/map-search/<id>.sqlite "select count(*) from rows"` matches the printed counts, and `curl -I http://localhost:3333/map-search/<id>.sqlite` is a 404.
- [ ] **Step 6: Commit** — `git commit -m "feat(maps): build an offline place index per installed region"`

---

### Task 6: Search text handling, ranking and API

**Files:**
- Modify: `admin/app/utils/place_text.ts` (add query building, script detection), `admin/app/utils/place_index_store.ts` (add `searchIndexFile`)
- Create: `admin/app/utils/place_search.ts`, `admin/app/utils/geo.ts` (only `LngLat` + `haversineMeters`, R = 6 371 008.8 m; Task 10 extends it)
- Modify: `admin/app/services/place_index_service.ts` (`search`, `status`), Create: `admin/app/controllers/map_search_controller.ts`, Modify: `admin/start/routes.ts` (inside the `/api/maps` group, before `router.delete('/:filename')`)
- Test: `admin/tests/unit/place_text.spec.ts`, `admin/tests/unit/place_search.spec.ts`, extend `admin/tests/unit/place_index_store.spec.ts`

**Interfaces:**
- Produces (`place_text.ts`):
  - `needsTrigram(s: string): boolean` — true if it contains any of `\p{Script=Han}`, `Hiragana`, `Katakana`, `Hangul`, `Thai`, `Lao`, `Khmer`, `Myanmar`.
  - `type SearchPlan = { kind: 'words'; match: string } | { kind: 'grams'; match: string } | { kind: 'like'; pattern: string } | null`
  - `planSearch(raw: string): SearchPlan` — trim; empty → null. If `needsTrigram(raw)`: compact length ≥ 3 → `grams` with each whitespace-separated piece double-quoted (internal `"` doubled), else `like` with `%raw%` (`%`, `_`, `\` escaped). Otherwise: `foldLatin`, split on `/[^\p{L}\p{M}\p{N}]+/u`, max 8 tokens, each `"tok"*`, space-joined → `words`; no tokens → null.
- Produces (`place_search.ts`):
  - `type PlaceSearchResult = { key: string; name: string; altNames: string; layer: 'places' | 'pois'; kind: string; kindDetail: string | null; lon: number; lat: number; importance: number; region: string }`
  - `mergeSearchResults(lists: PlaceSearchResult[][], query: string, near: LngLat | null, limit: number): PlaceSearchResult[]` — drop exact `key` duplicates first; then, only among rows whose key is the coordinate fallback (no OSM id), drop a row with the same normalized name + kind within 150 m of an earlier one. Order: exact normalized name (or alt name) match, then name-prefix match, then (when `near`) distance asc for POIs / importance desc for places, else importance desc then distance. Normalize = `foldLatin`, NFD, strip `\p{M}` except inside Indic scripts (strip only Latin/Greek/Cyrillic combining marks), lowercase.
  - `zoomForResult(r)` — country 5, region 7, locality city 11 / town 13 / other 14, macrohood/neighbourhood 15, POI 16.
  - `searchIndexFile(dbPath: string, plan: Exclude<SearchPlan, null>, near: LngLat | null, limit: number): Omit<PlaceSearchResult, 'region'>[]` — readonly handle cached by path+mtime. `words`/`grams`: top `limit` by `bm25(<table>, 10.0, 2.0)`; **plus**, when `near` is set, a second query joining the FTS match to `rows` with `lat BETWEEN near.lat±0.5 AND lon BETWEEN near.lng±0.5/cos(lat)` (top `limit` by bm25); union. `like`: `SELECT … FROM rows WHERE name LIKE ? ESCAPE '\' OR alt_names LIKE ? ESCAPE '\' ORDER BY importance DESC LIMIT ?`.
  - `PlaceIndexService.search(q, near, limit)` — only over indexes whose region id is installed (`orphanIndexes` complement), 50 candidates per file, then merge.
  - `type PlaceIndexStatus = { region: string; mapFile: string; state: 'ready' | 'building' | 'queued' | 'failed' | 'missing' | 'skipped'; meta: PlaceIndexMeta | null; error: string | null }` — one row per installed map file (planet archives are `skipped` unless an index exists); world reported with `meta.plan.reason === 'basemap'`.
  - Routes: `GET /api/maps/search?q=&near=lat,lng&limit=` → `{ results }` (q 1–100 chars; limit 1–50, default 20; malformed `near` ignored); `GET /api/maps/search/status` → `{ regions }`; `POST /api/maps/search/rebuild { filename?: string }` → `{ queued: string[] }`. Without filename: every installed non-planet file lacking a ready index. With filename: must end `.pmtiles`, `resolve(join(pmtilesDir, filename))` must start with `pmtilesDir + sep` (same guard as `map_service.ts:924-945`) and exist; planet archives allowed only when named explicitly.

- [ ] **Step 1: Write failing tests**

```ts
// place_text.spec.ts
test('planSearch quotes tokens and neutralises FTS syntax', () => {
  assert.deepEqual(planSearch('St. Louis'), { kind: 'words', match: '"St"* "Louis"*' })
  assert.deepEqual(planSearch('"foo" OR *'), { kind: 'words', match: '"foo"* "OR"*' })
  assert.equal(planSearch('  ...  '), null)
})
test('planSearch keeps Devanagari vowel signs inside the token', () =>
  assert.deepEqual(planSearch('दिल्ली'), { kind: 'words', match: '"दिल्ली"*' }))
test('planSearch folds ł and ß', () => assert.deepEqual(planSearch('Łódź Straße'), { kind: 'words', match: '"Lódź"* "Strasse"*' }))  // ó/ź stay; unicode61 remove_diacritics folds them
test('planSearch uses trigrams for 3+ CJK/Thai characters and LIKE for shorter', () => {
  assert.equal(planSearch('กรุงเทพ')!.kind, 'grams'); assert.equal(planSearch('京都')!.kind, 'like')
})
// place_index_store.spec.ts (index built with PlaceIndexWriter from literal rows)
test('zurich finds Zürich; lodz finds Łódź; strasse finds Neue Straße', ...)
test('दिल्ली finds नई दिल्ली and not दरभंगा or लखनऊ', ...)
test('京都 finds 東京都 and 京都市', ...)
test('กรุงเทพ finds กรุงเทพมหานคร', ...)
test('prefix as you type: Spring finds Springfield', ...)
test('alternate names: Munich finds München', ...)
test('near: the nearest of 200 identical "Pharmacy" POIs is returned', ...)  // 200 rows far away + 1 near; limit 50
// place_search.spec.ts
test('exact match above a more important prefix match', ...)       // Paris vs Parisville
test('same OSM key from overlapping regions appears once', ...)
test('two distinct "Aldi" POIs 1 km apart are both kept', ...)
test('same-name places far apart are both kept', ...)              // Springfield IL / MO
test('near orders POIs by distance', ...)
test('zoomForResult', ...)
```
- [ ] **Step 2: Run** the three specs → FAIL. **Step 3: Implement.** **Step 4: Run** → PASS; typecheck clean.
- [ ] **Step 5: Manual check** with a built index: `curl 'http://localhost:3333/api/maps/search?q=<town>'` returns it first; `curl -X POST …/search/rebuild -d '{"filename":"../../x.pmtiles"}'` → 422; `…/search/status` lists every region.
- [ ] **Step 6: Commit** — `git commit -m "feat(maps): offline place search API with multi-script matching"`

---

### Task 7: Search box on the map + index status in Settings

**Files:**
- Create: `admin/inertia/components/maps/PlaceSearchBox.tsx`
- Modify: `admin/inertia/pages/maps.tsx` (navbar; `MapCommand` gains `zoom?: number`), `admin/inertia/components/maps/MapComponent.tsx:25-30,211-231` (same type; `'fly'` uses `mapCommand.zoom ?? currentZoom`)
- Modify: `admin/inertia/lib/api.ts` (`searchPlaces(q, near?, signal?)`, `getSearchIndexStatus()`, `rebuildSearchIndex(filename?)`), `admin/inertia/pages/settings/maps.tsx`

**Interfaces:**
- Consumes: Task 6 routes/types, `zoomForResult`.
- Produces: `PlaceSearchBox` props `{ onSelect(r: PlaceSearchResult): void; getNear(): LngLat | null; onDirectionsTo?(r: PlaceSearchResult): void }`.

Behaviour (copy fixed):
- Placeholder `Search places`. Debounce 250 ms, abort the previous request, minimum 2 characters (1 for CJK). Up to 10 results: name (bold), kind/kindDetail, region. Arrow keys + Enter select; Esc closes.
- Selecting sends `{ action: 'fly', lat, lng, zoom: zoomForResult(r) }`. A `lat,lng` entry still flies to coordinates.
- Empty states: no indexes → `No search index yet. Build one in Map Settings.`; building → `Search index is still building…`; no hits → `No matches in your downloaded maps.`; any non-basemap index with `partial` → footer `Some regions were downloaded at low detail; small places may be missing.`
- `getNear` returns the current map centre (kept from `onMoveEnd` in `maps.tsx`).
- Settings: each region row shows Ready / Building n% / Queued / Failed (tooltip) / Not built / Skipped (planet: `Too large to index automatically`); "Build search index" calls `rebuildSearchIndex()`; poll every 5 s while any row is building or queued.

- [ ] **Step 1:** API client + `PlaceSearchBox`. **Step 2:** wire into `maps.tsx`, extend `MapCommand`. **Step 3:** Settings column + button.
- [ ] **Step 4: Verify** — typecheck clean; `npm run test:unit` passes; browser: a town from an installed region appears within ~1 s and Enter flies there; `lat,lng` still flies; with the network disconnected search still works; with only the world basemap indexed, no "low detail" footer.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): search box that flies to places offline"`

---

### Task 8: (removed — see disposition M28)

Kept as a number so later references stay stable.

---

### Task 9: Valhalla as an optional Supply Depot app (offline-verified spike + catalog entry)

**Files:**
- Modify: `admin/constants/service_names.ts` (`VALHALLA: 'nomad_valhalla'`)
- Modify: `admin/database/seeders/service_seeder.ts` (append entry), `admin/inertia/lib/icons.ts:69-73,108` (register `IconRoute`)

Catalog entry (values fixed unless Step 1 disproves them):
```ts
{
  service_name: SERVICE_NAMES.VALHALLA,
  friendly_name: 'Offline Directions',
  powered_by: 'Valhalla',
  display_order: 29,
  description: 'Turn-by-turn driving, cycling and walking directions on your downloaded maps, with no internet',
  icon: 'IconRoute',
  container_image: 'ghcr.io/valhalla/valhalla-scripted:3.9.3',
  source_repo: 'https://github.com/valhalla/valhalla',
  container_command: null,
  container_config: JSON.stringify({
    HostConfig: {
      // Exits 1 with an empty /custom_files (configure_valhalla.sh:101-105); RoutingService starts it once a PBF exists.
      RestartPolicy: { Name: 'on-failure', MaximumRetryCount: 3 },
      Binds: [`${NOMAD_STORAGE_ABS_PATH}/routing:/custom_files`],
      // Loopback only: the admin uses nomad_valhalla:8002 on the docker network; this is for dev.
      PortBindings: { '8002/tcp': [{ HostIp: '127.0.0.1', HostPort: '8600' }] },
    },
    ExposedPorts: { '8002/tcp': {} },
    // Every internet fetch the image can do at build time is off.
    Env: ['use_default_speeds_config=False', 'build_time_zones=False', 'build_elevation=False',
          'build_transit=False', 'build_admins=True', 'use_tiles_ignore_pbf=True', 'force_rebuild=False',
          'build_tar=True', 'serve_tiles=True', 'server_threads=2', 'tile_urls='],
  }),
  ui_location: '/maps',
  installed: false, installation_status: 'idle', is_dependency_service: false, is_custom: false,
  category: 'productivity', depends_on: null,
  metadata: JSON.stringify({ minMemoryMB: 2048, minDiskMB: 2048 }),
}
```

- [ ] **Step 1: Spike — record every answer in the PR.** On a Docker box:
  ```bash
  rm -rf /tmp/vh-online /tmp/vh-offline && mkdir -p /tmp/vh-online /tmp/vh-offline
  curl -L -o /tmp/monaco.osm.pbf https://download.geofabrik.de/europe/monaco-latest.osm.pbf
  cp /tmp/monaco.osm.pbf /tmp/vh-offline/
  ENV="-e use_default_speeds_config=False -e build_time_zones=False -e build_elevation=False -e build_transit=False -e build_admins=True -e use_tiles_ignore_pbf=True -e build_tar=True -e serve_tiles=True -e tile_urls="
  # (a) fresh folder, no network: must build and serve
  docker run --rm -d --name vh --network none -v /tmp/vh-offline:/custom_files $ENV ghcr.io/valhalla/valhalla-scripted:3.9.3
  docker logs -f vh      # expect "Starting valhalla service", no "Couldn't download"
  docker exec vh curl -s localhost:8002/status
  docker exec vh curl -s localhost:8002/route -d '{"locations":[{"lat":43.7384,"lon":7.4246},{"lat":43.7311,"lon":7.4197}],"costing":"pedestrian"}'
  docker rm -f vh
  ```
  Expected: `/status` JSON with `version`; `/route` has `trip.legs[0].shape`; `ls /tmp/vh-offline` has no `default_speeds.json` or `timezones.sqlite`. Then check and note:
  1. Empty `/custom_files` → exit code 1 (keeps the `on-failure` policy and "start only after a PBF exists").
  2. Region change: copy a second PBF (e.g. `andorra-latest.osm.pbf`), delete monaco PBF + `valhalla_tiles/`, `valhalla_tiles.tar`, `admins.sqlite`, `file_hashes.txt`, restart with `--network none` → rebuilds; Andorra routes work, Monaco routes fail with 171/442.
  3. Root-owned bind mount writable by the container user (else Task 12 chmods the dir `0o777`).
  4. On a Pi 5 (and the dev box): wall time and peak memory (`docker stats`) for one US-state PBF and, if possible, one ~1–2 GB country PBF; disk used by PBF, `valhalla_tiles/` and `.tar`. These numbers set Task 11's thresholds.
  5. `HostIp: '127.0.0.1'` is honoured by `DockerService` install (`docker port nomad_valhalla` shows `127.0.0.1:8600`) and its port-conflict check does not choke on `HostIp`.
- [ ] **Step 2:** Add constant, catalog entry (adjusted by Step 1) and `IconRoute` in `icons.ts`.
- [ ] **Step 3: Verify** — typecheck; `node ace db:seed` on a dev DB; Supply Depot shows "Offline Directions" with its icon; installing it creates the container with the `routing` bind and stops after 3 retries with no PBF; Phase 5's `no two services publish the same host port` test (if merged) passes.
- [ ] **Step 4: Commit** — `git commit -m "feat(routing): offer Valhalla as an optional, offline-building Supply Depot app"`

---

### Task 10: Geodesy helpers

**Files:**
- Modify: `admin/app/utils/geo.ts`
- Test: `admin/tests/unit/geo.spec.ts`

**Interfaces:**
- Produces (`LngLat` from Task 6):
  - `initialBearingDegrees(a, b): number` in [0, 360); `compassPoint(deg): string` (16-point).
  - `decodePolyline(s: string, precision = 6): [number, number][]` → `[lng, lat]`.
  - `greatCirclePath(a: LngLat, b: LngLat, segments = 64): [number, number][]` — densified great circle with **unwrapped** longitudes (consecutive points differ by < 180°, so MapLibre draws the short way across ±180).
  - `formatDistance(m: number, units: 'metric' | 'imperial' | 'nautical'): string` — metric `< 1 km` → `"850 m"` else `"12.3 km"`; imperial `< 0.1 mi` → `"420 ft"` else `"7.6 mi"`; nautical `"6.7 nmi"` (1 852 m).

- [ ] **Step 1: Failing tests**

```ts
test('haversine London→Paris ≈ 343.5 km', ...)                  // ±1 km
test('haversine across the antimeridian is short', () => assert.ok(haversineMeters({ lng: 179, lat: -40 }, { lng: -179, lat: -40 }) < 200_000))
test('bearing due east on the equator is 90; due west is 270', ...)
test('bearing from 179° to -179° is roughly east', () => assert.ok(Math.abs(initialBearingDegrees({ lng: 179, lat: 0 }, { lng: -179, lat: 0 }) - 90) < 1))
test('compassPoint', ...)                                        // 0 N, 47 NE, 359 N
test('decodePolyline decodes the reference example at precision 5', () =>
  assert.deepEqual(decodePolyline('_p~iF~ps|U_ulLnnqC_mqNvxq`@', 5), [[-120.2, 38.5], [-120.95, 40.7], [-126.453, 43.252]]))
test('decodePolyline round-trips at precision 6', ...)           // spec-local reference encoder
test('greatCirclePath across the antimeridian never jumps more than 180°', ...)
test('formatDistance metric, imperial, nautical', ...)
```
- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): distance, bearing, great-circle and polyline helpers"`

---

### Task 11: Routing decision logic (Valhalla mapping, Geofabrik, feasibility, region change)

**Files:**
- Create: `admin/app/utils/valhalla.ts`, `admin/app/utils/geofabrik.ts`, `admin/app/utils/routing_feasibility.ts`, `admin/app/utils/routing_state.ts`
- Test: `admin/tests/unit/valhalla.spec.ts`, `geofabrik.spec.ts`, `routing_feasibility.spec.ts`, `routing_state.spec.ts`

**Interfaces:**
- Consumes: `decodePolyline` (Task 10); Task 9 Step 1 measurements.
- Produces:
  - `type RouteMode = 'auto' | 'bicycle' | 'pedestrian'`
  - `buildValhallaRouteRequest(from, to, mode, units: 'kilometers' | 'miles'): object` → `{ locations: [{ lat, lon }, { lat, lon }], costing: mode, units, directions_options: { units, language: 'en-US' } }`
  - `type RouteResult = { distance: number; seconds: number; geometry: { type: 'LineString'; coordinates: [number, number][] }; maneuvers: { instruction: string; distance: number; seconds: number }[] }`
  - `parseValhallaRoute(json: unknown): RouteResult` — concatenates legs; throws `Error('Malformed routing response')` without `trip.legs`.
  - `valhallaErrorMessage(status: number, body: unknown): string` — 171 → `No road or path near one of the points. Move it closer to a road.`; 170 and 442 → `No route found between these points in the installed routing region.`; 154 → `These points are too far apart for this travel mode.`; else `Routing failed (${error_code ?? status}).` (codes per valhalla 3.9.3 `src/exceptions.cc:82-83`).
  - `valhallaBaseUrl(nodeEnv: string | undefined): string` — production `http://nomad_valhalla:8002`; otherwise `http://127.0.0.1:8600`.
  - `type RoutingRegion = { id: string; name: string; parent: string | null; pbfUrl: string; countries: string[]; subdivisions: string[] }`; `parseGeofabrikIndex(json: unknown): RoutingRegion[]` (from `index-v1-nogeom.json` properties `id`, `name`, `parent`, `urls.pbf`, `iso3166-1:alpha2`, `iso3166-2`; drops entries failing `isAllowedPbfUrl`).
  - `isAllowedPbfUrl(url: string): boolean` — `https:`, host exactly `download.geofabrik.de`, path ends `-latest.osm.pbf`.
  - `suggestRoutingRegions(regions, countryCodes: string[], usStates: string[]): RoutingRegion[]` — smallest covering region first.
  - `type RoutingVerdict = { verdict: 'ok' | 'slow' | 'blocked'; reasons: string[] }`; `assessRoutingBuild({ pbfBytes, totalMemBytes, freeDiskBytes }): RoutingVerdict` — constants `ROUTING_DISK_FACTOR`, `ROUTING_RAM_BLOCK_RATIO`, `ROUTING_RAM_SLOW_RATIO` set from Task 9's measurements (disk must count PBF + `valhalla_tiles/` + `.tar`). Starting values if no Pi was available: 5, 0.5, 0.15, with a code comment saying they are unmeasured. Reasons copy: `Needs about {size} free disk`, `Too large to build on a machine with {n} GB RAM`, `Building may take several hours`, `Size unknown`. Unknown size (0) → slow.
  - `routingFilesToDelete(listing: string[], keepPbf: string): string[]` (`routing_state.ts`) — every `*.osm.pbf` except `keepPbf`, plus `valhalla_tiles`, `valhalla_tiles.tar`, `admins.sqlite`, `file_hashes.txt`, `timezones.sqlite`, `default_speeds.json` when present. Never `valhalla.json` or `geofabrik-index.json`.
  - `deriveRoutingState(input: { installed: boolean; running: boolean; pbfPresent: boolean; downloadActive: boolean; statusOk: boolean; exitedWithError: boolean }): RoutingStatus['state']` with `RoutingStatus['state'] = 'not_installed' | 'no_region' | 'downloading' | 'building' | 'ready' | 'error'`.

- [ ] **Step 1: Failing tests** (at least):

```ts
test('valhallaErrorMessage maps 171 to the no-road sentence', ...)
test('valhallaErrorMessage maps 170 (unconnected regions) to no-route', () =>
  assert.equal(valhallaErrorMessage(400, { error_code: 170 }), 'No route found between these points in the installed routing region.'))
test('valhallaErrorMessage falls back to the status', ...)
test('parseValhallaRoute decodes shape into [lng,lat] and sums legs', ...)
test('isAllowedPbfUrl rejects other hosts, http and non-pbf paths', ...)
test('suggestRoutingRegions prefers germany over europe; US-WA → us/washington', ...)
test('assessRoutingBuild: ok / slow / blocked on an 8 GB box (values from the constants)', ...)
test('assessRoutingBuild: low disk blocks a small region', ...)
test('routingFilesToDelete removes the old PBF, graph, tar, admin db and hashes but keeps the new PBF and config', () =>
  assert.deepEqual(routingFilesToDelete(['monaco-latest.osm.pbf','andorra-latest.osm.pbf','valhalla_tiles','valhalla_tiles.tar','admins.sqlite','file_hashes.txt','valhalla.json','geofabrik-index.json'], 'andorra-latest.osm.pbf').sort(),
    ['admins.sqlite','file_hashes.txt','monaco-latest.osm.pbf','valhalla_tiles','valhalla_tiles.tar']))
test('deriveRoutingState: installed, no PBF → no_region; PBF + running + no status → building; status ok → ready; exited with error → error', ...)
```
- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat(routing): Valhalla, Geofabrik and build-size decision logic"`

---

### Task 12: RoutingService, region download/rebuild, routing API

**Files:**
- Create: `admin/app/services/routing_service.ts`, `admin/app/controllers/routing_controller.ts`
- Modify: `admin/types/kv_store.ts` (`'maps.routing.regionId': 'string'`, `'maps.routing.pbfFilename': 'string'`), `admin/app/jobs/run_download_job.ts:315-318` (`filetype === 'routing'` branch), `admin/start/routes.ts`

**Interfaces:**
- Consumes: Task 11 utils; `DockerService.affectContainer(name, 'start' | 'restart')`, `RunDownloadJob.dispatch`, `KVStore`, `assertNotPrivateUrl`.
- Produces:
  - `ROUTING_DIR = join(process.cwd(), 'storage/routing')`; Geofabrik index cached at `storage/routing/geofabrik-index.json` (fetched from `https://download.geofabrik.de/index-v1-nogeom.json`, 30 s timeout; cache served offline).
  - `type RoutingStatus = { installed: boolean; running: boolean; region: RoutingRegion | null; state: …; message: string | null }` built with `deriveRoutingState` (`statusOk` = `GET {valhallaBaseUrl}/status` 200 within 3 s).
  - `class RoutingBlockedError extends Error { reasons: string[] }`, `class RoutingRequestError extends Error {}` (message user-facing).
  - `RoutingService { listRegions(); suggestions(); preflight(regionId): Promise<{ region; bytes; assessment }>; selectRegion(regionId): Promise<{ jobId?: string }>; onPbfDownloaded(filepath): Promise<void>; status(): Promise<RoutingStatus>; route(from, to, mode, units): Promise<RouteResult> }`
  - `selectRegion`: unknown id → error; re-runs `preflight`, `blocked` → `RoutingBlockedError`; dispatches `RunDownloadJob` (`filetype: 'routing'`, `filepath: ROUTING_DIR/<basename of pbfUrl>`, `allowedMimeTypes: ['application/octet-stream']`); stores regionId.
  - `onPbfDownloaded`: deletes `routingFilesToDelete(readdir(ROUTING_DIR), basename(filepath))` (recursive for the tiles dir), stores `pbfFilename`, then `affectContainer('nomad_valhalla', running ? 'restart' : 'start')` if installed.
  - `route`: POST to `{valhallaBaseUrl}/route` (60 s timeout); non-2xx → `RoutingRequestError(valhallaErrorMessage(...))`.
  - `preflight` sizes: HEAD `content-length`; `os.totalmem()`; `fs.statfs(ROUTING_DIR)` `bavail * bsize`.
  - Routes: `GET /api/maps/routing/status`; `GET /api/maps/routing/regions` → `{ regions, suggestions }`; `POST /api/maps/routing/preflight {regionId}`; `POST /api/maps/routing/region {regionId}` (409 `{ message, reasons }` when blocked); `POST /api/maps/route { from:{lat,lng}, to:{lat,lng}, mode, units }` → `RouteResult` | 503 `{ message: 'Offline directions are not installed or not ready yet.' }` | 422 `{ message }`.

- [ ] **Step 1: Implement** service, controller, routes, KV keys, download-job branch (`else if (filetype === 'routing') await new RoutingService().onPbfDownloaded(filepath)`). All decisions call Task 11 utils; no new logic lives only here.
- [ ] **Step 2: Verify** — typecheck clean; `npm run test:unit` passes. Manual, with Valhalla installed: `POST /api/maps/routing/region {"regionId":"monaco"}` → download in Active Downloads → status `building` → `ready`; `POST /api/maps/route` with two Monaco points returns a LineString. Switch to `andorra` → `ls storage/routing` shows no Monaco PBF, no old `admins.sqlite`; Andorra routes work. Disconnect the network, delete `valhalla_tiles*` and restart the container → it rebuilds and routes again.
- [ ] **Step 3: Commit** — `git commit -m "feat(routing): download a routing region and proxy directions"`

---

### Task 13: Routing section in Map Settings

**Files:**
- Create: `admin/inertia/components/RoutingSettingsSection.tsx`, `admin/inertia/components/RoutingRegionModal.tsx`
- Modify: `admin/inertia/pages/settings/maps.tsx`, `admin/inertia/lib/api.ts` (`getRoutingStatus`, `listRoutingRegions`, `routingPreflight`, `selectRoutingRegion`, `getRoute`)

**Interfaces:** Consumes Task 12 routes and types.

Behaviour (copy fixed):
- Header "Offline directions (optional)". `not_installed` → `Install "Offline Directions" from the Supply Depot to get turn-by-turn directions without internet. It needs a separate road-network download per region.` + link to the app; `no_region` → button `Choose routing region`; `downloading` → existing `ActiveDownloads`; `building` → `Building the road network for {region}. This can take from minutes to several hours on small computers.`; `ready` → `Directions ready for {region}` + `Change region`; `error` → message + `Choose routing region`.
- `RoutingRegionModal`: suggestions on top, then a search field over all regions; selecting runs `routingPreflight` and shows size + verdict (ok green; slow amber + reasons; blocked red + reasons, confirm disabled). Note: `One routing region at a time. Choosing another replaces it.`

- [ ] **Step 1:** API client. **Step 2:** components. **Step 3: Verify** — typecheck clean; walk each state with Monaco; pick `europe` → blocked, confirm disabled.
- [ ] **Step 4: Commit** — `git commit -m "feat(routing): choose and monitor the routing region in Map settings"`

---

### Task 14: Directions panel on the map (with great-circle fallback)

**Files:**
- Create: `admin/inertia/components/maps/DirectionsPanel.tsx`, `admin/inertia/components/maps/RouteLayer.tsx`
- Modify: `admin/inertia/components/maps/MapComponent.tsx` (lift `scaleUnit` state, `:25,:160`, to `maps.tsx` as a controlled prop with the same localStorage persistence; new props `pickMode`, `onPick`, `route`, `endpoints`; `handleMapClick` calls `onPick` and returns early while `pickMode` is set), `admin/inertia/pages/maps.tsx` (navbar toggle `IconRoute`, title `Directions`), `admin/inertia/components/maps/PlaceSearchBox.tsx` (`Directions to here`)

**Interfaces:**
- Consumes: `haversineMeters`, `initialBearingDegrees`, `compassPoint`, `formatDistance`, `greatCirclePath` (Tasks 6, 10); `api.getRoute`, `api.getRoutingStatus` (Task 13); markers via `useMapMarkers`.
- Produces: `RouteLayer` props `{ route: RouteResult | null; endpoints: { from?: LngLat; to?: LngLat } }` — `<Source type="geojson">` with a line `<Layer>` (desert-orange, width 5); when `route` is null, a dashed `greatCirclePath(from, to)`.

Behaviour (copy fixed):
- "From"/"To" slots, each set by `Pick on map`, a saved-marker dropdown, or `Directions to here` (sets To). Swap button. Mode: Drive / Bike / Walk. Request units: `metric` → kilometers, `imperial`/`nautical` → miles; displayed distances use `formatDistance` with the current scale unit (nautical shown in nmi).
- With both points: `Straight line: {formatDistance} · bearing {deg}° {compassPoint}`.
- Routing `ready`: request, draw, show distance/time and maneuvers. 422 → server message under the straight-line row; 503 → `Offline directions are not set up. Map Settings → Offline directions.` Not ready: straight-line row + that hint, no request sent.

- [ ] **Step 1:** lift scale unit; `RouteLayer` + MapComponent props. **Step 2:** `DirectionsPanel`, navbar toggle, search-result action.
- [ ] **Step 3: Verify** — typecheck clean; `npm run test:unit` passes; browser: without Valhalla, two points → dashed line + straight-line row and no `/api/maps/route` request; points at 179° and −179° → short dashed line; with Monaco ready → route drawn, Walk ≠ Drive; a point in the sea → 171 message, straight-line row remains; nautical scale → nmi.
- [ ] **Step 4: Commit** — `git commit -m "feat(maps): directions panel with offline routing and straight-line fallback"`

---

### Task 15: Docs

**Files:** `admin/docs/getting-started.md` (Maps: presets, search, directions), `admin/docs/faq.md` (Content Questions: "How do I get maps outside the US?"; "Why can't search find a small village or a state?" — index detail follows the extract's max zoom; states/provinces are searchable only in the US, Canada, Brazil, India, China and Australia; very large downloads index cities only; rebuild button; "Can NOMAD give directions offline?" — optional app, one region, Pi size limits, PBF from Geofabrik downloaded once, built without internet), `admin/docs/supply-depot-apps.md` (Offline Directions: image, internal port 8002, loopback-only 8600, `storage/routing/`, RAM/disk guidance from Task 9), `admin/docs/api-reference.md`, `admin/docs/release-notes.md`, `README.md` (one Maps bullet).

- [ ] **Step 1:** Write the sections; every number (budget, thresholds, ports) must match code constants.
- [ ] **Step 2: Verify** — `/docs/faq` renders (`npm run dev`); `npm run test:unit` (incl. `docs_markdoc.spec.ts`) passes.
- [ ] **Step 3: Commit** — `git commit -m "docs(maps): presets, offline search and offline directions"`

---

## Review disposition

Source: `docs/superpowers/reviews/2026-12-06-4-maps-review.md`. Each finding's evidence was re-opened before deciding.

| ID | Disposition | Where / why |
|---|---|---|
| M1 | Accepted | Verified in valhalla 3.9.3 `Dockerfile-scripted:49,52-54` and `configure_valhalla.sh:215-222`. `use_default_speeds_config=False` (plus `build_time_zones=False`, empty `tile_urls`) in Task 9; the spike runs `--network none` on a fresh folder; Task 12 has an offline rebuild check. |
| M2 | Accepted | Homebox owns 8470 (`service_seeder.ts:466`). Valhalla gets 8600, loopback only, outside Phase 5's 8510–8590/8123/8700–8990; Global Constraints point at Phase 5's uniqueness test. |
| M3 | Accepted | `regionIdForMapFile` covers both naming schemes (Task 5), with orphan sweep, installed-only search, and re-extract and orphan tests. |
| M4 | Accepted | Testable code moved to `app/utils/*` (`place_index_store`, `map_region_id`, `routing_state`, `pmtiles_reader`); service/job specs dropped in favour of manual verification; rule added to Global Constraints. |
| M5 | Accepted | Hard ceiling (low zooms only, or nothing), planet archives skipped unless named, tiles streamed (Tasks 3–5). |
| M6 | Accepted | Index uses `categories 'L* N* Co M*'`, trigram table for unspaced scripts with LIKE fallback under 3 chars, `foldLatin` map. Tests cover Hindi, Japanese, Thai, Polish and German (Tasks 4–6). The India and Japan presets stay. |
| M7 | Accepted | Presets apply only with `presetId` (Task 2); there's a test that `CA` stays `ca`. |
| M8 | Accepted (presets) / resolved by removal (default view) | Per-preset `bbox` with `filterPolygonsToBbox` excludes overseas parts deliberately (Task 1). Task 8 removed (see M28). |
| M9 | Accepted | `routingFilesToDelete` lists the tiles, tar, `admins.sqlite` and `file_hashes.txt` (verified at `helpers.sh:21-22`, `configure_valhalla.sh:26`), with a test. |
| M10 | Accepted | Batched `PlaceIndexWriter` every 500 tiles, peak-RSS measurement, stall options `LONG_LOCK_DURATION`/`maxStalledCount: 0`. Row counts remain to be measured in Task 5 Step 5. |
| M11 | Accepted | Key-first dedupe; the name/proximity dedupe applies only to id-less rows, at 150 m. A `near` bounding-box candidate query has a nearest-pharmacy test. |
| M12 | Accepted | In-test PMTiles writer; brute-force `tilesAtZoom`/`countTilesByZoom` tests; lifecycle tests in Task 5. |
| M13 | Accepted | 170 now gives the no-route message; test added. |
| M14 | Accepted | World gets reason `basemap`, not partial; the footer ignores it. |
| M15 | Accepted | Behaviour kept (culled z12 POIs are still useful); test and Review Focus renamed. |
| M16 | Accepted | `key UNIQUE` + `INSERT OR IGNORE` dedupes across all passes; there's a test. |
| M17 | Accepted | Decision 2 and FAQ copy say states are searchable only in the six countries. |
| M18 | Accepted | Line citations corrected (`map_service.ts:791-866`, `:1013-1024`, `:203`, `:466`, `:924`). |
| M19 | Accepted | `.pmtiles` suffix + resolve/startsWith guard; 422 manual check (Task 6). |
| M20 | Accepted | Indexes moved to `storage/map-search/` (not served); Task 5 checks a 404. |
| M21 | Accepted (modified) | Kept a host port for dev, but bound to `127.0.0.1` so the LAN can't reach Valhalla's API; production uses the docker network name. |
| M22 | Accepted | `IconRoute` registered in `icons.ts` (Task 9). |
| M23 | Accepted | Scale unit lifted to `maps.tsx`; nautical branch in `formatDistance`. |
| M24 | Accepted | `greatCirclePath` with unwrapped longitudes, plus antimeridian tests. |
| M25 | Accepted | Per-run unique tmp names; concurrent-build test. |
| M26 | Accepted | `build_tar` set explicitly; the disk factor counts PBF + dir + tar; thresholds come from Task 9's measurements, and the Valhalla task now runs before the logic task. |
| M27 | Accepted | `label` and `presetId` are sent only while the selection matches; the server ignores a stale label too; test added. |
| M28 | Accepted | Task 8 (default map view) cut. It isn't in spec Goal 4 and carried the M8 defect. Search fly-to plus the saved view covers the need. |

None of the findings was rejected.
