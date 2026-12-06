# Adversarial review: Phase 2 (ARM64 + Library mode) and Phase 3 (Wi-Fi hotspot) plans

**Date:** 2026-12-06
**Plans:** `docs/superpowers/plans/2026-12-06-2-arm64-library-mode.md` (B-findings), `docs/superpowers/plans/2026-12-06-3-wifi-hotspot.md` (H-findings), cross-plan (X-findings)
**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md`
**Method:** I opened every file and line the plans cite. `@openzim/libzim@4.0.0` was unpacked from npm (`npm pack`) to read its install scripts. The libzim aarch64 tarball could not be fetched because `download.openzim.org` is blocked by the egress proxy. systemd and Docker behaviour that cannot be checked in this repo is labelled **unverified hypothesis**.

## Summary

| Plan | Blocker | Major | Minor |
|---|---|---|---|
| Phase 2 ARM64 / Library mode | 1 | 5 | 6 |
| Phase 3 Wi-Fi hotspot | 0 | 4 | 8 |
| Cross-plan | 0 | 1 | 1 |

---

## Phase 2: ARM64 + Library mode

### B1. blocker. Tasks 9, 10, 11. Nothing the fork builds reaches a Pi installed by this fork's installer.

**Claim.** The plan publishes multi-arch images and assumes the installer then runs them. In reality, every step from CI publishing to install to update is hard-wired to the upstream `crosstalk-solutions` namespace and `main` branch:
- The fork cannot push there with `GITHUB_TOKEN`.
- The installer downloads upstream's compose file and scripts, so it pulls upstream's admin image. That image has no install-profile code and no marker reader.
- Whether it even has an arm64 variant is outside this repo's control.

Task 9 Step 3 inspects `ghcr.io/<owner>/project-nomad:0.0.0-arm64test.1`, but no workflow ever pushes to `<owner>`. The plan never says which registry or compose file a Pi user ends up with.

**Evidence.**
- `.github/workflows/build-primary-image.yml:48-50`: `ghcr.io/crosstalk-solutions/project-nomad:${{ inputs.version }}`. The same hard-coded namespace appears in `build-disk-collector.yml:49-51` and `build-sidecar-updater.yml:49-51`. `git remote -v` gives `origin https://github.com/jamesjohnu/project-nomad_usplusaiV2`.
- `install/install_nomad.sh:33`: `MANAGEMENT_COMPOSE_FILE_URL="https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/refs/heads/main/install/management_compose.yaml"`. Lines 34-36 do the same for the start, stop and update scripts.
- `install/management_compose.yaml:21`: `image: ghcr.io/crosstalk-solutions/project-nomad:latest`. Lines 128 and 140 do the same for the updater and disk-collector.
- `install/sidecar-updater/update-watcher.sh:46`: `sed -i "s|\(image: ghcr\.io/crosstalk-solutions/project-nomad\):.*|\1:${target_tag}|"`.
- `build-primary-image.yml:25`: `contains(secrets.DEPLOYMENT_AUTHORIZED_USERS, github.triggering_actor)`. The fork needs this secret, or every publish job is skipped.

**Fix direction.** Before Task 9, decide which image namespace and raw-file base URL the fork uses. Parameterise the workflows, compose file, installer and updater with it, and test the end-to-end path that a Pi user actually runs.

### B2. major. Task 6 (Library-mode gates). The remote-Ollama gate can be bypassed through the generic settings PATCH.

**Claim.** The plan blocks `configureRemote` in Library mode. It also keeps `system.installProfile` out of `SETTINGS_KEYS` "so the generic PATCH cannot bypass the switch guard". However, `ai.remoteOllamaUrl` is already in `SETTINGS_KEYS`. So `PATCH /api/system/settings {key:'ai.remoteOllamaUrl', value:'http://…'}` sets a remote AI server in Library mode, and nothing refuses it.

`OllamaService._initialize` and `SystemService` read that key directly and never go through the `getServiceURL` gate. The chat and model APIs (`/api/ollama/*`) therefore become live again, which contradicts "AI surfaces hidden". The `getServiceURL` gate stops only EmbedFileJob and Qdrant.

**Evidence.**
- `admin/constants/kv_store.ts:12`: `'ai.remoteOllamaUrl',` (inside `SETTINGS_KEYS`).
- `admin/app/services/ollama_service.ts:229-231`: `const customUrl = (await KVStore.getValue('ai.remoteOllamaUrl')) … if (customUrl && customUrl.trim()) { this.baseUrl = customUrl.trim()`.
- `admin/app/services/system_service.ts:254`: `const ollamaUrl = remoteOllamaUrl || (await this.dockerService.getServiceURL(SERVICE_NAMES.OLLAMA))`.

**Fix direction.** Do one of the following:
- Refuse `ai.*` keys in `SettingsController.updateSetting` while the profile is `library`.
- Gate `OllamaService._initialize` on the profile as well.

Add a functional test for the PATCH.

### B3. major. Task 10 (`check_page_size`). The default Pi OS kernel makes a fresh install fail, and the installer cannot be re-run.

**Claim.** Raspberry Pi OS on a Pi 5 boots the 16K-page `kernel_2712.img` by default. The plan only warns, sleeps 10 s and continues, then defers the decision to a hardware checklist. With this redis build, Redis's jemalloc aborts on 16K pages ("Unsupported system page size"; this is upstream redis/jemalloc behaviour and was not reproduced here: **unverified hypothesis**, though widely reported).

What happens next is verified in code:
1. `admin` has `depends_on: redis: condition: service_healthy`, so `docker compose up -d` fails.
2. `start_management_containers` then calls `exit 1`.
3. On a re-run, the port preflight fails because 8080/9999 are now bound. If the preflight is bypassed instead, the MySQL directory is wiped.

So the target hardware's default configuration breaks the install halfway, with no re-run path.

**Evidence.**
- `install/management_compose.yaml:73-77`: `depends_on: … redis: condition: service_healthy`.
- `install/install_nomad.sh:499-501`: `if ! sudo docker compose … up -d; then … exit 1`.
- `install/install_nomad.sh:601-609`: `Port ${port}/${protocol} is already in use … Rerunning the installer is not an update path and will reset the database.`
- `install/install_nomad.sh:453-456`: `sudo rm -rf "${NOMAD_DIR}/mysql"`.

**Fix direction.** Make a non-4096 page size fatal on arm64 from the start, before any resources are created. Tell the user to set `kernel=kernel8.img` and reboot. Use the hardware checklist to relax this check only if Redis and MySQL are later shown to work on 16K pages.

### B4. major. Task 10. `parse_install_args` runs before `host_arch` exists, so a no-flag Pi install writes no marker.

**Claim.** The interface says the default is `library` when `host_arch=arm64`. But `main` is specified as "`parse_install_args "$@"` first, then `check_is_debian_based`, `check_supported_arch`". `host_arch` is set only by `check_supported_arch`, so on a real Pi `install_profile` stays empty and `write_install_profile_marker` writes nothing.

The unit test sets `host_arch` before calling `parse_install_args`, so it passes and hides this. Checklist step 2 ("marker … contains `library`") would fail.

**Evidence.** Plan lines 526-528: "Default: `library` when `host_arch=arm64`" and "`main`: `parse_install_args "$@"` first, then … `check_supported_arch`". Test bullet at line 535: "no args with `host_arch=arm64` → `library`".

**Fix direction.** Split the work in two: parse flags first, then resolve the default after `check_supported_arch`. Add a test that runs the real `main` ordering with `uname` stubbed to `aarch64`.

### B5. major. Task 8 Step 3 (libzim fallback). The prescribed fallback breaks libzim on amd64.

**Claim.** The fallback is: "switch them to `npm ci --ignore-scripts` followed by `if [ "$TARGETARCH" = arm64 ]; then (… libzim …); fi && npm rebuild … sharp better-sqlite3`". The `--ignore-scripts` change applies to both architectures, but libzim is rebuilt only on arm64.

`@openzim/libzim`'s install script is the only thing that downloads libzim and compiles `zim_binding.node`. On amd64 the addon is therefore never built, which is an x86 regression. It would hit the Kiwix library and ZIM extraction, which `kiwix_library_service.ts`, `zim_extraction_service.ts` and `utils/fs.ts` import.

`--ignore-scripts` also silently skips every other install script in the lockfile: `@swc/core`, `esbuild`, `protobufjs`, `msgpackr-extract`, `ssh2`/`cpu-features` and `tesseract.js`.

**Evidence.**
- npm package `@openzim/libzim@4.0.0` `package.json`: `"install": "npm run download && node-gyp rebuild -v && npm run bundle"`.
- `admin/package-lock.json`: `hasInstallScript: true` on `@openzim/libzim`, `@swc/core`, `better-sqlite3`, `esbuild`, `protobufjs`, `sharp`, `ssh2`, `tesseract.js`, `msgpackr-extract` and `cpu-features`.

**Fix direction.** Keep plain `npm ci` on amd64. On arm64, either run `npm ci` with `LIBZIM` pre-staged, or run the libzim steps for every architecture. Add `npm rebuild` for the other scripted packages if `--ignore-scripts` stays.

The plan's diagnosis of the arm64 path mismatch is confirmed from source:
- `download-libzim.js:36` fetches `aarch64-manylinux`.
- `binding.gyp:37-38` and `bundle-libzim.js:22` expect `download/lib/aarch64-rpi3-linux-gnu/libzim.so.9`.
- Download errors are swallowed at `download-libzim.js:78-80`.

The tarball's real directory layout is an **unverified hypothesis** (fetching it was blocked).

### B6. major. Task 9 (merge job). The verification step always fails, after the tags are already pushed.

**Claim.** The step is "`docker buildx imagetools inspect …` piped to `grep -q linux/arm64 && grep -q linux/amd64`". In `a | grep -q x && grep -q y`, only the first grep receives the pipe. The second reads the step's empty stdin and returns 1.

The job therefore goes red on every release, and it does so after `imagetools create` has already moved `:latest`. The step decides nothing. The plan also omits a `docker/login-action` step in the `merge` job, which `imagetools create` needs to push.

**Evidence.** Plan line 497: "finally `docker buildx imagetools inspect ghcr.io/crosstalk-solutions/project-nomad:${{ inputs.version }}` piped to `grep -q linux/arm64 && grep -q linux/amd64`".

**Fix direction.** Capture the output once, for example `out=$(docker buildx imagetools inspect …); grep -q linux/arm64 <<<"$out" && grep -q linux/amd64 <<<"$out"`. Run it before tagging `:latest`, and add the login step to the merge job.

### B7. minor. Task 6. "RAG jobs not scheduled" (spec) is not met. They are still scheduled and then fail.

**Claim.** The plan claims the single `getServiceURL` gate "turns off every RAG path". But `POST` uploads to the knowledge base enqueue `EmbedFileJob` without any check: the file is moved into storage and a job is queued, which then fails with `UnrecoverableError`. Several `RagService` paths also dispatch unconditionally.

The manual check only covers ZIM uploads, so this goes unnoticed.

**Evidence.**
- `admin/app/controllers/rag_controller.ts:36-41`: `// Dispatch background job for embedding` followed by `const result = await EmbedFileJob.dispatch({`.
- `admin/app/services/rag_service.ts:2066, 2122, 2247, 2668`: `EmbedFileJob.dispatch(`.

**Fix direction.** Return 409 from `RagController.upload` (and the rag sync/scan endpoints) in Library mode, and add that case to Step 3.

### B8. minor. Task 1 / Task 4. The switch-refusal reason is wrong when a remote AI server is configured.

**Claim.** Configuring a remote Ollama sets the Ollama `Service.installed = true`. `InstallProfileService.set` builds `ollamaInstalled` from `Service.installed`, and `checkProfileSwitch` "check[s] local install first". A user with only a remote URL is therefore told to "Uninstall the AI Assistant from Supply Depot", when the right instruction is to clear the remote URL.

The unit test (`{...none, remoteOllamaUrl}` with `ollamaInstalled:false`) models a state that cannot occur in production.

**Evidence.** `admin/app/controllers/ollama_controller.ts:462-464`: `await KVStore.setValue('ai.remoteOllamaUrl', remoteUrl.trim()); ollamaService.installed = true`.

**Fix direction.** Check the remote URL first, or derive `ollamaInstalled` from the presence of a local container.

### B9. minor. Task 6 Step 3. The manual check uses a route that does not exist.

**Evidence.**
- The plan says `POST /api/benchmark/run-system`.
- The real route is `admin/start/routes.ts:794`, `router.post('/run/system', …)`, under `.prefix('/api/benchmark')` (`routes.ts:844`). The plan's URL returns 404, so the step cannot pass as written.

### B10. minor. Task 3 Step 3. `supported_platforms` never reaches user-modified curated rows.

**Claim.** The plan says "sync it even for installed rows". But the sync loop skips `is_user_modified` rows entirely. A curated amd64-only app that the user once edited, such as Translate, keeps `supported_platforms = NULL` forever. It is then shown and installable on arm64, which defeats Task 5's guard.

**Evidence.** `admin/database/seeders/service_seeder.ts:619`: `if (existing && !existing.is_custom && !existing.is_user_modified) {`.

**Fix direction.** Write `supported_platforms` in a separate update with no `is_user_modified` condition.

### B11. minor. Task 4 Step 3. The dev marker check cannot work.

**Claim.** `MARKER_PATH = '/app/storage/.nomad-install-profile'` is absolute. The check writes `storage/.nomad-install-profile` "(dev storage path)", which a dev server never reads. The existing GPU marker has the same hard-coding.

**Evidence.** `admin/app/services/docker_service.ts:1497`: `readFile('/app/storage/.nomad-gpu-type', 'utf8')`.

**Fix direction.** Resolve the path with `app.makePath('storage', …)` or allow an override.

### B12. minor. Task 8 Step 1 / Task 9. CI assumptions not checked against this repo.

**Claims.**
- The arm64 PR job has no fallback when `ubuntu-24.04-arm` is unavailable for this repo's visibility or plan. Only the publish job gets a QEMU fallback, so an unavailable label leaves every PR's check queued and never finishing. **Unverified hypothesis**: repository visibility was not checked.
- The smoke test `require('better-sqlite3')` checks a dependency that the app never imports. The DB client is `mysql2` (`admin/config/database.ts:8`) and no `.ts` file imports `better-sqlite3`. If its prebuild download fails on arm64, the build fails for a package that is not used.

---

## Phase 3: Wi-Fi hotspot

### H1. major. Task 3 (systemd units). Leftover dotfiles stop the agent's path unit for good.

**Claim.** `.path` uses `DirectoryNotEmpty=…/requests`, and the agent "ignore[s] dotfiles". The admin writes `requests/.<id>.tmp` before renaming it.

If a dotfile stays behind (the admin crashes or is restarted between write and rename, or an I/O error occurs), the directory is permanently non-empty while the service has nothing to delete. systemd re-activates the service each time it exits while the condition holds. The service soon hits its start rate limit (default 5 starts per 10 s), and the path unit enters a failed state (`unit-start-limit-hit`). The agent is then dead until someone runs `systemctl reset-failed`, and every Settings request times out.

The same applies to any request the agent cannot delete. **Unverified hypothesis** for the exact systemd retrigger and rate-limit behaviour; man pages are not available here.

**Evidence.** Plan line 43: "admin (write `requests/.<id>.tmp`, mode 0600, then `rename`)". Line 46: "ignore dotfiles". Line 216: "`.path` uses `DirectoryNotEmpty=…`". None of the hostctl tests cover a leftover dotfile.

**Fix direction.** Do one of the following:
- Write temp files to a sibling `requests.tmp/` directory, then rename into `requests/`.
- Have the agent delete dotfiles older than N seconds.

Add a test that a stale `.x.tmp` does not cause a trigger loop.

### H2. major. Spec Goal 3 / Task 6. The hotspot hands an unauthenticated, near-root admin to every Wi-Fi guest.

**Claim.** Auth is off by default (spec Goal 1), and the plan only protects hotspot routes "when Phase 1 auth is enabled". The hotspot exists to let people outside the trusted LAN join: anyone given the Wi-Fi password, such as a classroom or a shelter. Every such client gets the full admin on :8080. That includes custom containers, which may bind any host path not on a short blocklist, and may bind the storage root with no warning at all.

A guest can therefore:
- change the SSID or password and lock everyone out;
- bind `/opt/project-nomad/storage` in a custom app and drive the root hostctl agent directly;
- with the force flag, bind `/usr/local/lib/nomad-hostctl` (only warned on) and replace the script that the root agent executes, which is root code execution on the host.

The plan's D1 says the design needs "no new container privileges" but never addresses who can reach the request directory.

**Evidence.**
- `admin/app/services/custom_app_guard.ts:21`: `SYSTEM_BLOCK_PREFIXES = ['/etc', '/proc', '/sys', '/boot', '/dev', '/run', '/var/run']`.
- `custom_app_guard.ts:100-104`: paths outside the storage root are only `warnings.push(...)`. Paths inside the storage root (including `…/storage/hostctl`) get neither a block nor a warning.
- Plan line 22: "When Phase 1 auth is enabled, every mutating hotspot route is admin-only".

**Fix direction.**
- Require auth to be enabled, or show an explicit acknowledgement, before Enable.
- Block `<storage>/hostctl` and `/usr/local/lib/nomad-hostctl` in `custom_app_guard`.
- Install the agent's code in a root-only path and verify it.

### H3. major. D8 / Task 7 copy. The internet-sharing claim is incomplete about LAN exposure and may be false on Docker hosts.

**Claim, part (a), privacy.** NM `shared` mode masquerades AP clients onto the uplink network. They can reach the owner's whole upstream LAN (router admin page, NAS, printers), not just "the internet". The UI note ("devices on the hotspot can use it too") and D8 understate this.

**Claim, part (b), correctness.** Docker sets the iptables `FORWARD` policy to `DROP`. Docker's own docs say this breaks routing for other interfaces ("Docker on a router"). NM's forwarding accept rules live in a separate nftables table or chain, and a drop in any base chain at the same hook is final. Forwarding from hotspot clients is then probably dropped on every NOMAD host (all of which run Docker). The stated behaviour would be false, and no checklist item tests it: item 12 only checks inbound port publishing. **Unverified hypothesis** for (b).

**Evidence.** Plan line 33 (D8): "Internet sharing is a side effect of NM `shared` mode (it NATs AP clients to the uplink). Accepted". Line 350: "If this server is connected to the internet, devices on the hotspot can use it too." Line 386: checklist 12 covers only `docker ps` port publishing from the LAN.

**Fix direction.** Add checklist items for "client can or cannot reach the uplink LAN and the internet" on both machines, and write the copy from the observed result. Consider `ipv4.method shared` with an explicit nft rule that drops forwarding to RFC1918 uplink subnets, or a NOMAD-only (no forward) design.

### H4. major. Task 1 / Task 4 (eligibility). The default-route rule has holes, and enabling can cut a host's uplink.

**Claims.**
1. Only interfaces whose current connection is non-null count as "in use". A Wi-Fi uplink that is temporarily disconnected (out of range, router rebooting) is eligible. The new profile has `autoconnect yes` and `connection.autoconnect-priority 100`, so after the next reboot it outranks the saved client profile on the same radio. A headless Pi whose only uplink is Wi-Fi then never rejoins its network. This keeps the letter of the spec ("current default route") but breaks its intent.
2. The "field after `dev`" parse of `ip -o route show default` sees only the first nexthop of a multipath default (`… nexthop via A dev eth0 … nexthop via B dev wlan0`).
3. That command reads only the `main` table. Policy-routing defaults (WireGuard `wg-quick` table 51820, Tailscale table 52) are missed.

**Evidence.**
- Plan line 134: "reason precedence … `in_use` (connection non-null and ≠ `nomad-hotspot`)".
- Line 247: "`ip -o route show default` + `ip -6 -o route show default` (field after `dev`)".
- Line 256: `autoconnect yes connection.autoconnect-priority 100`.

**Fix direction.**
- Treat any saved, autoconnect-enabled `802-11-wireless` client profile bound to (or unbound and able to use) the interface as `in_use`, unless the user explicitly overrides.
- Parse every `dev` token.
- Check `ip route show table all type unicast default` (`ip -6` likewise).
- Add tests for the multipath and saved-profile cases.

### H5. minor. Contract timeouts. The admin times out before `nmcli` does.

**Claim.** The admin timeout for apply is 45 s, but `nmcli connection up` waits up to 90 s by default (nmcli `--wait`; **unverified hypothesis** from nmcli documentation). The agent deletes the request before running it, so after the admin times out the apply still completes on the host. The UI reports failure, the user retries, and a second apply is queued.

**Evidence.** Plan line 52: "Admin timeouts: status 10 s, apply 45 s"; line 46: "delete each request **before** running it".

**Fix direction.** Pass `nmcli --wait 30` and set the admin timeout above the agent's worst case. Alternatively, have `status` report "apply in progress".

### H6. minor. Task 4 step 6. The PSK is exposed on the command line.

**Claim.** `nmcli … wifi-sec.psk PASS` puts the password in `/proc/<pid>/cmdline`, which every local user can read while nmcli runs. This contradicts D5's "password is never stored or returned".

**Evidence.** Plan line 256: `… wifi-sec.pmf disable wifi-sec.psk PASS`.

**Fix direction.** Create the profile without a PSK, then set it with `nmcli connection modify … wifi-sec.psk` from a `passwd-file` (`nmcli connection up nomad-hotspot passwd-file <0600 file>`).

### H7. minor. Task 5 / Task 7. Root code is fetched from a mutable branch, and the agent and admin versions can drift.

**Claim.** The hostctl files run as root but are downloaded from `refs/heads/main` of the fork. The UI tells users to run `curl … | sudo bash` from the same moving branch. Nothing pins the agent to the admin version, and the protocol checks only action names (`outdated`), so contract changes inside an action go undetected.

**Evidence.** Plan line 292: `NOMAD_RAW_BASE_URL=…/refs/heads/main`. Line 346: "`curl -fsSL <NOMAD_RAW_BASE_URL>/install/install_hostctl.sh | sudo bash`". Line 319: `outdated` is derived only from the action list.

**Fix direction.** Pin the download to the release tag matching `version.json`, and compare `agent_version` against it.

### H8. minor. D7. Setting the regulatory domain off Raspberry Pi OS may do nothing.

**Claim.** `options cfg80211 ieee80211_regdom=CC` takes effect only when the module loads, which on a running host means the next boot. `iw reg set` is overridden by self-managed drivers (Intel `iwlwifi` LAR), and brcmfmac (Ubuntu on a Pi 5, which has no `raspi-config`) uses its firmware country code. The x86 checklist item 4 only partly covers this. **Unverified hypothesis**.

**Evidence.** Plan line 32 (D7) and line 272 test, which asserts only that the file is written and a command is called.

**Fix direction.** After setting the country, read back `iw reg get` / `regulatoryCountry` and surface a mismatch. Add Ubuntu-on-Pi to the matrix or document it as unsupported.

### H9. minor. Task 4 tests. No test covers a host without NetworkManager installed.

**Claim.** D3 depends on `hotspot.status` returning `networkManager.running=false` on Ubuntu Server. Every test fixture stubs `nmcli`, so a host where `nmcli` is not installed at all (the D3 case) is never exercised. A `set -e`/`pipefail` failure there would turn the D3 UI state into `nm_failed` or a timeout.

**Evidence.** Plan line 264: "Stub `nmcli`, `ip`, `iw`, `raspi-config` as bash functions"; line 28 (D3).

**Fix direction.** Add a `status with no nmcli on PATH` test.

### H10. minor. Contract rules. Path-ancestor trust for a root agent.

**Claim.** The agent rejects only `requests/` or `responses/` being symlinks or resolving outside the root. `/opt/project-nomad` is chowned to the installing user. When the installer runs as a normal user (it uses `sudo` internally), that user can rename `storage` or `storage/hostctl` and plant their own tree, and so feed requests to a root process. The response-pruning `find` also runs in that tree.

**Evidence.** `install/install_nomad.sh:412-413`: `sudo mkdir -p "$NOMAD_DIR"; sudo chown "$(whoami):$(whoami)" "$NOMAD_DIR"`. Plan line 46: "refuse to run if `requests/` or `responses/` is a symlink or resolves outside the root".

**Fix direction.** Require every path component from `/` to the root to be root-owned and not group- or world-writable, or keep the root outside the user-owned tree.

### H11. minor. Phase 1 interplay. Hotspot status is readable by guests under Phase 1.

**Claim.** Under the Phase 1 policy, GETs default to `read` (guest) unless they are listed in `ADMIN_API_GETS`. `GET /api/system/hotspot` returns the SSID, interfaces and routing table, and the hotspot plan does not add it to that list.

**Evidence.** `docs/superpowers/plans/2026-12-06-1-optional-auth.md:106`: an explicit `ADMIN_API_GETS` list. The hotspot plan's line 22 covers only "mutating" routes.

### H12. minor. Task 5 / Task 7. Relocated storage leads to a loop telling the user to reinstall.

**Claim.** The agent watches `/opt/project-nomad/storage/hostctl` unless `--storage` is passed. On a relocated-storage install, the admin sees no `agent.json` and keeps showing "run `curl … | sudo bash`". That same command (with no `--storage`) installs to the wrong path again. The admin already knows the real host path, from the mount inspection or `NOMAD_STORAGE_PATH`, but the copy does not use it.

**Evidence.** `install/management_compose.yaml:42,50` (relocation instructions and `NOMAD_STORAGE_PATH`); plan line 346 (fixed copy without `--storage`).

**Fix direction.** Render `--storage <detected host path>` into the alert.

---

## Cross-plan

### X1. major. Phase 2 Task 10 vs Phase 3 Task 5. The two installer changes contradict each other.

**Claim.** Phase 2 keeps the upstream compose, script and image URLs. Phase 3 adds a fork URL (`NOMAD_RAW_BASE_URL`) "used only for hostctl files". After both land:
- A fresh install fetches its compose file and admin image from upstream (B1) but its root agent from the fork, two code bases with no shared versioning.
- The hotspot Pi checklist needs Phase 2's arm64 images (plan 3 line 374), but those images go to a namespace the fork cannot publish to (B1).
- Both plans rewrite `main` and `ensure_dependencies_installed` (`jq`), so they will conflict when merged.
- If the 16K-page failure (B3) aborts the install, `install_hostctl` is never reached.

**Evidence.**
- `install/install_nomad.sh:33-36` (upstream URLs).
- Plan 3 line 292: "the four existing upstream URLs at `install_nomad.sh:33-36` are left alone".
- Plan 2 lines 515 and 528, and plan 3 line 287: both edit `main`.

**Fix direction.** Choose one base URL and image namespace for the fork (resolving B1 first), and land the shared `install_nomad.sh` changes in a single place.

### X2. minor. Both plans add host-side state through different channels without a shared rule.

Phase 2 uses an installer-written marker that is read-only for the admin. Phase 3 uses a root agent with a writable request directory. That is acceptable, but the spec sentence "Phase 3 depends on the host-access mechanism chosen in phase 2 only if phase 2 introduces one" should be recorded as resolved ("Phase 2 introduces none"). Otherwise a later phase may grow a third mechanism. Phase 3's D2 already invites reuse by Phase 2, which Phase 2 never takes up.

**Evidence.** Spec line 22; plan 3 line 27 (D2); plan 2 line 22 ("no new host mounts").

---

## Verified claims (checked against source, found correct)

- `install_nomad_preflight_test.sh:59` greps for `[[ "${BASH_SOURCE[0]}" == "$0" ]]`, while the installer uses `[ "${BASH_SOURCE:-$0}" = "$0" ]` (`install_nomad.sh` end of file). Plan 2's note that the test fails on main is correct.
- `Dockerfile:4` is pinned by a multi-arch index digest, and `Dockerfile:59-73` handles pmtiles per architecture with SHA256 pins.
- `package-lock.json` has arm64 optional binaries for sharp, esbuild, rollup, swc, lightningcss, tailwind oxide, msgpackr and napi canvas.
- The updater recreates only `admin mysql redis dozzle` (`update-watcher.sh:78`), which supports plan 3's D1.
- The SSID, password, localName and country inputs reach `nmcli` and the dnsmasq/modprobe files only after regex validation on both sides, and JSON is produced with `jq --arg`. No shell-injection path was found in the plan as written.
- `SettingsLayout.tsx:27,37` keys the Models nav entry off `useServiceInstalledStatus(SERVICE_NAMES.OLLAMA)`, as plan 2 Task 7 claims.
