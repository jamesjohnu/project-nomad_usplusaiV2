# Wi-Fi Hotspot Mode Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An opt-in Settings page that turns the host's spare Wi-Fi interface into a WPA2 access point. The user sets the SSID and password; clients get DHCP; `nomad.lan` resolves to the server; guests reach NOMAD only. It never touches an interface that carries or may carry a default route, and a host CLI can switch it off.

**Architecture:** A small, generic **host-control agent** (`nomad-hostctl`, bash + jq + nmcli + nft) is installed on the host as a path-activated systemd oneshot. The admin container talks to it through a root-only, file-based request/response directory inside the storage folder it already mounts (`/app/storage/hostctl` = `<host storage>/hostctl`). That means no compose change, no new image and no new container privileges. Custom apps are hard-blocked from mounting that directory and the agent's code. The agent's `hotspot.*` actions drive NetworkManager `shared` mode, where NM runs dnsmasq for DHCP and DNS and a drop-in maps the local name to the AP address. A NOMAD nftables table drops all forwarding from the AP except traffic to Docker-published ports. Enabling requires Phase 1 sign-in to be on. Eligibility, validation and subnet choice are pure functions in `admin/app/utils/`, and the host re-checks them before any change.

**Tech Stack:** AdonisJS 6 / TypeScript, VineJS, React + Inertia + TanStack Query, `node:test`. Host side: bash 5, jq, nftables CLI (`nft`), NetworkManager ≥ 1.30 (`nmcli`), systemd path units, iproute2.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Goal 3, Global constraints)

**Depends on:**
- **Phase 1** (`plans/2026-12-06-1-optional-auth.md`): `authState` / `effectiveAuthEnabled` and `access_policy.ts`. See D10.
- **Phase 0** (fork distribution, planned separately): the single raw-file base URL and release tag that installers download from. This plan adds **no** URL variable of its own.

## Global Constraints

- Opt-in: **off by default**. Nothing on the host network changes until an admin presses Enable in Settings. Installing the agent alone must change no network state, so it is invisible to existing installs.
- Never touch an interface that carries the host's default route. That covers IPv4 **or** IPv6, any routing table, and any multipath nexthop. It also covers an interface a saved Wi-Fi client profile would auto-join (D11). The admin checks this **and** the host checks it again immediately before acting.
- No internet at runtime: everything works fully offline once installed.
- Host-level actions go through an explicit, narrow mechanism and never mount the whole host. D1 explains why this is a host agent rather than a new `install/sidecar-*`.
- Pure decision logic in `admin/app/utils/*`, unit-tested with `node:test` in `admin/tests/unit/*.spec.ts` (`npm run test:unit` in `admin/`).
- Hotspot config is host state and lives on the host (D5). No KVStore keys, no migration.
- Docs under `admin/docs/` plus a README/FAQ line.
- Hotspot routes are admin-only under Phase 1 policy, **including** `GET /api/system/hotspot` (D10).

## Decisions (planner's calls, with reasons)

- **D1 – Host agent, not a sidecar.** NM is controlled over the host's D-Bus system bus.
  - **Against a sidecar:** it would need `/run/dbus/system_bus_socket` as uid 0, which is root-equivalent on the host because it can call `org.freedesktop.systemd1`. It would be a long-running root process. It needs a new multi-arch image and a compose edit on every existing install, because the in-UI updater only recreates `admin mysql redis dozzle` (`install/sidecar-updater/update-watcher.sh:78`). Its recovery path (`docker exec`) dies with Docker.
  - **For a host agent:** a path-activated oneshot runs only when a request appears. It has one input surface, which it validates field by field. Its CLI works with Docker stopped, which is the recovery requirement. NM persists the profile across reboots.
- **D2 – Generic contract for reuse.** The agent is an action dispatcher (`actions/*.sh`) that advertises its actions and a `protocol` number in `agent.json`. Later phases add actions without new plumbing. The admin side is a generic `HostCtlService.request(action, params, timeoutMs)`. Phase 2 introduces no host mechanism, which resolves spec line 22.
- **D3 – NetworkManager only.**
  - Raspberry Pi OS Bookworm and Debian/Ubuntu desktops use NM.
  - Ubuntu Server (netplan → networkd) and ifupdown Debian do not. There, `hotspot.status` reports `networkManager.running=false` and the UI links to docs.
  - The agent never installs or reconfigures NM itself.
  - Ubuntu on a Pi is documented as untested (see H8).
- **D4 – Radio settings.** 2.4 GHz only, channel 1/6/11 (default 6). WPA2-PSK (RSN/CCMP), PMF disabled (needed for brcmfmac AP mode), IPv6 disabled on the AP, no open networks.
- **D5 – Host is the source of truth.** The NM profile `nomad-hotspot` and `/etc/nomad/hotspot.json` (non-secret fields, plus the names of client profiles it paused, D11) hold the config. The admin never stores the password and the agent never returns it. On edit, a blank password means "keep the current one".
- **D6 – AP subnet.**
  - The admin picks from `['10.42.0.1/24', '10.43.0.1/24', '192.168.242.1/24']`: the first one that overlaps no IPv4 route on another interface. 10.42/16 is also k3s's default, hence the fallbacks.
  - The host accepts only addresses from this list.
- **D7 – Regulatory country is required** on first enable.
  - On Raspberry Pi OS: `raspi-config nonint do_wifi_country CC`. This persists the country and clears the rfkill soft-block.
  - Elsewhere: write `/etc/modprobe.d/nomad-wifi-regdom.conf` (`options cfg80211 ieee80211_regdom=CC`) and run `iw reg set CC` if `iw` exists.
  - Then run `nmcli radio wifi on`.
  - Afterwards, read the country back. A mismatch is returned as `regulatoryCountryApplied: false` and shown as a warning, not an error, because self-managed drivers (iwlwifi LAR, brcmfmac firmware) may ignore it.
- **D8 – Guests reach NOMAD only.** NM `shared` mode would NAT AP clients onto the uplink, exposing the owner's LAN as well as the internet. When the profile comes up, the agent installs table `inet nomad_hotspot`:
  - Its `forward` chain runs at `priority -5` with: `iifname "<ap>" ct status dnat accept`, then `iifname "<ap>" drop`.
  - Docker-published ports (DNAT'd) stay reachable. Everything else forwarded from the AP is dropped. A drop in any base chain is final, so this holds whatever Docker or NM add.
  - The table is applied by an NM dispatcher script, `/etc/NetworkManager/dispatcher.d/90-nomad-hotspot`, on `up`/`down` of `nomad-hotspot`. **Never** enable `nftables.service`: its stock `flush ruleset` would wipe Docker's rules.
  - Host services such as SSH on port 22 stay reachable from the AP, because that traffic is input, not forward. The docs say so.
- **D9 – Recovery.**
  - On the host: `sudo nomad-hostctl hotspot disable`.
  - On a headless Pi: create an empty file `nomad-hotspot-off` on the boot partition (`/boot/firmware/` or `/boot/`). The hotspot is disabled at the next boot.
- **D10 – Sign-in is required to enable the hotspot.** Without it, every Wi-Fi guest gets the full admin, including custom containers, which are a host-takeover vector.
  - **Rejected alternative:** an "AP clients are blocked from admin routes" mode. It depends on the admin seeing the real client IP through Docker's port publishing (the userland proxy can mask it) and would be a second access-control system.
  - **Rules:**
    - `HotspotService.apply` refuses with `auth_required` unless `effectiveAuthEnabled(await authState.get())`.
    - Phase 1's `POST /api/auth/disable` refuses with 409 "Turn off the Wi-Fi hotspot first." while `hotspot.json` reports a configured hotspot.
    - `node ace auth:disable` (host recovery) still works but prints a warning, and the hotspot page then shows a red banner: "Sign-in is off: anyone on the hotspot can change NOMAD's settings."
  - **Consequence:** Phase 3 now depends on Phase 1 (see Review disposition H2).
- **D11 – Saved Wi-Fi client profiles count as "in use".**
  - An autoconnect `802-11-wireless` profile that is not in AP mode and is bound to the interface (or unbound) would compete with the hotspot at boot. Example: the Pi Imager's `preconfigured`.
  - Such an interface is refused with `interface_in_use`, unless the admin ticks "Stop auto-joining these saved networks on this adapter" (`pauseSavedClients: true`).
  - With that tick, the agent sets `connection.autoconnect no` on exactly those profiles and records their names in `hotspot.json`. `hotspot.disable` restores `autoconnect yes` on them.
  - This is refused if any of those profiles is currently active.

## Contract (admin ⇄ host agent), protocol 1

Root: container `/app/storage/hostctl/`, host `${NOMAD_STORAGE}/hostctl/`. The installer creates `hostctl/`, `tmp/`, `requests/` and `responses/` owned by root with mode 0700.

| Path | Writer | Content |
|---|---|---|
| `agent.json` | agent (each run and at boot) | `{"protocol":1,"agent_version":"<release version>","actions":[...],"updated_at":ISO}` |
| `tmp/<id>.json` → `requests/<id>.json` | admin (write in `tmp/` with mode 0600, then `rename` into `requests/`) | `{"protocol":1,"id":<uuid v4>,"action":string,"params":object,"requested_at":ISO}`; ≤ 16 KiB |
| `responses/<id>.json` | agent (`mktemp` in `responses/`, then `mv -T`) | `{"protocol":1,"id","action","ok":true,"result":object,"finished_at"}` or `{..., "ok":false,"error":{"code":ErrorCode,"message":string}}` |

**Agent rules.**
- **Consume everything.** Every entry in `requests/` is deleted on each run, whatever its name or type, so `DirectoryNotEmpty=` can never stay true. Valid entries are deleted **before** their action runs.
- **Reject and answer `bad_request`** (when the id is usable) for:
  - a symlink, or anything that is not a regular file;
  - a file over 16 KiB, or invalid JSON;
  - `protocol≠1`;
  - an `id` not matching `^[0-9a-f-]{36}$`, or one that differs from the filename.
- **Expire stale requests.** If the file's mtime is more than 120 s old, answer `expired`.
- **Refuse to run** if `hostctl/`, `requests/`, `responses/` or `tmp/` is a symlink, is not owned by root, or is group- or world-writable.
- **Clean up.** Prune responses older than 1 h and `tmp/` files older than 10 min.
- **Validate params itself.** Every action re-validates every param, whatever the caller.

The admin deletes a response after reading it.

`ErrorCode` = `bad_request | unknown_action | expired | nm_missing | dnsmasq_missing | nft_missing | interface_not_found | interface_default_route | interface_in_use | interface_unmanaged | no_ap_support | password_required | subnet_invalid | country_invalid | nm_failed`. The admin side adds `auth_required | not_installed | outdated | timeout | io_error`.

**Actions.**

| Action | Params | Result |
|---|---|---|
| `hotspot.status` | `{}` | `HostNetworkFacts` |
| `hotspot.apply` | `HotspotApplyParams` | `HostNetworkFacts & { regulatoryCountryApplied: boolean }` |
| `hotspot.disable` | `{}` | `HostNetworkFacts` |

**Timeouts.**
- Agent: `nmcli --wait 30` on every activating call.
- Admin: status 10 s, apply 60 s (longer than the agent's worst case of about 40 s), disable 30 s. Poll interval 250 ms.
- On an apply timeout the UI says: "The server may still be applying the change. Refresh in a minute before trying again."

## Review Focus

1. **Phone with mobile data on.** Phones send DNS over cellular when the Wi-Fi has no internet, so `nomad.lan` fails while the IP works. The UI and docs must always show the IP URL as well (`buildAccessUrls` test, Task 1).
2. **A `.local` name.** Phones resolve `.local` over mDNS and never ask dnsmasq. Reject it with a clear message (tests in Task 1 and Task 4).
3. **A Wi-Fi uplink that is not obviously "the default route".** Three cases:
   - a secondary default route (metric 600);
   - a multipath nexthop, or a policy-routing table (wg-quick, Tailscale);
   - a temporarily disconnected Wi-Fi uplink whose saved profile would lose to the hotspot at boot.

   All must be refused on both sides (tests in Tasks 1 and 4).
4. **SSID/password with metacharacters** (`"`, `'`, `;`, `$(reboot)`, `\`, spaces). The SSID must reach `nmcli` as one literal argv element. The password must never appear in any argv (Task 4 test with a recording `nmcli` stub).
5. **A stale or leftover request file.** Two cases:
   - an apply written before the agent existed or before a reboot: answered `expired` (Task 3), and the admin deletes its own request on timeout (Task 2);
   - a stray file in `requests/`: deleted, so the path unit cannot re-trigger forever (Task 3).

---

## File Structure

Admin (container):
- `admin/types/hotspot.ts`: `HostNetworkFacts`, `HotspotApplyParams`, `HotspotConfigInput`, `InterfaceEligibility`, `HotspotStatusResponse`, `HostCtlErrorCode`.
- `admin/constants/wifi.ts`: `WIFI_COUNTRY_CODES`, `HOTSPOT_CHANNELS = [1, 6, 11]`, `HOTSPOT_SUBNET_CANDIDATES`, `HOTSPOT_CONNECTION_NAME = 'nomad-hotspot'`, `DEFAULT_LOCAL_NAME = 'nomad.lan'`, `HOSTCTL_PROTOCOL = 1`, `HOSTCTL_CODE_DIR = '/usr/local/lib/nomad-hostctl'`.
- `admin/app/utils/hotspot.ts`: pure validation, eligibility, subnet choice and access URLs.
- `admin/app/utils/host_ctl_protocol.ts`: pure request building and response / agent-info parsing.
- `admin/app/services/host_ctl_service.ts`: file-RPC client (generic and reusable).
- `admin/app/services/hotspot_service.ts`: status, apply and disable orchestration.
- `admin/app/validators/hotspot.ts`, `admin/app/controllers/hotspot_controller.ts`, and routes in `admin/start/routes.ts`.
- Modify: `admin/app/services/custom_app_guard.ts` (block list), Phase 1's `admin/app/utils/access_policy.ts` (`ADMIN_API_GETS`), and Phase 1's auth-disable controller and `ace auth:disable` (D10).
- `admin/inertia/pages/settings/hotspot.tsx`, a nav entry in `admin/inertia/layouts/SettingsLayout.tsx`, and client methods in `admin/inertia/lib/api.ts`.
- Tests: `admin/tests/unit/hotspot.spec.ts`, `host_ctl_protocol.spec.ts`, `host_ctl_service.spec.ts`, `hotspot_service.spec.ts`, plus additions to `custom_app_guard.spec.ts` and Phase 1's access-policy spec.

Host side. Code goes to `/usr/local/lib/nomad-hostctl/` (root:root 0755 dirs, 0644 files, 0755 entrypoint). `ExecStart` points there directly. `/usr/local/sbin/nomad-hostctl` is a convenience symlink only.
- `install/hostctl/nomad-hostctl`: dispatcher and CLI.
- `install/hostctl/actions/hotspot.sh`: hotspot actions.
- `install/hostctl/nm-dispatcher/90-nomad-hotspot`: applies and removes the nft table.
- `install/hostctl/systemd/nomad-hostctl.path`, `nomad-hostctl.service`, `nomad-hostctl-boot.service`.
- `install/install_hostctl.sh`: standalone installer, also called by `install_nomad.sh`.
- Tests: `install/tests/hostctl_test.sh`, `install/tests/hostctl_hotspot_test.sh`.

Docs: `admin/docs/hotspot.md`, `admin/docs/faq.md`, `README.md`.

---

### Task 1: Pure hotspot logic (types, constants, utils)

**Files:**
- Create: `admin/types/hotspot.ts`, `admin/constants/wifi.ts`, `admin/app/utils/hotspot.ts`
- Test: `admin/tests/unit/hotspot.spec.ts`

**Interfaces:**
- Produces (types):
  ```ts
  export type HostCtlErrorCode = 'bad_request' | 'unknown_action' | 'expired' | 'nm_missing' | 'dnsmasq_missing'
    | 'nft_missing' | 'interface_not_found' | 'interface_default_route' | 'interface_in_use'
    | 'interface_unmanaged' | 'no_ap_support' | 'password_required' | 'subnet_invalid'
    | 'country_invalid' | 'nm_failed'
  export interface HostNetworkFacts {
    networkManager: { running: boolean; version: string | null }
    dnsmasqAvailable: boolean
    nftAvailable: boolean
    devices: Array<{ name: string; type: string; state: string; connection: string | null; apCapable: boolean }>
    savedWifiClients: Array<{ name: string; interface: string | null; autoconnect: boolean; active: boolean }>
    defaultRouteInterfaces: string[]   // every dev of every IPv4/IPv6 default route, all tables, all nexthops
    ipv4Routes: Array<{ dst: string; dev: string }>
    regulatoryCountry: string | null
    wifiRadioEnabled: boolean
    isRaspberryPi: boolean
    hotspot: null | { interface: string; ssid: string; country: string; localName: string;
                      channel: number; address: string; active: boolean; pausedClients: string[] }
  }
  export interface HotspotConfigInput { interface: string; ssid: string; password?: string;
    country: string; localName: string; channel: number; pauseSavedClients?: boolean }
  export interface HotspotApplyParams extends HotspotConfigInput { address: string }
  export type IneligibleReason = 'default_route' | 'unmanaged' | 'no_ap_support' | 'in_use' | 'saved_clients'
  export interface InterfaceEligibility { name: string; eligible: boolean; reason: IneligibleReason | null;
    connection: string | null; competingClients: string[] }
  export interface HotspotStatusResponse {
    agent: 'not_installed' | 'outdated' | 'timeout' | 'ok'
    authEnabled: boolean
    hostStorageRoot: string
    facts: HostNetworkFacts | null
    interfaces: InterfaceEligibility[]
    suggestedAddress: string | null
  }
  ```
- Produces (`admin/app/utils/hotspot.ts`):
  - `validateHotspotConfig(input: HotspotConfigInput, opts: { passwordRequired: boolean }): { ok: true; value: HotspotConfigInput } | { ok: false; errors: Partial<Record<keyof HotspotConfigInput, string>> }`
  - `evaluateWifiInterfaces(facts: HostNetworkFacts): InterfaceEligibility[]`
  - `isEligibleWithPause(e: InterfaceEligibility): boolean`: true when `eligible`, or when `reason === 'saved_clients'` (eligible once the admin ticks pause).
  - `chooseHotspotSubnet(routes: HostNetworkFacts['ipv4Routes'], hotspotInterface: string): string | null`
  - `buildAccessUrls(localName: string, address: string, port: string): string[]`
  - `describeIneligibility(reason: IneligibleReason): string`

Rules the implementer cannot guess:
- **Field formats:**
  - SSID `^[\x20-\x7E]{1,32}$`.
  - Password `^[\x20-\x7E]{8,63}$`. Absent or empty is allowed only when `passwordRequired` is false.
  - Country upper-cased, then must be in `WIFI_COUNTRY_CODES`; `00` is never valid.
  - Channel must be in `HOTSPOT_CHANNELS`.
  - Interface `^[A-Za-z0-9_.-]{1,15}$`.
- **localName:**
  - Lower-cased first.
  - At least 2 labels; each label matches `^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`; total length ≤ 253.
  - The last label must not be `local`. Message: "Names ending in .local are resolved by phones over mDNS, not by the hotspot. Use .lan or .home.arpa."
- **`evaluateWifiInterfaces`:**
  - Lists only `type === 'wifi'` devices.
  - Reason precedence: `default_route` → `unmanaged` → `no_ap_support` → `in_use` (connection non-null and ≠ `nomad-hotspot`) → `saved_clients`.
  - `saved_clients` means at least one `savedWifiClients` entry with `autoconnect` and (`interface === name` or `interface === null`). Those entries' names go in `competingClients`.
  - `in_use` also applies when any competing client is `active`.
- **`chooseHotspotSubnet`:** returns the first candidate whose /24 overlaps no route with `dev ≠ hotspotInterface`. Two networks overlap when either one contains the other's network address.
- **`buildAccessUrls`:** returns `[http://<localName>:<port>, http://<address-without-prefix>:<port>]`. Omit `:<port>` when the port is `''` or `'80'`.

- [ ] **Step 1: Write the failing tests** in `admin/tests/unit/hotspot.spec.ts`:

```ts
test('validate: accepts a well-formed config and upper-cases country', ...)
  // { interface:'wlan0', ssid:'NOMAD', password:'correcthorse', country:'gb', localName:'NOMAD.lan', channel:6 }
  // → ok, value.country === 'GB', value.localName === 'nomad.lan'
test('validate: rejects 33-char SSID, 7- and 64-char passwords, channel 3, country "00" and "XX"', ...)
test('validate: password may be omitted only when passwordRequired=false', ...)
test('validate: rejects .local names with the mDNS message', ...)
test('validate: rejects single-label "nomad" and label "-bad-.lan"', ...)
test('eligibility: wlan0 eligible when eth0 holds the default route and no saved clients', ...)
test('eligibility: secondary default route on wlan0 → default_route', ...)
test('eligibility: IPv6-only default route on wlan0 → default_route', ...)
test('eligibility: saved autoconnect client "preconfigured" (unbound) → saved_clients, competingClients=["preconfigured"], isEligibleWithPause true', ...)
test('eligibility: saved client bound to wlan1 does not affect wlan0', ...)
test('eligibility: autoconnect=false saved client is ignored', ...)
test('eligibility: precedence default_route > unmanaged > no_ap_support > in_use > saved_clients', ...)
test('eligibility: own nomad-hotspot connection is not in_use; ethernet devices are not listed', ...)
test('subnet: picks 10.42.0.1/24 on a 192.168.1.0/24 LAN', ...)
test('subnet: skips 10.42.0.0/16 (k3s) and an uplink 10.43.0.0/24, returns 192.168.242.1/24', ...)
test('subnet: ignores routes on the hotspot interface itself', ...)
test('subnet: returns null when every candidate collides', ...)
test('access urls: name and IP, port kept for 8080, dropped for 80', ...)
  // buildAccessUrls('nomad.lan','10.42.0.1/24','8080') → ['http://nomad.lan:8080','http://10.42.0.1:8080']
```

- [ ] **Step 2: Run** `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/hotspot.spec.ts`. Expected: FAIL, module not found.
- [ ] **Step 3: Implement** the types, constants and functions. `WIFI_COUNTRY_CODES` is the full ISO 3166-1 alpha-2 list.
- [ ] **Step 4: Run** the same command. Expected: PASS. Then run `npm run typecheck`. Expected: no errors.
- [ ] **Step 5: Commit** `git commit -m "feat(hotspot): pure validation, interface eligibility and subnet choice"`

---

### Task 2: Generic host-control client and custom-app guard (admin side)

**Files:**
- Create: `admin/app/utils/host_ctl_protocol.ts`, `admin/app/services/host_ctl_service.ts`
- Modify: `admin/app/services/custom_app_guard.ts:21` and the blocking loop at `:86-97`
- Test: `admin/tests/unit/host_ctl_protocol.spec.ts`, `admin/tests/unit/host_ctl_service.spec.ts`, `admin/tests/unit/custom_app_guard.spec.ts`

**Interfaces:**
- Consumes: `HostCtlErrorCode`, `HOSTCTL_PROTOCOL`, `HOSTCTL_CODE_DIR` (Task 1).
- Produces:
  - `export interface AgentInfo { protocol: number; agentVersion: string; actions: string[]; updatedAt: string }`
  - `export type HostCtlResult<T> = { ok: true; result: T } | { ok: false; error: { code: HostCtlErrorCode | 'not_installed' | 'timeout' | 'io_error'; message: string } }`
  - `buildRequest(action: string, params: object, id: string, now: Date): string`
  - `parseResponse(text: string, expectedId: string): HostCtlResult<unknown>`. A malformed response or mismatched id gives `bad_request`.
  - `parseAgentInfo(text: string): AgentInfo | null`
  - `isAgentCompatible(info: AgentInfo, requiredActions: string[], appVersion: string): boolean`. True when `protocol === HOSTCTL_PROTOCOL`, all required actions are present, and `agentVersion === appVersion` (or `appVersion` is a dev build `0.0.0*`).
  - `class HostCtlService { constructor(rootDir = '/app/storage/hostctl', opts = { pollMs: 250 }); getAgentInfo(): Promise<AgentInfo | null>; request<T>(action: string, params: object, timeoutMs: number): Promise<HostCtlResult<T>> }`
  - Guard: `HOSTCTL_CODE_DIR` is added to the hard-block list. `<storageRoot>/hostctl` is hard-blocked, and so is any ancestor-or-self mount that would include it **except** the storage root itself. The storage root stays allowed, as existing apps need it. The agent's root-only 0700 directory plus the path block stop a custom app from mounting `hostctl/` directly. Mounting the whole storage root is still possible; see disposition H2.

`request` behaviour:
- Returns `not_installed` without writing anything when `agent.json` is missing.
- Writes `tmp/<id>.json` (mode 0600), then renames it into `requests/`.
- Polls `responses/<id>.json` and deletes the response after reading it.
- On timeout, deletes its own request if it is still present and returns `timeout`.
- Never logs params.

- [ ] **Step 1: Write failing tests.**
  - Protocol:
    - `buildRequest` round-trips.
    - `parseResponse` accepts the ok and error shapes, and rejects a wrong id, `protocol:2` and non-JSON.
    - `parseAgentInfo` maps snake_case.
    - `isAgentCompatible` returns false on a version mismatch, protocol 2, or a missing action, and true for a `0.0.0-dev` app.
  - Service, using a temp dir with a fake agent driven by `setInterval`:
    ```ts
    test('request: not_installed when agent.json absent, and nothing written', ...)
    test('request: writes in tmp/ then renames into requests/, mode 0600; requests/ never holds a partial file', ...)
    test('request: returns the agent result and deletes the response file', ...)
    test('request: on timeout returns timeout and removes its own unanswered request', ...)
    test('request: ignores a response for a different id', ...)
    ```
  - Guard (`custom_app_guard.spec.ts`):
    ```ts
    test('evaluateBindMounts hard-blocks the host agent code dir and the hostctl channel', ...)
      // '/usr/local/lib/nomad-hostctl', '/usr/local/lib/nomad-hostctl/actions', '<storage>/hostctl', '<storage>/hostctl/requests' → blocked
    test('evaluateBindMounts still allows the storage root and its other subdirs', ...)
    ```
- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/host_ctl_*.spec.ts tests/unit/custom_app_guard.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** the tests. Expected: PASS, including all pre-existing guard tests.
- [ ] **Step 5: Commit** `git commit -m "feat(hostctl): file-based host action client; guard blocks agent paths"`

---

### Task 3: Host agent dispatcher and systemd units

**Files:**
- Create: `install/hostctl/nomad-hostctl`, `install/hostctl/systemd/nomad-hostctl.path`, `install/hostctl/systemd/nomad-hostctl.service`, `install/hostctl/systemd/nomad-hostctl-boot.service`
- Test: `install/tests/hostctl_test.sh`

**Interfaces:**
- Consumes: the Contract section.
- Produces:
  - CLI:
    - `nomad-hostctl process`
    - `nomad-hostctl boot`: writes `agent.json` and calls `hotspot_boot_flag_check` if it is defined.
    - `nomad-hostctl agent-info`
    - `nomad-hostctl hotspot status|disable`
  - Test overrides: `HOSTCTL_ROOT`, `HOSTCTL_LIB_DIR`, `HOSTCTL_SOURCE_ONLY=1`, `HOSTCTL_SKIP_OWNER_CHECK=1` (tests only; the check is still exercised by one test that leaves it unset).
  - Functions:
    - `hostctl_handle_request <file>`
    - `hostctl_respond_ok <id> <action> <json>`
    - `hostctl_respond_err <id> <action> <code> <msg>`
    - `hostctl_write_agent_info`
    - `hostctl_check_dirs`
    - Action registration by function name `hostctl_action_<name_with_underscores>`.
  - `agent_version` is read from `/usr/local/lib/nomad-hostctl/VERSION`, which the installer writes.
- Units:
  - `.path`: `DirectoryNotEmpty=${NOMAD_STORAGE}/hostctl/requests`.
  - `.service`:
    - `Type=oneshot` and `ExecStart=/usr/local/lib/nomad-hostctl/nomad-hostctl process`.
    - Sandboxing: `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes`.
    - `StartLimitIntervalSec=0`, so a burst of real requests cannot trip the start limit. This is safe only because every run empties `requests/`.
  - `-boot.service`: `Type=oneshot`, `After=NetworkManager.service`, `WantedBy=multi-user.target`.
- All JSON is built with `jq -n --arg/--argjson`. Responses are written via `mktemp` + `mv -T`.

- [ ] **Step 1: Write failing tests** (same harness style as `install/tests/install_nomad_preflight_test.sh`; a test action `hostctl_action_test_echo` returns its params and touches a marker file):
  - `process answers a valid request and empties requests/`.
  - `unknown action → unknown_action`.
  - `id/filename mismatch, protocol:2, invalid JSON, 17 KiB → bad_request; file deleted`.
  - `request older than 120 s → expired, action not run`.
  - `symlinked request is deleted, its target not read or modified`.
  - `a leftover dotfile, a directory and a badly named file in requests/ are all removed; requests/ is empty after one run` (pins H1).
  - `pre-existing symlink at responses/<id>.json is replaced, target untouched`.
  - `responses/ as a symlink, or hostctl/ with mode 0777, or not root-owned (owner check enabled, stubbed stat) → exit non-zero, nothing written`.
  - `tmp/ files older than 10 min are pruned`.
  - `agent-info lists registered actions and protocol 1`.
- [ ] **Step 2: Run** `bash install/tests/hostctl_test.sh`. Expected: failures, exit 1.
- [ ] **Step 3: Implement** the script and the units.
- [ ] **Step 4: Run** the tests and `shellcheck install/hostctl/nomad-hostctl`. Expected: all `ok`, exit 0.
- [ ] **Step 5: Verify the systemd retrigger behaviour on a real host** (this is an **unverified hypothesis**, H1). Install the units on any systemd VM. Then:
  1. Drop a valid request: answered within 1 s.
  2. Drop a stray `requests/.x.tmp`: removed, and `systemctl is-failed nomad-hostctl.path` reports `active`.
  3. Drop 50 requests in a loop: all answered, path unit not failed.

  Record the results in the PR.
- [ ] **Step 6: Commit** `git commit -m "feat(hostctl): path-activated host agent with file request contract"`

---

### Task 4: Hotspot host actions

**Files:**
- Create: `install/hostctl/actions/hotspot.sh`, `install/hostctl/nm-dispatcher/90-nomad-hotspot`
- Test: `install/tests/hostctl_hotspot_test.sh`

**Interfaces:**
- Consumes: dispatcher functions (Task 3), the JSON shapes and error codes (Task 1).
- Produces: `hostctl_action_hotspot_status`, `hostctl_action_hotspot_apply <params>`, `hostctl_action_hotspot_disable`, `hotspot_boot_flag_check`, `hotspot_default_route_ifaces`.
- Test overrides: `NM_DNSMASQ_DIR`, `NM_DISPATCHER_DIR`, `NOMAD_ETC_DIR`, `MODPROBE_DIR`, `BOOT_FLAG_PATHS`.

**Facts sources:**
- NM state:
  - `nmcli -t -f RUNNING,VERSION general`, guarded by `command -v nmcli`. If it is missing, report `running:false`, an empty device list, and exit 0.
  - `nmcli -t -f DEVICE,TYPE,STATE,CONNECTION device`.
  - `nmcli -g WIFI-PROPERTIES.AP device show <dev>`.
- Saved clients: `nmcli -t -f NAME,TYPE,AUTOCONNECT,ACTIVE,DEVICE connection show`, then per wifi profile `nmcli -g connection.interface-name,802-11-wireless.mode connection show <name>` (modes `infrastructure` or empty).
- Default routes: `ip -o -4 route show table all type unicast default` and `ip -o -6 route show table all type unicast default`. Collect **every** token after `dev`, which covers multipath nexthop lines.
- Other routes: `ip -o -4 route show` minus defaults.
- Tools and platform: `command -v dnsmasq`, `command -v nft`, `iw reg get` if present, `nmcli radio wifi`, `/proc/device-tree/model`.
- Hotspot block: from `hotspot.json` plus the profile state.

**Apply sequence.** A failure at any step leads to rollback, then `nm_failed` with the last 5 stderr lines.
1. Re-validate every param with Task 1's rules:
   - `address` must be in the D6 list, else `subnet_invalid`.
   - country must match `^[A-Z]{2}$` and not be `00`, else `country_invalid`.
   - a `.local` name is `bad_request`.
   - `pauseSavedClients` must be a boolean.
2. Pre-flight checks, in order:
   - NM running, else `nm_missing`.
   - dnsmasq present, else `dnsmasq_missing`.
   - nft present, else `nft_missing`.
   - device exists and is wifi, else `interface_not_found`.
   - not in `hotspot_default_route_ifaces`, else `interface_default_route`.
   - not unmanaged, else `interface_unmanaged`.
   - AP-capable, else `no_ap_support`.
   - connection empty or `nomad-hotspot`, and no competing client active, else `interface_in_use`.
   - competing autoconnect clients exist and `pauseSavedClients` is not true, else `interface_in_use`.
3. If the password is absent and no profile exists, return `password_required`.
4. Country (D7), then `nmcli radio wifi on`.
5. Write `${NM_DNSMASQ_DIR}/nomad-hotspot.conf`, containing exactly `address=/<localName>/<ip>`.
6. Install `${NM_DISPATCHER_DIR}/90-nomad-hotspot` (root 0755). On `up` it runs `nft -f -` with the D8 table for `$DEVICE_IFACE`. On `down` it runs `nft delete table inet nomad_hotspot`. It only acts when `CONNECTION_ID=nomad-hotspot`.
7. If `nomad-hotspot` exists, rename it to `nomad-hotspot-prev`.
8. Create the new profile **without** the PSK:
   ```
   nmcli connection add type wifi ifname IF con-name nomad-hotspot autoconnect yes
     connection.autoconnect-priority 100 ssid SSID 802-11-wireless.mode ap
     802-11-wireless.band bg 802-11-wireless.channel CH ipv4.method shared
     ipv4.addresses ADDR ipv6.method disabled wifi-sec.key-mgmt wpa-psk
     wifi-sec.proto rsn wifi-sec.pairwise ccmp wifi-sec.group ccmp wifi-sec.pmf disable
   ```
9. Set the PSK through stdin, never argv: `printf 'set wifi-sec.psk %s\nsave persistent\nquit\n' "$psk" | nmcli connection edit nomad-hotspot`. Whether the editor reads values with spaces and quotes literally is an **unverified hypothesis**, so the hardware checklist tests it. If it does not, the fallback is to write `wifi-sec.psk=` into `/etc/NetworkManager/system-connections/nomad-hotspot.nmconnection` (0600, with glib keyfile escaping of `\`, leading space, newline) and run `nmcli connection reload`. Pick one and keep the "never in argv" test.
10. If `pauseSavedClients`, run `nmcli connection modify <name> connection.autoconnect no` for each competing client.
11. `nmcli --wait 30 connection up nomad-hotspot`.
12. **On success:** delete `-prev`, then write `hotspot.json` (no password; includes `pausedClients`). Read the country back for `regulatoryCountryApplied`.
13. **On failure:** delete the new profile, restore the paused clients' autoconnect, and rename `-prev` back and bring it up. If there was no `-prev`, remove the drop-in and the dispatcher script.

**Disable:**
- Delete `nomad-hotspot` and `nomad-hotspot-prev` only.
- Run `nft delete table inet nomad_hotspot` (ignore "no such table").
- Remove the drop-in and the dispatcher script.
- Restore `autoconnect yes` on `pausedClients`.
- Remove `hotspot.json`; keep the country file.
- Succeed if nothing was configured.

**Boot flag:** if a path in `BOOT_FLAG_PATHS` exists, run disable and rename the file to `<name>.done`.

- [ ] **Step 1: Write failing tests.** Stub `nmcli`, `ip`, `iw`, `nft` and `raspi-config` as functions that log `printf '%q '` argv lines (and stdin, for `nmcli connection edit`). Fixture: `eth0` is connected with the default route; `wlan0` is a disconnected wifi device that is AP-capable; there are no saved clients.
  - `status emits every HostNetworkFacts key`.
  - `status with nmcli absent from PATH → networkManager.running=false, exit 0` (H9).
  - `default route via wlan0 only in table 51820 → interface_default_route`.
  - `multipath default "nexthop via A dev eth0 ... nexthop via B dev wlan0" → interface_default_route`.
  - `IPv6 default via wlan0 → interface_default_route`, with no `connection add` logged.
  - `wlan0 connected to "HomeWiFi" → interface_in_use`.
  - `saved autoconnect "preconfigured" without pauseSavedClients → interface_in_use; with it → autoconnect no logged, hotspot.json pausedClients=["preconfigured"]`.
  - `SSID 'a"b;$(reboot) c' reaches nmcli as one literal argv element; password "p'w\\d \$HOME" appears in no argv line, only in the edit stdin`.
  - `address 10.99.0.1/24 → subnet_invalid; nomad.local → bad_request; country "00" → country_invalid`.
  - `apply writes drop-in "address=/nomad.lan/10.42.0.1", dispatcher script, hotspot.json without password`.
  - `dispatcher script "up" for nomad-hotspot on wlan0 feeds nft a table with "iifname \"wlan0\" ct status dnat accept" before "iifname \"wlan0\" drop"; ignores other connections`.
  - `no password and no existing profile → password_required; existing profile + no password → no edit of psk`.
  - `Pi → raspi-config nonint do_wifi_country GB; else modprobe conf; regulatoryCountryApplied=false when iw reg get still reports 00`.
  - `failed "connection up" → new profile deleted, paused clients restored, -prev renamed back and brought up`.
  - `disable deletes only nomad-hotspot* profiles, the nft table, drop-in and dispatcher; restores paused clients`.
  - `boot flag present → disable runs, flag renamed .done`.
- [ ] **Step 2: Run** `bash install/tests/hostctl_hotspot_test.sh`. Expected: failures.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** both host test scripts and run shellcheck on all hostctl files. Expected: all `ok`.
- [ ] **Step 5: Commit** `git commit -m "feat(hostctl): NM hotspot actions with route guard, NOMAD-only forwarding and rollback"`

---

### Task 5: Installing the agent (new and existing installs)

**Files:**
- Create: `install/install_hostctl.sh`
- Modify: `install/install_nomad.sh` (`ensure_dependencies_installed` at :121, `main` at ~:760), `install/uninstall_nomad.sh`
- Test: extend `install/tests/hostctl_test.sh`

**Interfaces:**
- Consumes: the raw-file base URL and release tag that **Phase 0** defines. Downloads are pinned to the release tag matching the admin version, never a branch.
- Produces:
  - `install_hostctl.sh [--from-dir <repo>/install] [--storage <path>] [--version <x.y.z>]`.
  - Functions `hostctl_install_files`, `hostctl_render_units <storage>`, `hostctl_prepare_channel <storage>`, `hostctl_enable_units`.
  - `INSTALL_HOSTCTL_SOURCE_ONLY=1`; `DESTDIR` honoured.

**Behaviour:**
- **Dependencies:** installs `jq` and `nftables` if missing (also added to `ensure_dependencies_installed`). Never enables `nftables.service`.
- **Files:**
  - Copies the code to `/usr/local/lib/nomad-hostctl/` (root:root; 0755 dirs and entrypoint, 0644 others).
  - Writes `VERSION`.
  - Symlinks `/usr/local/sbin/nomad-hostctl`.
  - Writes `/etc/nomad/hostctl.env` (`NOMAD_STORAGE=<path>`, default `/opt/project-nomad/storage`).
- **Channel:** creates `<storage>/hostctl/{tmp,requests,responses}` as root:root 0700.
- **Units:** renders them and runs `systemctl daemon-reload && systemctl enable --now nomad-hostctl.path nomad-hostctl-boot.service`.
- **NM missing:** warns if `nmcli` is absent.
- **No network change.**
- **Integration:**
  - `install_nomad.sh` calls it after `start_management_containers`.
  - Shared `install_nomad.sh` edits (`main`, `jq`) are coordinated with Phases 0 and 2. Land them in one place, as Phase 0 defines (X1).
  - `uninstall_nomad.sh` runs `nomad-hostctl hotspot disable`, then removes the units, the code dir, the symlink and `hostctl.env`.

- [ ] **Step 1: Write failing tests** with `DESTDIR=$tmp`, `--from-dir install --storage /mnt/Data/nomad --version 1.36.0`:
  - File modes and root ownership (stubbed `chown` logged).
  - `VERSION` = `1.36.0`.
  - The `.path` unit contains `DirectoryNotEmpty=/mnt/Data/nomad/hostctl/requests`.
  - The `.service` unit `ExecStart` is under `/usr/local/lib/nomad-hostctl/`.
  - Channel dirs are 0700.
  - `systemctl enable --now nomad-hostctl.path nomad-hostctl-boot.service` was logged.
  - `nftables.service` was never touched.
  - No `nmcli` or `nft` call was logged.
- [ ] **Step 2: Run** `bash install/tests/hostctl_test.sh`. Expected: the new cases fail.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** `bash install/tests/hostctl_test.sh && bash install/tests/install_nomad_preflight_test.sh`. Expected: the hostctl tests pass. The preflight test fails on main for an unrelated reason (the Phase 2 review notes its BASH_SOURCE grep mismatch), so compare against main's baseline: no new failures.
- [ ] **Step 5: Commit** `git commit -m "feat(install): install host control agent pinned to release; standalone script for existing installs"`

---

### Task 6: Hotspot service, controller, routes, access policy

**Files:**
- Create: `admin/app/services/hotspot_service.ts`, `admin/app/validators/hotspot.ts`, `admin/app/controllers/hotspot_controller.ts`
- Modify: `admin/start/routes.ts` (settings group ~:140; `/api/system` group ~:676), `admin/inertia/lib/api.ts`, Phase 1's `admin/app/utils/access_policy.ts` (`ADMIN_API_GETS` gains `GET /api/system/hotspot`), Phase 1's auth controller `disable` and `ace auth:disable` command (D10)
- Test: `admin/tests/unit/hotspot_service.spec.ts`, Phase 1's access-policy spec

**Interfaces:**
- Consumes:
  - From Tasks 1–2: utils, types, `HostCtlService` and `isAgentCompatible`.
  - From Phase 1: `authState`, `effectiveAuthEnabled`.
  - `DockerService.getHostStorageRoot()` (`docker_service.ts:541`).
  - The app version from `SystemService.getAppVersion()` (or `version.json`).
- Produces:
  - `class HotspotService`:
    - `constructor(hostCtl: HostCtlService, deps: { isAuthEnabled(): Promise<boolean>; hostStorageRoot(): Promise<string>; appVersion(): string })`
    - `getStatus(): Promise<HotspotStatusResponse>`
    - `apply(input): Promise<{ ok: true; status: HotspotStatusResponse; regulatoryCountryApplied: boolean } | { ok: false; code: string; message: string; fieldErrors?: Record<string, string> }>`
    - `disable()`, with the same result shape
    - `isConfigured(): Promise<boolean>`, which Phase 1's disable path uses.
  - Routes:
    - `GET /settings/hotspot` → `page`
    - `GET /api/system/hotspot` → `status`
    - `POST /api/system/hotspot` → `apply` (validator `applyHotspotValidator`)
    - `POST /api/system/hotspot/disable` → `disable`
    - All routes are `documented(...)` with tag `system`.
  - HTTP mapping:
    - 422 for validation errors.
    - 403 `{ code:'auth_required', error:'Turn on sign-in (Settings > Security) before enabling the hotspot. Otherwise anyone who joins it could change NOMAD's settings.' }`.
    - 503 for `not_installed`/`outdated`; 504 for `timeout`.
    - 409 for host error codes.
    - 200 `{ success:true, status, regulatoryCountryApplied }`.
  - `api.ts`: `getHotspotStatus()`, `applyHotspot(input)`, `disableHotspot()`.

**`getStatus`:**
- `agent`:
  - `not_installed` when no `agent.json`;
  - `outdated` when `!isAgentCompatible(info, ['hotspot.status','hotspot.apply','hotspot.disable'], appVersion)`;
  - otherwise the result of `hotspot.status` (10 s).
- Fills `authEnabled`, `hostStorageRoot`, `interfaces` and `suggestedAddress`.

**`apply`:**
1. Auth gate first (it runs no host call).
2. `validateHotspotConfig`, with `passwordRequired = facts.hotspot === null`.
3. The interface must satisfy `isEligibleWithPause`, and `saved_clients` requires `pauseSavedClients: true`. Otherwise 409 with the reason.
4. Address: the existing one when the interface is unchanged, otherwise `chooseHotspotSubnet`. Null gives 409 `subnet_invalid`.
5. Send `hotspot.apply` with a 60 s timeout.

Phase 1 `disable` controller: 409 when `isConfigured()`. `ace auth:disable`: proceeds, and prints "Warning: the Wi-Fi hotspot is on; anyone who joins it can now change NOMAD's settings. Run `sudo nomad-hostctl hotspot disable` on the host to turn it off."

- [ ] **Step 1: Write failing tests** with a fake `HostCtlService` and fake deps:
  - `getStatus → not_installed; outdated on version mismatch; outdated on protocol 2`.
  - `getStatus computes interfaces, suggestedAddress, authEnabled, hostStorageRoot`.
  - `apply with auth off → auth_required and no host request made`.
  - `apply rejects ineligible interface without calling hotspot.apply`.
  - `apply with saved_clients requires pauseSavedClients=true and forwards it`.
  - `apply requires password only on first enable`.
  - `apply keeps existing address on the same interface`.
  - `apply passes through interface_default_route; timeout → code timeout`.
  - Access policy: `resolveRouteAccess('GET','/api/system/hotspot') === 'admin'`.
  - Phase 1 auth disable: `decide...` or the controller test returns 409 when the hotspot is configured.
- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/hotspot_service.spec.ts` plus the access-policy spec. Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** `npm run test:unit && npm run typecheck && npm run lint`. Expected: pass.
- [ ] **Step 5: Commit** `git commit -m "feat(hotspot): admin-only status/apply/disable API, gated on sign-in"`

---

### Task 7: Settings page

**Files:**
- Create: `admin/inertia/pages/settings/hotspot.tsx`
- Modify: `admin/inertia/layouts/SettingsLayout.tsx:36-62` (add `{ name: 'Wi-Fi Hotspot', href: '/settings/hotspot', icon: IconWifi }` after "Maps Manager")

**Interfaces:**
- Consumes: Task 6 API methods; from Task 1, `HotspotStatusResponse`, `describeIneligibility`, `isEligibleWithPause`, `buildAccessUrls`, `validateHotspotConfig` and the constants. The page imports `../../app/utils/...` directly, as `ActiveModelDownloads.tsx` already does.

**Page states** (the copy is fixed here):
- **`not_installed` / `outdated`:** "The hotspot needs NOMAD's host helper (version <appVersion>). On the server, run:" followed by the Phase 0 install command for `install_hostctl.sh`, pinned to the current release tag and rendered with `--storage <hostStorageRoot>` (H12). Links to `/docs/hotspot`.
- **`timeout`:** "The host helper did not answer. On the server, check `systemctl status nomad-hostctl.path`."
- **`!authEnabled` and no hotspot configured:** Alert "Turn on sign-in first. Anyone who joins the hotspot could otherwise change NOMAD's settings." with a link to Settings > Security. The form is disabled.
- **`!authEnabled` and a hotspot configured:** a red banner, "Sign-in is off: anyone on the hotspot can change NOMAD's settings." with a "Turn off hotspot" button.
- **NM not running:** "This server's networking isn't managed by NetworkManager, which the hotspot needs." plus a docs link.
- **Interface list:**
  - Ineligible options are disabled and show `describeIneligibility`.
  - For `saved_clients`, show a checkbox: "Stop auto-joining these saved Wi-Fi networks on this adapter: <names>. They're turned back on when you turn the hotspot off."
  - With no Wi-Fi at all: "No Wi-Fi adapter found."
- **Form fields:**
  - SSID.
  - Password, with show/hide and an "Unchanged" placeholder when the hotspot is configured.
  - Country, prefilled from `hotspot.country ?? regulatoryCountry`.
  - Local name.
  - Channel.
- **Note under the form:** "Devices on the hotspot can reach NOMAD and its apps. They can't reach the internet or your other networks through it."
- **After success:** "Join **<SSID>**, then open" with both `buildAccessUrls(...)` links, then "If the name doesn't open on a phone, use the number address or turn off mobile data." If `regulatoryCountryApplied` is false, also show: "Your Wi-Fi adapter did not accept the country setting. It may use its own built-in setting."
- **Before saving**, if `window.location.hostname` is the hotspot address or local name, warn: "You are connected through the hotspot; you will need to rejoin the new network."

- [ ] **Step 1: Implement**, following the `advanced.tsx` patterns.
- [ ] **Step 2: Run** `npm run typecheck && npm run lint && npm run build`. Expected: success.
- [ ] **Step 3: Manually verify** with `npm run dev`, using a fake agent: a scratchpad node script that writes `agent.json` and answers requests. Every page state above should render, and 422 field errors should show under the right inputs.
- [ ] **Step 4: Commit** `git commit -m "feat(hotspot): Settings > Wi-Fi Hotspot page"`

---

### Task 8: Docs and hardware verification

**Files:**
- Create: `admin/docs/hotspot.md`
- Modify: `admin/docs/faq.md` (Troubleshooting: "I lost access after turning on the hotspot"), `README.md`, `admin/docs/release-notes.md`

`hotspot.md` covers:
- **Requirements:** a spare AP-capable adapter, NetworkManager, `dnsmasq-base`, nftables CLI, and **sign-in turned on**.
- **Install:** installing the helper with `--storage` for relocated storage.
- **Ubuntu Server/netplan guidance.** Ubuntu on a Pi is untested.
- **What clients get:** DHCP, `http://nomad.lan:8080` with the IP fallback, and other apps on their own ports. They do **not** get the internet or the uplink LAN. They **can** reach host services such as SSH.
- **Saved Wi-Fi networks being paused.**
- **The country requirement**, and drivers that ignore it.
- **Recovery:**
  - `sudo nomad-hostctl hotspot disable|status`.
  - The Pi boot-partition flag.
  - `journalctl -u nomad-hostctl.service`.
  - `systemctl reset-failed nomad-hostctl.path` if the path unit is ever failed.

- [ ] **Step 1: Write the docs** and check that `/docs/hotspot` renders.
- [ ] **Step 2: Run the checklists below** on both machines. Record pass/fail and notes in the PR. Adjust the UI copy and docs if steps 13–14 show different reachability.
- [ ] **Step 3: Commit** `git commit -m "docs(hotspot): setup, recovery and troubleshooting"`

**Manual checklist: Raspberry Pi 5, Raspberry Pi OS Bookworm Lite 64-bit, wired on eth0.** This needs Phase 0/2 arm64 images. Until those exist, run only the agent steps (1, 3, 9–11) against a dev admin.
1. Fresh install: `nomad-hostctl.path` is enabled. `nmcli connection`, `ip route` and `nft list ruleset` are unchanged from before the install. `ls -ld <storage>/hostctl` shows `drwx------ root root`.
2. With sign-in off, the page shows the sign-in alert and the form is disabled. A direct `POST /api/system/hotspot` returns 403. Turn sign-in on.
3. On a Pi imaged with Wi-Fi credentials, `wlan0` shows "preconfigured" as competing. Enabling without the tick gives 409; with the tick it succeeds, and `nmcli -g connection.autoconnect connection show preconfigured` gives `no`.
4. On a fresh Lite image with no country, enabling with GB unblocks wlan in `rfkill list`.
5. Enable `NOMAD-test` with password `pa ss"wo'rd` and channel 6. A phone (Wi-Fi only) joins with that exact password and gets 10.42.0.x. `http://nomad.lan:8080`, `http://10.42.0.1:8080` and an installed app's port all load. While applying, `ps -eo args | grep -c 'pa ss'` stays 0 (run it in a loop).
6. Phone with mobile data on: record whether `nomad.lan` resolves. The IP URL must work either way.
7. An SSH session over eth0 stays up throughout.
8. As a guest (not signed in) on the hotspot, `/settings/hotspot` and `GET /api/system/hotspot` are refused, and a custom-app install is refused.
9. Reboot: the hotspot comes back and `nft list table inet nomad_hotspot` exists.
10. `sudo nomad-hostctl hotspot disable` with Docker stopped: the AP is gone, the nft table is gone, and `preconfigured` autoconnect is back to `yes`.
11. Boot-partition flag `nomad-hotspot-off`: the hotspot is off after boot and the flag is renamed `.done`.
12. Change only the SSID (blank password): the new SSID accepts the old password.
13. **Forwarding check** (H3b, an **unverified hypothesis**). From a hotspot client:
    - `ping <uplink router IP>` fails;
    - `curl http://<another LAN host>` fails;
    - `curl http://example.com` fails (with uplink internet present);
    - `curl http://10.42.0.1:8080` works.

    Repeat with `nft delete table inet nomad_hotspot` and record what Docker's `FORWARD` policy alone does. That result goes in the docs as background.
14. Docker-published ports are still reachable from the wired LAN.
15. Unplug the ethernet and reboot: the hotspot still comes up and NOMAD is reachable over it.

**Manual checklist: x86 mini-PC with Intel Wi-Fi (AX200/AX210), Ubuntu Server 24.04, wired uplink:**
1. Before NM: the page shows the NetworkManager alert, and the host is unchanged.
2. Run `apt install network-manager dnsmasq-base`. The wired uplink stays on networkd, and the Wi-Fi device is NM-managed.
3. Repeat Pi steps 2, 5, 7, 8, 9, 10, 12, 13 and 14.
4. After enabling with country DE, record `iw reg get` and `regulatoryCountryApplied`. iwlwifi LAR may ignore it; the UI should then show the warning.
5. If the AP fails on this adapter, the UI shows `nm_failed` with nmcli's message and the previous state is restored.
6. With the wired LAN on 10.42.0.0/24, the suggested subnet is 10.43.0.1/24.
7. With Wi-Fi as the only uplink, the interface shows `default_route`; a direct POST returns 409 `interface_default_route`.
8. With WireGuard via `wg-quick` (default route in table 51820 via `wg0`), `wg0` is not wifi and is not listed. A Wi-Fi uplink carrying the tunnel's endpoint route still shows `default_route` when it holds a main-table default.

## Out of scope (follow-ups)

- Client-to-client isolation on the AP, a captive-portal redirect of port 80, 5 GHz, open networks, non-NM hosts, and multiple APs.
- The custom-app guard still only warns on host paths outside storage such as `/usr`, `/var/lib` and `/root`. Any admin can already reach host root through those, and through the admin's own `docker.sock`. With D10, hotspot guests are not admins, but tightening the guard is a separate hardening task.

---

## Review disposition

Review: `docs/superpowers/reviews/2026-12-06-2-3-arm64-hotspot-review.md`.

| Id | Disposition | Why / where |
|---|---|---|
| H1 | Accepted; behaviour converted to a verification step | Temp files now go to `tmp/`, and the agent deletes **every** entry in `requests/` each run (Contract; Task 3 test). `StartLimitIntervalSec=0` is set. Retrigger/rate-limit behaviour is unverified, so Task 3 Step 5 checks it on a real host. |
| H2 | Accepted | Verified: `custom_app_guard.ts:21` (block list) and `:100-104` (outside-storage paths only warn). Changes: D10 (enable requires sign-in, auth-disable refused while the hotspot is on, CLI warns), Task 2 (guard hard-blocks `<storage>/hostctl` and `/usr/local/lib/nomad-hostctl`, with tests), root-only 0700 channel, `ExecStart` not via `/usr/local/sbin`, agent re-validates all params. **Remaining gap, accepted:** an admin can still mount the whole storage root or `/usr` (warn-only). Non-admins cannot, and admins are already root-equivalent via `docker.sock`. This makes Phase 3 depend on Phase 1, which contradicts spec line 22 ("phases are independent"); security outweighs independence. |
| H3a | Accepted | D8: forwarding from the AP is dropped except DNAT'd published ports; the UI copy now says guests reach NOMAD only. |
| H3b | Converted to a verification step | Docker's `FORWARD DROP` effect is unverified. D8's explicit drop makes the outcome the same either way. Checklist step 13 measures both. |
| H4 | Accepted | D11 saved-client rule with explicit pause and restore. All `dev` tokens parsed. `table all type unicast default` for v4/v6. Tests for multipath, policy tables and saved profiles (Tasks 1 and 4). |
| H5 | Accepted | `nmcli --wait 30`; admin apply timeout 60 s; UI timeout copy. |
| H6 | Accepted, with an unverified sub-point | PSK set via `nmcli connection edit` stdin, with a keyfile fallback. Test asserts the PSK is in no argv. Checklist step 5 checks `ps` and an awkward password. |
| H7 | Accepted | Downloads pinned to the release tag via Phase 0. `agent.json` carries `protocol` and `agent_version`. `isAgentCompatible` requires a version match (dev builds exempt). |
| H8 | Accepted | Country read-back gives `regulatoryCountryApplied` and a UI warning. Ubuntu-on-Pi documented as untested. x86 checklist step 4. |
| H9 | Accepted | Test "status with nmcli absent from PATH" (Task 4). |
| H10 | Partly accepted | The agent requires the hostctl dirs to be root-owned 0700 and not symlinks, and the installer creates them that way. **Rejected:** checking ownership of every ancestor. The only non-root owner on the path is `/opt/project-nomad`, owned by the installing user (`install_nomad.sh:412-413`), who already has sudo (the installer requires it). Custom apps cannot mount it (`custom_app_guard.ts` blocks the install tree). |
| H11 | Accepted | `GET /api/system/hotspot` added to Phase 1 `ADMIN_API_GETS`, with a test (Task 6). |
| H12 | Accepted | Status returns `hostStorageRoot` (from `DockerService.getHostStorageRoot`, `docker_service.ts:541`), and the install command shows `--storage <path>`. |
| X1 | Accepted | `NOMAD_RAW_BASE_URL` removed. Task 5 consumes Phase 0's base URL and release tag. Shared `install_nomad.sh` edits are coordinated through Phase 0. |
| X2 | Accepted | D2 records that Phase 2 introduces no host mechanism, resolving spec line 22's condition. hostctl is the one host-action channel for later phases. |
