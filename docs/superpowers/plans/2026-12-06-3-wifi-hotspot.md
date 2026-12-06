# Wi-Fi Hotspot Mode Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An opt-in Settings page that turns the host's spare Wi-Fi interface into a WPA2 access point (user SSID/password, DHCP, `nomad.lan` resolving to the server), never touching an interface that carries a default route, with a host CLI to switch it off.

**Architecture:** A small, generic **host-control agent** (`nomad-hostctl`, bash + jq + nmcli) is installed on the host as a path-activated systemd oneshot. The admin container talks to it through a file-based request/response directory inside the storage folder it already mounts (`/app/storage/hostctl` = `/opt/project-nomad/storage/hostctl`), so no compose change, no new image and no new container privileges are needed. The agent's `hotspot.*` actions drive NetworkManager's `shared` mode (NM runs dnsmasq for DHCP and DNS; a drop-in maps the local name to the AP address). Eligibility, validation and subnet choice are pure functions in `admin/app/utils/`, re-checked on the host before any change.

**Tech Stack:** AdonisJS 6 / TypeScript, VineJS, React + Inertia + TanStack Query, `node:test`; host side bash 5, jq, NetworkManager ≥ 1.30 (`nmcli`), systemd path units, iproute2.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Goal 3, Global constraints)

## Global Constraints

- Opt-in: **off by default**; nothing on the host network changes until the user presses Enable in Settings. Installing the agent alone must change no network state (invisible to existing installs).
- Never touch the interface carrying the host's current default route (IPv4 **or** IPv6), checked in the admin **and** again on the host immediately before acting.
- No internet at runtime: everything works fully offline once installed.
- Host-level actions go through an explicit, narrow mechanism; never mount the whole host. (See Decision D1 for why this is a host agent rather than a new `install/sidecar-*`.)
- Pure decision logic in `admin/app/utils/*`, unit-tested with `node:test` in `admin/tests/unit/*.spec.ts` (`npm run test:unit` in `admin/`).
- Settings stay in `KVStore` where they are app settings; hotspot config is host state and lives on the host (D5).
- Docs under `admin/docs/` plus a README/FAQ line.
- When Phase 1 auth is enabled, every mutating hotspot route is admin-only (it sits under `/api/system`, which Phase 1 protects for mutating methods).

## Decisions (planner's calls, with reasons)

- **D1 – Host agent, not a sidecar.** NM is controlled over the host's D-Bus system bus. A sidecar would need `/run/dbus/system_bus_socket` as uid 0, which is root-equivalent on the host (it can call `org.freedesktop.systemd1`), would be a long-running root process, needs a new multi-arch image and a compose edit on every existing install (the in-UI updater only recreates `admin mysql redis dozzle`, `install/sidecar-updater/update-watcher.sh:78`, and never rewrites the host compose file), and its recovery path (`docker exec`) dies with Docker. A path-activated oneshot runs only when a request file appears, has one input surface (a JSON file it validates field by field), needs no new container privileges, and its CLI works with Docker stopped — the recovery requirement. NM persists the AP profile across reboots by itself, so no daemon is needed at boot.
- **D2 – Generic contract for reuse by Phase 2.** The agent is an action dispatcher (`hostctl/actions/*.sh`), advertising its actions in `agent.json`. Phase 2 (or later) adds actions without new plumbing; the admin side is a generic `HostCtlService.request(action, params, timeoutMs)`.
- **D3 – NetworkManager only.** Raspberry Pi OS Bookworm and Ubuntu/Debian desktop use NM. Ubuntu Server (netplan → systemd-networkd) and plain Debian (ifupdown) do not; the agent reports `networkManager.running=false` and the UI links to docs explaining how to install `network-manager` and leave the wired uplink on networkd. The agent never installs or reconfigures NM itself (doing so could cut the uplink).
- **D4 – 2.4 GHz only, channel 1/6/11 (default 6), WPA2-PSK (RSN/CCMP), PMF disabled, IPv6 disabled on the AP.** 2.4 GHz channels 1–11 are legal everywhere and avoid DFS/regdomain failures; PMF off is required for Pi brcmfmac AP mode. No open networks.
- **D5 – Host is the source of truth.** The NM profile `nomad-hotspot` plus `/etc/nomad/hotspot.json` (non-secret fields) hold the config; `hotspot.status` reports it. No KVStore keys and no DB migration. The password is never stored by the admin and never returned by the agent; "leave blank to keep" on edit.
- **D6 – AP subnet** chosen by the admin from a fixed list `['10.42.0.1/24', '10.43.0.1/24', '192.168.242.1/24']`, first that overlaps no existing IPv4 route on another interface (10.42/16 is also k3s's default, hence the fallbacks); the host accepts only addresses from the same list.
- **D7 – Regulatory country is required** on first enable. On Raspberry Pi OS the agent calls `raspi-config nonint do_wifi_country CC` (persists and clears the rfkill soft-block Pi OS applies until a country is set); elsewhere it writes `/etc/modprobe.d/nomad-wifi-regdom.conf` (`options cfg80211 ieee80211_regdom=CC`) and runs `iw reg set CC` if `iw` exists. Always then `nmcli radio wifi on`.
- **D8 – Internet sharing is a side effect of NM `shared` mode** (it NATs AP clients to the uplink). Accepted and stated in the UI and docs; client isolation is a follow-up, not in this plan.
- **D9 – Recovery:** `sudo nomad-hostctl hotspot disable` on the host; on a headless Pi, creating an empty file `nomad-hotspot-off` on the boot partition (`/boot/firmware/` or `/boot/`) disables the hotspot at next boot.

## Contract (admin ⇄ host agent), version 1

Root: container `/app/storage/hostctl/`, host `${NOMAD_STORAGE}/hostctl/` (default `/opt/project-nomad/storage/hostctl/`).

| Path | Writer | Content |
|---|---|---|
| `agent.json` | agent (each run + at boot) | `{"v":1,"agent_version":"1.0.0","actions":["hotspot.status","hotspot.apply","hotspot.disable"],"updated_at":ISO}` |
| `requests/<id>.json` | admin (write `requests/.<id>.tmp`, mode 0600, then `rename`) | `{"v":1,"id":<uuid v4>,"action":string,"params":object,"requested_at":ISO}`; ≤ 16 KiB |
| `responses/<id>.json` | agent (`mktemp` in `responses/`, then `mv -T`) | `{"v":1,"id","action","ok":true,"result":object,"finished_at"}` or `{"v":1,"id","action","ok":false,"error":{"code":ErrorCode,"message":string},"finished_at"}` |

Agent rules: ignore dotfiles; reject a request that is a symlink, not a regular file, > 16 KiB, invalid JSON, `v≠1`, or whose `id` is not `^[0-9a-f-]{36}$` or differs from the filename; delete each request **before** running it; answer `expired` if the file's mtime is > 120 s old; refuse to run if `requests/` or `responses/` is a symlink or resolves outside the root; prune responses older than 1 h. Admin deletes a response after reading it.

`ErrorCode` = `bad_request | unknown_action | expired | nm_missing | dnsmasq_missing | interface_not_found | interface_default_route | interface_in_use | interface_unmanaged | no_ap_support | password_required | subnet_invalid | country_invalid | nm_failed`.

`hotspot.status` params `{}` → result `HostNetworkFacts`. `hotspot.apply` params `HotspotApplyParams` → result `HostNetworkFacts` (after change). `hotspot.disable` params `{}` → result `HostNetworkFacts`.

Admin timeouts: status 10 s, apply 45 s, disable 20 s. Poll interval 250 ms.

## Review Focus

1. **Phone with mobile data on:** Android/iOS treat an internet-less Wi-Fi as unvalidated and send DNS over cellular, so `nomad.lan` fails while the IP works — the UI and docs must always show the IP URL next to the name (`buildAccessUrls` test in Task 1).
2. **A `.local` name:** phones resolve `.local` via mDNS and never ask dnsmasq — reject it with a clear message (Task 1 test; host regex in Task 4 test).
3. **Wi-Fi that is a client with a secondary default route** (eth metric 100 + wlan metric 600): the Wi-Fi interface is still a default-route interface and must be refused on both sides (Task 1 and Task 4 tests).
4. **SSID/password containing shell or keyfile metacharacters** (`"`, `'`, `;`, `$(reboot)`, `\`, spaces): must reach `nmcli` as one literal argument each (Task 4 test with a recording `nmcli` stub).
5. **Stale request processed later** (apply written while the agent wasn't installed, or just before a reboot): must not reconfigure the network minutes later — `expired` (Task 3 test) and the admin deletes its own unanswered request on timeout (Task 2 test).

---

## File Structure

Admin (container):
- `admin/types/hotspot.ts` — `HostNetworkFacts`, `HotspotApplyParams`, `HotspotConfigInput`, `InterfaceEligibility`, `HotspotStatusResponse`, `HostCtlErrorCode`.
- `admin/constants/wifi.ts` — `WIFI_COUNTRY_CODES` (ISO 3166-1 alpha-2), `HOTSPOT_CHANNELS = [1, 6, 11]`, `HOTSPOT_SUBNET_CANDIDATES`, `HOTSPOT_CONNECTION_NAME = 'nomad-hotspot'`, `DEFAULT_LOCAL_NAME = 'nomad.lan'`.
- `admin/app/utils/hotspot.ts` — pure validation, eligibility, subnet choice, access URLs.
- `admin/app/utils/host_ctl_protocol.ts` — pure request building / response + agent-info parsing.
- `admin/app/services/host_ctl_service.ts` — file-RPC client (generic, reusable).
- `admin/app/services/hotspot_service.ts` — status/apply/disable orchestration.
- `admin/app/validators/hotspot.ts`, `admin/app/controllers/hotspot_controller.ts`, routes in `admin/start/routes.ts`.
- `admin/inertia/pages/settings/hotspot.tsx`, nav entry in `admin/inertia/layouts/SettingsLayout.tsx`, client methods in `admin/inertia/lib/api.ts`.
- Tests: `admin/tests/unit/hotspot.spec.ts`, `host_ctl_protocol.spec.ts`, `host_ctl_service.spec.ts`, `hotspot_service.spec.ts`.

Host (installed to `/usr/local/lib/nomad-hostctl/`, CLI symlinked to `/usr/local/sbin/nomad-hostctl`):
- `install/hostctl/nomad-hostctl` — dispatcher + CLI.
- `install/hostctl/actions/hotspot.sh` — hotspot actions.
- `install/hostctl/systemd/nomad-hostctl.path`, `nomad-hostctl.service`, `nomad-hostctl-boot.service`.
- `install/install_hostctl.sh` — standalone installer (also called by `install_nomad.sh`).
- Tests: `install/tests/hostctl_test.sh`, `install/tests/hostctl_hotspot_test.sh`.

Docs: `admin/docs/hotspot.md`, `admin/docs/faq.md`, `README.md`.

---

### Task 1: Pure hotspot logic (types, constants, utils)

**Files:**
- Create: `admin/types/hotspot.ts`, `admin/constants/wifi.ts`, `admin/app/utils/hotspot.ts`
- Test: `admin/tests/unit/hotspot.spec.ts`

**Interfaces:**
- Produces (types, `admin/types/hotspot.ts`):
  ```ts
  export type HostCtlErrorCode = 'bad_request' | 'unknown_action' | 'expired' | 'nm_missing' | 'dnsmasq_missing'
    | 'interface_not_found' | 'interface_default_route' | 'interface_in_use' | 'interface_unmanaged'
    | 'no_ap_support' | 'password_required' | 'subnet_invalid' | 'country_invalid' | 'nm_failed'
  export interface HostNetworkFacts {
    networkManager: { running: boolean; version: string | null }
    dnsmasqAvailable: boolean
    devices: Array<{ name: string; type: string; state: string; connection: string | null; apCapable: boolean }>
    defaultRouteInterfaces: string[]           // union of IPv4 and IPv6 default routes
    ipv4Routes: Array<{ dst: string; dev: string }>  // non-default, CIDR form
    regulatoryCountry: string | null
    wifiRadioEnabled: boolean
    isRaspberryPi: boolean
    hotspot: null | { interface: string; ssid: string; country: string; localName: string;
                      channel: number; address: string; active: boolean }
  }
  export interface HotspotConfigInput { interface: string; ssid: string; password?: string;
    country: string; localName: string; channel: number }
  export interface HotspotApplyParams extends HotspotConfigInput { address: string }
  export type IneligibleReason = 'default_route' | 'unmanaged' | 'no_ap_support' | 'in_use'
  export interface InterfaceEligibility { name: string; eligible: boolean; reason: IneligibleReason | null; connection: string | null }
  export interface HotspotStatusResponse {
    agent: 'not_installed' | 'outdated' | 'timeout' | 'ok'
    facts: HostNetworkFacts | null
    interfaces: InterfaceEligibility[]
    suggestedAddress: string | null
  }
  ```
- Produces (`admin/app/utils/hotspot.ts`):
  - `validateHotspotConfig(input: HotspotConfigInput, opts: { passwordRequired: boolean }): { ok: true; value: HotspotConfigInput } | { ok: false; errors: Partial<Record<keyof HotspotConfigInput, string>> }`
  - `evaluateWifiInterfaces(facts: HostNetworkFacts): InterfaceEligibility[]`
  - `chooseHotspotSubnet(routes: HostNetworkFacts['ipv4Routes'], hotspotInterface: string): string | null`
  - `buildAccessUrls(localName: string, address: string, port: string): string[]`
  - `describeIneligibility(reason: IneligibleReason): string`

Rules the implementer cannot guess:
- SSID `^[\x20-\x7E]{1,32}$`; password `^[\x20-\x7E]{8,63}$` (absent/empty allowed only when `passwordRequired` is false); country ∈ `WIFI_COUNTRY_CODES` (upper-cased before check; `00` never valid); channel ∈ `HOTSPOT_CHANNELS`; interface `^[A-Za-z0-9_.-]{1,15}$`.
- localName: lower-cased; ≥ 2 labels; each label `^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`; total ≤ 253; last label must not be `local` (message: "Names ending in .local are resolved by phones over mDNS, not by the hotspot. Use .lan or .home.arpa.").
- `evaluateWifiInterfaces`: only `type === 'wifi'` devices are listed; reason precedence `default_route` → `unmanaged` (state `unmanaged`) → `no_ap_support` → `in_use` (connection non-null and ≠ `nomad-hotspot`).
- `chooseHotspotSubnet`: first candidate whose /24 overlaps no route whose `dev` ≠ `hotspotInterface`; overlap = either network contains the other's network address.
- `buildAccessUrls`: `[http://<localName>:<port>, http://<address-without-prefix>:<port>]`; omit `:<port>` when port is `''` or `'80'`.

- [ ] **Step 1: Write the failing tests** in `admin/tests/unit/hotspot.spec.ts`:

```ts
test('validate: accepts a well-formed config and upper-cases country', ...)
  // { interface:'wlan0', ssid:'NOMAD', password:'correcthorse', country:'gb', localName:'NOMAD.lan', channel:6 }
  // → ok, value.country === 'GB', value.localName === 'nomad.lan'
test('validate: rejects 33-char SSID, 7- and 64-char passwords, channel 3, country "00" and "XX"', ...)
test('validate: password may be omitted only when passwordRequired=false', ...)
test('validate: rejects .local names with the mDNS message', ...)   // 'nomad.local' → errors.localName matches /mDNS/
test('validate: rejects single-label "nomad" and label "-bad-.lan"', ...)
test('eligibility: wlan0 eligible when eth0 holds the default route', ...)
test('eligibility: wlan0 refused as default_route when it also has a secondary default route', ...)
  // defaultRouteInterfaces: ['eth0','wlan0'] → wlan0 { eligible:false, reason:'default_route' }
test('eligibility: IPv6-only default route on wlan0 is still default_route', ...)
test('eligibility: precedence default_route > unmanaged > no_ap_support > in_use', ...)
test('eligibility: own nomad-hotspot connection is not in_use; ethernet devices are not listed', ...)
test('subnet: picks 10.42.0.1/24 on a 192.168.1.0/24 LAN', ...)
test('subnet: skips 10.42.0.0/16 (k3s) and an uplink 10.43.0.0/24, returns 192.168.242.1/24', ...)
test('subnet: ignores routes on the hotspot interface itself', ...)
test('subnet: returns null when every candidate collides', ...)
test('access urls: name and IP, port kept for 8080, dropped for 80', ...)
  // buildAccessUrls('nomad.lan','10.42.0.1/24','8080') → ['http://nomad.lan:8080','http://10.42.0.1:8080']
```

- [ ] **Step 2: Run** `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/hotspot.spec.ts` — Expected: FAIL, module not found.
- [ ] **Step 3: Implement** the types, constants and functions above. `WIFI_COUNTRY_CODES` is the full ISO 3166-1 alpha-2 list as a `readonly string[]`; the UI renders names with `Intl.DisplayNames`.
- [ ] **Step 4: Run** the same command — Expected: PASS. Then `npm run typecheck` — Expected: no errors.
- [ ] **Step 5: Commit** `git add admin/types/hotspot.ts admin/constants/wifi.ts admin/app/utils/hotspot.ts admin/tests/unit/hotspot.spec.ts && git commit -m "feat(hotspot): pure validation, interface eligibility and subnet choice"`

---

### Task 2: Generic host-control client (admin side)

**Files:**
- Create: `admin/app/utils/host_ctl_protocol.ts`, `admin/app/services/host_ctl_service.ts`
- Test: `admin/tests/unit/host_ctl_protocol.spec.ts`, `admin/tests/unit/host_ctl_service.spec.ts`

**Interfaces:**
- Consumes: `HostCtlErrorCode` (Task 1).
- Produces:
  - `export interface AgentInfo { v: 1; agentVersion: string; actions: string[]; updatedAt: string }`
  - `export type HostCtlResult<T> = { ok: true; result: T } | { ok: false; error: { code: HostCtlErrorCode | 'not_installed' | 'timeout' | 'io_error'; message: string } }`
  - `buildRequest(action: string, params: object, id: string, now: Date): string` (JSON text)
  - `parseResponse(text: string, expectedId: string): HostCtlResult<unknown>` — malformed/mismatched id → `{ ok:false, error:{ code:'bad_request' } }`
  - `parseAgentInfo(text: string): AgentInfo | null`
  - `class HostCtlService { constructor(rootDir = '/app/storage/hostctl', opts = { pollMs: 250 }); getAgentInfo(): Promise<AgentInfo | null>; request<T>(action: string, params: object, timeoutMs: number): Promise<HostCtlResult<T>> }`

Behaviour: `request` returns `not_installed` without writing when `agent.json` is missing; creates `requests/`/`responses/` if absent; writes `requests/.<id>.tmp` (mode 0600) then renames; polls `responses/<id>.json`; deletes the response after reading; on timeout deletes its own request file if still present and returns `timeout`.

- [ ] **Step 1: Write failing tests.**
  - protocol: `buildRequest` round-trips `{v:1,id,action,params,requested_at}`; `parseResponse` accepts ok and error shapes, rejects wrong id, `v:2`, non-JSON; `parseAgentInfo` maps snake_case, returns null on missing `actions`.
  - service (temp dir via `fs.mkdtemp`, a fake agent implemented in the test that watches `requests/` with a `setInterval` and writes a response):
    ```ts
    test('request: not_installed when agent.json absent, and no request file written', ...)
    test('request: writes via dotfile+rename, request file mode is 0600', ...)
    test('request: returns the agent result and deletes the response file', ...)
    test('request: on timeout returns timeout and removes its own unanswered request', ...) // timeoutMs: 300
    test('request: ignores a response for a different id', ...)
    ```
- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/host_ctl_*.spec.ts` — Expected: FAIL.
- [ ] **Step 3: Implement** both files (ids from `crypto.randomUUID()`; `fs/promises` only; log via `@adonisjs/core/services/logger` in the service, never log params).
- [ ] **Step 4: Run** tests — Expected: PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(hostctl): file-based request/response client for host actions"`

---

### Task 3: Host agent dispatcher and systemd units

**Files:**
- Create: `install/hostctl/nomad-hostctl`, `install/hostctl/systemd/nomad-hostctl.path`, `install/hostctl/systemd/nomad-hostctl.service`, `install/hostctl/systemd/nomad-hostctl-boot.service`
- Test: `install/tests/hostctl_test.sh`

**Interfaces:**
- Consumes: the Contract section (exact paths, shapes, rules).
- Produces:
  - CLI: `nomad-hostctl process` (handle all pending requests), `nomad-hostctl boot` (write agent.json, honour boot-flag), `nomad-hostctl agent-info`, `nomad-hostctl hotspot status|disable` (delegates to Task 4 functions, prints JSON).
  - Environment overrides for tests: `HOSTCTL_ROOT` (default from `/etc/nomad/hostctl.env` `NOMAD_STORAGE` + `/hostctl`), `HOSTCTL_LIB_DIR`, `HOSTCTL_SOURCE_ONLY=1` (define functions, don't run main).
  - Bash functions: `hostctl_handle_request <file>`, `hostctl_respond_ok <id> <action> <result-json>`, `hostctl_respond_err <id> <action> <code> <message>`, `hostctl_write_agent_info`, and action registration: each `actions/*.sh` defines `hostctl_action_<name_with_underscores>` (e.g. `hostctl_action_hotspot_apply <params-json>`), and `HOSTCTL_ACTIONS` is derived from the defined functions.
- Units: `.path` uses `DirectoryNotEmpty=${NOMAD_STORAGE}/hostctl/requests` and `MakeDirectory=yes`; `.service` is `Type=oneshot`, `ExecStart=/usr/local/sbin/nomad-hostctl process`, `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes`; `-boot.service` is `Type=oneshot`, `After=NetworkManager.service`, `WantedBy=multi-user.target`, `ExecStart=/usr/local/sbin/nomad-hostctl boot`. The installer (Task 5) substitutes `${NOMAD_STORAGE}`.

All JSON is produced with `jq -n --arg/--argjson` (never string concatenation); responses are written with `mktemp "$root/responses/.resp.XXXXXX"` then `mv -T`.

- [ ] **Step 1: Write failing tests** in `install/tests/hostctl_test.sh` (same harness style as `install/tests/install_nomad_preflight_test.sh`: `fail`/`pass`, temp `HOSTCTL_ROOT`, a test-only action file defining `hostctl_action_test_echo` that returns its params):
  - `process answers a valid request and deletes it` — response has `ok:true`, `result` equals params.
  - `unknown action → ok:false code unknown_action`.
  - `id/filename mismatch, v:2, invalid JSON, 17 KiB file → bad_request` (or no response when the id is unusable; the request is still deleted).
  - `request older than 120 s (touch -d '-5 min') → expired, action not run` (action writes a marker file; assert absent).
  - `symlinked request file is deleted and not read` (symlink → a file outside root containing a valid request; assert no response).
  - `pre-existing symlink at responses/<id>.json is replaced, its target untouched`.
  - `responses/ being a symlink → process exits non-zero and writes nothing`.
  - `dotfiles in requests/ are ignored`.
  - `agent-info lists registered actions, including test.echo`.
- [ ] **Step 2: Run** `bash install/tests/hostctl_test.sh` — Expected: `not ok` lines, exit 1.
- [ ] **Step 3: Implement** `nomad-hostctl` and the three unit files.
- [ ] **Step 4: Run** `bash install/tests/hostctl_test.sh` and `shellcheck install/hostctl/nomad-hostctl` — Expected: all `ok`, exit 0, no shellcheck errors.
- [ ] **Step 5: Commit** `git commit -m "feat(hostctl): path-activated host agent with file request contract"`

---

### Task 4: Hotspot host actions

**Files:**
- Create: `install/hostctl/actions/hotspot.sh`
- Test: `install/tests/hostctl_hotspot_test.sh`

**Interfaces:**
- Consumes: dispatcher functions (Task 3); `HostNetworkFacts` / `HotspotApplyParams` JSON shapes and error codes (Task 1).
- Produces: `hostctl_action_hotspot_status`, `hostctl_action_hotspot_apply <params>`, `hostctl_action_hotspot_disable`, `hotspot_boot_flag_check` (called by `nomad-hostctl boot`), `hotspot_default_route_ifaces` (prints one iface per line). Test overrides: `NM_DNSMASQ_DIR` (default `/etc/NetworkManager/dnsmasq-shared.d`), `NOMAD_ETC_DIR` (default `/etc/nomad`), `MODPROBE_DIR`, `BOOT_FLAG_PATHS` (default `/boot/firmware/nomad-hotspot-off /boot/nomad-hotspot-off`).

Facts sources: `nmcli -t -f RUNNING,VERSION general`; `nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device`; `nmcli -g WIFI-PROPERTIES.AP device show <dev>` (`yes` → apCapable); `ip -o route show default` + `ip -6 -o route show default` (field after `dev`); `ip -o -4 route show` minus defaults; `command -v dnsmasq`; `iw reg get` if present; `nmcli radio wifi`; `/proc/device-tree/model` contains `Raspberry Pi`; hotspot block from `/etc/nomad/hotspot.json` + `nmcli -t -f GENERAL.STATE connection show nomad-hotspot`.

Apply sequence (each step's failure → `nm_failed` with the last 5 lines of nmcli stderr, after rollback):
1. Re-validate every param with the same regexes as Task 1 (`address` ∈ the D6 list → else `subnet_invalid`; country `^[A-Z]{2}$` and ≠ `00` → else `country_invalid`; localName rejects `.local`).
2. NM running → else `nm_missing`; dnsmasq present → else `dnsmasq_missing`; device exists and is wifi → else `interface_not_found`; iface not in `hotspot_default_route_ifaces` → else `interface_default_route`; state ≠ unmanaged → else `interface_unmanaged`; AP capable → else `no_ap_support`; connection empty or `nomad-hotspot` → else `interface_in_use`.
3. Password absent: read existing via `nmcli -s -g 802-11-wireless-security.psk connection show nomad-hotspot`; none → `password_required`.
4. Set country (D7), then `nmcli radio wifi on`.
5. Write `${NM_DNSMASQ_DIR}/nomad-hotspot.conf` containing exactly `address=/<localName>/<address-without-prefix>`.
6. If `nomad-hotspot` exists, rename it to `nomad-hotspot-prev`. Add the new profile with one argv element per value:
   `nmcli connection add type wifi ifname IF con-name nomad-hotspot autoconnect yes connection.autoconnect-priority 100 ssid SSID 802-11-wireless.mode ap 802-11-wireless.band bg 802-11-wireless.channel CH ipv4.method shared ipv4.addresses ADDR ipv6.method disabled wifi-sec.key-mgmt wpa-psk wifi-sec.proto rsn wifi-sec.pairwise ccmp wifi-sec.group ccmp wifi-sec.pmf disable wifi-sec.psk PASS`
   then `nmcli connection up nomad-hotspot`.
7. Success → delete `nomad-hotspot-prev`, write `${NOMAD_ETC_DIR}/hotspot.json` (interface, ssid, country, localName, channel, address; mode 0644, no password), return status facts. Failure → delete new profile, rename `-prev` back and `up` it (if it existed, else remove the dnsmasq drop-in), return `nm_failed`.

Disable: delete `nomad-hotspot` and `nomad-hotspot-prev` profiles only (never any other profile), remove the drop-in and `hotspot.json`, keep the country file; succeed if nothing was configured.

Boot flag: if any path in `BOOT_FLAG_PATHS` exists, run disable and rename the file to `<name>.done`.

- [ ] **Step 1: Write failing tests** in `install/tests/hostctl_hotspot_test.sh`. Stub `nmcli`, `ip`, `iw`, `raspi-config` as bash functions that append `printf '%q ' "$@"` lines to a log and return canned output; facts fixture: `eth0` ethernet connected (default route), `wlan0` wifi disconnected AP-capable.
  - `status emits facts JSON matching HostNetworkFacts keys` (`jq -e` on each key).
  - `apply refuses wlan0 when ip -6 shows a default route via wlan0 → interface_default_route, no nmcli connection add logged`.
  - `apply refuses wlan0 with connection "HomeWiFi" → interface_in_use`.
  - `apply passes SSID 'a"b;$(reboot) c' and password "p'w\\d \$HOME" as single literal argv elements` (assert exact `%q` line in log).
  - `apply rejects address 10.99.0.1/24 → subnet_invalid; localName nomad.local → bad_request`.
  - `apply writes drop-in "address=/nomad.lan/10.42.0.1" and hotspot.json without the password`.
  - `apply without password and no existing profile → password_required; with existing profile reuses its psk`.
  - `apply on a Pi (raspi-config present) calls raspi-config nonint do_wifi_country GB; elsewhere writes modprobe conf with ieee80211_regdom=GB`.
  - `failed "connection up" restores nomad-hotspot-prev and brings it up`.
  - `disable deletes only nomad-hotspot* profiles and the drop-in`.
  - `boot flag present → disable runs and flag is renamed .done`.
- [ ] **Step 2: Run** `bash install/tests/hostctl_hotspot_test.sh` — Expected: failures, exit 1.
- [ ] **Step 3: Implement** `install/hostctl/actions/hotspot.sh`.
- [ ] **Step 4: Run** both host test scripts and `shellcheck install/hostctl/actions/hotspot.sh` — Expected: all `ok`, exit 0.
- [ ] **Step 5: Commit** `git commit -m "feat(hostctl): NetworkManager hotspot actions with default-route guard and rollback"`

---

### Task 5: Installing the agent (new and existing installs)

**Files:**
- Create: `install/install_hostctl.sh`
- Modify: `install/install_nomad.sh` (constants near line 33; `ensure_dependencies_installed` at 121; `main` at ~760), `install/uninstall_nomad.sh`
- Test: extend `install/tests/hostctl_test.sh` with an installer section

**Interfaces:**
- Produces: `install_hostctl.sh [--from-dir <repo>/install] [--storage <path>]`; functions `hostctl_install_files`, `hostctl_render_units <storage>`, `hostctl_enable_units`. Sourcing guard `INSTALL_HOSTCTL_SOURCE_ONLY=1`; `DESTDIR` prefix honoured for tests.
- New constant in `install_nomad.sh`: `NOMAD_RAW_BASE_URL="${NOMAD_RAW_BASE_URL:-https://raw.githubusercontent.com/jamesjohnu/project-nomad_usplusaiV2/refs/heads/main}"`, used only for hostctl files (the four existing upstream URLs at `install_nomad.sh:33-36` are left alone).

Behaviour: installs `jq` if missing (also added to `ensure_dependencies_installed`); copies `nomad-hostctl` and `actions/` to `/usr/local/lib/nomad-hostctl/` (0755/0644, root-owned), symlinks `/usr/local/sbin/nomad-hostctl`; writes `/etc/nomad/hostctl.env` with `NOMAD_STORAGE=<path>` (default `/opt/project-nomad/storage`; with `--storage` for relocated storage); renders units with that path into `/etc/systemd/system/`; `systemctl daemon-reload && systemctl enable --now nomad-hostctl.path nomad-hostctl-boot.service`; prints a warning (not an error) if `nmcli` is absent. Changes no network state. `install_nomad.sh` runs it after `start_management_containers`. `uninstall_nomad.sh` runs `nomad-hostctl hotspot disable`, disables and removes the units, `/usr/local/lib/nomad-hostctl`, the symlink and `/etc/nomad/hostctl.env`.

- [ ] **Step 1: Write failing tests**: with `DESTDIR=$tmp` and `--from-dir install --storage /mnt/Data/nomad`, assert files exist with the right modes, the `.path` unit contains `DirectoryNotEmpty=/mnt/Data/nomad/hostctl/requests`, `hostctl.env` contains `NOMAD_STORAGE=/mnt/Data/nomad`, `systemctl` stub was called with `enable --now nomad-hostctl.path nomad-hostctl-boot.service`, and no `nmcli` call was logged.
- [ ] **Step 2: Run** `bash install/tests/hostctl_test.sh` — Expected: new cases fail.
- [ ] **Step 3: Implement** `install_hostctl.sh` and the installer/uninstaller edits.
- [ ] **Step 4: Run** `bash install/tests/hostctl_test.sh && bash install/tests/install_nomad_preflight_test.sh` — Expected: all `ok` (preflight test must still pass).
- [ ] **Step 5: Commit** `git commit -m "feat(install): install host control agent; standalone script for existing installs"`

---

### Task 6: Hotspot service, controller, routes, API client

**Files:**
- Create: `admin/app/services/hotspot_service.ts`, `admin/app/validators/hotspot.ts`, `admin/app/controllers/hotspot_controller.ts`
- Modify: `admin/start/routes.ts` (settings page group ~line 140; `/api/system` group ~line 676), `admin/inertia/lib/api.ts`
- Test: `admin/tests/unit/hotspot_service.spec.ts`

**Interfaces:**
- Consumes: Task 1 utils/types; `HostCtlService` (Task 2).
- Produces:
  - `class HotspotService { constructor(hostCtl: HostCtlService); getStatus(): Promise<HotspotStatusResponse>; apply(input: HotspotConfigInput): Promise<{ ok: true; status: HotspotStatusResponse } | { ok: false; code: string; message: string; fieldErrors?: Record<string, string> }>; disable(): Promise<same shape> }`
  - Routes: `GET /settings/hotspot` → `HotspotController.page` (renders `settings/hotspot`); `GET /api/system/hotspot` → `status`; `POST /api/system/hotspot` → `apply` (body `HotspotConfigInput`, validator `applyHotspotValidator`); `POST /api/system/hotspot/disable` → `disable`. All wrapped in `documented(...)` with tag `system`.
  - HTTP mapping: validation → 422 `{ success:false, errors }`; `not_installed`/`outdated` → 503; `timeout` → 504; host error codes → 409 `{ success:false, code, error }`; success → 200 `{ success:true, status }`.
  - `api.ts`: `getHotspotStatus()`, `applyHotspot(input)`, `disableHotspot()` using `catchInternal` like neighbours.

`getStatus`: agent missing → `not_installed`; agent lacks any of the three hotspot actions → `outdated`; else `hotspot.status` (10 s) → `facts`, `interfaces = evaluateWifiInterfaces(facts)`, `suggestedAddress = facts.hotspot?.address ?? chooseHotspotSubnet(...)`. `apply`: `validateHotspotConfig(input, { passwordRequired: facts.hotspot === null })`; chosen interface must be eligible in fresh facts (else 409 with the reason); address = existing hotspot address if the interface is unchanged, else `chooseHotspotSubnet` (null → 409 `subnet_invalid` "No free private subnet…"); send `hotspot.apply` (45 s).

- [ ] **Step 1: Write failing tests** with a fake `HostCtlService` (object with `getAgentInfo`/`request` returning canned values; record calls):
  - `getStatus → not_installed when agent info null; outdated when actions lack hotspot.apply`.
  - `getStatus computes interfaces and suggestedAddress from facts`.
  - `apply rejects ineligible interface without calling hotspot.apply`.
  - `apply requires password only on first enable`.
  - `apply keeps existing address when re-applying on the same interface`.
  - `apply passes host error code through (interface_default_route)`.
  - `apply maps timeout to { ok:false, code:'timeout' }`.
- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/hotspot_service.spec.ts` — Expected: FAIL.
- [ ] **Step 3: Implement** service, validator (vine shape only: strings/number; semantics come from `validateHotspotConfig`), controller and routes.
- [ ] **Step 4: Run** `npm run test:unit && npm run typecheck && npm run lint` — Expected: all pass.
- [ ] **Step 5: Commit** `git commit -m "feat(hotspot): status/apply/disable API backed by host agent"`

---

### Task 7: Settings page

**Files:**
- Create: `admin/inertia/pages/settings/hotspot.tsx`
- Modify: `admin/inertia/layouts/SettingsLayout.tsx:36-62` (add `{ name: 'Wi-Fi Hotspot', href: '/settings/hotspot', icon: IconWifi }` after "Maps Manager")

**Interfaces:**
- Consumes: `api.getHotspotStatus/applyHotspot/disableHotspot` (Task 6); `HotspotStatusResponse`, `describeIneligibility`, `buildAccessUrls`, `validateHotspotConfig` (Task 1, imported for instant client feedback as `advanced.tsx` mirrors its backend validation); `WIFI_COUNTRY_CODES`, `HOTSPOT_CHANNELS`, `DEFAULT_LOCAL_NAME`.

Page states (copy is fixed here):
- `not_installed` / `outdated`: Alert "The hotspot needs NOMAD's host helper. On the server, run: `curl -fsSL <NOMAD_RAW_BASE_URL>/install/install_hostctl.sh | sudo bash`" with a link to `/docs/hotspot`.
- `timeout`: Alert "The host helper did not answer. Check `systemctl status nomad-hostctl.path` on the server."
- `networkManager.running === false`: Alert "This server's networking isn't managed by NetworkManager, which the hotspot needs." + docs link.
- No eligible interface: list each Wi-Fi interface with `describeIneligibility(reason)`; if there are none at all: "No Wi-Fi adapter found."
- Form: interface select (ineligible options disabled with reason), SSID, password (show/hide; placeholder "Unchanged" when configured), country select (prefilled from `hotspot.country ?? regulatoryCountry`), local name (default `nomad.lan`), channel select (1/6/11). Note under the form: "If this server is connected to the internet, devices on the hotspot can use it too."
- Buttons: "Enable hotspot" / "Save changes" and, when configured, "Turn off hotspot" (confirm dialog). After success show "Join **<SSID>**, then open" + both `buildAccessUrls(localName, address, window.location.port)` links, and "If the name doesn't open on a phone, use the number address or turn off mobile data."
- Warn before saving when `window.location.hostname` equals the hotspot address or local name: "You are connected through the hotspot; you will need to rejoin the new network."
- Status is fetched with `useQuery(['hotspot'])`, refetched after mutations.

- [ ] **Step 1: Implement** the page and nav entry following `advanced.tsx` patterns (`SettingsLayout`, `StyledSectionHeader`, `Alert`, `Input`, `StyledButton`, `useNotifications`).
- [ ] **Step 2: Run** `npm run typecheck && npm run lint && npm run build` — Expected: success.
- [ ] **Step 3: Manually verify** with `npm run dev` and a fake agent: create `storage/hostctl/agent.json` and answer requests by hand (or a 10-line node script in the scratchpad) — each page state above renders; ineligible options are disabled; 422 field errors show under the right inputs.
- [ ] **Step 4: Commit** `git commit -m "feat(hotspot): Settings > Wi-Fi Hotspot page"`

---

### Task 8: Docs and hardware verification

**Files:**
- Create: `admin/docs/hotspot.md`
- Modify: `admin/docs/faq.md` (Troubleshooting: "I lost access after turning on the hotspot"), `README.md` (one feature line), `admin/docs/release-notes.md` (unreleased entry)

`hotspot.md` covers: requirements (spare Wi-Fi adapter with AP mode; NetworkManager; `dnsmasq-base`), installing the helper on existing installs (`install_hostctl.sh`, `--storage` for relocated storage), Ubuntu Server/netplan guidance (install `network-manager`, keep the wired uplink on networkd, don't list the Wi-Fi interface in `/etc/netplan/*.yaml`), what clients get (DHCP from 10.42.0.x, `http://nomad.lan:8080`, the IP fallback, other apps on their own ports e.g. `http://nomad.lan:8090`), internet sharing (D8), country requirement (D7), and recovery: `sudo nomad-hostctl hotspot disable`, `sudo nomad-hostctl hotspot status`, Pi boot-partition flag `nomad-hotspot-off`, `journalctl -u nomad-hostctl.service`.

- [ ] **Step 1: Write the docs**; check `/docs/hotspot` renders in `npm run dev`.
- [ ] **Step 2: Run the manual checklist below on both machines**; record results (pass/fail + notes) in the PR description.
- [ ] **Step 3: Commit** `git commit -m "docs(hotspot): setup, recovery and troubleshooting"`

**Manual checklist — Raspberry Pi 5, Raspberry Pi OS Bookworm Lite 64-bit, wired on eth0** (needs Phase 2 for arm64 images; until then run the agent checks only, with the admin from a dev build):
1. Fresh install: `systemctl is-enabled nomad-hostctl.path` → enabled; `nmcli connection` unchanged vs before install; `ip route` unchanged.
2. Settings > Wi-Fi Hotspot shows `wlan0` eligible, `eth0` absent; country empty on a fresh Lite image (rfkill-blocked) → enabling with GB succeeds and `rfkill list` shows wlan unblocked.
3. Enable SSID `NOMAD-test`, password `correcthorse`, channel 6. Phone (Wi-Fi only) joins, gets 10.42.0.x, `http://nomad.lan:8080` and `http://10.42.0.1:8080` load; Kiwix/other installed app ports load via `nomad.lan:<port>`.
4. Phone with mobile data on: confirm whether `nomad.lan` resolves; IP URL works regardless (record behaviour for docs).
5. SSH session over eth0 stays up throughout steps 3–8.
6. Reboot → hotspot back without opening the UI; admin page shows it active.
7. Change SSID only (password blank) → old network gone, new one accepts old password.
8. Unplug ethernet, reboot: hotspot still comes up; NOMAD reachable over it.
9. Connect wlan0 as a client to another network, then reload page → `wlan0` shown as in use; enabling refused (409).
10. `sudo nomad-hostctl hotspot disable` with Docker stopped → AP disappears; `nmcli connection` shows no `nomad-hotspot*`.
11. Re-enable, power off, create `nomad-hotspot-off` on the SD card's boot partition from another computer, boot → hotspot off, file renamed `.done`.
12. `docker ps` port publishing still works from the LAN on eth0 (no regressions from NM shared nft rules).

**Manual checklist — x86 mini-PC with Intel Wi-Fi (e.g. AX200/AX210), Ubuntu Server 24.04, wired uplink:**
1. Before installing NM: page shows the NetworkManager alert; nothing changes on the host.
2. `apt install network-manager dnsmasq-base`; wired uplink remains on networkd (`networkctl` shows it `routable`/`configured`), `nmcli device` shows the Wi-Fi device managed and disconnected.
3. Repeat Pi steps 3, 5, 6, 7, 9, 10, 12.
4. If the adapter's AP mode is limited to 2.4 GHz with a regdomain lock (`iw list` "no IR"), record whether channel 6 comes up; if it fails, the UI shows `nm_failed` with nmcli's message and the previous state is restored.
5. Wired LAN uses 10.42.0.0/24 (configure a test router): suggested subnet becomes 10.43.0.1/24.
6. Wi-Fi as the only uplink (unplug ethernet, connect Wi-Fi as client) → the interface is shown as `default_route`, Enable is disabled, and a direct `POST /api/system/hotspot` returns 409 `interface_default_route`.

## Out of scope (follow-ups)

- Client isolation / blocking internet sharing (D8); captive-portal redirect of port 80; 5 GHz; open networks; non-NM hosts; multiple simultaneous APs.
