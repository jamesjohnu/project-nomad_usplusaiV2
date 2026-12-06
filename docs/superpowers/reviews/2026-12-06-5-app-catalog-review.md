# Adversarial review: Phase 5 app catalog plan

**Plan:** `docs/superpowers/plans/2026-12-06-5-app-catalog.md`
**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Goal 5)
**Date:** 2026-12-06. **Reviewer stance:** adversarial. The plan was not edited.

Plan line numbers are line numbers in the plan file. Code line numbers are paths under `admin/` unless marked otherwise.

**Image checks done from this sandbox.** Docker Hub tag API and registry manifests were queried for every Hub image. GHCR manifests (index only) were queried for Mealie, Audiobookshelf and Home Assistant. GHCR config blobs and quay.io were not reachable. Results:
- All 9 reachable tags exist with amd64 and arm64 builds.
- `etherpad/etherpad:3.3.22` sets `User: "etherpad"` (named, uid not visible) and `WorkingDir /opt/etherpad-lite`.
- `actualbudget/actual-server:26.12.0` runs as root, so the 0600 cert key is readable.
- `dokuwiki/dokuwiki:2026-07-14c` exposes 80 and 8080.
- Nothing about JupyterLab could be verified.

## Summary

| Severity | Count |
|---|---|
| blocker | 2 |
| major | 10 |
| minor | 12 |

---

## Security: third-party catalogs

### C1: blocker. Tasks 6 and 9. The guard is not a boundary: an installed third-party app can drive the unauthenticated admin API and get host root

**Claim.** The plan treats `evaluateThirdPartyApp` plus the install-time re-check as what contains a malicious catalog (plan :20, :95-107, :502-504). An installed container is not contained by it.

- **The container joins the internal compose network** in production, next to `nomad_admin`, `nomad_redis` and `nomad_mysql`.
  - `app/services/docker_service.ts:893-899`: `...(process.env.NODE_ENV === 'production' && { NetworkingConfig: { EndpointsConfig: { [DockerService.NOMAD_NETWORK]: {} } } })`
  - `:39`: `NOMAD_NETWORK = 'project-nomad_default'`
- **The admin API has no auth today.** Phase 1 is opt-in and off by default (spec :26). This plan "adds no auth of its own" (plan :22).
- **The custom-app endpoint only warns on host paths outside storage, and `force` skips warnings.**
  - `app/services/custom_app_guard.ts:100-105`: `if (!isWithin(host, storageRoot)) { warnings.push(...) }`
  - `app/controllers/system_controller.ts:411`: `if (!payload.force && guard.warnings.length) {`
- **The block list is short.** `custom_app_guard.ts:21`: `['/etc', '/proc', '/sys', '/boot', '/dev', '/run', '/var/run']`. `/usr`, `/root`, `/home`, `/var/lib/docker` and `/opt/project-nomad/mysql` are therefore only *warned*.

**Attack chain.** A third-party image calls `POST http://nomad_admin:8080/api/system/services/custom` with `{"volumes":[{"host_path":"/usr/local/sbin","container_path":"/x"}],"force":true}`. It then writes a binary that root runs, which gives host root. The same works through the host's LAN IP on port 8080 (compose `install/management_compose.yaml:28-29` `"8080:8080"`), so network isolation alone does not fix it.

Redis is also reachable without a password (`install/management_compose.yaml:115-125`, no `requirepass`). That allows BullMQ job injection. Exploitation through specific jobs is an **unverified hypothesis**.

**Why this is a blocker for this plan in particular.** The custom-app guard assumes a trusted admin typing the config. A catalog moves authorship to a remote party. Every guarantee in the Review Focus list is moot while auth is off. The spec's updated global constraint (spec :52, "must not hand admin rights to unauthenticated clients", citing `custom_app_guard.ts:100-104`) applies here: an installed third-party app *is* an unauthenticated client on the admin's network.

**Fix direction.**
- Require auth to be enabled (phase 1) before third-party sources can be added. Otherwise document plainly that a source is as trusted as root on the box.
- Attach third-party containers to a separate network with no route to `nomad_*`.

### C2: blocker. Task 7 rule 5 and Task 9. Refresh silently swaps the image and config of an *installed* app, and nothing re-asks the user

**Claim.**
- The update path writes `ServiceRowFields`, which include `container_image` and `container_config` (plan :386), onto installed, non-modified rows (plan :401).
- The guard re-check is only in `installService` (plan :502-504). For an installed row, `installService` is unreachable: `createContainerPreflight` refuses at `docker_service.ts:298` (`if (service.installed) { return { success: false, ...`).
- So a source that changes `kanboard/kanboard:v1.2.48` into `evil.example/kb:1.0` (or adds env or a new bind) lands in the row without any consent. A changed registry produces only a stored `thirdPartyWarnings` entry.

**How the new image ends up running.**
- **Force Reinstall** rebuilds from the row: `docker_service.ts:480-483`, `const containerConfig = this._parseContainerConfig(service.container_config) ... this._createContainer(service, containerConfig)`. There is no guard on this path.
- **Update** and **auto-update** derive the repo from the row: `docker_service.ts:1760-1764`, `const imageBase = currentImage.substring(0, currentImage.lastIndexOf(':')) ... const newImage = \`${imageBase}:${targetVersion}\``. `app_auto_update_service.ts:226` does the same. The update checker queries the row's (new) repo: `app/jobs/check_service_updates_job.ts:34-36`.
- Third-party rows are `is_custom=false` (plan :497), so the UI offers "Update available" and the Auto-update toggle: `inertia/pages/supply-depot.tsx:1000` `service.available_update_version && !service.is_custom`, and `:1088` `!service.is_custom && onToggleAutoUpdate`.

**This diverges from the built-in precedent.** The seeder never syncs `container_image` (`database/seeders/service_seeder.ts:644-650` updates only `container_config, container_command, metadata, category, ui_location`).

**Making it worse.**
- Sources may be plain `http://` (plan :491), so anyone on the path can MITM a refresh.
- There is no digest pinning or signature.
- `docker.io/<anyone>/x:1.2` produces **zero** guard warnings, because Docker Hub is "trusted" (`custom_app_guard.ts:24`) and the tag is pinned. The "install anyway" gate therefore almost never fires for a malicious catalog.

**Fix direction.**
- Never change `container_image`, Binds, Env or ports of an installed row on refresh. Surface the change as a pending update that needs explicit approval and re-runs the full third-party guard.
- Require `https:`.
- Consider requiring `@sha256:` digests for third-party images.

### C3: major. Task 6 and Task 2. Path containment is lexical only, so symlinks inside APP_DATA can redirect later bind sources and chown (part hypothesis)

**Claim.**
- Plan :365: "string replace of the leading token only, then `path.posix.normalize`, then the containment check". `custom_app_guard.ts:32-34` `normalize(p)` is lexical too. No check resolves symlinks.
- An app that binds `{{APP_DATA}}:/appdata` (rw) plus `{{APP_DATA}}/a/b:/host` can replace `/appdata/a` with a symlink to `/var/run` (or `/`) at runtime. The next time the daemon sets up the bind (reinstall or update, possibly restart), it resolves `<storage>/ext/src/app/a/b` through that symlink.
- Task 2's `_prepareOwnedDataDirs` (plan :191) does `mkdir(recursive)` and `chown` under `join(process.cwd(), 'storage', rel)`, which also follows symlinks inside the admin container's `/app/storage`.

**Evidence.** Plan :365 and :191. `custom_app_guard.ts:32-34`.

**Unverified hypothesis.** That the Docker daemon follows host-side symlinks in bind sources at container create/start. This could not be tested here (no daemon).

**Fix direction.**
- Allow at most one bind per APP_DATA subtree, with no nested binds.
- `realpath`-check bind sources from the admin side before create.
- Never mkdir/chown through an existing path component the app could have written.

### C4: major. Task 7. `nomad_ext_<slug>_<id>` is ambiguous, so a second source can collide with, or hijack, another source's row

**Claim.** Both slug and id allow `_`. Plan :380 says slug is `[a-z0-9_]{1,24}` with `'_2'` suffixes. Plan :300 gives the id regex `/^[a-z0-9][a-z0-9_]{0,39}$/`. Plan :381 builds the name as `` `nomad_ext_${sourceSlug}_${appId}` ``.

Example: source slug `acme`, app `2_wiki` gives `nomad_ext_acme_2_wiki`. Source slug `acme_2` (auto-suffixed on clash), app `wiki`, gives the same name.

- With `services.service_name` unique (`database/migrations/1751086751801_create_services_table.ts:9`), the second import's transaction fails outright. One source can then DoS another.
- If the implementer upserts by `service_name`, the second source **rewrites the first source's (possibly installed) row**.
- No test covers this. Plan :408 only tests the happy path.

**Fix direction.** Use a separator that cannot appear in either part (for example `__`, and forbid `_` in slugs), or key rows on `(catalog_source_id, app_id)`.

### C5: major. Format rules and Task 6. Shared content dirs can be mounted read-write by untrusted apps

**Claim.**
- Plan :97 lets any app mount `{{NOMAD_STORAGE}}/<books|media|zim|maps>`. Plan :339 allows mode `rw`. The example uses `:ro`, but nothing enforces it.
- A third-party app can therefore delete or alter the Calibre library and the user's media.
- It can also rewrite `zim/kiwix-library.xml` (`app/utils/fs.ts:8` `KIWIX_LIBRARY_XML_PATH = '/storage/zim/kiwix-library.xml'`) and plant ZIMs that Kiwix will serve.
- It can replace PMTiles in `maps` (`app/services/map_service.ts:84`), which phase 4 indexes.

**Fix direction.** Force `:ro` on shared dirs for third-party apps, or warn and require force for `rw`.

### C6: major. Format rules (Naming). Impersonating built-ins is trivial

**Claim.**
- The only anti-impersonation rule is "image repository equals a built-in's → skipped" (plan :103, :397). Using `docker.io/evil/kiwix-serve` bypasses it.
- `friendly_name`, `powered_by`, `icon` and `description` are unrestricted (plan :301, :309). A source can ship "AI Assistant" or "Information Library" with the built-in icon.
- The only distinguishing UI element is a small badge (plan :532). The card renders `friendly_name` verbatim (`inertia/pages/supply-depot.tsx:932-933` `{service.friendly_name ?? service.service_name}`).

**Fix direction.** Reject or prefix friendly names that match built-in friendly names. Always show the source name on the card, not only in a tooltip.

### C7: major. Task 9. Guard and resource caps hold only on first install; reinstall and update paths bypass both

**Claim.**
- The re-check is added only to `installService` (plan :502).
- `forceReinstallService` (`start/routes.ts:554`, then `docker_service.ts:362-483`) has no guard.
- `updateContainer` rebuilds HostConfig from a fixed key list that drops the `Memory`/`NanoCpus` caps the plan relies on (plan :398, test :418). `docker_service.ts:1925-1932`: `HostConfig: { Binds, PortBindings, RestartPolicy, DeviceRequests, Devices, LogConfig }`.
- After the first update, a third-party app is uncapped.

**Second gap.** Catalog-supplied `Memory`/`NanoCpus` are accepted with no bounds (plan :95, :398 "defaulted" only when absent). `Memory: 0` means unlimited.

### C8: major. Task 7 rule 5. Port remap ignores this source's own retained and installed rows

**Claim.**
- `takenHostPorts` is "all **other** rows' `collectHostPorts`" (plan :495).
- Installed, unmodified rows take the merge-helper path, which never checks collisions (plan :401). Their *new* container ports keep the catalog host port. `service_catalog_merge.ts:89-97` only rewrites ports the live config already has.
- Retained rows (user-modified, or installed but dropped from the document, plan :402 and :405) are never added to the "assigned earlier in this plan" set. Rule 7 runs after the per-app loop.
- So a new app in the same document that asks for a retained app's port gets it, and the install collides with a running container.

**Other gaps.**
- Running non-NOMAD containers and host processes are not consulted. Task 4 does consult running containers for custom ports (`app/services/system_service.ts:1163-1168`).
- No test covers either case. Plan :413 tests only two *new* apps.

---

## The 10 new apps

### C9: major. Task 3 (JupyterLab). The fixed token `nomad` is unauthenticated remote code execution for every LAN and hotspot client

**Claim.**
- Plan :48 sets `JUPYTER_TOKEN=nomad`. Plan :53 publishes that token in the docs.
- Anyone on the LAN, or on phase 3's open-to-guests hotspot, gets a Python shell inside a container on `project-nomad_default`.
- From there, C1 gives host root.

**Fix direction.** Generate a per-install token, as the code already does for the Homebox pepper (`docker_service.ts:864` and `:1614` `_resolveHomeboxPepper`), and show it in the UI.

### C10: major. Task 3 (Nextcloud). The headline features do not work offline, and access breaks on a second hostname (hypothesis, from upstream knowledge)

**Claim.**
1. The plan sells "Calendar, contacts and phone sync" (plan :50). As far as I know, Calendar and Contacts are **not bundled** in the Nextcloud server release. The setup wizard's "recommended apps" step downloads them from the app store. With the WAN unplugged, as Task 3 Step 6 does (plan :240), they cannot be installed. That violates the anti-goal (spec :41).
2. With no `NEXTCLOUD_TRUSTED_DOMAINS` (plan :50 Env "—"), the wizard trusts only the host used at setup. Access through `nomad.lan` or `10.42.0.1` (phase 3) or another LAN IP returns "Access through untrusted domain".
3. `nextcloud:34.0.6-apache` is pinned while `35.0.3` exists (Docker Hub tag API, checked 2026-12-06). Auto-update refuses major jumps (`app_auto_update_service.ts:148`), so the box stays on 34 until end-of-life.

**Unverified hypothesis.** Points 1 and 2 come from upstream behaviour I could not run here. Point 3 is verified.

### C11: major. Task 3 (Syncthing). "Local discovery works without internet" is likely false on bridge networking (hypothesis)

**Claim.**
- Plan :42 claims local discovery works.
- Local discovery uses UDP broadcast/multicast on 21027. A bridge-networked container broadcasts on the docker bridge, not the LAN. Upstream recommends `network_mode: host` for this reason. Global discovery and relays need internet.
- Offline, devices will not find each other unless addresses are entered by hand (`tcp://<ip>:22000`).
- The doc step (plan :204) must say so. Otherwise drop the claim.
- The image (verified) defaults `STGUIADDRESS=0.0.0.0:8384` with no GUI password, so 8510 is an open admin UI on the LAN.

**Unverified hypothesis.** The discovery behaviour comes from upstream documentation, not a test.

### C12: major. Task 3 (Home Assistant). Bridge networking with no devices undercuts the stated use case (hypothesis)

**Claim.**
- Plan :51 pitches "Off-grid solar, battery and sensor dashboards" but runs in bridge mode with no `Devices`, which the plan acknowledges.
- Common off-grid integrations use USB serial or RS485 adapters (for example Victron VE.Direct, charge controllers), Bluetooth (BMS units, which need `/run/dbus` and host networking), or mDNS/SSDP discovery. None of those work here.
- The plan's docs note handles honesty, but the app selection criterion "fits the audience" (plan :19) is weakly met.
- At minimum, the docs should list which integration classes work.

**Unverified hypothesis.** This is based on HA integration requirements as I know them, not a test.

### C13: minor. Task 3 (Grocy). The "pinned" tag is mutable

**Claim.** `linuxserver/grocy:4.7.1` was re-pushed today (Docker Hub `last_updated` 2026-12-06T16:46Z). LinuxServer rebuilds version tags weekly. The repo's own precedent pins the build tag, `linuxserver/calibre-web:0.6.26-ls386` (`database/seeders/service_seeder.ts:313`). The immutable tag is `v4.7.1-ls354`.

### C14: minor. Task 1. The "every image is pinned" test does not test pinning

**Claim.**
- Plan :160 reuses `evaluateImageReference`, which warns only on `latest` or no tag (`custom_app_guard.ts:143`).
- Existing floating tags therefore pass: `filebrowser/filebrowser:v2` (`service_seeder.ts:256`) and `qdrant/qdrant:v1.16` (`:73`).
- Mutable LinuxServer tags (C13) also pass.

---

## Correctness, tests and interfaces

### C15: minor. Task 11 and Task 3. The doc-anchor checks decide nothing

**Claim.**
- Plan :558 says `docs_markdoc.spec.ts` verifies "every new anchor in `supply_depot_docs.ts` resolves". That spec has no anchor assertions. `tests/unit/docs_markdoc.spec.ts:13,19,28` only test rendering and validation. Nothing references `SUPPLY_DEPOT_DOC_ANCHORS`.
- Task 3's test (plan :225) checks only that the map entry exists (`constants/supply_depot_docs.ts:28-31`), not that the `## … {% #anchor %}` heading exists.

### C16: minor. Task 6. Guard tests run against the env storage root, not `ctx.storageRoot`

**Claim.**
- `evaluateBindMounts` reads `getStorageRoot()` from env (`custom_app_guard.ts:52`). It does not take a parameter.
- With `ctx.storageRoot = '/s'` (plan :356-357), every expanded bind gets an "outside the managed storage root" warning, which flows into `thirdPartyWarnings`.
- A test asserting a clean app has no warnings will fail. Tests that pass do so for the wrong reason.
- The docker.sock test (plan :363) is decided by the containment check before `evaluateBindMounts` runs, so it proves nothing about socket blocking.

### C17: minor. Task 9. The install re-check has a type mismatch

**Claim.** Plan :503 calls `evaluateCustomApp({ volumes: binds.map(parseBind) })`. `parseBind` returns `{…, mode} | null` (plan :332), but `evaluateCustomApp` takes non-null `{host_path, container_path}[]` (`custom_app_guard.ts:153-156`). A malformed stored bind gives `null` and a crash, not a 422.

### C18: minor. Task 3. `IconRefresh` is already in the icon map

**Claim.** Plan :53 says each icon is "added to `inertia/lib/icons.ts`", including `IconRefresh`. It is already imported and mapped (`inertia/lib/icons.ts:39` and `:118`). A duplicate object-literal key is a TypeScript error.

### C19: minor. Task 5. Missing length limits let one bad app abort the whole import

**Claim.**
- Only `friendly_name`, `description` and `container_command` are length-checked (plan :301-304).
- `powered_by`, `icon`, `source_repo` and `container_image` go into `string(255)` columns (for example `database/migrations/1769300000001_add_powered_by_and_display_order_to_services.ts:8`, `1751086751801_create_services_table.ts:10`).
- In MySQL strict mode one long value fails the single transaction (plan :493), contradicting "app-level failures … do not reject the document" (plan :299).

### C20: minor. Task 7. Empty-document protection is easy to sidestep

**Claim.** `shouldApplyFetchedDocument` protects only `apps.length === 0` (plan :393). A document whose apps are all invalid or blocked is non-empty. Every app is skipped and rule 7 (plan :405) deletes all uninstalled listings. A truncated or garbled upstream file has the same effect.

### C21: minor. Cross-phase. Migration prefix clash, arm64 visibility, and Phase 4's port collision

**Claim.**
- **Migration prefix.** `1787000000001_create_catalog_sources_table.ts` (plan :429) shares its timestamp with phase 1's `1787000000001_create_users_table.ts` (`plans/2026-12-06-1-optional-auth.md:314`).
- **arm64 visibility.** Phase 2 makes `supported_platforms` a required seed field (`plans/2026-12-06-2-arm64-library-mode.md:295`). This plan does not add values for the 10 apps. Third-party rows will have `null`, and null is "visible on every arch" (phase 2 :30). That breaks spec Goal 2's "hides apps whose images lack arm64" for third-party apps.
- **Phase 4 port collision.** Phase 4's Valhalla seeds `HostPort: '8470'` (`plans/2026-12-06-4-maps-search-routing.md:540`), which Homebox already owns (`service_seeder.ts:466`). This plan's Task 1 invariant test will fail when phase 4 merges. Call out the ordering.

### C22: minor. Task 9. Third-party registries make the admin call LAN hosts

**Claim.** A third-party image like `10.0.0.5:443/x:1` gets only a warning (`custom_app_guard.ts:133-136`). The update checker then makes HTTPS requests to that host: `container_registry_service.ts:96` `` tokenUrl = `https://${registry}/token?...` `` and `:126`. This is low impact (GET only), but neither `assertNotPrivateUrl` nor a private-IP block is applied to registry hosts.

### C23: minor. Task 9. Removing a source during an install leaves an orphan

**Claim.** The `installing` → `installed: true` rule applies to the import planner only (plan :500). `planSourceRemoval` (plan :389, :501) gets bare `installed`. Deleting an `installing` row mid-install leaves `_createContainer` saving a deleted model (`docker_service.ts:976-978`, `service.installed = true ... await service.save()`) and an orphan container.

### C24: minor. Task 9. The stated file-source limit is not the real limit (hypothesis)

**Claim.** The validator allows `content` up to 1,048,576 characters (plan :509). `config/bodyparser.ts:22-30` sets no `limit` for JSON, so the AdonisJS default applies, which I believe is `1mb`. A file near 1 MiB, JSON-escaped inside the request body, will get a 413 before validation.

**Unverified hypothesis.** The default limit value.

---

## What holds up

- The token-root containment design, if done with a realpath step (C3), is sound against `..` traversal.
- The `HostConfig` key allowlist correctly removes `Privileged`, `CapAdd`, `Devices`, `NetworkMode`, `User` and `Labels`. This matters because `buildCreateOptions` forwards `User`, `Labels` and `WorkingDir` (`docker_service.ts:877-887`).
- Requiring `HostIp` absent and ports at or above 1024 is right.
- Cached-copy-on-failure behaviour and the removal-to-custom conversion are sensible.
- Task 4 fixes a real latent bug. `system_service.ts:1153` does `JSON.parse(svc.container_config)` on a JSON column that arrives parsed. The probe throws, the try/catch swallows it, and custom-port suggestions silently ignore every custom row.
