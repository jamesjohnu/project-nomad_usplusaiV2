# Maps: non-US presets, offline place search, offline directions — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let a non-US user install a sensible region in one click, search installed maps by place/POI name with no internet, and (optionally, on hardware that can take it) get turn-by-turn directions offline.

**Architecture:** (a) Curated country-group presets are a constant list fed into the existing `pmtiles extract` flow (`MapService.extractRegion` + `CountryPickerModal`), so no new hosting. (b) A BullMQ job reads each installed `.pmtiles` archive on disk with the `pmtiles` JS reader, decodes the `places` and `pois` MVT layers with `@mapbox/vector-tile`, and writes one SQLite FTS5 file per region under `storage/maps/search/`; a search API fans out over those files and the map gets a search box that flies to results. (c) Routing is an optional Supply Depot app (`nomad_valhalla`, Valhalla's own multi-arch image) that builds a graph from one Geofabrik `.osm.pbf` region the admin downloads; the admin proxies `/route`, and the map gets a Directions panel that falls back to straight-line distance + bearing when routing is absent.

**Tech Stack:** AdonisJS 6, BullMQ, `better-sqlite3` 12.6.2 (already in `admin/package.json:106`, FTS5 compiled in — `deps/defines.gypi` sets `SQLITE_ENABLE_FTS5`), `pmtiles` 4.4.0 (already a dependency), new deps `@mapbox/vector-tile` ^3 + `pbf` ^5 (prod), `vt-pbf` + `geojson-vt` (dev, for test fixtures), React/Inertia + react-map-gl 8 / MapLibre 4, Valhalla image `ghcr.io/valhalla/valhalla-scripted:3.9.3` (manifest verified: linux/amd64 + linux/arm64).

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Phase 4, goal 4a/4b/4c)

## Global Constraints

- Stack: AdonisJS 6 + TypeScript backend, React/Inertia frontend, Lucid migrations in `admin/database/migrations/`, settings in `KVStore`, background work on BullMQ queues.
- Tests: `node:test` unit specs in `admin/tests/unit/*.spec.ts` (run with `npm run test:unit` in `admin/`); pure decision logic goes in `admin/app/utils/*`.
- Every behaviour change is opt-in or invisible to existing installs.
- Anti-goal: no feature may need internet at runtime after its content is downloaded (search index build and Valhalla graph build must run fully offline once the `.pmtiles` / `.pbf` is on disk).
- Anti-goal: never lock out or break an existing install on upgrade; no destructive migration. (This plan adds no MySQL table.)
- Each plan ends with docs updates under `admin/docs/` and a README/FAQ line where user-visible.
- Run a single spec: `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/<name>.spec.ts`. Typecheck: `cd admin && npm run typecheck`.
- If Phase 1 (auth) has merged, every mutating route added here (`POST`/`DELETE`) goes under its admin-only middleware; read routes (`GET` search, `POST /route`) follow its "visitors may read maps" toggle.

## Decisions and evidence (read before Task 1)

1. **Presets already half-exist.** `CountriesService` already builds six continent groups (`admin/app/services/countries_service.ts:30-73`) and `CountryPickerModal` already shows them as chips (`admin/inertia/components/CountryPickerModal.tsx:240-264`). A continent at z15 is tens of GB, so the gap is *curated sub-continental presets with a sized max zoom*, surfaced as cards. The extract still pulls from build.protomaps.com at download time, exactly like today.
2. **Search data is in the tiles, but spread across zooms** (verified in protomaps/basemaps `tiles/src/main/java/com/protomaps/basemap/layers/Places.java` and `Pois.java`, `main` branch):
   - `places`: every feature has `name` (+ `name2`, `name3`, `name:<lang>`), `kind` (country/region/locality/neighbourhood/macrohood), `kind_detail`, `population`, `population_rank`, and a stable OSM-derived id. Zoom ranges are *bounded*: country z5–8, region z8–11 (`setZoomRange(minZoom, maxZoom)`), locality min z7–z14 → max z15. Locality label grid at z15 is 16 px / limit 3, i.e. effectively complete; at ≤z11 limit 1.
   - `pois`: zoom range `min(minZoom,15)..15`; a `setPointLabelGridSizeAndLimit(14, 8, 1)` culls POIs at z≤14, so **POIs are complete only at z15**.
   - Therefore the index reads several zooms (5, 8, 10 for countries/regions; the deepest ≤15 for localities + POIs) and dedupes. An extract made with max zoom < 13 yields a partial index; this is flagged, not hidden.
   - Cost: z15 tile count ≈ land area / 0.8 km² at mid-latitudes (a US state ≈ 0.5 M tiles; Europe ≈ tens of millions). A per-archive tile budget (`SEARCH_INDEX_TILE_BUDGET = 1_500_000`) steps the detail zoom down and drops POIs for very large archives so a Pi 5 is not busy for a day.
   - Live tiles could not be fetched from this environment (egress to build.protomaps.com blocked); Task 5 includes a manual measurement step on a real archive.
3. **Storage is per-region SQLite, not MySQL.** The app DB is MySQL (`admin/config/database.ts:5-9`), whose natural-language FULLTEXT has a 3-char min token, no diacritic folding and would hold millions of POI rows in the shared DB. A per-region SQLite FTS5 file (`tokenize='unicode61 remove_diacritics 2'`, prefix queries) lives and dies with its `.pmtiles`, needs no migration, and `better-sqlite3` is already a production dependency (currently unused). Build writes `<region>.sqlite.tmp` then renames.
4. **Routing: Valhalla, one region at a time, with an honest size gate.** All engines need OSM PBF input that PMTiles do not contain. OSRM's `osrm-extract` needs several × PBF in RAM and its ghcr tags are mostly amd64; GraphHopper is JVM-heap-hungry and one-profile-per-graph. Valhalla builds tiled graphs with modest RAM, serves car/bike/foot from one graph, and its scripted image builds from PBFs in a mounted folder. On a Pi 5 (8 GB): a US state / small–medium country (PBF ≲ 1.2 GB) is realistic (tens of minutes to a few hours); a large country (4+ GB PBF) is blocked by the gate; continents are out of scope. PBFs come from Geofabrik (download step only). Elevation and time-zone builds are **off** because both fetch data from the internet.
5. **Marker routes (`route_id` / `route_order`)** exist in the schema (`admin/database/migrations/1771200000001_create_map_markers_table.ts:18-19`) but nothing uses them: the model marks them "(future)" (`admin/app/models/map_marker.ts:21-31`) and the controller validators don't accept them (`admin/app/controllers/maps_controller.ts:200-260`). This plan leaves them alone; directions are ad-hoc from/to.

## Review Focus

1. **A region at a max zoom below 13 (or 15)** — search must still return cities, and the UI must say the index is partial rather than silently missing villages/POIs. → test `planIndexZooms marks maxZoom 12 archive partial and skips POIs` (Task 4).
2. **Search typed with accents, punctuation or FTS syntax** (`Zurich` vs `Zürich`, `St. Louis`, `"foo" OR`, `*`, empty) — must neither throw an FTS5 syntax error nor return nothing for the unaccented spelling. → tests `toFtsQuery escapes FTS syntax` and `searchIndexFile finds Zürich for zurich` (Task 6).
3. **Deleting or replacing a region while its index exists/builds** — the old index must go, a newer version must replace it, and a stale `.tmp` must not be served. → test `indexFileNameFor maps dated and undated files of one region to the same index` (Task 5) and the delete hook test in Task 5.
4. **Routing on a box that cannot build the chosen region** (8 GB Pi + 4 GB PBF, or low disk) — the download must be refused up front with a reason, not start a multi-hour build that OOMs. → tests in `routing_feasibility.spec.ts` (Task 10).
5. **Directions endpoints off the road network or outside the routed region** — the user must get a plain message ("No road near the start point…"), and still see straight-line distance/bearing. → test `valhallaErrorMessage maps 171 to a plain sentence` (Task 10) and the fallback rendering check in Task 14.

---

## File Structure

Shared constants / pure logic
- Create `admin/constants/map_presets.ts` — `MAP_REGION_PRESETS` + `presetInstalledFilename()` (imported by server and React).
- Modify `admin/constants/map_regions.ts` — add search-index constants.
- Create `admin/app/utils/pmtiles_directory.ts` — expand PMTiles directory entries into tile refs.
- Create `admin/app/utils/place_index_plan.ts` — which zooms to read.
- Create `admin/app/utils/place_feature.ts` — MVT feature → index row.
- Create `admin/app/utils/place_search.ts` — FTS query building, result merge, fly-to zoom.
- Create `admin/app/utils/geo.ts` — haversine, bearing, polyline6.
- Create `admin/app/utils/valhalla.ts` — request/response/error mapping.
- Create `admin/app/utils/geofabrik.ts` — index parsing, URL allow-list, suggestions.
- Create `admin/app/utils/routing_feasibility.ts` — size gate.
- Create `admin/app/utils/map_default_view.ts` — initial view from installed regions.

Server
- Create `admin/app/services/pmtiles_reader.ts` — Node file source, header, tile iteration.
- Create `admin/app/services/place_index_service.ts` — build, search, status, delete.
- Create `admin/app/jobs/build_place_index_job.ts`.
- Create `admin/commands/maps/build_search_index.ts` — `node ace maps:build-search-index`.
- Create `admin/app/services/routing_service.ts`.
- Create `admin/app/controllers/map_search_controller.ts`, `admin/app/controllers/routing_controller.ts`.
- Modify `admin/app/services/map_service.ts`, `admin/app/jobs/run_extract_pmtiles_job.ts`, `admin/app/jobs/run_download_job.ts`, `admin/commands/queue/work.ts`, `admin/start/routes.ts`, `admin/types/maps.ts`, `admin/types/kv_store.ts`, `admin/constants/service_names.ts`, `admin/database/seeders/service_seeder.ts`, `admin/app/controllers/maps_controller.ts`.

Frontend
- Create `admin/inertia/components/maps/PlaceSearchBox.tsx`, `DirectionsPanel.tsx`, `RouteLayer.tsx`.
- Create `admin/inertia/components/RegionPresetsSection.tsx`, `RoutingSettingsSection.tsx`, `RoutingRegionModal.tsx`.
- Modify `admin/inertia/components/CountryPickerModal.tsx`, `admin/inertia/components/maps/MapComponent.tsx`, `admin/inertia/pages/maps.tsx`, `admin/inertia/pages/settings/maps.tsx`, `admin/inertia/lib/api.ts`.

Docs
- Modify `admin/docs/getting-started.md`, `admin/docs/faq.md`, `admin/docs/supply-depot-apps.md`, `admin/docs/api-reference.md`, `README.md`.

---

### Task 1: Curated non-US region presets (data + helper)

**Files:**
- Create: `admin/constants/map_presets.ts`
- Test: `admin/tests/unit/map_presets.spec.ts`

**Interfaces:**
- Produces:
  - `type MapRegionPreset = { id: string; name: string; description: string; countries: string[]; maxzoom: number }`
  - `const MAP_REGION_PRESETS: readonly MapRegionPreset[]`
  - `presetInstalledFilename(presetId: string, filenames: string[]): string | null` — newest (lexicographically greatest) filename matching `^${presetId}_[\w-]+_z\d+\.pmtiles$`.
  - `presetsAsGroups(presets: readonly MapRegionPreset[]): CountryGroup[]` — countries sorted, same shape as `CountriesService.listGroups()`.

Preset list (planner's call; ids are filename slugs, so never rename one after release):

| id | name | countries | maxzoom |
|---|---|---|---|
| `uk-ireland` | United Kingdom & Ireland | GB, IE | 15 |
| `dach` | Germany, Austria & Switzerland | DE, AT, CH, LI | 15 |
| `benelux` | Benelux | BE, NL, LU | 15 |
| `france` | France & Monaco | FR, MC | 14 |
| `iberia` | Spain & Portugal | ES, PT, AD | 14 |
| `italy` | Italy & Malta | IT, SM, VA, MT | 14 |
| `nordics` | Nordic countries | DK, NO, SE, FI, IS | 13 |
| `canada` | Canada | CA | 13 |
| `mexico-central-america` | Mexico & Central America | MX, GT, BZ, SV, HN, NI, CR, PA | 13 |
| `australia-nz` | Australia & New Zealand | AU, NZ | 13 |
| `japan` | Japan | JP | 14 |
| `philippines` | Philippines | PH | 14 |
| `southern-africa` | South Africa, Lesotho & Eswatini | ZA, LS, SZ | 13 |
| `east-africa` | Kenya, Tanzania, Uganda & Rwanda | KE, TZ, UG, RW | 13 |
| `brazil` | Brazil | BR | 12 |
| `india` | India | IN | 12 |

Descriptions: one sentence naming what is covered, e.g. "Street-level maps of Germany, Austria, Switzerland and Liechtenstein."

- [ ] **Step 1: Write the failing tests**

```ts
test('every preset id is a filename-safe slug and unique', () => {
  const ids = MAP_REGION_PRESETS.map((p) => p.id)
  assert.equal(new Set(ids).size, ids.length)
  for (const id of ids) assert.match(id, /^[a-z0-9-]+$/)
})
test('no preset id collides with a continent group id', () => {
  for (const id of ['north-america','south-america','europe','africa','asia','oceania'])
    assert.ok(!MAP_REGION_PRESETS.some((p) => p.id === id))
})
test('every preset maxzoom is within EXTRACT_MIN_ZOOM..EXTRACT_MAX_ZOOM', ...)
test('every preset country code exists in the Natural Earth file', () => {
  // read admin/resources/geodata/ne_50m_admin_0_countries.geojson; a code counts if
  // ISO_A2 or ISO_A2_EH equals it (same rule as countries_service.ts resolveIso2)
})
test('no preset is US-only', () => assert.ok(MAP_REGION_PRESETS.every((p) => !p.countries.includes('US'))))
test('presetInstalledFilename picks the newest matching build', () => {
  assert.equal(
    presetInstalledFilename('dach', ['dach_20251101_z15.pmtiles', 'dach_20260301_z15.pmtiles', 'dachshund.pmtiles', 'de_20260301_z15.pmtiles']),
    'dach_20260301_z15.pmtiles')
  assert.equal(presetInstalledFilename('dach', ['de_20260301_z15.pmtiles']), null)
})
test('presetsAsGroups sorts country codes', () => {
  assert.deepEqual(presetsAsGroups([{ id: 'x', name: 'X', description: '', countries: ['IE', 'GB'], maxzoom: 15 }])[0].countries, ['GB', 'IE'])
})
```

- [ ] **Step 2: Run to verify failure** — `node --import ts-node-maintained/register/esm --test tests/unit/map_presets.spec.ts` → FAIL (module not found).
- [ ] **Step 3: Implement `admin/constants/map_presets.ts`** with the table above and the two helpers. Import `CountryGroup` as a type from `../types/maps.js`.
- [ ] **Step 4: Run to verify pass** — same command → PASS.
- [ ] **Step 5: Commit** — `git add admin/constants/map_presets.ts admin/tests/unit/map_presets.spec.ts && git commit -m "feat(maps): curated non-US region presets"`

---

### Task 2: Presets wired into extract naming and Settings UI

**Files:**
- Modify: `admin/app/services/map_service.ts:404-416` (extractRegion group match), `admin/app/services/map_service.ts:614-626` (move `findExactGroupMatch`)
- Create: `admin/app/utils/region_group_match.ts`
- Modify: `admin/inertia/components/CountryPickerModal.tsx` (add initial selection props)
- Create: `admin/inertia/components/RegionPresetsSection.tsx`
- Modify: `admin/inertia/pages/settings/maps.tsx` (render section above "Download by country or region")
- Test: `admin/tests/unit/region_group_match.spec.ts`

**Interfaces:**
- Consumes: `MAP_REGION_PRESETS`, `presetsAsGroups`, `presetInstalledFilename` (Task 1).
- Produces:
  - `findExactGroupMatch(countries: string[], groups: CountryGroup[]): CountryGroup | null` in `admin/app/utils/region_group_match.ts` (moved verbatim from map_service.ts; `countries` is already sorted by `resolveCodes`).
  - `CountryPickerModal` new optional props: `initialCountries?: string[]`, `initialMaxzoom?: number`, `label?: string` (passed as `label` to `api.extractMapRegion`).

- [ ] **Step 1: Write the failing tests**

```ts
test('matches a preset when the selection equals its countries', () => {
  const groups = [...continentGroupsFixture, ...presetsAsGroups(MAP_REGION_PRESETS)]
  assert.equal(findExactGroupMatch(['AT', 'CH', 'DE', 'LI'], groups)?.id, 'dach')
})
test('no match for a subset of a preset', () => {
  assert.equal(findExactGroupMatch(['AT', 'DE'], presetsAsGroups(MAP_REGION_PRESETS)), null)
})
test('continent groups still win when listed first', ...) // fixture group {id:'europe', countries:[...]} equal to selection
```

- [ ] **Step 2: Run** `tests/unit/region_group_match.spec.ts` → FAIL.
- [ ] **Step 3: Implement** the util; in `extractRegion` pass `[...groups, ...presetsAsGroups(MAP_REGION_PRESETS)]` to `findExactGroupMatch` so a preset extract is saved as `dach_<date>_z15.pmtiles` titled with the preset name. Delete the module-local copy at the bottom of map_service.ts.
- [ ] **Step 4: Run** → PASS; `npm run typecheck` → no errors.
- [ ] **Step 5: UI.** `RegionPresetsSection` renders a `StyledSectionHeader` "Region presets (outside the US)" and a grid of cards (name, description, `Max zoom {n}`, country count). A card shows an "Installed" badge when `presetInstalledFilename(preset.id, regionFiles.map(f => f.name))` is non-null. Clicking "Choose" opens `CountryPickerModal` (same `openModal` pattern as `openCountryPickerModal` at `settings/maps.tsx:254-268`) with `initialCountries`, `initialMaxzoom`, `label = preset.name`; the modal seeds `selected`/`maxzoom` from them on mount so the existing debounced preflight shows the size estimate before the user confirms.
- [ ] **Step 6: Manual check.** `npm run dev`, open `/settings/maps`, click "Choose" on "Benelux": modal opens with BE, NL, LU ticked and max zoom 15, an estimate appears (needs internet). Cancel leaves nothing queued.
- [ ] **Step 7: Commit** — `git commit -m "feat(maps): one-click region presets on Map settings"`

---

### Task 3: PMTiles reader for Node + directory expansion

**Files:**
- Modify: `admin/package.json` — add `"@mapbox/vector-tile": "^3.0.0"`, `"pbf": "^5.2.1"` (dependencies); `"vt-pbf": "^3.1.3"`, `"geojson-vt": "^4.0.2"` (devDependencies). Run `npm install` in `admin/`.
- Create: `admin/app/utils/pmtiles_directory.ts`
- Create: `admin/app/services/pmtiles_reader.ts`
- Test: `admin/tests/unit/pmtiles_directory.spec.ts`

**Interfaces:**
- Produces:
  - `type TileRef = { tileId: number; offset: number; length: number }` (offset relative to `header.tileDataOffset`)
  - `type LeafRef = { offset: number; length: number }` (relative to `header.leafDirectoryOffset`)
  - `expandDirectory(entries: { tileId: number; offset: number; length: number; runLength: number }[]): { tiles: TileRef[]; leaves: LeafRef[] }` — `runLength === 0` → leaf; else emit `runLength` refs with consecutive tileIds sharing offset/length.
  - `class NodeFileSource implements Source` (`getKey()`, `getBytes(offset, length)` via `fs/promises` `FileHandle.read`; `close()`).
  - `openArchive(path: string): Promise<{ pm: PMTiles; header: Header; source: NodeFileSource }>` — `new PMTiles(source, new SharedPromiseCache(), gunzipDecompress)` where `gunzipDecompress` uses `zlib.gunzipSync` for `Compression.Gzip`, passthrough for `None`, throws otherwise.
  - `listTiles(archive, zooms: Set<number>): Promise<{ z: number; x: number; y: number; ref: TileRef }[]>` — walks root then leaf directories via `pm.cache.getDirectory(source, offset, length, header)`, converts with `tileIdToZxy`, keeps only wanted zooms. Leaf directories are only fetched if their tileId span can contain a wanted zoom (skip by comparing to `zxyToTileId(z,0,0)` bounds) so a z5 pass over a z15 archive stays cheap.
  - `countTilesByZoom(archive): Promise<Map<number, number>>`.
  - `readTile(archive, ref: TileRef): Promise<Uint8Array>` — reads `header.tileDataOffset + ref.offset`, decompresses per `header.tileCompression`.

- [ ] **Step 1: Write failing tests** for the pure util:

```ts
test('a run-length entry expands to consecutive tile ids sharing one blob', () => {
  assert.deepEqual(expandDirectory([{ tileId: 10, offset: 0, length: 50, runLength: 3 }]).tiles,
    [{ tileId: 10, offset: 0, length: 50 }, { tileId: 11, offset: 0, length: 50 }, { tileId: 12, offset: 0, length: 50 }])
})
test('runLength 0 is a leaf directory pointer, not a tile', () => {
  const r = expandDirectory([{ tileId: 0, offset: 100, length: 20, runLength: 0 }])
  assert.deepEqual(r.leaves, [{ offset: 100, length: 20 }]); assert.equal(r.tiles.length, 0)
})
```

- [ ] **Step 2: Run** `tests/unit/pmtiles_directory.spec.ts` → FAIL.
- [ ] **Step 3: Implement** `expandDirectory`, then `pmtiles_reader.ts` per the interface.
- [ ] **Step 4: Run** → PASS; `npm run typecheck` → clean.
- [ ] **Step 5: Smoke check** against any real archive (e.g. a curated state file in `admin/storage/maps/pmtiles/` in dev, or `world.pmtiles`): `node --import ts-node-maintained/register/esm -e "import('./app/services/pmtiles_reader.ts').then(async m => { const a = await m.openArchive(process.argv[1]); console.log(a.header.maxZoom, Object.fromEntries(await m.countTilesByZoom(a))) })" <path>` prints the max zoom and a per-zoom count map.
- [ ] **Step 6: Commit** — `git commit -m "feat(maps): read PMTiles archives from disk on the server"`

---

### Task 4: Index planning and feature-to-row logic

**Files:**
- Modify: `admin/constants/map_regions.ts` — add `SEARCH_INDEX_TILE_BUDGET = 1_500_000`, `SEARCH_INDEX_LOW_ZOOMS = [5, 8, 10]`, `SEARCH_INDEX_MAX_DETAIL_ZOOM = 15`, `SEARCH_INDEX_COMPLETE_PLACES_ZOOM = 13`, `SEARCH_INDEX_MIN_POI_ZOOM = 12`.
- Create: `admin/app/utils/place_index_plan.ts`, `admin/app/utils/place_feature.ts`
- Test: `admin/tests/unit/place_index_plan.spec.ts`, `admin/tests/unit/place_feature.spec.ts`

**Interfaces:**
- Produces:
  - `type IndexPlan = { lowZooms: number[]; detailZoom: number; poiZoom: number | null; partial: boolean; reason: string | null }`
  - `planIndexZooms(header: { minZoom: number; maxZoom: number }, countAt: (z: number) => number, budget?: number): IndexPlan` — algorithm:
    ```
    detail = min(maxZoom, 15)
    while detail > 13 and countAt(detail) > budget: detail -= 1
    poiZoom = (detail >= 12 and countAt(detail) <= budget) ? detail : null
    lowZooms = [5, 8, 10] filtered to minZoom <= z <= maxZoom and z < detail
    partial = detail < 13 or poiZoom == null or poiZoom < 15
    reason = 'max_zoom_low' if maxZoom < 13; 'too_large' if any step-down/POI drop happened; else null
    ```
  - `type PlaceRow = { key: string; name: string; altNames: string; layer: 'places' | 'pois'; kind: string; kindDetail: string | null; lon: number; lat: number; importance: number }`
  - `toPlaceRow(layer: 'places' | 'pois', id: number | undefined, props: Record<string, unknown>, lon: number, lat: number): PlaceRow | null` — null when `name` is missing/blank. `altNames` = distinct non-empty of `name:en`, `name2`, `name3` other than `name`, joined by a space. `key` = `${layer}:${id}` when id > 0, else `${layer}:${kind}:${name}:${lon.toFixed(3)}:${lat.toFixed(3)}`. `importance`: country 100, region 90, locality `min(89, 50 + 3 * population_rank)`, macrohood 45, neighbourhood 40, any POI 30.
  - `isInsideTile(px: number, py: number, extent: number): boolean` — `0 <= p < extent` (drops buffer-zone duplicates).

- [ ] **Step 1: Write failing tests**

```ts
test('planIndexZooms reads z15 with POIs for a small z15 archive', () =>
  assert.deepEqual(planIndexZooms({ minZoom: 0, maxZoom: 15 }, () => 1000),
    { lowZooms: [5, 8, 10], detailZoom: 15, poiZoom: 15, partial: false, reason: null }))
test('planIndexZooms steps down when z15 is over budget', () => {
  const counts: Record<number, number> = { 15: 4_000_000, 14: 1_000_000 }
  const p = planIndexZooms({ minZoom: 0, maxZoom: 15 }, (z) => counts[z] ?? 10)
  assert.equal(p.detailZoom, 14); assert.equal(p.poiZoom, 14); assert.equal(p.partial, true); assert.equal(p.reason, 'too_large')
})
test('planIndexZooms keeps z13 places but drops POIs when even z13 is over budget', () => {
  const p = planIndexZooms({ minZoom: 0, maxZoom: 15 }, () => 9_000_000)
  assert.equal(p.detailZoom, 13); assert.equal(p.poiZoom, null)
})
test('planIndexZooms marks maxZoom 12 archive partial and skips POIs', () => {
  const p = planIndexZooms({ minZoom: 0, maxZoom: 12 }, () => 10)
  assert.deepEqual([p.detailZoom, p.poiZoom, p.partial, p.reason], [12, 12, true, 'max_zoom_low'])
})
test('world basemap (z0-5) reads only z5 places', () => {
  const p = planIndexZooms({ minZoom: 0, maxZoom: 5 }, () => 10)
  assert.deepEqual([p.lowZooms, p.detailZoom, p.poiZoom], [[], 5, null])
})
test('toPlaceRow drops unnamed features', () => assert.equal(toPlaceRow('pois', 1, { kind: 'bench' }, 0, 0), null))
test('toPlaceRow collects alternate names without duplicating name', () =>
  assert.equal(toPlaceRow('places', 7, { name: 'München', 'name:en': 'Munich', name2: 'München', kind: 'locality' }, 11.5, 48.1)!.altNames, 'Munich'))
test('toPlaceRow ranks a big city above a hamlet', ...) // population_rank 13 vs 2
test('toPlaceRow falls back to a coordinate key without id', ...)
test('isInsideTile rejects buffer coordinates', () => {
  assert.equal(isInsideTile(-1, 10, 4096), false); assert.equal(isInsideTile(4096, 10, 4096), false); assert.equal(isInsideTile(0, 4095, 4096), true)
})
```

- [ ] **Step 2: Run** both specs → FAIL.
- [ ] **Step 3: Implement** both utils.
- [ ] **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): plan which zooms feed the place index"`

---

### Task 5: Build per-region search index (service, job, ace command, lifecycle hooks)

**Files:**
- Create: `admin/app/services/place_index_service.ts`
- Create: `admin/app/jobs/build_place_index_job.ts`
- Create: `admin/commands/maps/build_search_index.ts`
- Modify: `admin/commands/queue/work.ts:192-247` (register handler, queue, concurrency 1)
- Modify: `admin/app/jobs/run_extract_pmtiles_job.ts` (after `onComplete`), `admin/app/services/map_service.ts` (`downloadRemoteSuccessCallback`, `delete`, `_setupWorldBasemap` success)
- Test: `admin/tests/unit/place_index_service.spec.ts`

**Interfaces:**
- Consumes: `openArchive`, `listTiles`, `countTilesByZoom`, `readTile` (Task 3); `planIndexZooms`, `toPlaceRow`, `isInsideTile` (Task 4); `CollectionManifestService.parseMapFilename`.
- Produces:
  - `indexFileNameFor(pmtilesFilename: string): string` — `${regionName}.sqlite`, where `regionName` is `parseMapFilename(f)?.resource_id ?? f.replace(/\.pmtiles$/, '')` (same rule as `generateSourcesArray`, map_service.ts:560-575); `world.pmtiles` → `world.sqlite`.
  - `SEARCH_INDEX_DIR = join(process.cwd(), 'storage/maps/search')`
  - `writePlaceIndex(dbPath: string, rows: Iterable<PlaceRow>, meta: PlaceIndexMeta): void` — creates schema, inserts in transactions of 5 000 rows.
  - Schema: `CREATE VIRTUAL TABLE places USING fts5(name, alt_names, layer UNINDEXED, kind UNINDEXED, kind_detail UNINDEXED, lon UNINDEXED, lat UNINDEXED, importance UNINDEXED, tokenize='unicode61 remove_diacritics 2')` and `CREATE TABLE meta(key TEXT PRIMARY KEY, value TEXT)`.
  - `type PlaceIndexMeta = { source: string; builtAt: string; plan: IndexPlan; placeCount: number; poiCount: number }`
  - `class PlaceIndexService { build(pmtilesPath: string, onProgress?: (done: number, total: number) => void): Promise<PlaceIndexMeta>; deleteFor(pmtilesFilename: string): Promise<void>; readMeta(dbPath: string): PlaceIndexMeta | null }`
  - `BuildPlaceIndexJob` — `queue = 'map-search-index'`, `key = 'build-place-index'`, `static dispatch({ pmtilesPath }: { pmtilesPath: string })`, jobId `place-index-${indexFileNameFor(basename(pmtilesPath))}`, `attempts: 1`, `removeOnComplete: true`, `removeOnFail: 20`; progress `{ percent }`.
  - Ace: `node ace maps:build-search-index [filename] [--all]` — runs the build in-process and prints counts, plan and elapsed seconds.

Build algorithm (in `build`): open archive → `countTilesByZoom` → `planIndexZooms` → `lowKeys = new Set<string>()`; pass 1 over `lowZooms` reads `places` only, keeps rows with `isInsideTile`, adds keys to `lowKeys`; pass 2 over `detailZoom` reads `places` (+ `pois` if `poiZoom === detailZoom`), skips rows whose key is in `lowKeys`. Decode with `new VectorTile(new Pbf(bytes))`; lon/lat from `feature.toGeoJSON(x, y, z).geometry.coordinates`; tile-local coords from `feature.loadGeometry()[0][0]`. Write to `<name>.sqlite.tmp`, then `rename` over `<name>.sqlite`. Always delete the `.tmp` in `finally`. Report progress every 1 000 tiles.

- [ ] **Step 1: Write failing tests** (no Docker/DB; temp dir via `mkdtemp`):

```ts
test('indexFileNameFor maps dated and undated files of one region to the same index', () => {
  assert.equal(indexFileNameFor('washington_2025-12.pmtiles'), indexFileNameFor('washington.pmtiles'))
  assert.equal(indexFileNameFor('world.pmtiles'), 'world.sqlite')
})
test('writePlaceIndex then readMeta round-trips the plan', ...)
test('extractRowsFromTile keeps in-tile named points and drops buffer duplicates', () => {
  // fixture: geojson-vt over 3 points (one named locality inside, one unnamed poi, one named
  // locality just outside the tile), serialised with vt-pbf fromGeojsonVt({ places, pois })
  // expect exactly one row, name 'Testville', layer 'places'
})
```
  `extractRowsFromTile(bytes: Uint8Array, z: number, x: number, y: number, layers: ('places' | 'pois')[]): PlaceRow[]` is exported from `place_index_service.ts` for this test.
- [ ] **Step 2: Run** `tests/unit/place_index_service.spec.ts` → FAIL.
- [ ] **Step 3: Implement** service, job, ace command; register the job in `work.ts` (`handlers.set`, `queues.set`, concurrency map entry `[BuildPlaceIndexJob.queue]: 1`).
- [ ] **Step 4: Hooks.** After a successful extract (`RunExtractPmtilesJob.handle`, after `onComplete`) and in `downloadRemoteSuccessCallback` for each file that exists, dispatch `BuildPlaceIndexJob` (wrap in try/catch + `logger.warn`; a failed dispatch must not fail the download). In `MapService.delete`, call `placeIndexService.deleteFor(fileName)` only when no other `.pmtiles` with the same region name remains. After the world basemap extract succeeds, dispatch for `world.pmtiles`.
- [ ] **Step 5: Run** the spec → PASS; `npm run typecheck` → clean.
- [ ] **Step 6: Measure on a real archive** (dev box, then a Pi 5 if available): `node ace maps:build-search-index <file>.pmtiles`. Expected: prints `places=<n> pois=<n> detailZoom=<z> partial=<bool> seconds=<s>`, and `sqlite3 storage/maps/search/<region>.sqlite "select count(*) from places"` matches. Record tiles/second for both machines in the PR description; if the Pi rate × `SEARCH_INDEX_TILE_BUDGET` exceeds ~1 hour, lower the budget constant and re-run Task 4 tests.
- [ ] **Step 7: Commit** — `git commit -m "feat(maps): build an offline place-name index per installed region"`

---

### Task 6: Search query, result merge, API

**Files:**
- Create: `admin/app/utils/place_search.ts`
- Modify: `admin/app/services/place_index_service.ts` (add search/status)
- Create: `admin/app/controllers/map_search_controller.ts`
- Modify: `admin/start/routes.ts` (inside the `/api/maps` group, before `router.delete('/:filename')`)
- Test: `admin/tests/unit/place_search.spec.ts`, extend `admin/tests/unit/place_index_service.spec.ts`

**Interfaces:**
- Consumes: `writePlaceIndex`, `SEARCH_INDEX_DIR`, `BuildPlaceIndexJob` (Task 5).
- Creates `admin/app/utils/geo.ts` with only `type LngLat = { lng: number; lat: number }` and `haversineMeters(a: LngLat, b: LngLat): number` (R = 6 371 008.8 m); Task 9 extends that file.
- Produces:
  - `toFtsQuery(raw: string): string | null` — split on `/[^\p{L}\p{N}]+/u`, drop empties, max 8 tokens, each emitted as `"token"*` (double quotes inside a token doubled), joined by a space; null when no tokens.
  - `type PlaceSearchResult = { name: string; altNames: string; layer: 'places' | 'pois'; kind: string; kindDetail: string | null; lon: number; lat: number; importance: number; region: string }`
  - `mergeSearchResults(lists: PlaceSearchResult[][], query: string, near: LngLat | null, limit: number): PlaceSearchResult[]` — order: exact normalized name match, then name-prefix match, then importance desc, then distance to `near` asc; drop a result whose normalized name + kind equals an earlier one within 2 000 m (overlapping regions). Normalize = NFD, strip `\p{M}`, lowercase.
  - `zoomForResult(r: Pick<PlaceSearchResult, 'layer' | 'kind' | 'kindDetail'>): number` — country 5, region 7, locality city 11 / town 13 / other 14, macrohood/neighbourhood 15, POI 16.
  - `searchIndexFile(dbPath: string, ftsQuery: string, limit: number): PlaceSearchResult[]` — readonly `better-sqlite3` handle cached per path+mtime; `SELECT … FROM places WHERE places MATCH ? ORDER BY bm25(places, 10.0, 2.0) LIMIT ?`.
  - `PlaceIndexService.search(q: string, near: LngLat | null, limit: number): Promise<PlaceSearchResult[]>` — over every `*.sqlite` in `SEARCH_INDEX_DIR` (not `.tmp`), 50 per file, then merge.
  - `PlaceIndexService.status(): Promise<PlaceIndexStatus[]>` with `type PlaceIndexStatus = { region: string; pmtiles: string; state: 'ready' | 'building' | 'queued' | 'failed' | 'missing'; meta: PlaceIndexMeta | null; error: string | null }` — one row per installed region (`MapService.listRegions()` + world), job state looked up by jobId.
  - Routes: `GET /api/maps/search?q=&near=lat,lng&limit=` → `{ results: PlaceSearchResult[] }` (q trimmed 1–100 chars; limit 1–50, default 20; bad `near` ignored); `GET /api/maps/search/status` → `{ regions: PlaceIndexStatus[] }`; `POST /api/maps/search/rebuild` body `{ filename?: string }` → `{ queued: string[] }` (no filename = all regions without a ready index; filename validated with `filenameParamValidator` rules and must exist).

- [ ] **Step 1: Write failing tests**

```ts
test('toFtsQuery escapes FTS syntax', () => {
  assert.equal(toFtsQuery('St. Louis'), '"St"* "Louis"*')
  assert.equal(toFtsQuery('"foo" OR *'), '"foo"* "OR"*')
  assert.equal(toFtsQuery('  ...  '), null)
})
test('mergeSearchResults puts an exact match above a more important prefix match', ...)  // 'Paris' (locality, 70) vs 'Parisville' (city, 89) for query 'paris'
test('mergeSearchResults dedupes the same place from overlapping regions', ...)  // two 'Bend' localities 300 m apart → one
test('mergeSearchResults keeps same-name places far apart', ...)  // 'Springfield' IL and MO → both
test('mergeSearchResults breaks ties by distance to near', ...)
test('zoomForResult', () => { assert.equal(zoomForResult({ layer: 'places', kind: 'country', kindDetail: null }), 5); assert.equal(zoomForResult({ layer: 'pois', kind: 'hospital', kindDetail: null }), 16) })
// place_index_service.spec.ts
test('searchIndexFile finds Zürich for zurich', ...)  // writePlaceIndex with one row, then searchIndexFile(db, toFtsQuery('zurich')!, 10)
test('searchIndexFile prefix-matches as you type', ...)  // 'Spring' finds 'Springfield'
test('searchIndexFile matches alternate names', ...)  // 'Munich' finds 'München'
```
- [ ] **Step 2: Run** both specs → FAIL.
- [ ] **Step 3: Implement** utils, service methods, controller, routes (use `documented(...)` with `tags: ['maps']` like neighbours).
- [ ] **Step 4: Run** → PASS; `npm run typecheck` → clean.
- [ ] **Step 5: Manual check** — with an index from Task 5: `curl 'http://localhost:3333/api/maps/search?q=<town>'` returns that town first with lon/lat; `curl …/search/status` lists every region with a state.
- [ ] **Step 6: Commit** — `git commit -m "feat(maps): offline place search API"`

---

### Task 7: Search box on the map + index status in Settings

**Files:**
- Create: `admin/inertia/components/maps/PlaceSearchBox.tsx`
- Modify: `admin/inertia/pages/maps.tsx` (navbar; `MapCommand` gets `zoom?: number`), `admin/inertia/components/maps/MapComponent.tsx:25-30, 217-231` (same type; `'fly'` uses `mapCommand.zoom ?? currentZoom`)
- Modify: `admin/inertia/lib/api.ts` (`searchPlaces(q, near?, signal?)`, `getSearchIndexStatus()`, `rebuildSearchIndex(filename?)`)
- Modify: `admin/inertia/pages/settings/maps.tsx` (a "Search index" column/badge per region + "Build search index" button)

**Interfaces:**
- Consumes: routes and types from Task 6; `zoomForResult`.
- Produces: `PlaceSearchBox` props `{ onSelect(r: PlaceSearchResult): void; getNear(): { lat: number; lng: number } | null }`.

Behaviour (copy is fixed):
- Input placeholder `Search places`. Debounce 250 ms, abort the previous request, min 2 characters. Dropdown shows up to 10 results: name (bold), `kind`/`kindDetail`, region. Arrow keys + Enter select; Esc closes.
- Selecting sends `{ action: 'fly', lat, lng, zoom: zoomForResult(r) }`; the existing target indicator marks the spot. The existing `lat,lng` input keeps working: if the text parses as coordinates, Enter flies there instead of searching.
- Empty states: no indexes at all → `No search index yet. Build one in Map Settings.`; indexes building → `Search index is still building…`; no hits → `No matches in your downloaded maps.`; any index `partial` → footer `Some regions were downloaded at low detail; small places may be missing.`
- `getNear` returns the current map centre (lift a `mapRef` getter or keep last `onMoveEnd` view in `maps.tsx`).
- Settings: each region row shows Ready / Building n% / Queued / Failed (with error tooltip) / Not built; "Build search index" calls `rebuildSearchIndex()` and invalidates the status query; poll status every 5 s while any row is building or queued.

- [ ] **Step 1:** Implement the API client functions and `PlaceSearchBox`.
- [ ] **Step 2:** Wire into `maps.tsx` and extend `MapCommand` in both files.
- [ ] **Step 3:** Settings status column + button.
- [ ] **Step 4: Verify** — `npm run typecheck` clean; `npm run test:unit` all pass; in the browser: type a town from an installed region → it appears within ~1 s → Enter flies there at the right zoom; type `lat,lng` → still flies; disconnect the network → search still works.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): search box that flies to places offline"`

---

### Task 8: Initial map view follows installed regions

**Files:**
- Create: `admin/app/utils/map_default_view.ts`
- Modify: `admin/app/controllers/maps_controller.ts:24-37` (`index` passes `defaultView`), `admin/inertia/pages/maps.tsx`, `admin/inertia/components/maps/MapComponent.tsx:45-46,164` (use prop before `DEFAULT_MAP_VIEW`)
- Test: `admin/tests/unit/map_default_view.spec.ts`

**Interfaces:**
- Consumes: `openArchive` (Task 3) to read each region header (`centerLon`, `centerLat`, `centerZoom`, `minLon..maxLat`).
- Produces: `chooseDefaultView(regions: { name: string; mtimeMs: number; header: { centerLon: number; centerLat: number; centerZoom: number } }[]): { longitude: number; latitude: number; zoom: number } | null` — the most recently modified region's centre, zoom clamped to 4..10; null for an empty list or non-finite centre.

Rationale: `DEFAULT_MAP_VIEW` is the continental US (`MapComponent.tsx:46`), so a user who installed only "Japan" lands over Kansas. Priority stays: URL params > saved view (localStorage) > `defaultView` > `DEFAULT_MAP_VIEW`.

- [ ] **Step 1: Failing tests** — newest region wins; zoom 14 clamps to 10 and 1 to 4; empty → null; NaN centre is skipped in favour of the next region.
- [ ] **Step 2: Run** → FAIL. **Step 3: Implement** util + controller (header reads in `Promise.allSettled`, failures ignored) + props. **Step 4: Run** → PASS; typecheck clean; clear localStorage `nomad:map-view`, open `/maps` with only a non-US region → map opens over it.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): open the map over installed regions, not the US"`

---

### Task 9: Geodesy helpers (distance, bearing, polyline)

**Files:**
- Modify: `admin/app/utils/geo.ts` (created in Task 6 with `LngLat` + `haversineMeters`)
- Test: `admin/tests/unit/geo.spec.ts`

**Interfaces:**
- Produces (`type LngLat = { lng: number; lat: number }`):
  - (`haversineMeters` already exists from Task 6; add its tests here)
  - `initialBearingDegrees(a: LngLat, b: LngLat): number` in [0, 360)
  - `compassPoint(deg: number): string` — 16-point (`N`, `NNE`, … `NNW`)
  - `decodePolyline(s: string, precision = 6): [number, number][]` — returns `[lng, lat]` pairs; Valhalla uses precision 6
  - `formatDistance(m: number, units: 'metric' | 'imperial'): string` — `< 1 km` → `"850 m"`, else one decimal `"12.3 km"`; imperial `< 0.1 mi` → feet, else `"7.6 mi"`.

- [ ] **Step 1: Failing tests**

```ts
test('haversine London→Paris ≈ 343.5 km', () => assert.ok(Math.abs(haversineMeters({ lng: -0.1278, lat: 51.5074 }, { lng: 2.3522, lat: 48.8566 }) - 343_500) < 1_000))
test('bearing due east on the equator is 90', () => assert.equal(Math.round(initialBearingDegrees({ lng: 0, lat: 0 }, { lng: 1, lat: 0 })), 90))
test('bearing is never negative', ...)  // west → 270
test('compassPoint', () => { assert.equal(compassPoint(0), 'N'); assert.equal(compassPoint(47), 'NE'); assert.equal(compassPoint(359), 'N') })
test('decodePolyline decodes the reference example at precision 5', () =>
  assert.deepEqual(decodePolyline('_p~iF~ps|U_ulLnnqC_mqNvxq`@', 5), [[-120.2, 38.5], [-120.95, 40.7], [-126.453, 43.252]]))
test('decodePolyline round-trips at precision 6', ...)  // spec-local reference encoder over the same three points
test('formatDistance', () => { assert.equal(formatDistance(850, 'metric'), '850 m'); assert.equal(formatDistance(12_345, 'metric'), '12.3 km') })
```
- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat(maps): distance, bearing and polyline helpers"`

---

### Task 10: Routing decision logic (Valhalla mapping, Geofabrik index, feasibility gate)

**Files:**
- Create: `admin/app/utils/valhalla.ts`, `admin/app/utils/geofabrik.ts`, `admin/app/utils/routing_feasibility.ts`
- Test: `admin/tests/unit/valhalla.spec.ts`, `admin/tests/unit/geofabrik.spec.ts`, `admin/tests/unit/routing_feasibility.spec.ts`

**Interfaces:**
- Consumes: `decodePolyline` (Task 9).
- Produces:
  - `type RouteMode = 'auto' | 'bicycle' | 'pedestrian'`
  - `buildValhallaRouteRequest(from: LngLat, to: LngLat, mode: RouteMode, units: 'kilometers' | 'miles'): object` → `{ locations: [{ lat, lon }, { lat, lon }], costing: mode, units, directions_options: { units, language: 'en-US' } }`
  - `type RouteResult = { distance: number /* in units */; seconds: number; geometry: { type: 'LineString'; coordinates: [number, number][] }; maneuvers: { instruction: string; distance: number; seconds: number }[] }`
  - `parseValhallaRoute(json: unknown): RouteResult` — concatenates every leg's decoded `shape` and maneuvers; throws `Error('Malformed routing response')` if `trip.legs` missing.
  - `valhallaErrorMessage(status: number, body: unknown): string` — `error_code` 170/171 → `No road or path near one of the points. Move it closer to a road.`; 442 → `No route found between these points in the installed routing region.`; 154 → `These points are too far apart for this travel mode.`; anything else → `Routing failed (${error_code ?? status}).`
  - `valhallaBaseUrl(nodeEnv: string | undefined): string` — production `http://nomad_valhalla:8002`, otherwise `http://localhost:8470`.
  - `type RoutingRegion = { id: string; name: string; parent: string | null; pbfUrl: string; countries: string[]; subdivisions: string[] }`
  - `parseGeofabrikIndex(json: unknown): RoutingRegion[]` — from `index-v1-nogeom.json` `features[].properties` (`id`, `name`, `parent`, `urls.pbf`, `iso3166-1:alpha2`, `iso3166-2`); drops entries whose `pbfUrl` fails `isAllowedPbfUrl`.
  - `isAllowedPbfUrl(url: string): boolean` — `https:` + host exactly `download.geofabrik.de` + path ends `-latest.osm.pbf`.
  - `suggestRoutingRegions(regions: RoutingRegion[], countryCodes: string[], usStates: string[]): RoutingRegion[]` — exact country matches (and `US-XX` subdivision matches for curated US state packs) first, smallest-scope (deepest `parent` chain) first.
  - `type RoutingVerdict = { verdict: 'ok' | 'slow' | 'blocked'; reasons: string[] }`
  - `assessRoutingBuild({ pbfBytes, totalMemBytes, freeDiskBytes }: { pbfBytes: number; totalMemBytes: number; freeDiskBytes: number }): RoutingVerdict` — blocked if `pbfBytes * 4 > freeDiskBytes` (reason `Needs about {formatBytes(pbfBytes*4)} free disk`) or `pbfBytes > 0.5 * totalMemBytes` (reason `Too large to build on a machine with {n} GB RAM`); slow if `pbfBytes > 0.15 * totalMemBytes` (reason `Building may take several hours`); else ok. Unknown size (0) → slow with reason `Size unknown`. (Heuristic; planner's call; revisit after Task 11's measurements.)

- [ ] **Step 1: Failing tests** — include at least:

```ts
test('parseValhallaRoute decodes shape into [lng,lat] and sums legs', ...)  // fixture with one leg, shape from geo.spec, summary { length: 12.3, time: 900 }
test('valhallaErrorMessage maps 171 to a plain sentence', () =>
  assert.equal(valhallaErrorMessage(400, { error_code: 171 }), 'No road or path near one of the points. Move it closer to a road.'))
test('valhallaErrorMessage falls back to the status', () => assert.equal(valhallaErrorMessage(502, 'x'), 'Routing failed (502).'))
test('isAllowedPbfUrl rejects other hosts and http', () => {
  assert.equal(isAllowedPbfUrl('https://download.geofabrik.de/europe/monaco-latest.osm.pbf'), true)
  assert.equal(isAllowedPbfUrl('http://download.geofabrik.de/europe/monaco-latest.osm.pbf'), false)
  assert.equal(isAllowedPbfUrl('https://download.geofabrik.de.evil.com/x-latest.osm.pbf'), false)
  assert.equal(isAllowedPbfUrl('https://download.geofabrik.de/europe/monaco.poly'), false)
})
test('suggestRoutingRegions prefers the smallest region covering a country', ...)  // 'germany' over 'europe'
test('suggestRoutingRegions maps a US state pack to its Geofabrik state', ...)  // US-WA → 'us/washington'
test('8 GB box: 600 MB PBF ok, 2 GB slow, 4.5 GB blocked', () => {
  const GB = 1024 ** 3
  assert.equal(assessRoutingBuild({ pbfBytes: 0.6 * GB, totalMemBytes: 8 * GB, freeDiskBytes: 500 * GB }).verdict, 'ok')
  assert.equal(assessRoutingBuild({ pbfBytes: 2 * GB, totalMemBytes: 8 * GB, freeDiskBytes: 500 * GB }).verdict, 'slow')
  assert.equal(assessRoutingBuild({ pbfBytes: 4.5 * GB, totalMemBytes: 8 * GB, freeDiskBytes: 500 * GB }).verdict, 'blocked')
})
test('low disk blocks even a small region', ...)
```
- [ ] **Step 2: Run** the three specs → FAIL. **Step 3: Implement.** **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** — `git commit -m "feat(routing): Valhalla, Geofabrik and build-size decision logic"`

---

### Task 11: Valhalla as an optional Supply Depot app (verified spike + catalog entry)

**Files:**
- Modify: `admin/constants/service_names.ts` (`VALHALLA: 'nomad_valhalla'`)
- Modify: `admin/database/seeders/service_seeder.ts` (append entry)
- Test: extend `admin/tests/unit/service_catalog_merge.spec.ts` only if the merge needs a case; otherwise none (data-only).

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
      RestartPolicy: { Name: 'on-failure', MaximumRetryCount: 3 },
      Binds: [`${NOMAD_STORAGE_ABS_PATH}/routing:/custom_files`],
      PortBindings: { '8002/tcp': [{ HostPort: '8470' }] },
    },
    ExposedPorts: { '8002/tcp': {} },
    // Elevation and time zones download data from the internet at build time; keep them off.
    Env: ['use_tiles_ignore_pbf=True', 'force_rebuild=False', 'build_elevation=False',
          'build_admins=True', 'build_time_zones=False', 'build_transit=False',
          'serve_tiles=True', 'server_threads=2'],
  }),
  ui_location: '/maps',
  installed: false, installation_status: 'idle', is_dependency_service: false, is_custom: false,
  category: 'productivity', depends_on: null,
  metadata: JSON.stringify({ minMemoryMB: 2048, minDiskMB: 2048 }),
}
```

- [ ] **Step 1: Spike (must be done before Step 2; record results in the PR).** On a dev box with Docker:
  ```bash
  mkdir -p /tmp/vh && curl -L -o /tmp/vh/monaco-latest.osm.pbf https://download.geofabrik.de/europe/monaco-latest.osm.pbf
  docker run --rm -d --name vh -p 8470:8002 -v /tmp/vh:/custom_files \
    -e use_tiles_ignore_pbf=True -e build_elevation=False -e build_admins=True \
    -e build_time_zones=False -e build_transit=False -e serve_tiles=True ghcr.io/valhalla/valhalla-scripted:3.9.3
  docker logs -f vh   # wait for the service to start listening
  curl -s localhost:8470/status
  curl -s localhost:8470/route -d '{"locations":[{"lat":43.7384,"lon":7.4246},{"lat":43.7311,"lon":7.4197}],"costing":"pedestrian"}'
  ```
  Expected: `/status` returns JSON with `version`; `/route` returns `trip.legs[0].shape`. Then verify, and note each answer:
  1. Env var names match the image README for 3.9.3 (fix the list above if not).
  2. Behaviour with an **empty** `/custom_files` (does it exit non-zero? keep `on-failure` + 3 retries if so; `unless-stopped` if it idles).
  3. Whether deleting `valhalla_tiles.tar` and `valhalla_tiles/` (or whatever the build output is named) and restarting triggers a rebuild from the PBF present — this is the rebuild mechanism Task 12 relies on.
  4. Whether the container can write to a root-owned bind mount (if not, Task 12's `ensureRoutingDir` chmods it `0o777`).
  5. With the network disabled (`--network none` after the PBF is present), the build still completes.
  6. On a Pi 5 if available: wall time and peak RSS (`docker stats`) for one US-state PBF; feed the numbers into `assessRoutingBuild` thresholds (Task 10) if they disagree.
- [ ] **Step 2:** Add the constant and catalog entry (adjusted by Step 1).
- [ ] **Step 3: Verify** — `npm run typecheck`; `node ace db:seed` on a dev DB; Supply Depot shows "Offline Directions"; install it; the container exists with the `routing` bind.
- [ ] **Step 4: Commit** — `git commit -m "feat(routing): offer Valhalla as an optional Supply Depot app"`

---

### Task 12: RoutingService, region download/rebuild, routing API

**Files:**
- Create: `admin/app/services/routing_service.ts`
- Create: `admin/app/controllers/routing_controller.ts`
- Modify: `admin/types/kv_store.ts` (`'maps.routing.regionId': 'string'`, `'maps.routing.pbfFilename': 'string'`)
- Modify: `admin/app/jobs/run_download_job.ts:315-318` (branch for `filetype === 'routing'`)
- Modify: `admin/start/routes.ts` (`/api/maps/routing/*`, `/api/maps/route`)
- Test: `admin/tests/unit/routing_service.spec.ts` (pure parts only; inject fetch/docker doubles)

**Interfaces:**
- Consumes: Task 10 utils; `DockerService.affectContainer(name, 'restart')`, `RunDownloadJob.dispatch`, `KVStore`, `assertNotPrivateUrl`.
- Produces:
  - `ROUTING_DIR = join(process.cwd(), 'storage/routing')`; Geofabrik index cached at `storage/routing/geofabrik-index.json` (fetched from `https://download.geofabrik.de/index-v1-nogeom.json`, 30 s timeout; served from cache when offline).
  - `type RoutingStatus = { installed: boolean; running: boolean; region: RoutingRegion | null; state: 'not_installed' | 'no_region' | 'downloading' | 'building' | 'ready' | 'error'; message: string | null }` — `ready` when `GET {valhallaBaseUrl}/status` answers 200; `building` when a PBF is present but `/status` is unreachable and the container is running; `downloading` when a `RunDownloadJob` for the stored URL is active.
  - `class RoutingBlockedError extends Error { reasons: string[] }`, `class RoutingRequestError extends Error {}` (message is user-facing)
  - `class RoutingService { listRegions(): Promise<RoutingRegion[]>; suggestions(): Promise<RoutingRegion[]>; preflight(regionId: string): Promise<{ region: RoutingRegion; bytes: number; assessment: RoutingVerdict }>; selectRegion(regionId: string): Promise<{ jobId?: string }>; onPbfDownloaded(filepath: string): Promise<void>; status(): Promise<RoutingStatus>; route(from: LngLat, to: LngLat, mode: RouteMode, units: 'kilometers' | 'miles'): Promise<RouteResult> }`
  - `selectRegion`: re-runs `preflight` and throws `RoutingBlockedError(reasons)` on `blocked`; dispatches `RunDownloadJob` with `filetype: 'routing'`, `filepath: ROUTING_DIR/<id with / → _>-latest.osm.pbf`, `allowedMimeTypes: ['application/octet-stream']`; stores regionId in KVStore.
  - `onPbfDownloaded`: deletes every other `*.osm.pbf` and the Valhalla build output found in Task 11 Step 1, stores `pbfFilename`, restarts `nomad_valhalla` if installed.
  - `route`: POSTs `buildValhallaRouteRequest` to `{valhallaBaseUrl}/route` (60 s timeout); non-2xx → `RoutingRequestError(valhallaErrorMessage(...))`.
  - Routes: `GET /api/maps/routing/status`, `GET /api/maps/routing/regions` → `{ regions, suggestions }`, `POST /api/maps/routing/preflight {regionId}`, `POST /api/maps/routing/region {regionId}` (409 + `{ message, reasons }` on blocked), `POST /api/maps/route { from:{lat,lng}, to:{lat,lng}, mode, units }` → `RouteResult`; 503 `{ message: 'Offline directions are not installed or not ready yet.' }` when status ≠ ready; 422 with the friendly message on `RoutingRequestError`.
  - `preflight` size: HEAD the PBF URL `content-length`; `totalMemBytes = os.totalmem()`; `freeDiskBytes` from `fs.statfs(ROUTING_DIR)` (`bavail * bsize`).

- [ ] **Step 1: Failing tests** (`routing_service.spec.ts`, using constructor-injected doubles for fetch, docker and the filesystem dir):
  - `selectRegion refuses a blocked region and dispatches nothing`
  - `selectRegion rejects a region id not in the index`
  - `onPbfDownloaded removes the previous PBF and build output, keeps the new PBF, restarts the container`
  - `route maps a Valhalla 400/171 to RoutingRequestError with the plain message`
  - `status is no_region when installed but no PBF is stored`
- [ ] **Step 2: Run** → FAIL. **Step 3: Implement** service, controller, routes, KV keys, download-job branch (`else if (filetype === 'routing') await new RoutingService().onPbfDownloaded(filepath)`). **Step 4: Run** → PASS; typecheck clean.
- [ ] **Step 5: Manual check** — with Valhalla installed: `POST /api/maps/routing/region {"regionId":"monaco"}` → download appears in Active Downloads → after it finishes `GET …/routing/status` goes `building` → `ready`; `POST /api/maps/route` with two Monaco points returns a LineString. Pull the network cable and repeat the route request → still works.
- [ ] **Step 6: Commit** — `git commit -m "feat(routing): download a routing region and proxy directions"`

---

### Task 13: Routing section in Map Settings

**Files:**
- Create: `admin/inertia/components/RoutingSettingsSection.tsx`, `admin/inertia/components/RoutingRegionModal.tsx`
- Modify: `admin/inertia/pages/settings/maps.tsx`, `admin/inertia/lib/api.ts` (`getRoutingStatus`, `listRoutingRegions`, `routingPreflight`, `selectRoutingRegion`, `getRoute`)

**Interfaces:**
- Consumes: Task 12 routes and types.

Behaviour (copy fixed):
- Header "Offline directions (optional)". By state: `not_installed` → text `Install "Offline Directions" from the Supply Depot to get turn-by-turn directions without internet. It needs a separate road-network download per region.` + button linking to the Supply Depot app; `no_region` → button `Choose routing region`; `downloading` → defer to existing `ActiveDownloads`; `building` → `Building the road network for {region}. This can take from minutes to several hours on small computers.`; `ready` → `Directions ready for {region}` + `Change region`; `error` → message.
- `RoutingRegionModal`: suggestions (from installed map regions) on top, then a search field over all regions; selecting one runs `routingPreflight` and shows size + verdict: ok → green; slow → amber with reasons; blocked → red with reasons and the confirm button disabled. Note under the list: `One routing region at a time. Choosing another replaces it.`

- [ ] **Step 1:** API client. **Step 2:** Components. **Step 3: Verify** — typecheck clean; in the browser walk each state (use the Monaco region); a blocked verdict disables confirm (fake it by temporarily pointing at a large region such as `europe`).
- [ ] **Step 4: Commit** — `git commit -m "feat(routing): choose and monitor the routing region in Map settings"`

---

### Task 14: Directions panel on the map (with straight-line fallback)

**Files:**
- Create: `admin/inertia/components/maps/DirectionsPanel.tsx`, `admin/inertia/components/maps/RouteLayer.tsx`
- Modify: `admin/inertia/components/maps/MapComponent.tsx` (new props `pickMode`, `onPick`, `route`, `endpoints`; `handleMapClick` calls `onPick` and returns early when `pickMode` is set), `admin/inertia/pages/maps.tsx` (navbar toggle button `IconRoute`, title `Directions`), `admin/inertia/components/maps/PlaceSearchBox.tsx` (result row action `Directions to here`)

**Interfaces:**
- Consumes: `haversineMeters`, `initialBearingDegrees`, `compassPoint`, `formatDistance` (Task 9); `api.getRoute`, `api.getRoutingStatus` (Task 13); saved markers via `useMapMarkers`.
- Produces: `RouteLayer` props `{ route: RouteResult | null; endpoints: { from?: LngLat; to?: LngLat } }` — a `<Source type="geojson">` with a line `<Layer>` (desert-orange, width 5) plus a dashed straight line between endpoints when `route` is null.

Behaviour (copy fixed):
- Two slots "From" and "To"; each can be set by `Pick on map` (next map click), a saved-marker dropdown, or `Directions to here` (sets To) from a search result. Swap button. Mode select: Drive / Bike / Walk (`auto`/`bicycle`/`pedestrian`). Units follow the existing scale-unit toggle (`metric`→kilometers, else miles).
- Always show, as soon as both points exist: `Straight line: {formatDistance} · bearing {deg}° {compassPoint}`.
- When routing status is `ready`: call `getRoute`, draw the line, show total distance/time and the maneuver list (instruction, distance). On 422 show the server message under the straight-line row; on 503 show `Offline directions are not set up. Map Settings → Offline directions.`
- When not ready: only the straight-line row + that hint; no request is sent.

- [ ] **Step 1:** `RouteLayer` + MapComponent props. **Step 2:** `DirectionsPanel` + navbar toggle + search-result action.
- [ ] **Step 3: Verify** — typecheck clean; `npm run test:unit` all pass; in the browser: without Valhalla, pick two points → dashed line + straight-line row, no `/api/maps/route` request in the network tab; with Monaco ready → drawn route, maneuvers, Walk vs Drive differ; a point in the sea → the 171 message shows and the straight-line row remains.
- [ ] **Step 4: Commit** — `git commit -m "feat(maps): directions panel with offline routing and straight-line fallback"`

---

### Task 15: Docs

**Files:**
- Modify: `admin/docs/getting-started.md` (Maps section: presets, search, directions), `admin/docs/faq.md` (new Q&As under Content Questions: "How do I get maps outside the US?", "Why can't search find a small village?" (index detail vs extract max zoom; rebuild button), "Can NOMAD give directions offline?" (optional app, one region, Pi size limits, PBF from Geofabrik downloaded once)), `admin/docs/supply-depot-apps.md` (Offline Directions entry: image, port 8470, storage `routing/`, RAM guidance), `admin/docs/api-reference.md` (new endpoints), `admin/docs/release-notes.md` (unreleased entry), `README.md` (one Maps bullet: "Region presets worldwide, offline place search, optional offline directions").

- [ ] **Step 1:** Write the sections; every number quoted (budget, thresholds, port) must match the constants in code.
- [ ] **Step 2: Verify** — `/docs/faq` renders in the app (`npm run dev`, open `/docs/faq`), and `npm run test:unit` (includes `docs_markdoc.spec.ts`) passes.
- [ ] **Step 3: Commit** — `git commit -m "docs(maps): presets, offline search and offline directions"`
