# Adversarial review: Optional Authentication plan

**Plan:** `docs/superpowers/plans/2026-12-06-1-optional-auth.md`
**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Goal 1)
**Date:** 2026-12-06
**Method:** Every claim checked against the repo at HEAD `1864184`. `admin/node_modules` is not installed, so the exact package versions were fetched with `npm pack` and read from source: `@adonisjs/shield@8.2.0`, `@adonisjs/auth@9.6.0`, `@adonisjs/session@7.7.1`, `@adonisjs/transmit@2.0.2`, `@adonisjs/inertia@3.1.1`, `@uppy/xhr-upload@5.2.0` and `@adonisjs/http-server@7.7.0`. The lockfile pins http-server 7.8.1, and the code paths quoted below are unchanged in that minor release.

**Counts:** 1 blocker, 8 major, 9 minor.

---

## Resolved open checks (not findings)

The plan's "Open check for the implementer" (Task 3 Step 4) can be closed now:

- Shield 8.2 accepts a function for `exceptRoutes`. `build/src/types.d.ts:76`: `exceptRoutes?: string[] | ((ctx: HttpContext) => boolean);`. The guard returns `!this.#routesToIgnore(ctx)` (`build/chunk-MON32NSL.js`, `#shouldValidateRequest`), so the plan's `(ctx) => !shouldEnforceCsrf(...)` has the right polarity.
- `XSRF-TOKEN` is set even on excepted requests. In `CsrfGuard.handle`, `ctx.response.encryptedCookie("XSRF-TOKEN", ...)` runs **before** `if (this.#shouldValidateRequest(ctx))`. The fallback middleware is therefore not needed. A1 explains why that cookie still never reaches the browser.
- The route patterns that `ctx.route.pattern` and `router.toJSON().root` report have a leading slash. Transmit registers `'__transmit/events'`, and http-server's `dropSlash` (`build/chunk-6FSCILWX.js:539-544`) turns it into `/__transmit/events`, so rule 3 (`/__transmit/` prefix) matches.

---

## Blocker

### A1 (blocker): In production, the `XSRF-TOKEN` cookie is `Secure`, so every mutating request fails once sign-in is on, including login itself

- **Plan sections:** Task 3 Step 4 (`config/shield.ts`: "Keep `enableXsrfCookie: true`"), Review Focus 1, Task 3 Step 5.
- **Claim:** The plan pins only the *session* cookie to `secure: false`. Shield writes `XSRF-TOKEN` with `response.encryptedCookie`, and that call merges the app-wide cookie defaults, which set `secure: app.inProduction`. On a production install served over `http://192.168.x.x:8080`, browsers drop the cookie. axios, Inertia and the planned `xsrfHeaders()` then have no token to send. `POST /api/auth/enable` still succeeds, because CSRF is skipped while sign-in is off. After that, every POST/PUT/PATCH/DELETE fails CSRF: `/api/auth/login`, `/api/auth/logout`, `/api/auth/disable`, chat, installs. The browser UI is locked out, and only `docker exec ... ace auth:disable` recovers it. This is exactly the failure Review Focus 1 sets out to prevent, moved to a different cookie.
- **Evidence:**
  - `admin/config/app.ts:32-38`: `cookie: { domain: '', path: '/', maxAge: '2h', httpOnly: true, secure: app.inProduction, sameSite: 'lax' }`
  - `@adonisjs/http-server build/chunk-6FSCILWX.js:2922-2923`: `encryptedCookie(key, value, options) { options = Object.assign({}, this.#config.cookie, options);`
  - `@adonisjs/shield build/chunk-MON32NSL.js` (`CsrfGuard.handle`): `ctx.response.encryptedCookie("XSRF-TOKEN", ctx.request.csrfToken, { ...this.#options.cookieOptions, httpOnly: false });`. `cookieOptions` is optional (`types.d.ts:87`), and neither `admin/config/shield.ts` nor the plan sets it.
  - The same merge gives `XSRF-TOKEN` a `maxAge` of `2h`, while the session lasts `24h`. The first mutating click after more than 2 h idle in an open tab arrives with no token.
  - The plan's only check is `curl -sI localhost:8080/home | grep set-cookie` under `node ace serve` (Task 3 Step 5). That runs in development, where `app.inProduction` is false, so it cannot catch this.
- **Fix direction:** Set `csrf.cookieOptions: { secure: false, sameSite: 'lax', path: '/', maxAge: SESSION_AGE }` (or change `config/app.ts` `http.cookie.secure` to `false`). Pin it in `auth_constants.spec.ts` alongside the session cookie test, and add a `NODE_ENV=production` header check.

---

## Major

### A2 (major): A CSRF failure is a 302 "redirect back", not a 403, and Shield runs before access control

- **Plan sections:** Task 5 middleware order and verification table, Task 7 (`authErrorMessage`, interceptor, Step 6 "no 403 or CSRF errors in the network tab"), Task 4 Step 5.4.
- **Claim:**
  - `E_BAD_CSRF_TOKEN` handles itself by flashing to the session and calling `redirect().back()`. The app's exception handler delegates to it. axios and `fetch` follow the 302 with a GET and receive the HTML page with a 200, so a CSRF failure looks like success. For example:
    - `login.tsx` sees `ok`, calls `window.location.assign(next)`, and bounces back to `/login`.
    - `streamChatMessage` gets `response.ok` with an HTML body.
    - `api.updateSetting` resolves with HTML.
  - The planned 401/403 toasts never fire for CSRF failures.
  - Because Shield sits before `initialize_auth` and access control, a guest or curl client that sends no token to an admin route gets the CSRF 302 rather than the "401 JSON" in the Task 5 table. The table only holds if the tester sends a valid XSRF header, and the plan doesn't say so.
- **Evidence:**
  - `@adonisjs/shield build/chunk-IGRWBR6H.js:11-33`: `status = 403; ... async handle(error, ctx) { ctx.session.flashExcept([...]); ctx.session.flashErrors({...}); ctx.response.redirect().back(); }`
  - `admin/app/exceptions/handler.ts:32-34`: `async handle(error, ctx) { return super.handle(error, ctx) }`. There is no override, so the self-handling exception wins.
  - The planned kernel order (Task 3 Interfaces): `bodyparser → session → auth_state → shield → initialize_auth → compression; Task 5 inserts access control after initialize_auth.`
- **Fix direction:** In `handler.ts`, turn `E_BAD_CSRF_TOKEN` into a JSON 403 `{error:'csrf'}` for `/api/*` and `/__transmit/*`. Have `authErrorMessage` tell that apart from `forbidden`. Add a functional test that asserts the status and shape.

### A3 (major): The auth-state DB read now sits in front of every route, including `/api/health`, and the plan never says what happens when that read fails

- **Plan sections:** Task 3 (`auth_state_middleware`: `ctx.authState = await authState.get()`, then `next()`), Decisions ("The compose healthcheck hits `GET /api/health`, which is `public`"), Review Focus 2.
- **Claim:**
  - `auth_state_middleware` is router-level and runs before the access decision, so `public` does not exempt `/api/health` from the DB query. If MySQL is unreachable or slow, the loader throws. `auth_settings_cache.spec.ts` asserts "a failed load is not cached", so every request retries the DB.
  - Every route, the healthcheck included, then returns 500. Today `/api/health` returns `{status:'ok'}` without touching the DB.
  - The same applies if the `users` table is missing. Examples: a dev run without `migration:run`, or a rollback that leaves new code on an old schema. One missing table takes the whole UI down even with sign-in off.
  - The plan defines fail-open for "enabled with zero admins" but not for "state unknown". Behaviour when the load fails with sign-in on (fail closed, or serve the last known state?) is undecided and untested.
- **Evidence:**
  - `admin/start/routes.ts:292-298`: `router.get('/api/health', () => { return { status: 'ok' } })`. It makes no DB call today.
  - `install/management_compose.yaml:78-79`: `test: ["CMD", "curl", "-f", "http://localhost:8080/api/health"]`
  - `install/entrypoint.sh:35`: `node ace migration:run --force` is the only migration step.
- **Fix direction:**
  - Skip `authState` for `PUBLIC_ROUTES`.
  - On a load error, keep the last good state; if none exists, fail open only when the last persisted state was off.
  - Add a unit test for the error path.

### A4 (major): Cookie-store sessions can't be revoked and never expire on the server

- **Plan sections:** Decisions → Session ("Sessions survive container restarts because cookies are signed with `APP_KEY`"), Task 6 (recovery), Task 9 ("Sessions last 24 h").
- **Claim:**
  - With `store: 'cookie'`, all session data lives in an encrypted cookie that has no expiry inside it. The server never checks age; `maxAge` only tells the browser when to drop the cookie, and `touch()` rewrites it on every request.
  - Consequences: a copied cookie stays valid indefinitely. `logout()` only clears the browser's own copy. `auth:reset-password`, the "recovery" tool a user reaches for after a compromise, leaves every existing session signed in. So do `POST /api/auth/password` and `auth:disable` followed by re-enable.
  - Deleting a user does work, because the guard re-loads the user by id.
  - The only real revocation is rotating `APP_KEY`, which the docs don't mention. "Sessions last 24 h" is false.
- **Evidence:**
  - `@adonisjs/session build/cookie-3C33DMWA.js`: `read(sessionId) { const cookieValue = this.#ctx.request.encryptedCookie(sessionId); ...}`, `write(...) { this.#ctx.response.encryptedCookie(sessionId, values, this.#config); }`, and `touch()` rewrites the cookie.
  - `@adonisjs/http-server build/chunk-6FSCILWX.js:911`: `return \`e:${encryption.encrypt(value, void 0, key)}\``. The expiry argument is `void 0`.
  - `@adonisjs/auth build/modules/session_guard/main.js:384`: `logout()` → `session.forget(this.sessionKeyName)`. It has no server-side state to invalidate.
- **Fix direction:**
  - Either use the redis session store (redis is always present, `config/transmit.ts` already uses it, and it survives an admin restart), or store a per-user `session_version`, check it in the middleware, and bump it on password reset, role change, disable and logout-all.
  - Also write an issued-at into the session and reject anything older than `SESSION_AGE`.

### A5 (major): The chat page automatically POSTs an admin-only route for guests and `user`s

- **Plan sections:** Task 1 `READ_API_WRITES` (only `POST /api/ollama/chat` and the chat-session writes), Review Focus 4 (claims to list the guest-page writes).
- **Claim:**
  - The chat UI calls `POST /api/ollama/unload-chat-models` with no user action: on page load, on a sidebar session switch and on a model switch. That route is not listed, so it is `admin`.
  - Results: every guest or `user` chat page load returns 401/403, and the Task 7 interceptor shows "Sign in to do that." / "Only an administrator can do that." for a background call.
  - Worse, the "one chat model at a time" invariant breaks for non-admins. Old models stay resident and fight for VRAM, which runs against the anti-goal "making the x86 + GPU AI path slower".
  - Review Focus 4 lists only the theme and `chat.lastModel` writes.
- **Evidence:**
  - `admin/inertia/components/chat/index.tsx:261-266` (an effect on page load: `api.unloadChatModels(selectedModel)`), `:296` (model switch) and `:378` (session switch).
  - `admin/start/routes.ts:332`: `router.post('/unload-chat-models', [OllamaController, 'unloadChatModels'])` inside the `/api/ollama` group.
- **Fix direction:**
  - Add `POST /api/ollama/unload-chat-models` to `READ_API_WRITES`. It is housekeeping and the server already exempts the embedding model.
  - Add a test that walks every *automatic* write on read pages.
  - Also audit `chat/index.tsx:99` (`rag.enabled` toggle) and `KbPolicyPromptBanner.tsx:45,67`, which show admin-only buttons to guests.

### A6 (major): A drive-by CSRF to `POST /api/auth/enable` can lock the owner out

- **Plan sections:** Decisions → First-run flow and CSRF ("skips every request while effective auth is off"), Task 4 `enable`.
- **Claim:**
  - While sign-in is off, CSRF is skipped for every route and the bodyparser accepts `application/x-www-form-urlencoded`. Any web page a LAN user visits can therefore auto-submit `<form method=post action="http://192.168.1.x:8080/api/auth/enable">` with attacker-chosen `username`/`password`/`password_confirmation`.
  - That creates the attacker's admin, turns sign-in on, and locks the owner out of administration on every device until someone runs `ace` on the host.
  - Other CSRF writes are possible today, but this is a **new lockout** vector, which the anti-goal forbids. The plan adds it and doesn't discuss it.
- **Evidence:**
  - `admin/config/bodyparser.ts`: `form: { ..., types: ['application/x-www-form-urlencoded'] }`
  - Plan Task 1 `shouldEnforceCsrf`: `effectiveAuthEnabled && !path.startsWith('/__transmit/')`
  - Shield's guard reads `_csrf` from input, so plain form posts are the expected CSRF shape.
- **Fix direction:** Always enforce CSRF (or a same-origin `Origin`/`Sec-Fetch-Site` check) on `/api/auth/*` writes, whatever the auth state. Require `application/json` on `/api/auth/enable`.

### A7 (major): "New routes fail closed" is false for API GETs, and existing management GETs become guest-readable

- **Plan sections:** Decisions → Default rule ("New routes therefore fail closed"), Task 1 rule 6, `ADMIN_API_GETS`.
- **Claim:**
  - Rule 6 makes every `GET /api/*` `read` unless it is listed. So any GET added later, by this fork or a later phase, is open to guests by default. One example is Phase 3's `GET /api/system/hotspot`, which returns the interface and SSID.
  - Several existing management-only GETs are left `read`:
    - `GET /api/zim/browse-library?url=` makes the server fetch an arbitrary public URL.
    - `GET /api/system/latest-version?force=true` makes an outbound call and writes `system.latestVersion`/`updateAvailable` to the KV store.
    - `GET /api/ollama/remote-status` and `GET /api/system/internet-status` make outbound probes.
    - `GET /api/benchmark/settings` returns `installation_id`.
    - `GET /api/rag/files/download` and `/files/content` serve every uploaded knowledge-base document, which may be private.
  - None of these are "library, maps or chat".
- **Evidence:**
  - `admin/start/routes.ts:751` (`browse-library`) and `admin/app/controllers/zim_controller.ts:220-223` (`this.zimService.browseLibraryUrl(payload.url)`).
  - `routes.ts:659` and `system_controller.ts:85-87` (`checkLatestVersion(payload.force)`).
  - `routes.ts:341` and `ollama_controller.ts:394-403` (`fetch(\`${remoteUrl}/v1/models\`)`).
  - `app/models/benchmark_setting.ts:46-57` (`installation_id`).
  - `routes.ts:443,448` (`/files/content`, `/files/download`).
- **Fix direction:** Invert rule 6. Make API GETs `admin` unless they are listed in a `READ_API_GETS` allow-list, and extend the Task 5 functional test to assert that list.

### A8 (major): The plan contradicts the spec's "admin-only for ... deletions ... and any mutating API"

- **Plan sections:** Decisions → Roles and Chat for guests, `MEMBER_API_WRITES`, `READ_API_WRITES`.
- **Claim:**
  - The spec lists deletions and "any mutating API" as admin-only. The plan makes `DELETE /api/chat/sessions/all` `member`, so any `user` account can wipe the whole household's shared chat history in one call. The same goes for `DELETE /api/maps/markers/:id` and the other marker writes.
  - Guests can `PUT /api/chat/sessions/:id` (rename) and `POST /api/chat/sessions/:id/messages` (append) on *any* shared session.
  - The spec only gives guests "read" on chat. Allowing guests to send chat is a defensible reading; allowing bulk deletion by non-admins is not.
- **Evidence:**
  - Spec Goal 1: "admin-only for settings, installs, deletions, updates, custom containers and any mutating API".
  - Plan line 108: `MEMBER_API_WRITES: DELETE /api/chat/sessions/:id, DELETE /api/chat/sessions/all, POST /api/maps/markers, PATCH ..., DELETE /api/maps/markers/:id, POST /api/auth/password`.
- **Fix direction:**
  - Keep `DELETE /api/chat/sessions/all` admin-only.
  - Flag the marker and per-chat deletes as explicit spec deviations for the user to approve, or make them admin-only too.

### A9 (major): The enforcement middleware has no automated test, and the Task 5 "failing test" decides nothing

- **Plan sections:** Task 5 Steps 1-4, Review Focus 4 ("Pinned by the `settingKey` cases in `access_policy.spec.ts`").
- **Claim:**
  - Every security property that lives in the middleware is checked only by a manual curl table. That covers:
    - pulling `settingKey` from `request.input('key')` and `request.qs().key`
    - mapping `denialResponse` onto status, redirect or page
    - the order relative to Shield (A2)
    - the 401-vs-redirect split for Inertia XHR
    - the fail-open warning
  - Review Focus 4 is "pinned" only for the pure function. A middleware that pulls the key from the wrong place would pass every test.
  - Task 5 Step 1 says the new functional test fails "only if Task 1's lists contain a pattern that differs". It can pass on the first run, so it isn't a red-green step.
  - The second gate test only covers a hand-picked regex (`system/(services|update)|zim/(upload|download|custom)|...`). It doesn't assert that the set of non-admin non-GET routes equals the five reviewed lists, so a stray addition to `READ_API_WRITES` would go unnoticed.
- **Evidence:** Plan lines 481-503 (the only functional test), lines 505-519 (a manual table) and line 38 (the Review Focus 4 "pin").
- **Fix direction:**
  - Add Japa HTTP tests (`testUtils.httpServer()` is already started for functional suites in `tests/bootstrap.ts`) for:
    - each row of the Task 5 table with seeded users
    - the PATCH/GET `settingKey` cases, including body vs query-string conflicts
    - CSRF ordering
  - Add a snapshot test: the routes where `resolveRouteAccess !== 'admin'` must equal the expected set.

---

## Minor

### A10 (minor): The Task 7 grep gate is wrong both ways

- **Plan section:** Task 7 Step 4.
- **Claim:**
  - The gate regex `fetch\([^)]*\{[^}]*method: '(POST|...)'` only matches single-line calls. The `fetch` calls in `api.ts` are multi-line, so it can never flag them.
  - In the other direction, `ZimUploader/index.tsx:36` reads `}).use(XHRUpload, {`. The headers go on a later line, so this line always matches `XHRUpload` and lacks `xsrfHeaders`. The stated expected output ("only the `import XHRUpload` line") is therefore unreachable even after a correct fix.
- **Evidence:** `admin/inertia/lib/api.ts:344-347` (`fetch('/api/ollama/chat', {` / `method: 'POST',` on its own line) and `admin/inertia/components/ZimUploader/index.tsx:36`.

### A11 (minor): "Sign in as a different user" loops for a signed-in `user`

- **Plan sections:** Task 5 Step 3 (forbidden page link to `/login?next=<current>`) and Task 4 `loginPage` ("If signed in, redirect to `safeNextPath(qs.next)`").
- **Claim:** A signed-in `user` who clicks the link is sent straight back to the admin page, gets the 403 page again, and never sees the login form.
- **Evidence:** Plan lines 420 and 504.

### A12 (minor): A failed login shows two conflicting messages

- **Plan sections:** Task 7 (global interceptor: "a 401 on a non-GET returns 'Sign in to do that.'") and Task 4 (`POST /api/auth/login` → 401 on bad credentials).
- **Claim:** The auth methods use the same axios client, so a wrong password shows "Sign in to do that." as a toast next to the inline "Username or password is incorrect." The interceptor needs to skip `/api/auth/*`.
- **Evidence:** Plan lines 422, 574 and 576.

### A13 (minor): `user` accounts have no UI to change their own password

- **Plan sections:** Task 8 (manage mode holds the "Change my password" form) and Task 1 (`/settings/security` falls to rule 5 → `admin`).
- **Claim:** `POST /api/auth/password` is `member`, but its only UI sits on an admin-only page.
- **Evidence:** Plan line 144 asserts `/settings/security` is `admin`; plan line 632 puts the form there.

### A14 (minor): `ace auth:reset-password --create` can create a user who can never sign in through the UI

- **Plan section:** Task 6.
- **Claim:** The command only applies `normalizeUsername` and `validatePassword`, never `USERNAME_PATTERN`. `loginValidator` applies `.regex(USERNAME_PATTERN)`, so `auth:reset-password "jo smith" --create` succeeds but that account is rejected with a 422 at login.
- **Evidence:** Plan line 532 (Consumes: `validatePassword`, `normalizeUsername`) and line 415 (username rule `vine.string().trim().toLowerCase().regex(USERNAME_PATTERN)`).

### A15 (minor): Concurrent demotions can leave zero admins, which silently turns enforcement off

- **Plan sections:** Task 4 `updateUser`/`deleteUser` (`checkUserChange` on a list read outside any transaction) and Decisions → Fail-open state.
- **Claim:** Two admins who demote each other at the same moment both pass the check. That gives `hasAdmin=false`, so `decideAccess` allows everything. The plan says this state "can only be reached by tampering with the database". Not true: concurrent demotions reach it. The fix is to run the check and the write inside a transaction with a row lock.
- **Evidence:** Plan lines 51 and 120 (`return allow if !authEnabled || !hasAdmin`).

### A16 (minor): The limitations docs miss Transmit channels and Dozzle

- **Plan sections:** Task 1 rule 3 (`/__transmit/*` is `read`) and Task 9 limitations.
- **Claim:**
  - Guests (when guest reading is on) can subscribe to any channel, including `service-installation` and `service-updates` install logs. No channel authorization exists.
  - The plan makes `GET /api/system/services/:name/logs` admin-only, yet Dozzle on port 9999 serves every container log to anyone on the LAN. The docs should list both.
- **Evidence:** `admin/constants/broadcast.ts:2-8` (channel list); `grep transmit.authorize` over `app/` and `start/` finds nothing; `install/management_compose.yaml` (Dozzle on `"9999:8080"`).

### A17 (minor): The legacy `/knowledge-base` redirect becomes admin-only

- **Claim:** The route isn't in `READ_PAGES`, so guests following an old link are sent to `/login` instead of `/chat`.
- **Evidence:** `admin/start/routes.ts:104`: `router.on('/knowledge-base').redirectToPath('/chat?knowledge_base=true')`.

### A18 (minor): Migration timestamp shared with Phase 5

- **Claim:** `1787000000001_create_users_table.ts` and Phase 5's `1787000000001_create_catalog_sources_table.ts` share a timestamp. Lucid keys migrations by filename, so nothing crashes, but the order between them is arbitrary. Pick a distinct prefix.
- **Evidence:** `docs/superpowers/plans/2026-12-06-5-app-catalog.md:124`.
