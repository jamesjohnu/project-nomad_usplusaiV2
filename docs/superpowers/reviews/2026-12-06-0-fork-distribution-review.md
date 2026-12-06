# Adversarial review: Fork distribution plan (Phase 0)

Plan under review: `docs/superpowers/plans/2026-12-06-0-fork-distribution.md`
Spec: `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Phase 0 row line 15; global constraints line 50: "Every behaviour change is opt-in or invisible to existing installs")
Date: 2026-12-06

Summary: 1 blocker, 9 major, 7 minor.

How the evidence was gathered: I opened every cited file, ran `git grep -i 'crosstalk-solutions|raw.githubusercontent|cosmistack'` across the repo, ran the existing installer test, ran the proposed `sed` on sample compose lines, and queried the fork on GitHub (`gh api repos/jamesjohnu/project-nomad_usplusaiV2/releases` and `/tags`, which both returned `0`).

What the plan gets right: every `crosstalk-solutions` hit in `.ts/.tsx/.sh/.yml/.json` outside `docs/superpowers` is either re-pointed or on the allowlist. The proposed `sed` keeps the `${NOMAD_IMAGE_PREFIX:-…}` expression and leaves `-sidecar-updater` and `-disk-collector` alone, which I checked by running it. `${GITHUB_REPOSITORY_OWNER,,}` correctly lower-cases the owner, and the build jobs already have `packages: write`.

---

## F1: blocker. The fork can never offer an update: it has no releases or tags, and the plan never sets a version baseline
**Tasks:** 4 and 6 (Goal: "check for updates and update from its own GitHub repo")

**Claim:** The admin learns about updates only from GitHub Releases, never from GHCR tags. The fork has no releases and no tags. As a result:
- After Task 6, `releases/latest` on the fork returns 404, so every update check fails.
- Running `release.yml` with no previous tags makes semantic-release cut `v1.0.0`, and `@semantic-release/npm` rewrites `package.json` from 1.35.2 to 1.0.0.
- 1.0.0 is not newer than any 1.35.x admin, and auto-update only considers releases with the same major version. Hosts never move.

Task 6 step 3 ("Publish a newer test tag, then run Settings > Update") cannot pass as written. A GHCR tag alone does not make an update available. Task 6 step 1 also never says which `version` to build the primary image with.

**Evidence:**
- `gh api repos/jamesjohnu/project-nomad_usplusaiV2/releases --jq length` gives `0`, and `/tags` gives `0`.
- `admin/app/services/system_service.ts:715-727`: `axios.get('https://api.github.com/repos/…/releases/latest' …)` then `latestVersion = response.data.tag_name…`
- `admin/app/services/system_update_service.ts:46-47`: `targetTag = latestVersion ? \`v${latestVersion}\` : 'latest'`
- `admin/app/services/auto_update_service.ts:257-258`: `.filter((r) => parseMajorVersion(r.version) === currentMajor)` and `.filter((r) => isNewerVersion(r.version, currentVersion))`
- `.releaserc.json`: `["@semantic-release/npm", {"npmPublish": false}]` and `@semantic-release/git` with `"assets": ["package.json"]`
- `package.json:3`: `"version": "1.35.2"`

**Fix direction:** Before the first release, push a baseline tag such as `v1.35.2` to the fork, or seed the version some other way. Then make Task 6 run `release.yml` and build every image with the released version. Finally, check `releases/latest` on the fork.

## F2: major. No explicit, data-preserving way to switch an existing host to the fork
**Tasks:** 3 and 6; Global Constraints line 29

**Claim:** Every host installed today runs upstream images, including hosts installed with this fork's own installer. After Phase 0 those hosts keep pulling upstream, so they never receive Phases 1-6. The plan offers no documented switch, so the only route is re-running `install_nomad.sh`, and that wipes MySQL and regenerates `APP_KEY` and the DB passwords.

The constraint at line 29 tests a combination that never occurs in practice: the fork's updater against a compose file that still has the upstream image. The real question, how an existing host opts in, is not answered. Not switching registries silently is correct. Having no explicit switch at all is the gap.

**Evidence:**
- `install/management_compose.yaml:21`: `image: ghcr.io/crosstalk-solutions/project-nomad:latest`
- `install/install_nomad.sh:33`: `MANAGEMENT_COMPOSE_FILE_URL="https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/…"`
- `install/install_nomad.sh:452-455`: `if [[ -d "${NOMAD_DIR}/mysql" ]]; then … sudo rm -rf "${NOMAD_DIR}/mysql"`
- `install/install_nomad.sh:445-447`: `local app_key=$(generateRandomPass)` and the lines after it

**Fix direction:** Add an opt-in `switch_to_fork.sh`, or a documented procedure. It should rewrite the three `image:` lines to the `${NOMAD_IMAGE_PREFIX:-…}` form, write `.env`, and pull and recreate the containers, keeping data. Test it on an upstream install.

## F3: major. The guard test never runs in CI
**Task:** 5; Review Focus 5 ("must fail CI")

**Claim:** No workflow runs `npm run test:unit`. The only PR workflow installs dependencies and builds. The guard, the defaults-agreement test and the bash test in Task 3 therefore all run only when someone remembers to run them.

**Evidence:** `.github/workflows/build-admin-on-pr.yml` has two steps, `run: npm ci` and `run: npm run build`, with no test step. No other workflow triggers on `pull_request` or `push`.

**Fix direction:** Add a PR job that runs `npm run test:unit` (with `fetch-depth` set so `git ls-files` works) and `bash install/tests/*.sh`.

## F4: major. Phase 3 expects a release-tag base URL; Phase 0 can only build branch URLs
**Tasks:** 1 and 3, against `2026-12-06-3-wifi-hotspot.md`

**Claim:** Phase 3 pins its downloads to "the release tag matching the admin version, never a branch" and says Phase 0 provides that tag. Phase 0 provides only `NOMAD_REF`, and both `rawFileUrl` and `NOMAD_RAW_BASE_URL` hard-code `refs/heads/`. A tag such as `v1.36.0` placed under `refs/heads/` returns 404. No builder exists for a tag URL or for "the current admin version's tag".

**Evidence:**
- Plan line 53: `rawFileUrl … → https://raw.githubusercontent.com/${repo}/refs/heads/${ref}/…`
- Plan line 143: `NOMAD_RAW_BASE_URL=…/refs/heads/${NOMAD_REF}`
- Phase 3 plan line 462: "Consumes: the raw-file base URL and release tag that **Phase 0** defines. Downloads are pinned to the release tag…"
- Phase 3 plan lines 15 and 680 (H7): "Downloads pinned to the release tag via Phase 0."

## F5: major. The seeder does not move existing translate rows to the fork, contrary to the plan
**Task:** 2

**Claim:** The plan says "The seeder sync then moves existing non-modified rows to the fork namespace." The sync loop never writes `container_image`, so existing rows keep the upstream translate image. Only fresh inserts get the new value. The plan's claim is false and no test covers it. Phase 2's platform table also assumes TRANSLATE is `<NOMAD_IMAGE_PREFIX>/project-nomad-translate`.

**Evidence:** `admin/database/seeders/service_seeder.ts:643-649`:
`await Service.query().where('service_name', service.service_name).update({ container_config: containerConfig, container_command: …, metadata: …, category: service.category, ui_location: uiLocation, })`. There is no `container_image` field. Compare Phase 2 plan line 217: `TRANSLATE | <NOMAD_IMAGE_PREFIX>/project-nomad-translate:0.1.2 (Phase 0)`.

**Fix direction:** Either delete the claim, or sync `container_image` for rows that are not installed and not user-modified, and add a test for it. Do not change installed rows silently.

## F6: major. Install-time overrides never reach the admin, so "one identity" splits
**Tasks:** 2 and 3; Global Constraints line 23

**Claim:** The installer's `NOMAD_IMAGE_PREFIX` override goes into `.env`, which only feeds compose interpolation. `NOMAD_GITHUB_REPO` and `NOMAD_REF` affect only the installer. The admin container's environment is fixed in the compose file and gets neither value, so the admin keeps the identity baked in by CI. Consider a host installed with `NOMAD_GITHUB_REPO=acme/nomad NOMAD_IMAGE_PREFIX=ghcr.io/acme`:
- it runs acme's images;
- its update checks still go to whatever repo the image was built for;
- its disk preflight inspects `imageRef(DISTRIBUTION,'project-nomad')` under the baked prefix.

The claim "Every value can be overridden: env vars at install time" is only true for the installer.

**Evidence:**
- `install/management_compose.yaml:45-71`: the admin `environment:` list (`NODE_ENV`, `NOMAD_STORAGE_PATH`, `PORT`, … `DISABLE_COMPRESSION`) has no `NOMAD_*` distribution keys.
- `admin/app/services/auto_update_service.ts:334`: `image: \`${NOMAD_IMAGE_REPO}:${targetTag}\``.

**Fix direction:** Add `NOMAD_GITHUB_REPO=${NOMAD_GITHUB_REPO:-}`-style entries to the admin environment, filled from `.env`, or state plainly that overrides are build-time only.

## F7: major. The "same harness" bash test is already red, so its failing-first step proves nothing
**Task:** 3, steps 1, 2 and 4

**Claim:** The harness Task 3 tells you to copy exits on its first assertion. It greps the installer for a source-guard string that the installer does not contain. A copied test therefore prints `not ok` before checking anything, which satisfies step 2 for the wrong reason. Step 4 runs only the new test and shellcheck, never the existing preflight test, which Phase 0's edits to `install_nomad.sh` could break unnoticed. Phase 3's planned guard on `update-watcher.sh` uses the same `${BASH_SOURCE:-$0}` form, so a copied grep would reject it too.

**Evidence:**
- `install/tests/install_nomad_preflight_test.sh:59`: `if ! grep -Fq '[[ "${BASH_SOURCE[0]}" == "$0" ]]' "$INSTALLER"; then fail …; exit 1`
- `install/install_nomad.sh:790`: `if [ "${BASH_SOURCE:-$0}" = "$0" ]; then`
- Running `bash install/tests/install_nomad_preflight_test.sh` today prints `not ok - installer can be sourced without running main`.

## F8: major. The allowlist guard is easy to fool and blind to whole file types
**Task:** 5

**Claim:** The guard misses real regressions in five ways:
1. **Line-level allowlist.** A line that matches an allowed pattern is accepted whole. Under the ".ts issue reference" rule, `'https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/main/x' // Crosstalk-Solutions/project-nomad#12` passes. The same holds for any line containing `vendor=` in the Dockerfile.
2. **Regex too narrow.** `/crosstalk-solutions/i` does not match `CrosstalkSolutions`, which already appears in the Dockerfile.
3. **Markdown skipped.** `*.md` is excluded, yet `admin/docs` is copied into the image and shown in the app.
4. **Untracked files skipped.** `git ls-files` ignores new files that have not been added yet.
5. **The regression it should catch is allowlisted.** `update-watcher.sh` may contain `ghcr.io/crosstalk-solutions/project-nomad:`, so going back to the upstream-only `sed` still passes.

**Evidence:**
- Plan line 209: `Any .ts file: /Crosstalk-Solutions\/project-nomad#\d+/`
- Plan line 210: `install/sidecar-updater/update-watcher.sh … /ghcr\.io\/crosstalk-solutions\/project-nomad:/`
- `Dockerfile:82-83`: `documentation="https://github.com/CrosstalkSolutions/project-nomad/…"` and `source="https://github.com/CrosstalkSolutions/project-nomad"`
- `Dockerfile`: `COPY admin/docs /app/docs`
- `admin/docs/faq.md:308`: `curl -fsSL https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/refs/heads/main/install/uninstall_nomad.sh …`

**Fix direction:**
- Remove only the allowed substring from a line, then re-test the rest of the line.
- Match `/crosstalk-?solutions/i`.
- Scan `.md` and `.py`, with an allowlist for credits.
- Use `git ls-files --cached --others --exclude-standard`.
- Allow only a comment or fixture line in `update-watcher.sh`, not the `sed`.

## F9: major. User-facing docs still send people to upstream files
**Task:** 6

**Claim:** Task 6 re-points only `README.md:24-35`. Other references remain:
- The README "Advanced Installation" link points to the upstream compose template, which pulls upstream images.
- The README uninstall command, the in-app FAQ, About and Community Add-ons pages, and the disk-collector migration doc all point upstream.

The spec requires each plan to end with updates under `admin/docs/`.

**Evidence:**
- `README.md:38`: `[Docker Compose template](https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/refs/heads/main/install/management_compose.yaml)`
- `README.md:198`: `curl -fsSL https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/…/uninstall_nomad.sh`
- `admin/docs/faq.md:308` (same uninstall URL)
- `admin/docs/about.md:16`: `[Crosstalk-Solutions/project-nomad](https://github.com/Crosstalk-Solutions/project-nomad)`
- `admin/docs/community-add-ons.md:5`: `…/Crosstalk-Solutions/project-nomad/issues/new`
- `install/migrate-disk-collector.md:31`: `image: ghcr.io/crosstalk-solutions/project-nomad-disk-collector:latest`
- Spec line 52: "Each plan ends with docs updates under `admin/docs/`".

## F10: minor. Task 2 step 2's grep can never print nothing
**Task:** 2, step 2

**Claim:** The plan deliberately keeps the Creator Packs licence link, but that link matches the step's grep. The step's expected result ("grep prints nothing") is impossible.

**Evidence:**
- `admin/inertia/components/CreatorPacksSection.tsx:16`: `'https://github.com/Crosstalk-Solutions/project-nomad/blob/main/collections/creator-pack-license.md'`. Here `project-nomad/` matches `project-nomad[^-]`.
- Plan line 117: `grep -rnI -i "crosstalk-solutions/project-nomad[^-]" app config database inertia` → "grep prints nothing".
- Plan line 208 keeps that link on the allowlist.

## F11: minor. The new tag rewrite can fail silently or corrupt a quoted image line
**Task:** 3 (`rewrite_admin_tag`)

**Claim:**
- When nothing matches (for example, a digest-pinned admin image), `sed` still exits 0. The watcher logs success, pulls and recreates, and the version does not change.
- With a quoted image, `[^[:space:]]+` also consumes the closing quote, leaving invalid YAML.

The planned tests cover neither case. Neither form is produced by the installer, but both appear in hand-edited "Advanced Installation" compose files.

**Evidence:**
- Running the plan's regex on sample lines:
  - `image: "ghcr.io/x/project-nomad:latest"` became `image: "ghcr.io/x/project-nomad:1.36.0` (closing quote lost);
  - `image: ghcr.io/x/project-nomad@sha256:abc` stayed unchanged;
  - `rc=0` in both cases.
- `install/sidecar-updater/update-watcher.sh:46-47`: `if sed -i … ; then log "Successfully updated compose.yml admin image tag…"`

**Fix direction:** Count matches before and after (`grep -c`), fail if the count is not exactly 1, and allow optional quotes.

## F12: minor. Fork images lose Creator Packs, and the plan does not say so
**Tasks:** 4 and 6

**Claim:** The primary build passes the `CREATOR_PACKS_APP_KEY` secret. The fork does not have it, so the image ships unconfigured and the Creator Packs UI is hidden. A user who switches from upstream loses a visible feature, which conflicts with "invisible to existing installs". Neither Task 6 nor CONTRIBUTING mentions this.

**Evidence:**
- `.github/workflows/build-primary-image.yml`: `CREATOR_PACKS_APP_KEY=${{ secrets.CREATOR_PACKS_APP_KEY }}`
- `Dockerfile` comment above `ARG CREATOR_PACKS_APP_KEY=""`: "Empty by default, so builds … without the secret ship UNCONFIGURED and hide the Creator Packs UI."

## F13: minor. `release.yml` still commits as the upstream bot, and pushing to main with `GITHUB_TOKEN` is unchecked
**Task:** 4

**Claim:** Only the token gets a fallback. The release and notes commits are still authored as `cosmistack-bot <dev@cosmistack.com>`, an upstream identity, in the fork's history. If the fork protects `main`, pushes with `GITHUB_TOKEN` from `@semantic-release/git` and the notes step will be rejected. That rejection is an **unverified hypothesis**: branch protection on the fork was not checked.

**Evidence:**
- `.github/workflows/release.yml:36-39`: `GIT_AUTHOR_NAME: cosmistack-bot` / `GIT_AUTHOR_EMAIL: dev@cosmistack.com`
- `.github/workflows/release.yml:68-72`: `git config user.name "cosmistack-bot"` … `git push origin main`

## F14: minor. `.env` handling leaves a stale prefix in place
**Task:** 3 (`write_compose_env_file`)

**Claim:** The function writes `.env` only when the prefix is not the default, and never changes an existing key. Re-installing with a different prefix, or going back to the default, silently keeps the old registry.

**Evidence:** Plan line 149: "when `NOMAD_IMAGE_PREFIX` differs from the default, write … Leave an existing `.env` key alone."

## F15: minor. Documented override method may be stripped by sudo (unverified hypothesis)
**Tasks:** 3 and 6

**Claim:** The README runs the installer through `sudo bash`. Debian's default sudoers has `Defaults env_reset`, so `NOMAD_GITHUB_REPO=… sudo bash install_nomad.sh` would drop the variable, and the install would silently fall back to the default. CONTRIBUTING should give the `sudo NOMAD_GITHUB_REPO=… bash install_nomad.sh` form instead. This was not tested on a target host.

**Evidence:** `README.md:28-30`: `curl … -o install_nomad.sh && \ sudo bash install_nomad.sh`

## F16: minor. The defaults-agree test covers only two of the places that hold a default
**Task:** 5 (second test)

**Claim:** The cross-layer test compares only the installer and compose defaults. `run_updater_fixes.sh` and `migrate-disk-collector.sh` get their own copies of the defaults (plan line 152), and nothing checks them. Nothing stops a later phase from hard-coding `ghcr.io/jamesjohnu` or the fork repo outside the distribution module. That would defeat the override promise and pass the guard, which only looks for upstream names.

**Evidence:**
- Plan line 152: "`run_updater_fixes.sh` and `migrate-disk-collector.sh` use the same … defaults."
- Plan line 213: the second test reads only the installer and compose.

## F17: minor. Package visibility is a one-time manual step with no check afterwards
**Task:** 6, step 1

**Claim:** On first push, GHCR creates user packages as private. The plan sets the four existing packages public by hand, but nothing in CI or the installer checks visibility later. Any image added later starts private, and the only symptom is a failed `docker compose up` during install. That GHCR makes a public package irreversible is an **unverified hypothesis** from memory of GitHub's documentation.

**Evidence:** Plan line 229: "In GitHub > Packages, set all four packages to **Public**". No workflow step runs an anonymous pull. `.github/workflows/build-*.yml` log in only to push.

**Fix direction:** After pushing, add a workflow step that runs `docker logout ghcr.io && docker manifest inspect <image>` and fails when the image is not public.
