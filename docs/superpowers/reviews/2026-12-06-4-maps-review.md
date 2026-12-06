# Adversarial review: Phase 4 plan (maps presets, offline search, offline routing)

**Plan:** `docs/superpowers/plans/2026-12-06-4-maps-search-routing.md`
**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Goal 4, anti-goal "no internet at runtime after download")
**Date:** 2026-12-06. The plan was not edited.

## How this was checked

- Read every cited repo file at its current HEAD.
- `admin/node_modules` does **not exist** in this checkout. Package claims were checked by `npm pack` of the exact versions into a scratch dir and reading their sources: better-sqlite3 12.6.2, pmtiles 4.4.0, @mapbox/vector-tile 3.0.0, pbf 5.2.1, vt-pbf 3.1.3, geojson-vt 4.0.3. better-sqlite3 12.6.2 was installed in scratch and FTS5 behaviour was **run**, not guessed.
- Upstream sources were fetched raw from GitHub: protomaps/basemaps `main` (`Places.java`, `Pois.java`, `OsmNames.java`), valhalla `3.9.3` (`docker/Dockerfile-scripted`, `docker/scripts/{configure_valhalla.sh,helpers.sh,docker-entrypoint.sh}`, `src/exceptions.cc`) and go-pmtiles `v1.30.2` (`pmtiles/extract.go`). The ghcr manifest was checked through the registry API.
- download.geofabrik.de could not be reached (the egress proxy returned 403), so Geofabrik header and index claims are unverified here.

### Claims that held up

- better-sqlite3 12.6.2 is a production dependency (`admin/package.json:106`, inside `"dependencies"` at line 69). Nothing in `app/` imports it today. `deps/defines.gypi:24` has `SQLITE_ENABLE_FTS5`, and the bundled SQLite is 3.51.2 (checked at runtime).
- `ghcr.io/valhalla/valhalla-scripted:3.9.3` exists as a multi-arch index with linux/amd64 and linux/arm64.
- The pmtiles 4.4.0 exports used by the plan exist: `SharedPromiseCache`, `tileIdToZxy`, `zxyToTileId`, `Cache.getDirectory(source, offset, length, header)`, and Header `centerLon/centerLat/centerZoom/tileDataOffset/leafDirectoryOffset`.
- @mapbox/vector-tile 3 is ESM, with `feature.id`, `loadGeometry()` and `toGeoJSON(x,y,z)`. The admin package is `"type": "module"`.
- Protomaps `Places.java` matches the plan's zoom ranges: country z5–8, region z8–11, locality maxzoom 15, and the locality grid `15 → 16 px / limit 3`. `Pois.java:547,565` matches `setZoomRange(min(minZoom,15),15)` and `setPointLabelGridSizeAndLimit(14, 8, 1)`. `setId(FeatureId.create(sf))` is present for places (`Places.java:287`) and POIs (`Pois.java:539`).
- All 45 preset country codes resolve in `ne_50m_admin_0_countries.geojson`.
- The new `/api/maps/*` JSON routes are not in `MAP_ASSET_EXACT_PATHS` (`maps_cors_middleware.ts:11`), so they get no wildcard CORS. That part is fine.

---

## Blockers

### M1: blocker. Task 11 (and Decision 4). The Valhalla build is not offline: default-speeds download is left on
**Claim in plan:** "Elevation and time-zone builds are **off** because both fetch data from the internet". The Env list is "values fixed" and the anti-goal says the "Valhalla graph build must run fully offline once the .pbf is on disk".
**Evidence:** the image also defaults a third internet fetch to on, and the plan's Env list does not override it.
- `docker/Dockerfile-scripted` (3.9.3): `ENV use_default_speeds_config=True` and `ENV default_speeds_config_url="https://raw.githubusercontent.com/OpenStreetMapSpeeds/schema/master/default_speeds.json"`
- `configure_valhalla.sh`: `if [[ $use_default_speeds_config == "True" ]]; then if ! test -f "${DEFAULT_SPEEDS_CONFIG}"; then ... download_file "${default_speeds_config_url}" ...`
- `helpers.sh:77-89`: `download_file` does `curl --head --fail` and otherwise `echo "ERROR: Couldn't download ..."; exit 1`. The script runs with `set -o errexit` (`configure_valhalla.sh:3`).

On an offline box the first build exits 1. With `RestartPolicy: on-failure, MaximumRetryCount: 3` the container then dies for good and routing never becomes `ready`. Spike step 5 (`--network none`) would catch this, but it runs on a box where Step 1 already ran online and wrote `default_speeds.json` into `/tmp/vh`. In that case the file already exists and the download is skipped, so the test passes falsely.
**Fix:** add `use_default_speeds_config=False` to the Env list. Run spike step 5 on a fresh, empty folder.

### M2: blocker. Tasks 10, 11 and 12. Host port 8470 is already Homebox's
**Evidence:** `admin/database/seeders/service_seeder.ts:466` has `PortBindings: { '7745/tcp': [{ HostPort: '8470' }] }` and line 471 has `ui_location: '8470'` (Homebox, display_order 25).

The plan's catalog entry publishes `'8002/tcp': [{ HostPort: '8470' }]`, and `valhallaBaseUrl()` returns `http://localhost:8470` outside production. Results:
- Installing Offline Directions on a box running Homebox fails. `docker_service.ts:514-521` turns "port is already allocated" into "Couldn't start because … is already in use".
- In dev, `/route` and `/status` hit Homebox, so `status()` can report `ready` against the wrong service.

Task 15 also tells users to document "port 8470".
**Fix:** pick a free port such as 8510. Better, do not publish a host port at all (see M21) and use the docker network name in production. Add a catalog test that asserts host ports are unique.

---

## Major

### M3: major. Tasks 5 and 6. Index lifecycle breaks for extracted regions: superseded extracts leave orphan indexes that stay searchable
**Claim:** `indexFileNameFor` maps "dated and undated files of one region to the same index", and the delete hook removes the old index.
**Evidence:**
- `parseMapFilename` only accepts `_YYYY-MM`: `collection_manifest_service.ts:418` has `name.match(/^(.+)_(\d{4}-\d{2})$/)`.
- Extract filenames are `${slug}_${dateSlug}_z${maxzoom}.pmtiles`, with `dateSlug` like `20260301` (`map_service.ts:815-817`). They never parse, so `indexFileNameFor('dach_20260301_z15.pmtiles')` is `dach_20260301_z15.sqlite`. Every re-extract of a preset produces a new index name.
- The old extract is removed by `RunExtractPmtilesJob.onComplete` with a direct `deleteFileIfExists` (`run_extract_pmtiles_job.ts:222-228` and the prefix prune at `:235-251`), not through `MapService.delete`. The plan's only cleanup hook (`MapService.delete`) never runs for it.
- Task 6: `search()` runs "over every `*.sqlite` in `SEARCH_INDEX_DIR`". The stale index keeps returning places from a map that is no longer installed, duplicated with the new one. `status()` is driven by installed regions, so the orphan is invisible in Settings.
- The Task 5 test covers only curated naming (`washington_2025-12`), so it passes while the bug is present.

**Fix:** key extract indexes on the region slug, for example with a regex for `_\d{8}_z\d+` or the InstalledResource `resource_id`. Make `search()`/`status()` consider only indexes whose region is installed, or garbage-collect orphans on every build. Add a test for `dach_20251101_z15` → `dach_20260301_z15`.

### M4: major. Tasks 5, 6 and 12. The specified unit tests cannot run under plain `node:test`
**Claim:** `place_index_service.spec.ts` and `routing_service.spec.ts` are run with `node --import ts-node-maintained/register/esm --test` and need "no Docker/DB".
**Evidence:**
- `tests/unit/zim_extraction_resume.spec.ts:2-5`: "A Japa spec, not a plain `node:test` file: ZIMExtractionService imports '@adonisjs/core/services/logger' at module scope and needs a booted app."
- The functions under test (`indexFileNameFor`, `writePlaceIndex`, `extractRowsFromTile`, `searchIndexFile`) are placed in `place_index_service.ts`. That file must import `CollectionManifestService` (for `parseMapFilename`), which pulls in `logger`, Lucid models and `RunDownloadJob` at module scope (`collection_manifest_service.ts:3-10`), plus the BullMQ job.
- `routing_service.ts` imports DockerService, KVStore and RunDownloadJob the same way.

It also breaks the global constraint "pure decision logic goes in `admin/app/utils/*`".
**Fix:** move `indexFileNameFor`, `extractRowsFromTile`, `writePlaceIndex` and `searchIndexFile` into `app/utils/place_index_store.ts` (better-sqlite3 + vector-tile only), with an inline copy or extraction of `parseMapFilename`. Test the routing logic through utils, or write a Japa spec.

### M5: major. Tasks 4, 6 and 7. The tile budget has no floor, and the planet archive is indexable
**Claim:** the budget keeps "a Pi 5 [from being] busy for a day".
**Evidence:**
- The Task 4 algorithm is `while detail > 13 and countAt(detail) > budget: detail -= 1`. At z13 it reads every tile no matter how many there are; the test "keeps z13 places … when even z13 is over budget" codifies this.
- `MapService.downloadGlobalMap()` saves the full planet as `<key>.pmtiles` in the same `pmtiles/` dir (`map_service.ts:676-700`). `listRegions()` only excludes `world.pmtiles` (`map_service.ts:92-97`).
- Task 6 `status()` lists "every installed region (`MapService.listRegions()` + world)", and `POST /api/maps/search/rebuild` with no filename queues "all regions without a ready index". One click indexes the planet at z13 (~10⁷+ tiles), and `listTiles` builds one JS object per tile in memory.

Continent groups (e.g. `asia`, ~44 M km²) have the same problem.
**Fix:** add a hard ceiling. If `countAt(minDetail) > budget`, index only the low zooms (cities, regions, countries) and mark the index partial. Skip planet-sized archives unless the user asks for them. Stream tiles rather than materialising the list.

### M6: major. Task 6. FTS query building fragments Indic and Thai words; some Latin letters are not folded
**Evidence:** run against better-sqlite3 12.6.2 / SQLite 3.51.2 with the plan's exact `toFtsQuery` and `tokenize='unicode61 remove_diacritics 2'`:
- `toFtsQuery('दिल्ली')` gives `"द"* "ल"* "ल"*` (vowel signs and virama are `\p{M}`, so the plan's `/[^\p{L}\p{N}]+/u` splits on them). FTS5's default token categories `L* N* Co` split the index the same way: the fts5vocab terms for `नई दिल्ली` are `द, नई, ल`. That query matches `दरभंगा लखनऊ` (a false positive in the test DB).
- Thai `กรุงเทพมหานคร` is indexed as `กร`, `งเทพมหานคร`, so search depends on where the combining marks fall.
- `lodz` does not find `Łódź`, `strasse` does not find `Straße`, and `aeroskobing` does not find `Ærøskøbing`. `remove_diacritics` only strips combining marks.
- `京都` does not find `東京都`, because CJK runs are one token and only prefix matching works.

The `india` preset (and `japan`) ship in this same plan. The "Zürich" test is the only i18n case.
**Fix:** at index time, tokenize with `categories 'L* N* Co M*'` (keeps marks inside tokens) and split on `[^\p{L}\p{M}\p{N}]`. For CJK and Thai, add a trigram column (FTS5 `trigram` tokenizer) or a `LIKE` fallback. Add a transliteration map for ł/ß/æ/ø/đ to both the indexed `alt_names` and the query. Add tests for Hindi, Japanese, Polish and German.

### M7: major. Task 2. Single-country presets silently rename ordinary single-country extracts
**Evidence:**
- `findExactGroupMatch` returns the first group whose sorted country list equals the selection (`map_service.ts:1013-1023`), and `buildRegionSlug` uses `groupMatch.id` when there is a match (`map_service.ts:844-849`).
- Presets `canada` [CA], `japan` [JP], `philippines` [PH], `brazil` [BR] and `india` [IN] therefore change a plain "pick CA" extract from `ca_…_z15.pmtiles` to `canada_…_z15.pmtiles`.

Consequences:
1. `CountryPickerModal` badges installed countries with `SINGLE_COUNTRY_FILENAME_RE = /^([a-z]{2})_[\w-]+_z\d+\.pmtiles$/` (`CountryPickerModal.tsx:42,94`), so CA stops showing as installed.
2. Re-extracting Canada no longer prunes the existing `ca_*` file: the orphan prune is prefix-based on the new resource_id (`run_extract_pmtiles_job.ts:237`, `prefix = \`${resource_id}_\``), and the InstalledResource row for `ca` stays. The user ends up with two Canada archives, two map sources and two search indexes.

**Fix:** only match presets when the request carries `presetId`, or exclude one-country presets from `findExactGroupMatch`. Add a test that `['CA']` without a preset id still slugs to `ca`.

### M8: major. Tasks 1 and 8. Default view (and some presets) are wrong for countries with overseas or antimeridian parts
**Evidence:**
- go-pmtiles v1.30.2 `pmtiles/extract.go:335-340` sets `header.CenterLonE7 = int32(bound.Center().X() * 10000000)` from the region multipolygon's bbox.
- Bboxes computed from `ne_50m_admin_0_countries.geojson`, before the 0.1° buffer:
  - `france` [FR, MC]: lon −61.8…55.8, lat −21.4…51.1, centre (−3.0, 14.9), which is in Mali. The NE France polygon includes French Guiana, Réunion, Mayotte, Guadeloupe and Martinique.
  - `benelux`: lon −68.4…7.2 (Caribbean Netherlands), centre (−30.6, 32.8), which is mid-Atlantic.
  - `australia-nz`: NZ spans −176.8…178.5 (Chatham Islands across the antimeridian), centre (0.8, −31.6), which is the South Atlantic.
- `chooseDefaultView` uses exactly this header centre, so a user who installs only `france` opens over the Sahel.
- The `france` preset at z14 also pulls street-level tiles for all overseas départements. That inflates the size estimate and contradicts its description.

**Fix:** store an explicit `center`/`bbox` per preset (and fit to it). For non-preset regions, compute the centre from the largest polygon. Decide deliberately whether presets should include overseas territories; a mainland-only geometry needs a custom region file, because the NE feature is one MultiPolygon.

### M9: major. Task 12 (and Task 11 spike item 3). Changing the routing region keeps the previous region's admin DB and hashes
**Evidence:** `configure_valhalla.sh:26-28` builds admins only when the DB is missing: `if ([[ "${build_admins}" == "True" ]] && ! test -f "${ADMIN_DB}") ...`. Here `ADMIN_DB="${CUSTOM_FILES}/admins.sqlite"` and `HASH_FILE="${CUSTOM_FILES}/file_hashes.txt"` (`helpers.sh:21-22`), and `use_tiles_ignore_pbf=True` skips any PBF-change detection (`configure_valhalla.sh:~86`).

`onPbfDownloaded` only "deletes every other `*.osm.pbf` and the Valhalla build output". If "build output" means `valhalla_tiles{,.tar}`, the new graph is built against an admin DB from the old region. That gives wrong driving side and border handling (e.g. Germany → UK).
**Fix:** on region change, delete `valhalla_tiles/`, `valhalla_tiles.tar`, `admins.sqlite`, `file_hashes.txt` (and `timezones.sqlite` if ever enabled). Alternatively set `force_rebuild=True`/`build_admins=Force` for the restart after a change. List these paths explicitly in the plan and assert them in the `onPbfDownloaded` test.

### M10: major. Task 5. `writePlaceIndex(dbPath, rows: Iterable, …)` is synchronous, so the whole region's rows are materialised in memory, in the shared worker process
**Evidence:** tile reads are async (`readTile(): Promise<Uint8Array>`), so a sync `Iterable` can only be a pre-built array. All jobs run in one `node ace queue:work --all` process (`commands/queue/work.ts:46-80`), with default stall settings for an unlisted queue (`queue_stall_options.ts`: `DEFAULT_LOCK_DURATION = 300_000`, default `maxStalledCount` 1). The new queue is not given an entry.

For a z15 DACH/UK extract with POIs, millions of row objects stay on the heap (8 GB Pi, Node default old-space ~2–4 GB). The synchronous insert loop also blocks every other queue (downloads, extracts) for its duration. *Row counts and Pi timings are an unverified hypothesis*; the plan's own Step 6 measures only tiles/s, not peak RSS.
**Fix:** write incrementally, with one transaction per N tiles, alternating async read and sync write batches. Record peak RSS in Step 6. Add a stall-options entry (long lock, `maxStalledCount: 0`, since a re-run would race on the same `.tmp`).

### M11: major. Task 6. Ranking: per-file `LIMIT 50` by bm25 happens before the distance/importance merge; the 2 km dedupe merges distinct POIs
**Evidence:** the plan text: `searchIndexFile … ORDER BY bm25(places, 10.0, 2.0) LIMIT ?` with "50 per file, then merge", and `mergeSearchResults` orders by exact, prefix, importance, then distance to `near`.
- For a common query ("school", "pharmacy", "Aldi") a region has thousands of matches. bm25 picks 50 essentially by name length and term frequency, so the user's nearest pharmacy is usually not among the candidates that get distance-sorted.
- "Drop a result whose normalized name + kind equals an earlier one within 2 000 m" collapses two real, different POIs (two "Shell" fuel stations or two "Aldi" supermarkets 1 km apart). With stable OSM ids in `key`, dedupe should use the id (exact duplicates across overlapping regions share it). Name + distance is only needed for rows without an id.

**Fix:** when `near` is given, add a bounding-box prefilter (store lon/lat in a plain indexed table or R*Tree joined by rowid) or a larger candidate limit. Dedupe on `key` first.

### M12: major. Tasks 3 and 5. The riskiest reader logic has no automated test; a cited test does not exist
**Evidence:**
- Task 3 tests only `expandDirectory`. `listTiles`'s leaf-skipping ("skip by comparing to `zxyToTileId(z,0,0)` bounds"), the leaf span end (next entry's tileId), `readTile` offsets (`tileDataOffset + ref.offset`) and decompression are checked only by a manual smoke step that prints counts. A wrong skip boundary silently drops tiles, and the index looks "ready" but misses towns.
- Review Focus 3 promises "the delete hook test in Task 5", but Task 5 Step 1 lists only `indexFileNameFor`, `writePlaceIndex/readMeta` and `extractRowsFromTile`. No test covers the delete or supersede lifecycle, which is exactly where M3 lives.

**Fix:** build a tiny PMTiles fixture in the test (write a v3 header, a root dir with one leaf pointer and run-length entries, and gzip MVT tiles from vt-pbf). Assert `listTiles({z15})` against a brute-force list and `countTilesByZoom` against a known count. Add lifecycle tests: delete, supersede, and an orphan sweep.

---

## Minor

### M13: minor. Task 10. Valhalla error 170 is mapped to the wrong message
**Evidence:** valhalla 3.9.3 `src/exceptions.cc:82` has `{170, … "Locations are in unconnected regions. Go check/edit the map at osm.org" … "impossible_route"}`, and `:83` has `{171, … "No suitable edges near location" … "no_edges_near"}`. The plan maps both 170 and 171 to "No road or path near one of the points." 170 should get the "No route found…" sentence (same as 442).

### M14: minor. Tasks 4 and 7. The world index is always "partial", so the low-detail footer shows forever
**Evidence:** `planIndexZooms({minZoom:0,maxZoom:5})` per the plan sets `partial = detail < 13` (true) and `reason = 'max_zoom_low'` (maxZoom < 13). Task 5 always indexes `world.pmtiles`, and Task 7 shows "Some regions were downloaded at low detail…" when "any index `partial`". Exclude the world index from the footer, or give it its own reason (`basemap`).

### M15: minor. Task 4. A test name contradicts its assertion
**Evidence:** test `planIndexZooms marks maxZoom 12 archive partial and skips POIs` asserts `[p.detailZoom, p.poiZoom, …]` equals `[12, 12, …]`, so POIs are **not** skipped. Review Focus 1 repeats "skips POIs". Decide which behaviour is intended; at z12 nearly all POIs are culled by `Pois.java:565`.

### M16: minor. Task 5. Pass 1 inserts duplicates across low zooms
**Evidence:** per `Places.java` zoomsIndex, cities have minzoom 7 and maxzoom 15, and countries are z5–8. The same feature therefore appears in z8 **and** z10 (cities) and in z5 **and** z8 (countries). The algorithm says pass 1 "keeps rows with `isInsideTile`, adds keys to `lowKeys`" but never skips a key already in `lowKeys`. The rows waste index space and the per-file LIMIT 50 (M11). Skip keys already present in pass 1.

### M17: minor. Decision 2. "region z8–11" holds for only six countries
**Evidence:** `Places.java:74-75`: `rule(with("place", "state", "province"), with("pm:country", "US", "CA", "BR", "IN", "CN", "AU"), use("pm:kind", "region"))`. States and provinces elsewhere (Bavaria, Ontario-like regions in DACH, Iberia, Japan prefectures and so on) never reach the `places` layer and are unsearchable. FAQ copy ("Why can't search find…") should say so.

### M18: minor. Task 2. Cited line numbers are wrong
**Evidence:** the plan cites `map_service.ts:404-416` (extractRegion group match) and `:614-626` (findExactGroupMatch). Actual: `extractRegion` starts at `map_service.ts:791` with the match at `:814`, and `findExactGroupMatch` is at `:1013-1024`. Lines 404-416 are inside `generateStylesJSON`, and 614-626 inside `generateSourcesArray`. An implementer following the citations edits the wrong code.

### M19: minor (security). Task 6. The rebuild `filename` has no traversal guard
**Evidence:** `filenameParamValidator` is just `vine.string().trim().minLength(1).maxLength(4096)` (`validators/common.ts:149-155`). Existing services add their own `resolve(...).startsWith(basePath + sep)` check (`map_service.ts:976-981`). The plan only says "validated with `filenameParamValidator` rules and must exist", so `../../…` paths can reach `openArchive` in the worker. Impact is low (header parse of an arbitrary file, error text in job state), but require the same resolve/startsWith check and the `.pmtiles` suffix.

### M20: minor (security/privacy). Task 5. Indexes are statically downloadable, bypassing any Phase-1 auth
**Evidence:** `providers/map_static_provider.ts:20` serves `join(process.cwd(), '/storage/maps')` at the web root through server-level middleware (`start/kernel.ts:25-34`). `SEARCH_INDEX_DIR = storage/maps/search`, so `GET /search/<region>.sqlite` (and `.sqlite.tmp` during a build) is served to anyone on the LAN. The data is public OSM, but it bypasses the auth toggle the plan relies on, and a half-written `.tmp` can be fetched. Put indexes under `storage/map-search/` (not served).

### M21: minor. Task 11. Publishing Valhalla's port exposes its whole API, unauthenticated
**Evidence:** the plan's `PortBindings: { '8002/tcp': [{ HostPort: '8470' }] }`. The admin only proxies `/route`, but the published port serves every Valhalla endpoint (`/isochrone`, `/expansion`, `/optimized_route`…), which are CPU-heavy on a Pi, to the whole LAN or hotspot. The admin reaches `nomad_valhalla:8002` over `project-nomad_default` in production (`docker_service.ts:890-896`). Drop `PortBindings` (and set `ui_location` to `/maps`, as the plan already does), or bind to 127.0.0.1 in dev only.

### M22: minor. Task 11. `icon: 'IconRoute'` is not registered for DynamicIcon
**Evidence:** `inertia/lib/icons.ts:69-73` holds an explicit allowlist ("Only icons that are actually used by DynamicIcon should be added here"), and `IconRoute` is absent (it is imported only in `components/maps/marker_icons.ts:26`). The Supply Depot card renders no icon. Add it to `icons.ts`.

### M23: minor. Task 14. Interface mismatch: the scale unit is private to MapComponent and has three values
**Evidence:** `MapComponent.tsx:25` has `type ScaleUnit = 'imperial' | 'metric' | 'nautical'`, and `:160` has `const [scaleUnit, setScaleUnit] = useState…` (local state, not lifted). `DirectionsPanel` lives in `maps.tsx` and "units follow the existing scale-unit toggle", but it cannot read that state. `formatDistance` has no nautical branch, and `nautical` is silently mapped to miles. Lift the state or read `localStorage['nomad:map-scale-unit']`, and add a nautical case.

### M24: minor. Tasks 9 and 14. The straight-line fallback is a Mercator segment with no antimeridian handling
**Evidence:** the plan's `RouteLayer` draws "a dashed straight line between endpoints" (a 2-vertex GeoJSON LineString), while the label shows the haversine (great-circle) distance and initial great-circle bearing. For long distances the drawn line and the bearing disagree. For endpoints such as 179° and −179° (inside the `australia-nz` preset, see M8) MapLibre draws the line the long way round the world. No geo test crosses the antimeridian. Densify the great-circle path and unwrap longitudes; add a test with `{lng:179}` and `{lng:-179}`.

### M25: minor. Task 5. The ace command and the queued job can build the same region concurrently
**Evidence:** both write `<name>.sqlite.tmp` and "Always delete the `.tmp` in `finally`". The `jobId` dedupe covers only queued jobs, and `node ace maps:build-search-index` runs in-process. One run's `finally` can delete the other's `.tmp` before its `rename`. Use a unique tmp name (`.<pid>.<rand>.tmp`) or a lock file. *Unverified hypothesis* about real-world frequency; the race itself follows from the specified design.

### M26: minor. Task 10. The feasibility thresholds are unmeasured, and the disk model ignores the duplicated tar
**Evidence:** `Dockerfile-scripted` sets `ENV build_tar=True`, and `docker-entrypoint.sh` builds `valhalla_tiles.tar` alongside `valhalla_tiles/`. The finished graph is therefore stored twice. `pbfBytes * 4` for disk and `0.5 * totalMem` for RAM are labelled heuristics; the RAM figure is an *unverified hypothesis* until the Task 11 Pi measurement. Set `build_tar` deliberately, and gate the Task 10 thresholds on Task 11's numbers rather than committing them first.

### M27: minor. Task 2. The preset label sticks after the user edits the selection
**Evidence:** `map_service.ts:835` has `const title = params.label ?? this.buildRegionTitle(...)`. The modal is seeded with `label = preset.name`. If the user then adds or removes countries, the slug becomes `custom-<hash>` but the download is titled "Benelux". Only send `label` while the selection still equals the preset.

### M28: minor. Task 8 is outside Goal 4
**Evidence:** spec Goal 4 lists only (a) presets, (b) offline search and (c) offline routing. Task 8 (initial map view) is not in it, and it carries the M8 defect. Either cut it or keep it with explicit per-preset centres.

---

## Summary by severity

| Severity | Count | IDs |
|---|---|---|
| Blocker | 2 | M1, M2 |
| Major | 10 | M3–M12 |
| Minor | 16 | M13–M28 |
