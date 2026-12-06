# Optional Authentication Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add opt-in sign-in to the NOMAD Command Center. It is off by default. When it is on, there are `admin` and `user` accounts, admin-only management and mutating APIs, and a "guests may read" toggle.

**Architecture:** One pure policy module (`admin/app/utils/access_policy.ts`) maps every `METHOD pattern` to an access level and decides allow, unauthenticated or forbidden. A single router-level middleware applies it to every registered route. Any route that is not on an allow-list, GETs included, is admin-only, so new routes fail closed. Sessions use `@adonisjs/session` (cookie store) and `@adonisjs/auth` (session guard). Each session carries an issued-at time and the user's `session_version`, so sessions can be revoked and expire on the server. Shield CSRF is enforced whenever sign-in is on, and always on `/api/auth/*`. Settings live in `KVStore` behind a 10-second in-process cache. Recovery uses two `ace` commands run inside the admin container.

**Tech Stack:** AdonisJS 6 (`@adonisjs/auth` 9.6.0, `@adonisjs/session` 7.7.1, `@adonisjs/shield` 8.2.0, Lucid 21, VineJS 4), React 19 + Inertia 2, axios 1.18, Uppy 5, `node:test` unit specs, Japa functional specs.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Phase 1, Goal 1). The spec now has a **Phase 0** (fork distribution: CI, installer, compose and updater pull this fork's images). This plan does not depend on it. Recovery commands run with `docker exec` inside whatever admin image Phase 0 ships, and the container name `nomad_admin` is assumed unchanged.

**Review:** `docs/superpowers/reviews/2026-12-06-1-optional-auth-review.md`. The disposition of each finding is at the end of this plan.

## Global Constraints

- Auth is "opt-in, **off by default** so existing installs and NOMAD's 'open on a trusted LAN' model are unchanged."
- "one admin account created in a first-run flow, optional extra accounts with role `admin` or `user`"
- "admin-only for settings, installs, deletions, updates, custom containers and any mutating API"
- "a toggle for whether unauthenticated visitors may read the library, maps and chat (default: may read)"
- "Built on `@adonisjs/auth` (already a dependency, not configured) with the session guard"
- "Password reset via an `ace` CLI command run on the host. Rate-limit login."
- Non-goal: "Protecting bundled third-party apps that listen on their own ports (Kiwix, Kolibri, Jellyfin...) behind NOMAD auth. Document the limitation."
- Non-goal: "Internet-facing hardening beyond what auth gives; NOMAD remains a LAN appliance."
- Anti-goal: "Locking out an existing install on upgrade (auth must default off; migrations must be additive)."
- Anti-goal: "Any feature that needs internet at runtime."
- "Lucid migrations in `admin/database/migrations/`, settings in `KVStore`."
- "`node:test` unit specs in `admin/tests/unit/*.spec.ts` (run with `npm run test:unit` in `admin/`); pure decision logic goes in `admin/app/utils/*`."
- "Every behaviour change is opt-in or invisible to existing installs."
- "Each plan ends with docs updates under `admin/docs/` and a README/FAQ line where user-visible."
- Planner's constraint: **no new required environment variables.** Existing `compose.yml` files on users' hosts must boot unchanged. `SESSION_DRIVER` stays unused, and the store is hard-coded to `cookie`.
- Planner's constraint: NOMAD is served over plain HTTP on a LAN. **No cookie may be `secure: true`.** That covers the session cookie (`config/session.ts`), the app-wide cookie defaults (`config/app.ts:37`, currently `secure: app.inProduction`, which Shield's `XSRF-TOKEN` inherits) and Shield's `csrf.cookieOptions`.
- Planner's constraint: **no trust by source address.** Every installed app container is attached to the shared `nomad` network (`app/services/docker_service.ts:890-897`) and can reach the admin API directly. The policy has no IP, network or loopback allow-list, and `decideAccess` takes no address input. Requests from containers, from loopback and from the LAN are treated the same: session or nothing. With sign-in off, unauthenticated container access to the admin API remains the accepted and documented risk it is today.
- Planner's constraint: all `/api` routes added here go through `documented()`. The OpenAPI completeness gate in `admin/tests/functional/openapi.spec.ts` must stay green.

## Review Focus

1. **Plain-HTTP cookies.** On `http://192.168.x.x:8080` in production, a `Secure` session or XSRF cookie is dropped by the browser. With the session cookie gone, login loops back to `/login`. With the XSRF cookie gone, every POST fails CSRF once sign-in is on. Pinned by `auth_constants.spec.ts` and by the functional test `cookie_config.spec.ts` (`effective cookie options are never secure`) in Task 3.
2. **Lockout while enabling or administering.** Cases to guard against:
   - The person who enables sign-in ends up not signed in.
   - The last admin is demoted or deleted, including by two concurrent demotions.
   - An admin deletes their own account.
   - A cross-site form posts to `/api/auth/enable` while sign-in is off.
   - `ace auth:disable` run from another process has to take effect without a restart.

   Pinned by the `decideEnableAuth` / `checkUserChange` tests (Task 2), the `AuthSettingsCache` TTL test (Task 3), the `/api/auth/*` CSRF case of `shouldEnforceCsrf` (Task 1), and the HTTP test `enable rejects form posts and missing XSRF` (Task 5).
3. **Requests that bypass axios.** Raw `fetch` and Uppy uploads skip axios, so they carry no XSRF header. Once sign-in is on, these fail CSRF: chat streaming (`inertia/lib/api.ts:344,370`), drug-reference download/ingest/reset (`inertia/pages/drug-reference/index.tsx:395,408,429`) and ZIM upload (`inertia/components/ZimUploader/index.tsx:36`). Pinned by the `readXsrfToken` tests and the file-level gate in Task 7. A CSRF failure is reported as JSON 403 `{error:'csrf'}` instead of Shield's silent 302, which the HTTP test in Task 5 pins.
4. **Automatic writes from read pages.** Guests and `user`s trigger these without clicking anything, so they must keep working:
   - the theme toggle (`inertia/hooks/useTheme.ts:26`)
   - chat model memory (`inertia/components/chat/index.tsx:252`)
   - unloading chat models on load, model switch and session switch (`inertia/components/chat/index.tsx:266,296,378`)

   Every other key stays admin-only. `apps.homebox.apiKeyPepper` must not be readable by non-admins. Pinned by the `settingKey` and unload cases in `access_policy.spec.ts` (Task 1) and the HTTP tests in Task 5 that hit the real middleware.
5. **Open redirect, odd usernames, stale sessions.** Cases:
   - `?next=//evil.example` and `?next=/\evil.example` land on `/home`.
   - `Admin` and `admin` are the same account.
   - `ace auth:reset-password "jo smith" --create` is refused.
   - A session from before a password reset stops working.

   Pinned by the `safeNextPath`, `normalizeUsername`, `resolveResetPlan` and `isSessionValid` tests (Tasks 1, 2, 6) and the HTTP test `password reset revokes other sessions` (Task 5).

---

## Decisions (planner's calls, referenced by tasks)

- **Roles:** `admin` (everything) and `user` (a signed-in reader who can also change their own password). Guests have no account.
- **Access levels:** `public` is always allowed. `read` lets guests in when `auth.guestRead` is on, plus any user. `member` needs any signed-in user. `admin` needs the admin role.
- **Default rule (fail closed):** every route is `admin` unless it appears in `PUBLIC_ROUTES`, `READ_PAGES`, `READ_API_GETS`, `READ_API_WRITES` or `MEMBER_API_WRITES`. GETs are included, so a route a later phase adds is admin-only until someone lists it on purpose. The Task 5 snapshot test fails when the non-admin set changes without review.
- **Chat for guests (a flagged, deliberate reading of the spec):** the spec gives guests "read" on chat, and chatting is a POST. These are therefore `read`, the minimum writes chatting needs:
  - `POST /api/ollama/chat`
  - creating a session, appending to it and renaming it
  - `POST /api/ollama/unload-chat-models`, which is automatic housekeeping that keeps one chat model resident
  - the `ui.theme` and `chat.lastModel` settings keys

  Every deletion stays `admin`, as the spec says, including single-chat delete and delete-all. Map marker writes are `admin` too. Chat history stays shared, as it is today; per-user chat ownership is out of scope.
- **Settings keys:** PATCH `/api/system/settings` is `read` for `ui.theme` and `chat.lastModel`, and `admin` for every other key. GET is `read` for keys in `GUEST_READABLE_SETTING_KEYS` and `admin` for all others, which keeps `apps.homebox.apiKeyPepper` admin-only. `auth.*` keys are never added to `SETTINGS_KEYS`, so the generic endpoint cannot toggle auth.
- **First-run flow:** the new Settings → Security page. With no users, a form creates the first admin and turns sign-in on in one request (`POST /api/auth/enable`), and the same request signs the creator in. If users already exist from an earlier enable/disable cycle, the form asks for an existing admin's credentials instead. Either way, the person who enables auth is signed in as admin when the response returns. `/api/auth/*` writes always require JSON and a valid XSRF token, even while sign-in is off, so another website cannot enable sign-in behind the owner's back.
- **Fail-open state:** `auth.enabled=true` with zero admins is a corrupted state. It is reachable through host database edits, and concurrent demotions are prevented by a row-locked transaction (Task 4). In that state the access check treats auth as off and logs a warning, which honours the "no lockout" anti-goal.
- **Auth state load failure:** `PUBLIC_ROUTES`, `/api/health` included, never load auth state, so the healthcheck stays DB-free. If a load fails, the cache serves the last good state. With no last good state it rethrows (500). A missing `users` table is treated as `hasAdmin: false`, so a dev DB that has not been migrated keeps working with auth effectively off.
- **Internal callers:** there are no internal HTTP callers. The updater sidecar talks over the shared volume `/app/update-shared` (`app/services/system_update_service.ts:15`), the disk collector writes files, and ace/queue commands call services in-process. The compose healthcheck hits `GET /api/health`, which is `public`. Cross-origin map consumers read `GET /api/maps/styles`, which is in `READ_API_GETS`, plus static tiles. Static tiles are served by server-level middleware (`start/kernel.ts:34`) that runs before the router, so they are not gated; this is documented. No API tokens and no IP trust (see Global Constraints).
- **Middleware order:** bodyparser → session → `auth_state` → `initialize_auth` → `access_control` → shield → compression. Access control runs before Shield, so a signed-out client gets the policy's 401/redirect rather than a CSRF failure. `E_BAD_CSRF_TOKEN` is converted to JSON 403 `{error:'csrf', message:'Your session expired. Reload the page and try again.'}` for `/api/*` and `/__transmit/*`. Pages keep Shield's redirect-back.
- **CSRF:** Shield CSRF is on, and `exceptRoutes` is a function that returns `!shouldEnforceCsrf(...)`. CSRF is enforced when effective auth is on and on every `/api/auth/*` route, and never on `/__transmit/*`. Curl scripts and existing installs see no change while sign-in is off. axios and Inertia send `X-XSRF-TOKEN` from the `XSRF-TOKEN` cookie automatically, and raw `fetch` and Uppy add it through `inertia/lib/csrf.ts`. Verified against shield 8.2.0 sources by the reviewer: `exceptRoutes` accepts a function, and the cookie is set even on excepted requests.
- **Rate limit:** an in-memory sliding window, since `@adonisjs/limiter` is not a dependency and the admin is a single web process. A key is blocked after 5 failures per (IP, username) or 20 failures per IP within 15 minutes. Blocked requests get 429 with `Retry-After`. The counters reset on restart (documented). The IP is used only for throttling, never for trust.
- **Session:**
  - Store and cookie: cookie store (it survives the admin container restart during self-update), cookie name `nomad-session`, age `24h`, `httpOnly: true`, `sameSite: 'lax'`, `secure: false`.
  - Server-side expiry: at login the session stores `auth_iat` (ms) and `auth_sv`, the user's `session_version`. The access middleware rejects sessions older than 24 h and sessions whose `auth_sv` differs from the user's current version. Either way it logs the user out and treats them as a guest.
  - Revocation: `session_version` is bumped on password change or reset, on role change, and for every user on `auth:disable` / `POST /api/auth/disable`. Logout clears only the browser's cookie, a cookie-store limitation that is documented.
- **Recovery:** `docker exec -it nomad_admin node ace auth:reset-password <username>` (with `--create` and `--role`), and `docker exec nomad_admin node ace auth:disable`.

## File Structure

| File | Responsibility |
|---|---|
| `admin/app/utils/access_policy.ts` (new) | Route → level mapping, allow/deny decision, denial response shape, `safeNextPath`, `shouldEnforceCsrf`. Pure. |
| `admin/app/utils/auth_guards.ts` (new) | Username/password rules, enable-flow decision, last-admin/self-delete guard. Pure. |
| `admin/app/utils/login_throttle.ts` (new) | In-memory login failure limiter with injected clock. |
| `admin/app/utils/auth_settings_cache.ts` (new) | TTL cache around an async `AuthState` loader. Pure (loader and clock injected). |
| `admin/constants/auth.ts` (new) | Session cookie options and auth KV defaults shared by config and tests. |
| `admin/database/migrations/1787100000001_create_users_table.ts` (new) | Additive `users` table. |
| `admin/app/models/user.ts` (new) | Lucid model with `withAuthFinder`. |
| `admin/config/auth.ts` (new), `admin/config/session.ts` (rewrite), `admin/config/shield.ts`, `admin/adonisrc.ts`, `admin/start/kernel.ts` | Wiring. |
| `admin/app/services/auth_state_service.ts` (new) | Singleton cache that loads KV and admin existence. |
| `admin/app/services/auth_service.ts` (new) | User CRUD, password set, enable/disable, guest-read. Shared by the controller and ace. |
| `admin/app/middleware/auth_state_middleware.ts` (new) | Puts `ctx.authState` on the request for non-public routes. |
| `admin/app/middleware/access_control_middleware.ts` (new) | Applies the policy and the session validity check to every route. |
| `admin/app/exceptions/handler.ts` | Turns `E_BAD_CSRF_TOKEN` into JSON 403 on API paths. |
| `admin/app/controllers/auth_controller.ts` (new), `admin/app/validators/auth.ts` (new) | Login page and auth API. |
| `admin/commands/auth/reset_password.ts`, `admin/commands/auth/disable.ts` (new) | Host-side recovery. |
| `admin/inertia/lib/csrf.ts`, `admin/inertia/lib/auth.ts` (new) | Frontend XSRF header and auth view helpers. |
| `admin/inertia/pages/login.tsx`, `admin/inertia/pages/errors/forbidden.tsx`, `admin/inertia/pages/settings/security.tsx`, `admin/inertia/components/AuthStatus.tsx` (new) | UI. |
| `admin/docs/authentication.md` (new) | User docs. |

---

### Task 1: Route access policy (pure)

**Files:**
- Create: `admin/app/utils/access_policy.ts`
- Test: `admin/tests/unit/access_policy.spec.ts`

**Interfaces:**
- Consumes: nothing.
- Produces:
  - `type AccessLevel = 'public' | 'read' | 'member' | 'admin'`
  - `type Role = 'admin' | 'user'`
  - `type AccessDecision = 'allow' | 'unauthenticated' | 'forbidden'`
  - `const PUBLIC_ROUTES, READ_PAGES, READ_API_GETS, READ_API_WRITES, MEMBER_API_WRITES: readonly string[]`. Entries are `"METHOD /pattern"`, exactly as Adonis reports `ctx.route.pattern`. The reviewer confirmed patterns carry a leading slash, and transmit's routes are `/__transmit/...`.
  - `const GUEST_WRITABLE_SETTING_KEYS = ['ui.theme', 'chat.lastModel'] as const`
  - `const GUEST_READABLE_SETTING_KEYS = ['ui.theme', 'ui.hasVisitedEasySetup', 'chat.lastModel', 'chat.suggestionsEnabled', 'rag.enabled', 'ai.assistantCustomName', 'ai.autoThinking'] as const`
  - `resolveRouteAccess(method: string, pattern: string | undefined, opts?: { settingKey?: string }): AccessLevel`
  - `decideAccess(input: { level: AccessLevel; authEnabled: boolean; guestRead: boolean; hasAdmin: boolean; role: Role | null }): AccessDecision`. It deliberately has **no** IP or network input; see Global Constraints.
  - `denialResponse(decision: 'unauthenticated' | 'forbidden', req: { method: string; path: string; url: string }): { kind: 'json'; status: 401 | 403; body: { error: 'auth_required' | 'forbidden'; message: string } } | { kind: 'redirect'; to: string } | { kind: 'forbidden_page' }`
  - `safeNextPath(raw: unknown): string`
  - `shouldEnforceCsrf(effectiveAuthEnabled: boolean, path: string): boolean`
  - `isApiPath(path: string): boolean`: true for `/api/` and `/__transmit/` prefixes. The Task 5 CSRF handler uses it too.

List contents (copy exactly; Task 5's tests check that each entry matches a real route, and snapshot the whole non-admin set):

- `PUBLIC_ROUTES`: `GET /api/health`, `GET /login`, `GET /api/auth/status`, `POST /api/auth/login`, `POST /api/auth/logout`
- `READ_PAGES`:
  - `GET /`, `GET /home`, `GET /about`, `GET /chat`, `GET /knowledge-base` (legacy redirect to chat), `GET /maps`
  - `GET /docs`, `GET /docs/:slug`
  - `GET /drug-reference`, `GET /drug-reference/interactions`, `GET /drug-reference/:id`
  - `GET /conditions`, `GET /conditions/:slug`
  - `GET /reference`, `GET /reference/assets/standalone.js`
- `READ_API_GETS`. These are the reads behind the library, maps, chat and medical reference pages, taken from the API calls those pages and their components make:
  - Library and services: `GET /api/system/services`, `GET /api/zim/list`, `GET /api/docs/list`
  - Maps: `GET /api/maps/regions`, `GET /api/maps/styles`, `GET /api/maps/markers`
  - Chat: `GET /api/ollama/installed-models`, `GET /api/chat/sessions`, `GET /api/chat/sessions/:id`, `GET /api/chat/suggestions`, `GET /api/rag/collections`
  - Medical reference: `GET /api/drug-reference/search`, `GET /api/drug-reference/status`, `GET /api/drug-reference/interactions`, `GET /api/conditions/drugs`
  - API docs: `GET /api/openapi.json`
- `READ_API_WRITES`: `POST /api/ollama/chat`, `POST /api/ollama/unload-chat-models`, `POST /api/chat/sessions`, `PUT /api/chat/sessions/:id`, `POST /api/chat/sessions/:id/messages`
- `MEMBER_API_WRITES`: `POST /api/auth/password`

Rule order for `resolveRouteAccess`:
1. Treat `HEAD` as `GET`. An `undefined` pattern returns `admin`.
2. A `PUBLIC_ROUTES` entry returns `public`.
3. A pattern starting with `/__transmit/` returns `read`.
4. `/api/system/settings`: GET returns `read` if the key is in `GUEST_READABLE_SETTING_KEYS`, otherwise `admin`. PATCH returns `read` if the key is in `GUEST_WRITABLE_SETTING_KEYS`, otherwise `admin`. A missing key returns `admin`.
5. Any GET returns `read` if it is in `READ_PAGES` or `READ_API_GETS`, otherwise `admin`.
6. A `READ_API_WRITES` entry returns `read`. A `MEMBER_API_WRITES` entry returns `member`.
7. Anything else returns `admin`.

`decideAccess`: return `allow` if `!authEnabled || !hasAdmin`, if the level is `public`, or if the role is `admin`. Otherwise use this table:

| Level | role `user` | guest |
|---|---|---|
| `read` | allow | allow if `guestRead`, else unauthenticated |
| `member` | allow | unauthenticated |
| `admin` | forbidden | unauthenticated |

`denialResponse`: when `isApiPath(path)`, return JSON. A 401 carries `{error:'auth_required', message:'Sign in to continue.'}`. A 403 carries `{error:'forbidden', message:'An administrator account is required for this action.'}`. Outside those paths, `unauthenticated` with GET redirects to `/login?next=` followed by `encodeURIComponent(url)`. A non-GET gets the 401 JSON. `forbidden` gets `forbidden_page`.

`safeNextPath`: return the input when it is a string that starts with `/`, does not start with `//` or `/\`, contains no characters below 0x20, and does not start with `/login`. Otherwise return `/home`.

`shouldEnforceCsrf`: `false` when the path starts with `/__transmit/`. Otherwise `true` when the path starts with `/api/auth/`, whatever the auth state (this stops cross-site enable). Otherwise `effectiveAuthEnabled`.

- [ ] **Step 1: Write the failing tests** in `admin/tests/unit/access_policy.spec.ts` (style: `node:test` + `node:assert/strict`, import `../../app/utils/access_policy.js`):

```ts
test('mutating routes default to admin, including every deletion', () => {
  assert.equal(resolveRouteAccess('POST', '/api/system/services/install'), 'admin')
  assert.equal(resolveRouteAccess('DELETE', '/api/zim/:filename'), 'admin')
  assert.equal(resolveRouteAccess('DELETE', '/api/chat/sessions/all'), 'admin')
  assert.equal(resolveRouteAccess('DELETE', '/api/chat/sessions/:id'), 'admin')
  assert.equal(resolveRouteAccess('PATCH', '/api/maps/markers/:id'), 'admin')
  assert.equal(resolveRouteAccess('POST', '/api/some/future/route'), 'admin')
})
test('page GETs: library/maps/chat are read, settings and installs are admin, unknown pages are admin', () => {
  for (const p of ['/home', '/chat', '/knowledge-base', '/maps', '/docs/:slug', '/drug-reference/:id']) assert.equal(resolveRouteAccess('GET', p), 'read')
  for (const p of ['/settings/system', '/supply-depot', '/easy-setup', '/settings/security', '/brand-new-page']) assert.equal(resolveRouteAccess('GET', p), 'admin')
})
test('API GETs fail closed: only the allow-list is read', () => {
  assert.equal(resolveRouteAccess('GET', '/api/zim/list'), 'read')
  assert.equal(resolveRouteAccess('HEAD', '/api/maps/styles'), 'read')
  for (const p of ['/api/system/debug-info', '/api/zim/browse-library', '/api/system/latest-version', '/api/ollama/remote-status',
                   '/api/benchmark/settings', '/api/rag/files/download', '/api/rag/files/content', '/api/system/future-thing'])
    assert.equal(resolveRouteAccess('GET', p), 'admin', p)
})
test('chat use is read, including the automatic model unload', () => {
  assert.equal(resolveRouteAccess('POST', '/api/ollama/chat'), 'read')
  assert.equal(resolveRouteAccess('POST', '/api/ollama/unload-chat-models'), 'read')
  assert.equal(resolveRouteAccess('POST', '/api/chat/sessions/:id/messages'), 'read')
  assert.equal(resolveRouteAccess('POST', '/api/auth/password'), 'member')
})
test('settings endpoint is keyed', () => {
  assert.equal(resolveRouteAccess('PATCH', '/api/system/settings', { settingKey: 'ui.theme' }), 'read')
  assert.equal(resolveRouteAccess('PATCH', '/api/system/settings', { settingKey: 'chat.lastModel' }), 'read')
  assert.equal(resolveRouteAccess('PATCH', '/api/system/settings', { settingKey: 'rag.enabled' }), 'admin')
  assert.equal(resolveRouteAccess('PATCH', '/api/system/settings', {}), 'admin')
  assert.equal(resolveRouteAccess('GET', '/api/system/settings', { settingKey: 'ui.theme' }), 'read')
  assert.equal(resolveRouteAccess('GET', '/api/system/settings', { settingKey: 'apps.homebox.apiKeyPepper' }), 'admin')
  assert.equal(resolveRouteAccess('GET', '/api/system/settings', { settingKey: 'ai.remoteOllamaUrl' }), 'admin')
  assert.equal(resolveRouteAccess('GET', '/api/system/settings', {}), 'admin')
})
test('public and transmit routes', () => {
  assert.equal(resolveRouteAccess('GET', '/api/health'), 'public')
  assert.equal(resolveRouteAccess('POST', '/api/auth/login'), 'public')
  assert.equal(resolveRouteAccess('POST', '/__transmit/subscribe'), 'read')
  assert.equal(resolveRouteAccess('GET', undefined), 'admin')
})
test('decideAccess: auth off or no admin allows everything', () => {
  const base = { level: 'admin' as const, guestRead: false, role: null }
  assert.equal(decideAccess({ ...base, authEnabled: false, hasAdmin: true }), 'allow')
  assert.equal(decideAccess({ ...base, authEnabled: true, hasAdmin: false }), 'allow')
})
test('decideAccess matrix', () => {
  const on = { authEnabled: true, hasAdmin: true }
  assert.equal(decideAccess({ ...on, level: 'read', guestRead: true, role: null }), 'allow')
  assert.equal(decideAccess({ ...on, level: 'read', guestRead: false, role: null }), 'unauthenticated')
  assert.equal(decideAccess({ ...on, level: 'read', guestRead: false, role: 'user' }), 'allow')
  assert.equal(decideAccess({ ...on, level: 'member', guestRead: true, role: null }), 'unauthenticated')
  assert.equal(decideAccess({ ...on, level: 'member', guestRead: true, role: 'user' }), 'allow')
  assert.equal(decideAccess({ ...on, level: 'admin', guestRead: true, role: 'user' }), 'forbidden')
  assert.equal(decideAccess({ ...on, level: 'admin', guestRead: true, role: null }), 'unauthenticated')
  assert.equal(decideAccess({ ...on, level: 'admin', guestRead: false, role: 'admin' }), 'allow')
  assert.equal(decideAccess({ ...on, level: 'public', guestRead: false, role: null }), 'allow')
})
test('decideAccess takes no source-address input (no network trust)', () => {
  assert.equal(decideAccess.length, 1)
  // @ts-expect-error: ip is not part of the input type
  assert.equal(decideAccess({ level: 'admin', authEnabled: true, guestRead: true, hasAdmin: true, role: null, ip: '127.0.0.1' }), 'unauthenticated')
})
test('denialResponse shapes', () => {
  assert.deepEqual(denialResponse('unauthenticated', { method: 'POST', path: '/api/zim/upload', url: '/api/zim/upload' }),
    { kind: 'json', status: 401, body: { error: 'auth_required', message: 'Sign in to continue.' } })
  assert.deepEqual(denialResponse('forbidden', { method: 'GET', path: '/api/system/debug-info', url: '/api/system/debug-info' }),
    { kind: 'json', status: 403, body: { error: 'forbidden', message: 'An administrator account is required for this action.' } })
  assert.deepEqual(denialResponse('unauthenticated', { method: 'GET', path: '/settings/maps', url: '/settings/maps?tab=1' }),
    { kind: 'redirect', to: '/login?next=%2Fsettings%2Fmaps%3Ftab%3D1' })
  assert.deepEqual(denialResponse('forbidden', { method: 'GET', path: '/settings/maps', url: '/settings/maps' }), { kind: 'forbidden_page' })
})
test('safeNextPath blocks open redirects', () => {
  assert.equal(safeNextPath('/settings/maps?x=1'), '/settings/maps?x=1')
  for (const bad of ['//evil.example', '/\\evil.example', 'https://evil.example', 'javascript:alert(1)', '/login?next=/x', '/a\nb', '', undefined, 42])
    assert.equal(safeNextPath(bad), '/home')
})
test('shouldEnforceCsrf', () => {
  assert.equal(shouldEnforceCsrf(false, '/api/zim/upload'), false)
  assert.equal(shouldEnforceCsrf(true, '/api/zim/upload'), true)
  assert.equal(shouldEnforceCsrf(true, '/__transmit/subscribe'), false)
  assert.equal(shouldEnforceCsrf(false, '/api/auth/enable'), true)   // cross-site enable while auth is off
  assert.equal(shouldEnforceCsrf(false, '/api/auth/login'), true)
})
```

- [ ] **Step 2: Run** `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/access_policy.spec.ts`. Expected: FAIL (module not found).
- [ ] **Step 3: Implement** `admin/app/utils/access_policy.ts` using the lists and rules above. Use `Set`s built from the lists for lookups. The file must import nothing from `@adonisjs/*` because the frontend imports `safeNextPath` from it.
- [ ] **Step 4: Run** the same command. Expected: all tests PASS.
- [ ] **Step 5: Commit** `git add admin/app/utils/access_policy.ts admin/tests/unit/access_policy.spec.ts && git commit -m "feat(auth): pure route access policy"`

---

### Task 2: Auth guards and login throttle (pure)

**Files:**
- Create: `admin/app/utils/auth_guards.ts`, `admin/app/utils/login_throttle.ts`
- Test: `admin/tests/unit/auth_guards.spec.ts`, `admin/tests/unit/login_throttle.spec.ts`

**Interfaces:**
- Consumes: `Role` from `access_policy.ts`.
- Produces (`auth_guards.ts`):
  - `USERNAME_PATTERN = /^[a-z0-9][a-z0-9._-]{2,31}$/`
  - `PASSWORD_MIN = 8`, `PASSWORD_MAX = 128`
  - `normalizeUsername(raw: string): string`: trim, then lowercase.
  - `validatePassword(pw: string): string | null`. Messages: `'Password must be at least 8 characters.'` and `'Password must be at most 128 characters.'`
  - `decideEnableAuth(input: { userCount: number; verifiedRole: Role | null }): { kind: 'create_first_admin' } | { kind: 'sign_in_admin' } | { kind: 'reject'; message: string }`
  - `checkUserChange(users: { id: number; role: Role }[], actorId: number | null, change: { targetId: number; kind: 'delete' } | { targetId: number; kind: 'set_role'; role: Role }): string | null`
  - `SESSION_MAX_AGE_MS = 24 * 60 * 60_000`
  - `isSessionValid(session: { iat: unknown; sv: unknown }, userSessionVersion: number, now: number, maxAgeMs?: number): boolean`. Returns true only when `iat` is a finite number with `0 <= now - iat <= maxAgeMs` and `sv === userSessionVersion`. A missing or garbled value returns false.
- Produces (`login_throttle.ts`):
  - `LOGIN_LIMITS = { perUser: 5, perIp: 20, windowMs: 15 * 60_000, maxKeys: 10_000 }`
  - `class LoginThrottle { constructor(opts?: Partial<typeof LOGIN_LIMITS> & { now?: () => number }); check(ip: string, username: string): { allowed: true } | { allowed: false; retryAfterSec: number }; recordFailure(ip: string, username: string): void; recordSuccess(ip: string, username: string): void }`
  - `export const loginThrottle = new LoginThrottle()` (process singleton)

Decision copy:
- `decideEnableAuth`: `userCount === 0` returns `create_first_admin`. Role `admin` returns `sign_in_admin`. Role `user` returns reject `'Only an administrator account can turn on sign-in.'`. `null` returns reject `'Username or password is incorrect.'`
- `checkUserChange`: if the target is missing, return `'User not found.'`. If the change is a delete with `targetId === actorId`, return `'You cannot delete the account you are signed in with.'`. If deleting or demoting the only admin, return `'NOMAD must keep at least one administrator.'`. Otherwise return `null`.
- Throttle: failures are timestamps in a sliding window, with keys `u:${ip}|${username}` and `ip:${ip}`. A key is blocked when its count within the window is at least the limit. `retryAfterSec = ceil((oldestInWindow + windowMs - now) / 1000)`. `recordSuccess` clears only the user key. When the key count exceeds `maxKeys`, evict the oldest-inserted keys, relying on `Map` order.

- [ ] **Step 1: Write the failing tests.**

```ts
// auth_guards.spec.ts
test('normalizeUsername folds case and whitespace', () => { assert.equal(normalizeUsername('  Admin '), 'admin') })
test('USERNAME_PATTERN', () => {
  for (const ok of ['admin', 'jo.doe', 'a_1', 'x-y-z']) assert.ok(USERNAME_PATTERN.test(ok))
  for (const bad of ['ab', '-lead', 'has space', 'UPPER', 'a'.repeat(33), 'émile']) assert.ok(!USERNAME_PATTERN.test(bad))
})
test('validatePassword bounds', () => {
  assert.equal(validatePassword('1234567'), 'Password must be at least 8 characters.')
  assert.equal(validatePassword('12345678'), null)
  assert.equal(validatePassword('x'.repeat(129)), 'Password must be at most 128 characters.')
})
test('isSessionValid: issued-at window and session version', () => {
  const day = 24 * 60 * 60_000
  assert.equal(isSessionValid({ iat: 1000, sv: 3 }, 3, 1000 + day), true)
  assert.equal(isSessionValid({ iat: 1000, sv: 3 }, 3, 1001 + day), false)   // older than 24 h
  assert.equal(isSessionValid({ iat: 1000, sv: 2 }, 3, 2000), false)         // revoked by password reset
  assert.equal(isSessionValid({ iat: 5000, sv: 3 }, 3, 1000), false)         // issued in the future
  assert.equal(isSessionValid({ iat: undefined, sv: 3 }, 3, 1000), false)
  assert.equal(isSessionValid({ iat: '1000', sv: '3' }, 3, 2000), false)
})
test('decideEnableAuth', () => {
  assert.deepEqual(decideEnableAuth({ userCount: 0, verifiedRole: null }), { kind: 'create_first_admin' })
  assert.deepEqual(decideEnableAuth({ userCount: 2, verifiedRole: 'admin' }), { kind: 'sign_in_admin' })
  assert.deepEqual(decideEnableAuth({ userCount: 2, verifiedRole: 'user' }), { kind: 'reject', message: 'Only an administrator account can turn on sign-in.' })
  assert.deepEqual(decideEnableAuth({ userCount: 2, verifiedRole: null }), { kind: 'reject', message: 'Username or password is incorrect.' })
})
test('checkUserChange protects the last admin and self', () => {
  const users = [{ id: 1, role: 'admin' as const }, { id: 2, role: 'user' as const }]
  assert.equal(checkUserChange(users, 1, { targetId: 1, kind: 'delete' }), 'You cannot delete the account you are signed in with.')
  assert.equal(checkUserChange(users, 1, { targetId: 1, kind: 'set_role', role: 'user' }), 'NOMAD must keep at least one administrator.')
  assert.equal(checkUserChange(users, 1, { targetId: 2, kind: 'delete' }), null)
  assert.equal(checkUserChange(users, 1, { targetId: 9, kind: 'delete' }), 'User not found.')
  const twoAdmins = [{ id: 1, role: 'admin' as const }, { id: 3, role: 'admin' as const }]
  assert.equal(checkUserChange(twoAdmins, 1, { targetId: 3, kind: 'set_role', role: 'user' }), null)
})
// login_throttle.spec.ts
test('blocks after 5 failures for one user and reports retry-after', () => {
  let t = 0; const th = new LoginThrottle({ now: () => t })
  for (let i = 0; i < 5; i++) { assert.deepEqual(th.check('1.1.1.1', 'admin'), { allowed: true }); th.recordFailure('1.1.1.1', 'admin'); t += 1000 }
  assert.deepEqual(th.check('1.1.1.1', 'admin'), { allowed: false, retryAfterSec: 895 })
  assert.deepEqual(th.check('1.1.1.1', 'other'), { allowed: true })
})
test('window slides: failures older than 15 minutes stop counting', () => {
  let t = 0; const th = new LoginThrottle({ now: () => t })
  for (let i = 0; i < 5; i++) th.recordFailure('ip', 'u')
  t = 15 * 60_000 + 1
  assert.deepEqual(th.check('ip', 'u'), { allowed: true })
})
test('per-IP cap across usernames', () => {
  const th = new LoginThrottle({ now: () => 0 })
  for (let i = 0; i < 20; i++) th.recordFailure('ip', `u${i}`)
  assert.equal(th.check('ip', 'fresh').allowed, false)
})
test('success clears the user key only', () => {
  const th = new LoginThrottle({ now: () => 0 })
  for (let i = 0; i < 5; i++) th.recordFailure('ip', 'u')
  th.recordSuccess('ip', 'u')
  assert.deepEqual(th.check('ip', 'u'), { allowed: true })
})
test('memory is bounded', () => {
  const th = new LoginThrottle({ now: () => 0, maxKeys: 100 })
  for (let i = 0; i < 1000; i++) th.recordFailure(`ip${i}`, 'u')
  assert.ok((th as any).size() <= 100)   // expose size(): number for tests
})
```

- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/auth_guards.spec.ts tests/unit/login_throttle.spec.ts`. Expected: FAIL (modules not found).
- [ ] **Step 3: Implement** both modules as specified. Add `size(): number` (total keys) to `LoginThrottle`.
- [ ] **Step 4: Run** the same command. Expected: PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(auth): username/password rules, last-admin guard, login throttle"` (add the four files).

---

### Task 3: Users table, session/auth/shield wiring, auth state cache

This task produces no visible behaviour change. Auth stays off, nothing is gated yet, and CSRF is skipped everywhere except `/api/auth/*`, which does not exist yet.

**Files:**
- Create:
  - `admin/database/migrations/1787100000001_create_users_table.ts`. The prefix is distinct from Phase 5's `1787000000001`.
  - `admin/app/models/user.ts`, `admin/config/auth.ts`, `admin/constants/auth.ts`
  - `admin/app/utils/auth_settings_cache.ts`, `admin/app/services/auth_state_service.ts`, `admin/app/middleware/auth_state_middleware.ts`
- Modify:
  - `admin/config/session.ts` (replace the commented file)
  - `admin/config/app.ts:32-38` (cookie defaults)
  - `admin/config/shield.ts:18-23`
  - `admin/adonisrc.ts:39-62` (providers)
  - `admin/start/kernel.ts:41-46`
  - `admin/types/kv_store.ts` (add keys)
- Test: `admin/tests/unit/auth_settings_cache.spec.ts`, `admin/tests/unit/auth_constants.spec.ts`, `admin/tests/functional/cookie_config.spec.ts`

**Interfaces:**
- Consumes: `shouldEnforceCsrf`, `PUBLIC_ROUTES` (Task 1).
- Produces:
  - `users` table with these columns. `down()` drops the table.
    - `id` increments
    - `username` string(64), unique, not null
    - `password` string(255), not null
    - `role` string(16), not null, default `'user'`
    - `session_version` integer unsigned, not null, default `0`
    - `created_at`, `updated_at`
  - `User` model (`#models/user`) built as `compose(BaseModel, withAuthFinder(() => hash.use('scrypt'), { uids: ['username'], passwordColumnName: 'password' }))`, with `declare role: Role` and `declare sessionVersion: number`. `password` is `serializeAs: null`.
  - KV keys `'auth.enabled': 'boolean'` and `'auth.guestRead': 'boolean'` in `KV_STORE_SCHEMA`. They are **not** added to `SETTINGS_KEYS`.
  - `constants/auth.ts`:
    - `SESSION_COOKIE_NAME = 'nomad-session'`
    - `SESSION_AGE = '24h'`
    - `SESSION_COOKIE_OPTIONS = { path: '/', httpOnly: true, secure: false, sameSite: 'lax' } as const`
    - `XSRF_COOKIE_OPTIONS = { path: '/', secure: false, sameSite: 'lax', maxAge: '24h' } as const`
    - `APP_COOKIE_SECURE = false`
    - `AUTH_STATE_TTL_MS = 10_000`
    - `GUEST_READ_DEFAULT = true`
  - `type AuthState = { enabled: boolean; guestRead: boolean; hasAdmin: boolean }` (in `auth_settings_cache.ts`)
  - `class AuthSettingsCache { constructor(loader: () => Promise<AuthState>, ttlMs?: number, now?: () => number); get(): Promise<AuthState>; invalidate(): void }`. A failed load serves the last good value if one exists, and rethrows otherwise. It never caches the failure.
  - `auth_state_service.ts`:
    - `export const authState: AuthSettingsCache`. Its loader reads `auth.enabled` (null→false), `auth.guestRead` (null→`GUEST_READ_DEFAULT`) and `hasAdmin` (a `User.query().where('role','admin').first()` that is not null). A MySQL `ER_NO_SUCH_TABLE` error on `users` yields `hasAdmin: false`.
    - `export function effectiveAuthEnabled(s: AuthState | undefined): boolean` returning `!!s && s.enabled && s.hasAdmin`.
  - `HttpContext.authState?: AuthState`, declared by module augmentation in `auth_state_middleware.ts`. It is left `undefined` for `PUBLIC_ROUTES`, so `/api/health` never touches the DB.
  - Router middleware order in `start/kernel.ts`: bodyparser → `@adonisjs/session/session_middleware` → `#middleware/auth_state_middleware` → `@adonisjs/auth/initialize_auth_middleware` → shield → compression. Task 5 inserts access control between `initialize_auth` and shield.

- [ ] **Step 1: Write the failing tests.**

```ts
// auth_constants.spec.ts
import { SESSION_COOKIE_OPTIONS, XSRF_COOKIE_OPTIONS, APP_COOKIE_SECURE, GUEST_READ_DEFAULT } from '../../constants/auth.js'
import { SETTINGS_KEYS } from '../../constants/kv_store.js'
import { KV_STORE_SCHEMA } from '../../types/kv_store.js'
test('no cookie is secure-only (NOMAD is served over plain HTTP on a LAN)', () => {
  assert.equal(SESSION_COOKIE_OPTIONS.secure, false)
  assert.equal(SESSION_COOKIE_OPTIONS.httpOnly, true)
  assert.equal(SESSION_COOKIE_OPTIONS.sameSite, 'lax')
  assert.equal(XSRF_COOKIE_OPTIONS.secure, false)
  assert.equal(XSRF_COOKIE_OPTIONS.maxAge, '24h')   // matches the session, not the app default of 2h
  assert.equal(APP_COOKIE_SECURE, false)
})
test('auth keys exist but are not writable via the generic settings API', () => {
  assert.equal(KV_STORE_SCHEMA['auth.enabled'], 'boolean')
  assert.equal(KV_STORE_SCHEMA['auth.guestRead'], 'boolean')
  assert.ok(!SETTINGS_KEYS.some((k) => k.startsWith('auth.')))
})
test('guests may read by default', () => { assert.equal(GUEST_READ_DEFAULT, true) })
// auth_settings_cache.spec.ts
const S = (enabled: boolean) => ({ enabled, guestRead: true, hasAdmin: true })
test('caches within TTL and reloads after it', async () => {
  let t = 0, calls = 0, enabled = false
  const c = new AuthSettingsCache(async () => { calls++; return S(enabled) }, 10_000, () => t)
  assert.equal((await c.get()).enabled, false)
  enabled = true                      // e.g. `ace auth:disable` in another process flips the KV row
  t = 9_999; assert.equal((await c.get()).enabled, false)
  t = 10_000; assert.equal((await c.get()).enabled, true)
  assert.equal(calls, 2)
})
test('invalidate forces a reload', async () => {
  let calls = 0
  const c = new AuthSettingsCache(async () => { calls++; return S(true) }, 10_000, () => 0)
  await c.get(); c.invalidate(); await c.get()
  assert.equal(calls, 2)
})
test('concurrent gets share one load', async () => {
  let calls = 0
  const c = new AuthSettingsCache(async () => { calls++; await new Promise((r) => setTimeout(r, 5)); return S(true) }, 10_000, () => 0)
  await Promise.all([c.get(), c.get(), c.get()])
  assert.equal(calls, 1)
})
test('with no last good value a failed load rethrows and is not cached', async () => {
  let fail = true
  const c = new AuthSettingsCache(async () => { if (fail) throw new Error('db'); return S(true) }, 10_000, () => 0)
  await assert.rejects(c.get()); fail = false
  assert.equal((await c.get()).enabled, true)
})
test('a failed reload serves the last good value', async () => {
  let t = 0, fail = false
  const c = new AuthSettingsCache(async () => { if (fail) throw new Error('db'); return S(true) }, 10_000, () => t)
  await c.get(); fail = true; t = 20_000
  assert.equal((await c.get()).enabled, true)
})
// tests/functional/cookie_config.spec.ts (Japa, app booted)
test('effective cookie options are never secure', ({ assert }) => {
  assert.isFalse(config.get('app.http.cookie.secure'))
  assert.isFalse(config.get('session.cookie.secure'))
  assert.isFalse(config.get('shield.csrf.cookieOptions.secure'))
})
```

- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/auth_constants.spec.ts tests/unit/auth_settings_cache.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** `constants/auth.ts`, `auth_settings_cache.ts` and the KV keys, then rerun the step-2 command. Expected: PASS.
- [ ] **Step 4: Wire the framework.**
  - `config/app.ts`: change `cookie.secure` from `app.inProduction` to `APP_COOKIE_SECURE`. Shield's `XSRF-TOKEN` is written via `encryptedCookie`, which merges these defaults.
  - `config/session.ts`: `defineConfig({ enabled: true, cookieName: SESSION_COOKIE_NAME, clearWithBrowser: false, age: SESSION_AGE, cookie: SESSION_COOKIE_OPTIONS, store: 'cookie', stores: { cookie: stores.cookie() } })`. Leave `SESSION_DRIVER` commented in `start/env.ts`; no new env var.
  - `config/auth.ts`: `defineConfig({ default: 'web', guards: { web: sessionGuard({ useRememberMeTokens: false, provider: sessionUserProvider({ model: () => import('#models/user') }) }) } })`, plus the `Authenticators` and `GuardEvents` type augmentations the package's own stub generates.
  - `adonisrc.ts`: add the `() => import('@adonisjs/auth/auth_provider')` provider after the session provider.
  - `auth_state_middleware.ts`: when `ctx.route?.pattern` with the method is in `PUBLIC_ROUTES`, call `next()` without loading. Otherwise `ctx.authState = await authState.get()`, then `next()`.
  - `config/shield.ts` csrf: set these keys. `exceptRoutes` accepting a function and the cookie being set on excepted requests are both confirmed in shield 8.2.0 by the review, so no fallback is needed.
    - `enabled: true`
    - `exceptRoutes: (ctx) => !shouldEnforceCsrf(effectiveAuthEnabled(ctx.authState), ctx.request.url())`
    - `enableXsrfCookie: true`
    - `cookieOptions: XSRF_COOKIE_OPTIONS`
  - `start/kernel.ts`: uncomment the session middleware and set the order listed under Interfaces.
- [ ] **Step 5: Verify that nothing changes for an existing install, in production mode.**
  1. `cd admin && npm ci && npm run typecheck`. Expected: no errors.
  2. With the dev stack running, `node ace migration:run`. Expected: `migrated database/migrations/1787100000001_create_users_table`.
  3. `node ace test functional --files tests/functional/cookie_config.spec.ts`. Expected: PASS.
  4. `npm run build`, then `cd build && NODE_ENV=production node bin/server.js` with the dev `.env` values.
     - `curl -s -o /dev/null -w '%{http_code}' -X POST localhost:8080/api/content-updates/check -H 'content-type: application/json' -d '{}'`. Expected: the same status as before this task (not 403/302; CSRF is not enforced while auth is off).
     - `curl -sI localhost:8080/home | grep -i set-cookie`. Expected: both `nomad-session` and `XSRF-TOKEN`, neither carrying `Secure`.
  5. Stop MySQL and run `curl -sf localhost:8080/api/health`. Expected: `{"status":"ok"}`.
- [ ] **Step 6: Run** `npm run test:unit`. Expected: all PASS.
- [ ] **Step 7: Commit** `git commit -m "feat(auth): users table, session+auth+shield wiring (auth off by default)"`

---

### Task 4: Auth service, controller, validators and routes

**Files:**
- Create: `admin/app/services/auth_service.ts`, `admin/app/controllers/auth_controller.ts`, `admin/app/validators/auth.ts`, `admin/app/validators/responses/auth.ts`
- Modify: `admin/start/routes.ts` (new `/login` page route and `/api/auth` group, all through `documented()`)
- Test: `admin/tests/unit/auth_validators.spec.ts`. The OpenAPI completeness gate in `admin/tests/functional/openapi.spec.ts` covers route documentation.

**Interfaces:**
- Consumes: `User`, `authState`, `effectiveAuthEnabled` (Task 3); `normalizeUsername`, `USERNAME_PATTERN`, `PASSWORD_MIN/MAX`, `decideEnableAuth`, `checkUserChange`, `loginThrottle` (Task 2); `safeNextPath` (Task 1).
- Produces:
  - `class AuthService`. Every write calls `authState.invalidate()`.
    - `createUser(username: string, password: string, role: Role): Promise<User>`. Normalizes the username and throws `E_USERNAME_TAKEN` (an `Exception` with status 409 and message `'That username is already taken.'`) on a duplicate.
    - `setPassword(user: User, password: string): Promise<void>`. Also increments `session_version`, which revokes every existing session of that user.
    - `changeUser(actorId: number | null, targetId: number, change: { role?: Role; password?: string } | 'delete'): Promise<void>`
      - Runs inside `db.transaction`. It loads all users with `.forUpdate()` and runs `checkUserChange` on that locked list, throwing a 422 `Exception` with the message. It then applies the change in the same transaction.
      - A role change bumps `session_version`. The row lock serializes concurrent demotions (A15).
    - `startSession(ctx: HttpContext, user: User): Promise<void>`: `auth.use('web').login(user)`, then `session.put('auth_iat', Date.now())` and `session.put('auth_sv', user.sessionVersion)`.
    - `listUsers(): Promise<{ id: number; username: string; role: Role; createdAt: string }[]>`
    - `setAuthEnabled(enabled: boolean): Promise<void>`. Disabling also increments every user's `session_version`, so cookies issued before a disable do not come back to life on re-enable.
    - `setGuestRead(guestRead: boolean): Promise<void>`
    - `getStatus(user: User | undefined): Promise<AuthStatusDto>`
  - `type AuthStatusDto = { enabled: boolean; guestRead: boolean; hasUsers: boolean; user: { id: number; username: string; role: Role } | null }` in `admin/types/auth.ts` (new; frontend imports it).
  - Validators (vine): `loginValidator {username, password}`, `enableAuthValidator {username, password, password_confirmation?}`, `authSettingsValidator {guestRead: boolean}`, `createUserValidator {username, password, role}`, `updateUserValidator {role?, password?}`, `changePasswordValidator {currentPassword, newPassword}`, `userIdParamValidator {id: number}`. The username rule is `vine.string().trim().toLowerCase().regex(USERNAME_PATTERN)`. The password rule is `vine.string().minLength(PASSWORD_MIN).maxLength(PASSWORD_MAX)`.
  - Routes (the `/api/auth` group is tagged `auth`):

| Method & path | Handler | Behaviour |
|---|---|---|
| `GET /login` | `loginPage` | If auth is off, redirect to `/home`. If signed in, redirect to `safeNextPath(qs.next)`. Otherwise render `login` with `{ next }`. |
| `GET /api/auth/status` | `status` | Returns `AuthStatusDto`. |
| `POST /api/auth/login` | `login` | 409 `'Sign-in is turned off.'` when auth is off. 429 plus `Retry-After` and `'Too many sign-in attempts. Try again in N minutes.'` when the throttle blocks. 401 `'Username or password is incorrect.'` on `User.verifyCredentials` failure (record the failure). 200 `{ user }` on success (record the success, `auth.use('web').login(user)`). |
| `POST /api/auth/logout` | `logout` | `auth.use('web').logout()`, 200 `{ success: true }`. |
| `POST /api/auth/enable` | `enable` | 409 `'Sign-in is already on.'` if already enabled. Uses `decideEnableAuth`. For `create_first_admin`, `password_confirmation` must match (422 `'Passwords do not match.'`), then `createUser(…,'admin')`. For `sign_in_admin`, verify the credentials and require role admin. Then `login(user)` and `setAuthEnabled(true)`, and return 200 `{ user }`. A reject returns 422 with its message. Failed credentials count against `loginThrottle`. |
| `POST /api/auth/disable` | `disable` | `setAuthEnabled(false)`, 200. |
| `PATCH /api/auth/settings` | `updateSettings` | `setGuestRead`, 200. |
| `GET /api/auth/users` | `listUsers` | 200 with the list. |
| `POST /api/auth/users` | `createUser` | 201 `{ user }` or 409. |
| `PATCH /api/auth/users/:id` | `updateUser` | `changeUser(actor, id, {role?, password?})`, returning 422 with the guard's message. |
| `DELETE /api/auth/users/:id` | `deleteUser` | `changeUser(actor, id, 'delete')`, returning 422 with the guard's message. |
| `POST /api/auth/password` | `changePassword` | 401 if signed out. 422 `'Current password is incorrect.'`. Otherwise `setPassword` (which revokes the user's other sessions), then `startSession` again so the current tab stays signed in. |

Every non-GET `/api/auth/*` handler requires `request.is(['json'])` and returns 415 `'Send JSON.'` otherwise. This, together with the always-on CSRF for `/api/auth/*` (Task 1 `shouldEnforceCsrf`), blocks cross-site form posts to `enable` (A6). `login` and `enable` call `startSession`. The client IP comes from `request.ip()` and is used only for throttling.

- [ ] **Step 1: Write the failing test** `auth_validators.spec.ts`, which calls `validate()` on the compiled vine validators directly:

```ts
test('loginValidator normalizes username', async () => {
  assert.deepEqual(await loginValidator.validate({ username: '  Admin ', password: 'x' }), { username: 'admin', password: 'x' })
})
test('createUserValidator rejects short passwords, bad usernames and unknown roles', async () => {
  await assert.rejects(createUserValidator.validate({ username: 'bob', password: 'short', role: 'user' }))
  await assert.rejects(createUserValidator.validate({ username: 'b', password: 'longenough', role: 'user' }))
  await assert.rejects(createUserValidator.validate({ username: 'bob', password: 'longenough', role: 'root' }))
  assert.deepEqual(await createUserValidator.validate({ username: 'Bob', password: 'longenough', role: 'user' }), { username: 'bob', password: 'longenough', role: 'user' })
})
test('authSettingsValidator requires a boolean', async () => {
  await assert.rejects(authSettingsValidator.validate({ guestRead: 'maybe' }))
  assert.deepEqual(await authSettingsValidator.validate({ guestRead: false }), { guestRead: false })
})
```

- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/auth_validators.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** the validators, then rerun. Expected: PASS.
- [ ] **Step 4: Implement** `AuthService`, `AuthController` and the routes. Register the `/api/auth` group near `/api/health` in `routes.ts`, and pass every route through `documented()` with `tags: ['auth']` and the response validators. A stub `inertia/pages/login.tsx` that renders `null` keeps `GET /login` from 500ing until Task 7.
- [ ] **Step 5: Verify.** `npm run typecheck` passes. `node ace test functional --files tests/functional/openapi.spec.ts` passes, including the completeness gate. Manual check against the dev stack, with auth still off:
  1. `curl -s localhost:8080/api/auth/status` returns `{"enabled":false,"guestRead":true,"hasUsers":false,"user":null}`.
  2. `curl -c j -b j -s localhost:8080/login -o /dev/null`. This sets `XSRF-TOKEN` in jar `j`; set `X=$(awk '/XSRF-TOKEN/{print $7}' j)`.
     - `curl -c j -b j -s -X POST localhost:8080/api/auth/enable -H "X-XSRF-TOKEN: $X" -H 'content-type: application/json' -d '{"username":"Admin","password":"correcthorse","password_confirmation":"correcthorse"}'`. Expected: 200 with `"username":"admin","role":"admin"`.
     - The same request with no `X-XSRF-TOKEN` header. Expected: JSON 403 `{"error":"csrf",…}`, once Task 5's handler exists; until then, Shield's 302.
     - The same request sent as `-d username=x&password=…` (form encoded). Expected: 415.
  3. `curl -b j -s localhost:8080/api/auth/status` shows `"enabled":true` and `user.username == "admin"`.
  4. Six bad logins in a row against `/api/auth/login`, with `X-XSRF-TOKEN`. The sixth returns 429 with a `Retry-After` header.
  5. Run `node ace auth:…` later (Task 6), or `UPDATE kv_store SET value='false' WHERE \`key\`='auth.enabled'` to reset.
- [ ] **Step 6: Commit** `git commit -m "feat(auth): auth API, login/enable/users endpoints with throttling"`

---

### Task 5: Access-control middleware, CSRF error shape, shared auth props, HTTP tests

**Files:**
- Create:
  - `admin/app/middleware/access_control_middleware.ts`
  - `admin/inertia/pages/errors/forbidden.tsx`
  - `admin/tests/functional/access_policy.spec.ts` (route/policy gate and snapshot)
  - `admin/tests/functional/access_http.spec.ts` (real HTTP through the middleware stack)
  - `admin/tests/functional/helpers/http_client.ts` (a tiny `fetch` wrapper with a cookie jar and XSRF handling)
- Modify:
  - `admin/start/kernel.ts` (insert between `initialize_auth_middleware` and shield)
  - `admin/app/exceptions/handler.ts:32-34`
  - `admin/config/inertia.ts` (shared `auth`)
  - `admin/types/system.ts:40-43` (`UsePageProps.auth: AuthStatusDto`)

**Interfaces:**
- Consumes: `resolveRouteAccess`, `decideAccess`, `denialResponse`, `isApiPath` and all lists (Task 1); `isSessionValid` (Task 2); `ctx.authState`, `effectiveAuthEnabled` (Task 3); `AuthService.getStatus`, `AuthStatusDto` (Task 4).
- Produces:
  - Middleware behaviour:
    1. Resolve the level first. If it is `public`, call `next()`.
    2. When `!effectiveAuthEnabled(ctx.authState)`, call `next()`. With auth on and no admin, also `logger.warn` once per process.
    3. Otherwise run `await ctx.auth.check()`. If a user is present but `!isSessionValid({ iat: session.get('auth_iat'), sv: session.get('auth_sv') }, user.sessionVersion, Date.now())`, call `auth.use('web').logout()` and treat the request as a guest.
    4. Compute the level from `ctx.request.method()` and `ctx.route?.pattern`, with `settingKey` taken from `request.input('key')` for PATCH or `request.qs().key` for GET. Then call `decideAccess` with `role: user?.role ?? null`. No IP or header is consulted.
    5. On deny, map `denialResponse` to `response.status(..).send(body)`, `response.redirect().toPath(to)`, or `response.status(403); inertia.render('errors/forbidden')`.
  - `handler.ts`: when `error.code === 'E_BAD_CSRF_TOKEN'` and `isApiPath(ctx.request.url())`, respond with JSON 403 `{ error: 'csrf', message: 'Your session expired. Reload the page and try again.' }`. Otherwise fall back to `super.handle`, where pages keep Shield's redirect-back.
  - Inertia shared prop `auth: (ctx) => AuthService.getStatus(ctx.auth?.user)`.
  - `http_client.ts`:
    - `class TestClient { constructor(baseUrl: string); get(path): Promise<Response>; send(method, path, body?, opts?: { xsrf?: boolean; form?: boolean }): Promise<Response>; login(username, password): Promise<void> }`
    - It stores `Set-Cookie` values and, unless `xsrf: false`, sends the current `XSRF-TOKEN` cookie as `X-XSRF-TOKEN`.
    - `redirect: 'manual'`. The base URL is `http://${env.get('HOST')}:${env.get('PORT')}`, the server `tests/bootstrap.ts` already starts for functional suites. No new dependency.

The functional suite needs the dev MySQL and Redis (the same `.env` as `node ace serve`). Each group in `access_http.spec.ts` runs `testUtils.db().migrate()` in setup. Before each test it truncates `users` and the `auth.*` KV rows, and calls `authState.invalidate()`.

- [ ] **Step 1: Write the failing tests.**

`access_policy.spec.ts` (Japa, same style as `openapi.spec.ts`):

```ts
const routeKeys = () => router.toJSON().root.flatMap((n) => n.methods.filter((m) => m !== 'HEAD').map((m) => `${m} ${n.pattern}`))
test('every policy entry names a real route (no stale or misspelled entries)', ({ assert }) => {
  const keys = new Set(routeKeys())
  assert.deepEqual([...PUBLIC_ROUTES, ...READ_PAGES, ...READ_API_GETS, ...READ_API_WRITES, ...MEMBER_API_WRITES].filter((k) => !keys.has(k)), [])
})
test('snapshot: the exact set of non-admin routes (review any change)', ({ assert }) => {
  const nonAdmin = routeKeys().filter((k) => { const [m, p] = k.split(' '); return resolveRouteAccess(m, p) !== 'admin' }).sort()
  // Literal list = PUBLIC_ROUTES + READ_PAGES + READ_API_GETS + READ_API_WRITES + MEMBER_API_WRITES
  // + the /__transmit/* routes. /api/system/settings is absent: with no key it resolves to admin.
  assert.deepEqual(nonAdmin, EXPECTED_NON_ADMIN_ROUTES /* sorted string[] literal in this file, written out in full */)
})
```

`access_http.spec.ts`. Each test enables auth via `POST /api/auth/enable` as admin `admin`, and creates `kid` (role `user`) where needed:

```ts
test('auth off: everything behaves as before, no CSRF needed outside /api/auth', async ({ assert }) => {
  const c = new TestClient(base)
  assert.equal((await c.get('/settings/system')).status, 200)
  assert.notInclude([401, 403, 302], (await c.send('POST', '/api/content-updates/check', {}, { xsrf: false })).status)
})
test('health stays public and DB-free', async ({ assert }) => { assert.equal((await new TestClient(base).get('/api/health')).status, 200) })
test('matrix: guest (guestRead on/off), user, admin', async ({ assert }) => {
  // one assertion per row of this table, all requests carrying a valid XSRF token
  // | request                                                   | guest on | guest off | user | admin |
  // | GET /home                                                 | 200      | 302→/login?next=%2Fhome | 200 | 200 |
  // | GET /settings/system                                      | 302      | 302       | 403  | 200   |
  // | GET /api/zim/list                                         | 200      | 401       | 200  | 200   |
  // | GET /api/zim/browse-library?url=http://x                  | 401      | 401       | 403  | !401/403 |
  // | POST /api/system/services/install {}                      | 401      | 401       | 403  | !401/403 |
  // | DELETE /api/chat/sessions/all                             | 401      | 401       | 403  | 200   |
  // | POST /api/ollama/unload-chat-models {}                    | !401/403 | 401       | !401/403 | !401/403 |
  // | PATCH /api/system/settings {key:'ui.theme',value:'dark'}  | 200      | 401       | 200  | 200   |
  // | PATCH /api/system/settings {key:'rag.enabled',value:true} | 401      | 401       | 403  | 200   |
  // | PATCH /api/system/settings?key=ui.theme body{key:'rag.enabled'} | 401 | 401     | 403  | 200   |  (body wins for PATCH)
  // | GET /api/system/settings?key=apps.homebox.apiKeyPepper    | 401      | 401       | 403  | 200   |
  // | GET /api/health                                           | 200      | 200       | 200  | 200   |
})
test('no network trust: loopback request without a session is a guest', async ({ assert }) => {
  const c = new TestClient('http://127.0.0.1:' + env.get('PORT'))
  const r = await c.send('POST', '/api/system/services/install', {}, {})
  assert.equal(r.status, 401)
  const spoof = await c.send('POST', '/api/system/services/install', {}, { headers: { 'X-Forwarded-For': '172.18.0.5' } })
  assert.equal(spoof.status, 401)
})
test('missing XSRF on an allowed mutation is a JSON 403 csrf, not a 302', async ({ assert }) => {
  const r = await admin.send('PATCH', '/api/system/settings', { key: 'ui.theme', value: 'dark' }, { xsrf: false })
  assert.equal(r.status, 403); assert.equal((await r.json()).error, 'csrf')
})
test('signed-out client gets 401 before any CSRF check', async ({ assert }) => {
  assert.equal((await new TestClient(base).send('POST', '/api/system/services/install', {}, { xsrf: false })).status, 401)
})
test('enable rejects form posts and missing XSRF while auth is off', async ({ assert }) => {
  const c = new TestClient(base); await c.get('/login')
  assert.equal((await c.send('POST', '/api/auth/enable', { username: 'evil', password: 'xxxxxxxx', password_confirmation: 'xxxxxxxx' }, { xsrf: false })).status, 403)
  assert.equal((await c.send('POST', '/api/auth/enable', { username: 'evil', password: 'xxxxxxxx', password_confirmation: 'xxxxxxxx' }, { form: true })).status, 415)
  assert.equal((await (await c.get('/api/auth/status')).json()).enabled, false)
})
test('password reset revokes other sessions', async ({ assert }) => {
  const other = new TestClient(base); await other.login('admin', 'correcthorse')
  await admin.send('POST', '/api/auth/password', { currentPassword: 'correcthorse', newPassword: 'newhorse12' })
  assert.equal((await other.get('/api/auth/status').then((r) => r.json())).user, null)
  assert.equal((await admin.get('/settings/system')).status, 200)   // the changing tab stays signed in
})
test('concurrent demotion of the last two admins leaves one admin', async ({ assert }) => {
  // create admin2; admin demotes admin2 while admin2 demotes admin, in parallel
  const [a, b] = await Promise.all([admin.send('PATCH', `/api/auth/users/${id2}`, { role: 'user' }), admin2.send('PATCH', `/api/auth/users/${id1}`, { role: 'user' })])
  assert.sameMembers([a.status, b.status], [200, 422])
})
```

- [ ] **Step 2: Run** `node ace test functional --files tests/functional/access_policy.spec.ts --files tests/functional/access_http.spec.ts`.
  - Expected: `access_http` FAILS on every auth-on case, because there is no middleware yet: 200s where 401/403 are expected, and a 302 where the csrf JSON is expected.
  - `access_policy` FAILS wherever a Task 1 list entry differs from the real pattern. Fix the list (e.g. the real pattern for `router.post('/')` in the chat group may be `/api/chat/sessions`) and the Task 1 unit test to match.
- [ ] **Step 3: Implement** the middleware, the kernel insertion, the handler change, the shared prop, the `UsePageProps` type and `errors/forbidden.tsx`.
  - The forbidden page uses `AppLayout`, with the copy "This page needs an administrator account."
  - It offers a "Sign in as a different user" button. The button calls `api.logout()` and then goes to `/login?next=<current>`, so a signed-in `user` is not bounced straight back (A11).
- [ ] **Step 4: Run** the step-2 command. Expected: PASS. Then `npm run test:unit && node ace test functional`. Expected: PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(auth): enforce route access policy, JSON CSRF errors, session revocation"`

---

### Task 6: Host recovery commands

**Files:**
- Create: `admin/commands/auth/reset_password.ts`, `admin/commands/auth/disable.ts`
- Test: `admin/tests/unit/auth_guards.spec.ts` (extend)

**Interfaces:**
- Consumes: `AuthService.createUser/setPassword/changeUser/setAuthEnabled` (Task 4); `validatePassword`, `normalizeUsername`, `USERNAME_PATTERN` (Task 2).
- Produces:
  - `node ace auth:reset-password <username> [--password=<pw>] [--create] [--role=admin|user]`, with `startApp: true`.
    - Without `--password`, prompt twice with `this.prompt.secure`. A mismatch exits 1 with `'Passwords do not match.'`
    - A password that fails `validatePassword` exits 1 with that message.
    - An unknown user without `--create` exits 1 with the `resolveResetPlan` error message `'No user by that name. Re-run with --create to add one.'`
    - `--create` defaults the role to `admin`. `--role` on an existing user changes the role through `changeUser(null, …)`, which uses the same locked last-admin guard.
    - `setPassword` bumps `session_version`, so every existing session of that user is signed out, which is what a recovery tool should do.
    - Success prints `'Password updated for <u>.'` or `'Created <role> <u>.'`
  - `node ace auth:disable`, with `startApp: true`, calls `setAuthEnabled(false)` (which also bumps every user's `session_version`) and prints `'Sign-in is now off. Anyone on the network can use NOMAD without an account. It takes effect within 10 seconds.'`
  - `export function resolveResetPlan(input: { username: string; exists: boolean; create: boolean; role?: string }): { kind: 'update' } | { kind: 'create'; role: Role } | { kind: 'error'; message: string }` in `auth_guards.ts`. `username` is already normalized. Checks run in this order:
    1. When `create && !exists`, a name that fails `USERNAME_PATTERN` gets `'Usernames are 3–32 characters: lowercase letters, digits, dot, dash or underscore.'`, so `ace` cannot create an account the login form rejects (A14).
    2. A role other than `admin` or `user` gets `'Role must be "admin" or "user".'`

- [ ] **Step 1: Write the failing tests** for `resolveResetPlan`:

```ts
test('resolveResetPlan', () => {
  assert.deepEqual(resolveResetPlan({ username: 'admin', exists: true, create: false }), { kind: 'update' })
  assert.deepEqual(resolveResetPlan({ username: 'bob', exists: false, create: false }), { kind: 'error', message: 'No user by that name. Re-run with --create to add one.' })
  assert.deepEqual(resolveResetPlan({ username: 'bob', exists: false, create: true }), { kind: 'create', role: 'admin' })
  assert.deepEqual(resolveResetPlan({ username: 'bob', exists: false, create: true, role: 'user' }), { kind: 'create', role: 'user' })
  assert.deepEqual(resolveResetPlan({ username: 'admin', exists: true, create: false, role: 'root' }), { kind: 'error', message: 'Role must be "admin" or "user".' })
  assert.deepEqual(resolveResetPlan({ username: 'jo smith', exists: false, create: true }), { kind: 'error', message: 'Usernames are 3–32 characters: lowercase letters, digits, dot, dash or underscore.' })
})
```
- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/auth_guards.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** `resolveResetPlan` and both commands, following `commands/queue/work.ts` for `BaseCommand`, `@args.string()` and `@flags`.
- [ ] **Step 4: Verify.** The unit test PASSES. Against the dev stack, `node ace auth:reset-password admin --password=newpassword1` prints "Password updated for admin." and login with the new password returns 200. `node ace auth:disable`, followed after 10 s by `curl localhost:8080/api/auth/status`, shows `"enabled":false`.
- [ ] **Step 5: Commit** `git commit -m "feat(auth): ace auth:reset-password and auth:disable recovery commands"`

---

### Task 7: Frontend plumbing: CSRF headers, 401/403 handling, login page, sign-in status

**Files:**
- Create: `admin/inertia/lib/csrf.ts`, `admin/inertia/lib/auth.ts`, `admin/inertia/pages/login.tsx` (replace the stub), `admin/inertia/components/AuthStatus.tsx`
- Modify: `admin/inertia/lib/api.ts` (constructor interceptor, auth methods, `fetch` calls at :344 and :370), `admin/inertia/pages/drug-reference/index.tsx:395,408,429`, `admin/inertia/components/ZimUploader/index.tsx:36`, `admin/inertia/layouts/AppLayout.tsx` (render `<AuthStatus/>` top-right), `admin/inertia/layouts/SettingsLayout.tsx` (render `<AuthStatus/>`), `admin/inertia/pages/home.tsx` (hide the Settings / Supply Depot / Easy Setup tiles when `!isAdminView(auth)`)
  - Also hide admin-only controls on read pages when `!isAdminView(auth)`: the `rag.enabled` toggle in `inertia/components/chat/index.tsx:99`, the knowledge-base management entry points in chat, and `KbPolicyPromptBanner` (`inertia/components/chat/KbPolicyPromptBanner.tsx:45,67`).
  - Add a "Change my password" modal reachable from `AuthStatus` for any signed-in user. A `user` cannot open the admin-only Security page, so this is their only way to change it (A13).
- Test: `admin/tests/unit/frontend_auth.spec.ts`

**Interfaces:**
- Consumes: `AuthStatusDto` (Task 4), `safeNextPath` (Task 1), the shared `auth` page prop (Task 5).
- Produces:
  - `readXsrfToken(cookieString: string): string | null`, which `decodeURIComponent`s the `XSRF-TOKEN` cookie value
  - `xsrfHeaders(): Record<string, string>`, which returns `{ 'X-XSRF-TOKEN': token }` or `{}`
  - `isAdminView(auth: AuthStatusDto | undefined): boolean`, true when auth is missing, off, or the role is admin
  - `authErrorMessage(status: number, method: string, url: string, errorCode?: string): string | null`. Returns `null` for GETs and for any URL containing `/auth/`, since auth forms show their own inline errors (A12). For other non-GETs:
    - 403 with `errorCode === 'csrf'`: `'Your session expired. Reload the page and try again.'`
    - 401: `'Sign in to do that.'`
    - 403: `'Only an administrator can do that.'`
    - anything else: `null`
  - `api.getAuthStatus()`, `api.login(username, password)`, `api.logout()`, `api.enableAuth(body)`, `api.disableAuth()`, `api.updateAuthSettings(guestRead)`, `api.listUsers()`, `api.createUser(body)`, `api.updateUser(id, body)`, `api.deleteUser(id)`, `api.changePassword(body)`. Each wraps the matching Task 4 route. These do **not** use `catchInternal`; they return `{ ok: true, data } | { ok: false, status: number, message: string }` so forms can show the server's message.
  - axios response interceptor: if `authErrorMessage` is non-null, send it through the global notification callback (`setGlobalNotificationCallback` in `inertia/lib/util.ts`) as type `error`, then reject as before. No automatic redirects.

- [ ] **Step 1: Write the failing tests:**

```ts
import { readXsrfToken } from '../../inertia/lib/csrf.js'
import { isAdminView, authErrorMessage } from '../../inertia/lib/auth.js'
test('readXsrfToken finds and decodes the cookie', () => {
  assert.equal(readXsrfToken('a=1; XSRF-TOKEN=abc%3D%3D; b=2'), 'abc==')
  assert.equal(readXsrfToken('a=1'), null)
  assert.equal(readXsrfToken('NOT-XSRF-TOKEN=x'), null)
})
test('isAdminView', () => {
  assert.equal(isAdminView(undefined), true)
  assert.equal(isAdminView({ enabled: false, guestRead: true, hasUsers: false, user: null }), true)
  assert.equal(isAdminView({ enabled: true, guestRead: true, hasUsers: true, user: null }), false)
  assert.equal(isAdminView({ enabled: true, guestRead: true, hasUsers: true, user: { id: 2, username: 'kid', role: 'user' } }), false)
  assert.equal(isAdminView({ enabled: true, guestRead: true, hasUsers: true, user: { id: 1, username: 'admin', role: 'admin' } }), true)
})
test('authErrorMessage is silent for GETs and auth forms', () => {
  assert.equal(authErrorMessage(401, 'post', '/system/services/install'), 'Sign in to do that.')
  assert.equal(authErrorMessage(403, 'DELETE', '/zim/x'), 'Only an administrator can do that.')
  assert.equal(authErrorMessage(403, 'post', '/ollama/chat', 'csrf'), 'Your session expired. Reload the page and try again.')
  assert.equal(authErrorMessage(401, 'post', '/auth/login'), null)
  assert.equal(authErrorMessage(401, 'get', '/zim/list'), null)
  assert.equal(authErrorMessage(500, 'post', '/zim/x'), null)
})
```

- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/frontend_auth.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** `csrf.ts` and `auth.ts`, then rerun. Expected: PASS.
- [ ] **Step 4: Apply the headers.**
  - Spread `xsrfHeaders()` into the headers of every raw mutating `fetch` listed under Files. For Uppy, use `headers: () => xsrfHeaders()` in the `XHRUpload` options.
  - Run the file-level gate (A10): `grep -rlE "method: '(POST|PUT|PATCH|DELETE)'|XHRUpload" admin/inertia --include=*.ts --include=*.tsx | xargs grep -L xsrfHeaders`. Expected: empty output. Every file with a raw mutating request also references `xsrfHeaders`.
  - Then confirm per call site that each `fetch(...)` with a mutating `method:` in those files spreads `xsrfHeaders()`, using `grep -rn -A4 "fetch(" admin/inertia | grep -B3 "method: '"`.
- [ ] **Step 5: Build the login page and status badge.**
  - `login.tsx` renders the username and password fields and a "Sign in" button, with server errors shown inline. On success it does `window.location.assign(safeNextPath(next))`, a full reload so the shared props refresh.
  - `AuthStatus.tsx` renders nothing when `!auth.enabled`. Otherwise it shows "Sign in" (linking to `/login?next=<current path>`) or "<username> · Sign out", where Sign out calls `api.logout()` and then `window.location.assign('/home')`.
- [ ] **Step 6: Guest walk-through for fail-closed GETs.** As a guest with guestRead on, open `/home`, `/chat`, `/maps`, `/docs/home`, `/drug-reference`, `/conditions` and `/about` with the network tab open. Expected: every 401 is from a call whose UI is admin-only and is hidden by `isAdminView`, such as the update banner or the benchmark banner. Any 401 that breaks a visible read feature means its route is added to `READ_API_GETS` and to the Task 5 snapshot, with a one-line justification in the commit message.
- [ ] **Step 7: Verify in a browser** (dev stack, auth on, guestRead on). As a guest, home shows a "Sign in" link and no Settings tile, chat sends and streams, the theme toggle works, and `/settings/system` lands on `/login?next=%2Fsettings%2Fsystem`. After signing in as admin you land back on `/settings/system`. As admin, uploading a ZIM, running drug-reference "Download" and sending a chat with an image all succeed with no 403 or CSRF errors in the network tab. As a `user`, clicking an install button shows the "Only an administrator can do that." toast. `npm run typecheck` and `npm run test:unit` PASS.
- [ ] **Step 8: Commit** `git commit -m "feat(auth): login page, XSRF headers on raw fetch/uploads, auth-aware UI"`

---

### Task 8: Settings → Security page (first-run flow, guest toggle, users)

**Files:**
- Create: `admin/inertia/pages/settings/security.tsx`
- Modify: `admin/app/controllers/settings_controller.ts` (add `security()`, which renders `settings/security` with `{ status: AuthStatusDto, users }`, where `users` is the list when the requester is admin and auth is on, otherwise `[]`), `admin/start/routes.ts` (add `router.get('/security', [SettingsController, 'security'])` in the `/settings` group), `admin/inertia/layouts/SettingsLayout.tsx` (nav item `{ name: 'Security', href: '/settings/security', icon: IconLock }` placed before "System"), `admin/inertia/lib/auth.ts`
- Test: `admin/tests/unit/frontend_auth.spec.ts` (extend)

**Interfaces:**
- Consumes: every `api.*Auth*`/user method (Task 7), `AuthStatusDto`.
- Produces: `securityPageMode(status: AuthStatusDto): 'setup' | 'enable_existing' | 'manage'` in `inertia/lib/auth.ts`. Auth off with no users gives `setup`. Auth off with users gives `enable_existing`. Auth on gives `manage`.

Page content by mode:
- **setup.** Explains that sign-in is optional, off today, and that turning it on creates the administrator account. Fields: username, password, confirm password. The button is "Create administrator and turn on sign-in". Show this warning: "Apps that open on their own port (Kiwix, Kolibri, Jellyfin and others) are not protected by this sign-in. Use your network settings to restrict them." Also show the recovery hint: "Locked out? Run `docker exec -it nomad_admin node ace auth:reset-password <username>` on the NOMAD host."
- **enable_existing.** Same layout. The fields are an administrator's username and password, and the button is "Turn on sign-in".
- **manage.**
  - The "Let visitors read without signing in" toggle (the library, maps, chat and medical reference), wired to `api.updateAuthSettings`.
  - A users table with username, role select, "Reset password" (modal) and "Delete" (confirm modal). The server's 422 messages appear verbatim.
  - An "Add user" form.
  - The same "Change my password" modal as in `AuthStatus`.
  - A "Turn off sign-in" button with a confirm modal: "Anyone on your network will be able to change settings and install apps. Accounts are kept, so you can turn sign-in back on later."

After a successful enable or disable, do `window.location.reload()`.

- [ ] **Step 1: Write the failing test:**

```ts
test('securityPageMode', () => {
  assert.equal(securityPageMode({ enabled: false, guestRead: true, hasUsers: false, user: null }), 'setup')
  assert.equal(securityPageMode({ enabled: false, guestRead: true, hasUsers: true, user: null }), 'enable_existing')
  assert.equal(securityPageMode({ enabled: true, guestRead: false, hasUsers: true, user: { id: 1, username: 'admin', role: 'admin' } }), 'manage')
})
```
- [ ] **Step 2: Run** `node --import ts-node-maintained/register/esm --test tests/unit/frontend_auth.spec.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** `securityPageMode`, then the page, controller method, route and nav item.
- [ ] **Step 4: Verify.**
  - The unit test PASSES.
  - `node ace test functional` PASSES. `/settings/security` is admin by default, and the gate test still passes.
  - Upgrade path in a browser, starting from a fresh DB with auth off: every page works as before, and the Security page shows the setup mode. Create the admin. After the reload, the header shows "admin · Sign out" and the page shows manage mode. Open a private window: home is readable and settings redirects to login. Turn off guest reading: home redirects to login in the private window. Try to demote yourself: "NOMAD must keep at least one administrator." Turn off sign-in: the private window reaches settings again.
- [ ] **Step 5: Commit** `git commit -m "feat(auth): Settings > Security page with first-run admin flow"`

---

### Task 9: Documentation

**Files:**
- Create: `admin/docs/authentication.md`
- Modify: `admin/app/services/docs_service.ts:12-23` (`DOC_ORDER`: insert `'authentication': 8`, then shift `faq` to 9, `about` to 10 and `release-notes` to 11), `admin/docs/faq.md` (add the entry "I forgot my NOMAD password" after the Kolibri password entry), `admin/docs/release-notes.md` (new entry), `README.md:117-122` ("About Security"), `FAQ.md` (one Q/A line)
- Test: existing `admin/tests/unit/docs_markdoc.spec.ts` (must still pass)

**Interfaces:**
- Consumes: the final copy and commands from Tasks 1–8.
- Produces: user docs. `authentication.md` covers:
  - Sign-in is off by default, and turning it on happens in Settings → Security.
  - What guests, users and admins can do (a table built from the Task 1 decisions).
  - The guest-reading toggle.
  - Recovery with `docker exec -it nomad_admin node ace auth:reset-password <username>` (`--create`, `--role`) and `docker exec nomad_admin node ace auth:disable`.
  - Limitations:
    - Apps on their own ports are not covered.
    - Static map tiles under `/pmtiles/` and `/storage/maps/` stay reachable.
    - Throttle counters reset on restart.
    - Sessions expire 24 h after sign-in. Changing or resetting a password, changing a role, or turning sign-in off signs that user (or everyone) out everywhere. "Sign out" only clears the cookie in that browser; to revoke a stolen cookie, reset the password.
    - Scripts that call the API must sign in with a cookie jar and send `X-XSRF-TOKEN` while sign-in is on. `/api/auth/*` always needs the token.
    - No address-based trust. Requests from other containers on the `nomad` Docker network, from the host or from the LAN all need a session. With sign-in **off**, any installed app container can call the admin API, the same accepted risk as today.
    - Live progress streams (`/__transmit`), such as install logs and model downloads, are visible to anyone who may read.
    - Dozzle on port 9999 shows every container log to anyone on the LAN. It is not covered by sign-in; restrict it at the network level.
    - Chat history is shared by everyone who can use chat.
    - Not designed for internet exposure.

  The README "About Security" section replaces "it includes no authentication" with "sign-in is optional and off by default", links the doc, and keeps the network-controls advice.

- [ ] **Step 1: Write** the docs and the `DOC_ORDER` change.
- [ ] **Step 2: Run** `cd admin && npm run test:unit`. Expected: PASS. Then `node ace serve` and open `/docs/authentication`. Expected: it renders, titled "Authentication", listed between "Updates" and "FAQ".
- [ ] **Step 3: Commit** `git commit -m "docs(auth): optional sign-in guide, recovery FAQ, README security note"`

---

## Self-review notes

- **Spec coverage:**

| Requirement | Task |
|---|---|
| Opt-in and off by default | Tasks 3 and 5: `auth.enabled` null→false, middleware no-ops |
| First-run admin | Task 8 setup mode plus Task 4 `/api/auth/enable` |
| `admin`/`user` roles | Tasks 2, 3, 4 |
| Admin-only settings, installs, deletions, updates, custom containers and mutating API | Task 1 fail-closed rules (GETs included), Task 5 snapshot and HTTP tests. The guest chat writes are the one flagged reading of "may read chat". |
| No source-address trust (cross-plan constraint) | Global Constraints, Task 1 `decideAccess` arity test, Task 5 loopback/X-Forwarded-For test |
| Guest-read toggle, default on | Tasks 3, 4, 8 |
| `@adonisjs/auth` session guard | Task 3 |
| `ace` reset | Task 6 |
| Login rate limit | Tasks 2 and 4 |
| Non-goal: third-party ports | Documented in Tasks 8 and 9 |
| Additive migration | Task 3 |
| Docs and README/FAQ | Task 9 |

- **Type names used across tasks:**
  - `AccessLevel`, `Role`, `AccessDecision` (Task 1)
  - `isSessionValid`, `SESSION_MAX_AGE_MS` (Task 2)
  - `AuthState`, `AuthSettingsCache`, `authState`, `effectiveAuthEnabled` (Task 3)
  - `AuthStatusDto` and `AuthService` methods (`createUser`, `setPassword`, `changeUser`, `startSession`, `setAuthEnabled`, `setGuestRead`, `listUsers`, `getStatus`) (Task 4)
  - `TestClient` (Task 5)
  - `resolveResetPlan` (Task 6)
  - `readXsrfToken`, `xsrfHeaders`, `isAdminView`, `authErrorMessage` (Task 7)
  - `securityPageMode` (Task 8)
- **Open checks:** both Shield questions were closed by the review using shield 8.2.0 sources. `node_modules` was not installed when this plan was written, so the implementer runs `npm ci` first.

## Review disposition

Findings are from `docs/superpowers/reviews/2026-12-06-1-optional-auth-review.md`. Evidence was re-checked against the repo at `config/app.ts:37`, `inertia/components/chat/index.tsx:266,296,378`, `config/bodyparser.ts:14-16`, `start/routes.ts:104`, `constants/broadcast.ts`, `tests/bootstrap.ts:33-36`, the Phase 5 plan's migration names, and `app/services/docker_service.ts:890-897` for the cross-plan network finding. The package-source claims (shield, session, auth) are taken from the reviewer's `npm pack` reading.

| Id | Disposition | Where / why |
|---|---|---|
| A1 | Accepted | `config/app.ts` cookie `secure` pinned false. Shield `cookieOptions: XSRF_COOKIE_OPTIONS` (`secure:false`, `maxAge:'24h'`). Unit test plus the functional `cookie_config.spec.ts` on the effective config, plus a `NODE_ENV=production` header check (Task 3). |
| A2 | Accepted | Access control runs before Shield. `handler.ts` turns `E_BAD_CSRF_TOKEN` into JSON 403 `{error:'csrf'}` on API paths. `authErrorMessage` distinguishes csrf. HTTP tests cover both (Tasks 3, 5, 7). |
| A3 | Accepted | `PUBLIC_ROUTES` skip the auth-state load (health stays DB-free). The cache serves the last good state on failure. A missing `users` table means `hasAdmin:false`. Unit and manual tests (Task 3). |
| A4 | Accepted (session_version + issued-at, not the redis store) | The redis session store needs `@adonisjs/redis`, which is not a dependency. Instead `users.session_version` plus `auth_iat`/`auth_sv` in the session give a 24 h server-side expiry and revocation on password/role change and disable. Logout-only-clears-cookie is documented (Tasks 2–5, 9). |
| A5 | Accepted | `POST /api/ollama/unload-chat-models` is `read`. Admin-only chat controls are hidden for non-admins (Tasks 1, 7). |
| A6 | Accepted | CSRF is always enforced on `/api/auth/*`, and JSON is required (415 otherwise). HTTP test (Tasks 1, 4, 5). |
| A7 | Accepted | API GETs fail closed via the `READ_API_GETS` allow-list. Snapshot test plus a guest walk-through (Tasks 1, 5, 7). |
| A8 | Accepted | Every deletion and the marker writes are `admin`. The guest chat writes remain, flagged as the deliberate reading of "may read chat" (Decisions). |
| A9 | Accepted | Real-HTTP functional tests through the middleware stack, via a `fetch` client with no new dependency. A non-admin route snapshot replaces the regex gate (Task 5). |
| A10 | Accepted | File-level grep gate (Task 7 Step 4). |
| A11 | Accepted | The forbidden page signs out before going to `/login` (Task 5). |
| A12 | Accepted | The interceptor ignores `/auth/` URLs (Task 7). |
| A13 | Accepted | "Change my password" lives in `AuthStatus` for any signed-in user (Tasks 7, 8). |
| A14 | Accepted | `resolveResetPlan` applies `USERNAME_PATTERN` on create (Task 6). |
| A15 | Accepted | `changeUser` runs in a transaction with `forUpdate()`. HTTP test for concurrent demotion (Tasks 4, 5). |
| A16 | Accepted as documentation | Transmit channels and Dozzle are listed under limitations (Task 9). Per-channel transmit authorization is deferred: the channels carry progress and logs, not secrets, and gating them would break live progress for read users. |
| A17 | Accepted | `GET /knowledge-base` is in `READ_PAGES` (Task 1). |
| A18 | Accepted | Migration renamed `1787100000001_create_users_table.ts` (Task 3). |
| Cross-plan (shared `nomad` network) | Accepted | Global Constraint "no trust by source address". `decideAccess` has no address input (arity test), and an HTTP test proves loopback and `X-Forwarded-For` get no special treatment. With auth off it is the documented accepted risk (Task 9). |

None rejected outright. A4 and A16 were accepted in modified form, for the reasons given.
