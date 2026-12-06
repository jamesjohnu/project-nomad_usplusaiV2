# Fork distribution (self-publishing fork) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make this fork publish, install, check for updates and update entirely from its own GitHub repo, releases and GHCR namespace. Fresh installs come from the fork, and existing hosts get an explicit switch that keeps their data.

**Architecture:** There is one distribution identity: a GitHub repo (`owner/name`), a git ref for raw files, and an image prefix (`ghcr.io/<owner>`). Each layer resolves it in the same order (runtime override, then baked build value, then default):

- **CI:** derives it from `github.repository` / `github.repository_owner` and bakes it into the admin image as `NOMAD_GITHUB_REPO` / `NOMAD_IMAGE_PREFIX`.
- **Compose:** passes optional `NOMAD_*_OVERRIDE` values from `.env` into the admin.
- **Admin:** resolves the identity through one pure module, `admin/app/utils/distribution.ts`. It uses this for the release feed, raw manifests, image refs and links.
- **Installer:** derives every URL from `NOMAD_GITHUB_REPO` + `NOMAD_REF`.
- **Updater:** rewrites only the admin tag, never the registry.

Existing upstream hosts move over only through an explicit `switch_to_fork.sh`, which never touches MySQL or secrets. The fork's version line continues from upstream `1.35.2`, so its first release is a same-major update. A guard test, run on every PR, fails on new upstream references or drifting defaults.

**Tech Stack:** AdonisJS 6 / TypeScript, `node:test`, bash, Docker Compose v2 interpolation, GitHub Actions, semantic-release.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (not a numbered phase). This plan is a prerequisite found by `docs/superpowers/reviews/2026-12-06-2-3-arm64-hotspot-review.md` (B1, X1) and revised per `docs/superpowers/reviews/2026-12-06-0-fork-distribution-review.md`. Phases 2 and 3 depend on it.

## Global Constraints

- Default identity: repo `jamesjohnu/project-nomad_usplusaiV2`, ref `main`, image prefix `ghcr.io/jamesjohnu` (lower-case). Image basenames are unchanged: `project-nomad`, `project-nomad-sidecar-updater`, `project-nomad-disk-collector`, `project-nomad-translate`.
- Precedence everywhere: runtime override (`NOMAD_GITHUB_REPO_OVERRIDE`, `NOMAD_IMAGE_PREFIX_OVERRIDE` in the admin; plain `NOMAD_*` env for the installer), then the value baked into the image, then the default. Overrides go through `sudo VAR=… bash install_nomad.sh`, because sudo resets the environment.
- Version line: the fork continues upstream's semver. Baseline tag `v1.35.2` on commit `932d2a5` (`chore(release): 1.35.2`). The first fork release is therefore `1.36.0` or later, on major 1, which `auto_update_service.ts:257` requires.
- Not re-pointed (upstream data or services used as-is; on the allowlist):
  - `Crosstalk-Solutions/project-nomad-maps` (PMTiles hosting);
  - `ghcr.io/crosstalk-solutions/nomad-sysbench@sha256:…` (its digest is allowlisted by the leaderboard);
  - the Creator Packs creator id and licence link;
  - plain credit and history links in `*.md`.
- Existing behaviour on hosts that do not opt in: an upstream-installed host keeps upstream images and upstream updates. The updater never changes a registry prefix.
- Fork-built images ship without `CREATOR_PACKS_APP_KEY` unless the owner adds that secret, so the Creator Packs UI is hidden on them (`Dockerfile`, comment above `ARG CREATOR_PACKS_APP_KEY`). Say so in the switch docs.
- Pure logic in `admin/app/utils/`; tests in `admin/tests/unit/*.spec.ts` (`npm run test:unit`) and `install/tests/*.sh`. Both run in PR CI (Task 5).
- Ends with `admin/docs/` and README updates.

## Review Focus

1. **Upstream host that never opts in:** it keeps updating from upstream, and the updater rewrites only its tag. Pinned in Task 3 (`rewrite_admin_tag` keeps the `ghcr.io/crosstalk-solutions/` prefix).
2. **Existing host switching to the fork:** MySQL data, `APP_KEY` and passwords survive; a backup allows rollback. Pinned in Task 4.
3. **Hand-edited compose** (quoted image, digest-pinned image, or no admin line): the tag rewrite must fail loudly, not report success with no change. Pinned in Task 3.
4. **Malformed or mixed-case override** (`foo`, `a/../b`, `ghcr.io/AcMe`): falls back or lower-cases, and never builds a broken URL. Pinned in Task 1.
5. **A later phase adds an upstream URL or a second hard-coded fork default:** PR CI fails. Pinned in Tasks 5 and 6.

---

### Task 1: Distribution identity module

**Files:**
- Create: `admin/app/utils/distribution.ts`, `admin/constants/distribution.ts`
- Test: `admin/tests/unit/distribution.spec.ts`

**Interfaces:**
- Produces:
  - `DEFAULT_GITHUB_REPO = 'jamesjohnu/project-nomad_usplusaiV2'`, `DEFAULT_REF = 'main'`, `DEFAULT_IMAGE_PREFIX = 'ghcr.io/jamesjohnu'`
  - `type Distribution = { githubRepo: string; ref: string; imagePrefix: string }`
  - `buildDistribution(env: Record<string, string | undefined>): Distribution`
    - Repo: the first valid value of `NOMAD_GITHUB_REPO_OVERRIDE`, then `NOMAD_GITHUB_REPO`, then the default. Valid means it matches `/^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+$/` and has no `..` segment.
    - Ref: `NOMAD_REF` if valid (`/^[A-Za-z0-9_.\/-]+$/`, no `..`), else the default.
    - Prefix: the first valid value of `NOMAD_IMAGE_PREFIX_OVERRIDE`, then `NOMAD_IMAGE_PREFIX`, then the default. Lower-case it first, then check `/^[a-z0-9.-]+(:\d+)?(\/[a-z0-9._-]+)+$/`.
    - Blank and invalid values are skipped. Each skipped invalid value gets a `console.warn`.
  - `rawFileUrl(d, path)` → `https://raw.githubusercontent.com/${repo}/refs/heads/${ref}/${path without leading /}`
  - `rawFileUrlAtTag(d, tag, path)` → `https://raw.githubusercontent.com/${repo}/refs/tags/${tag}/${path}`. Phase 3 pins its downloads with this.
  - `releaseTagForVersion(version: string): string | null` → `v${version}` for strict semver (`/^\d+\.\d+\.\d+(-[0-9A-Za-z.]+)?$/`), else `null` (`'dev'`, `'0.0.0'` and junk all return `null`).
  - `releasesApiUrl(d, latestOnly)`, `repoWebUrl(d, suffix = '')`, `imageRef(d, basename, tag?)`
  - `admin/constants/distribution.ts`: `export const DISTRIBUTION = buildDistribution(process.env)`

- [ ] **Step 1: Write the failing tests**

```ts
import * as assert from 'node:assert/strict'
import { test } from 'node:test'
import { buildDistribution, rawFileUrl, rawFileUrlAtTag, releaseTagForVersion, releasesApiUrl, imageRef, repoWebUrl, DEFAULT_GITHUB_REPO, DEFAULT_IMAGE_PREFIX } from '../../app/utils/distribution.js'

test('defaults when env is empty', () => {
  assert.deepEqual(buildDistribution({}), { githubRepo: DEFAULT_GITHUB_REPO, ref: 'main', imagePrefix: DEFAULT_IMAGE_PREFIX })
})
test('baked values are used; prefix lower-cased', () => {
  assert.deepEqual(buildDistribution({ NOMAD_GITHUB_REPO: 'acme/nomad', NOMAD_REF: 'release/2', NOMAD_IMAGE_PREFIX: 'ghcr.io/AcMe' }),
    { githubRepo: 'acme/nomad', ref: 'release/2', imagePrefix: 'ghcr.io/acme' })
})
test('runtime override beats baked; blank override falls through to baked', () => {
  const d = buildDistribution({ NOMAD_GITHUB_REPO: 'acme/nomad', NOMAD_GITHUB_REPO_OVERRIDE: 'beta/nomad', NOMAD_IMAGE_PREFIX: 'ghcr.io/acme', NOMAD_IMAGE_PREFIX_OVERRIDE: '' })
  assert.equal(d.githubRepo, 'beta/nomad'); assert.equal(d.imagePrefix, 'ghcr.io/acme')
})
test('each malformed value falls back independently', () => {
  assert.deepEqual(buildDistribution({ NOMAD_GITHUB_REPO: 'foo', NOMAD_REF: '../x', NOMAD_IMAGE_PREFIX: 'not a registry' }), buildDistribution({}))
  assert.equal(buildDistribution({ NOMAD_GITHUB_REPO_OVERRIDE: 'a/../b', NOMAD_GITHUB_REPO: 'acme/nomad' }).githubRepo, 'acme/nomad')
})
test('URL builders', () => {
  const d = buildDistribution({ NOMAD_GITHUB_REPO: 'acme/nomad', NOMAD_IMAGE_PREFIX: 'ghcr.io/acme' })
  assert.equal(rawFileUrl(d, '/install/x.sh'), 'https://raw.githubusercontent.com/acme/nomad/refs/heads/main/install/x.sh')
  assert.equal(rawFileUrlAtTag(d, 'v1.36.0', 'install/x.sh'), 'https://raw.githubusercontent.com/acme/nomad/refs/tags/v1.36.0/install/x.sh')
  assert.equal(releasesApiUrl(d, true), 'https://api.github.com/repos/acme/nomad/releases/latest')
  assert.equal(releasesApiUrl(d, false), 'https://api.github.com/repos/acme/nomad/releases')
  assert.equal(repoWebUrl(d, '/issues'), 'https://github.com/acme/nomad/issues')
  assert.equal(imageRef(d, 'project-nomad', '1.2.3'), 'ghcr.io/acme/project-nomad:1.2.3')
})
test('releaseTagForVersion', () => {
  assert.equal(releaseTagForVersion('1.36.0'), 'v1.36.0')
  assert.equal(releaseTagForVersion('1.36.0-rc.1'), 'v1.36.0-rc.1')
  for (const v of ['dev', '0.0.0', '', 'x.y']) assert.equal(releaseTagForVersion(v), null)
})
```

- [ ] **Step 2: Run to verify it fails.** `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/distribution.spec.ts` → FAIL (module not found).
- [ ] **Step 3: Implement** both files. Treat `'0.0.0'` explicitly as `null`; it is the "version unknown" value `SystemService.getAppVersion` returns. Do not import the Adonis logger.
- [ ] **Step 4: Run to verify it passes.** Same command → PASS.
- [ ] **Step 5: Commit**

```bash
git add admin/app/utils/distribution.ts admin/constants/distribution.ts admin/tests/unit/distribution.spec.ts
git commit -m "feat(dist): add single distribution identity for repo, raw files, releases and images"
```

---

### Task 2: Admin app and image use the identity

**Files:**
- Modify: `admin/app/services/auto_update_service.ts:21-22`. Use `imageRef(DISTRIBUTION,'project-nomad')` and `releasesApiUrl(DISTRIBUTION,false)`.
- Modify: `admin/app/services/system_service.ts:715,722`. Use `releasesApiUrl(DISTRIBUTION,false/true)`. This is the update-discovery feed; `system_update_service.ts:46-47` turns its `tag_name` into the target tag.
- Modify: `admin/app/services/collection_manifest_service.ts:33-36`. Use `rawFileUrl(DISTRIBUTION,'collections/<file>.json')`.
- Modify: `admin/app/services/zim_service.ts:51` and `admin/app/services/docker_service.ts:1057`.
- Modify: `admin/database/seeders/service_seeder.ts`.
  - Line 553 becomes `imageRef(DISTRIBUTION,'project-nomad-translate','0.1.2')`.
  - The sync update at `:644-650` gains `container_image: catalogImageForSync(existing, service.container_image)`.
  - `container_image` is added to the select at `:592-600`.
- Modify: `admin/app/utils/service_catalog_merge.ts`. Add `catalogImageForSync(existing: { installed: boolean; container_image: string }, catalogImage: string): string`. It returns the catalog image for rows that are not installed and keeps the existing image for installed rows. Custom and user-modified rows never reach this function, because the sync loop skips them at `:619`. An installed upstream translate container keeps its image until the user reinstalls it.
- Modify: `admin/tests/unit/service_catalog_merge.spec.ts` with the new tests.
- Modify: `admin/config/inertia.ts`. Add shared prop `distribution: { githubRepo: DISTRIBUTION.githubRepo }`.
- Modify: `admin/inertia/pages/settings/support.tsx:71,82` and `admin/inertia/components/DebugInfoModal.tsx:93`. Build links from that prop.
- Modify: `Dockerfile` production stage.
  - Add `ARG NOMAD_GITHUB_REPO=""` and `ARG NOMAD_IMAGE_PREFIX=""`, then `ENV NOMAD_GITHUB_REPO=$NOMAD_GITHUB_REPO NOMAD_IMAGE_PREFIX=$NOMAD_IMAGE_PREFIX`.
  - Replace the labels at `:82-83` (`CrosstalkSolutions/project-nomad`) with `https://github.com/${NOMAD_GITHUB_REPO}`. GHCR links the package to the repo through `source`.

**Interfaces:** Consumes Task 1. Produces shared prop `distribution.githubRepo: string` and `catalogImageForSync`.

- [ ] **Step 1: Write the failing tests** in `service_catalog_merge.spec.ts`:

```ts
test('catalogImageForSync moves a not-installed row to the catalog image', () => {
  assert.equal(catalogImageForSync({ installed: false, container_image: 'ghcr.io/crosstalk-solutions/project-nomad-translate:0.1.2' }, 'ghcr.io/jamesjohnu/project-nomad-translate:0.1.2'), 'ghcr.io/jamesjohnu/project-nomad-translate:0.1.2')
})
test('catalogImageForSync never changes an installed row', () => {
  assert.equal(catalogImageForSync({ installed: true, container_image: 'ghcr.io/crosstalk-solutions/project-nomad-translate:0.1.2' }, 'ghcr.io/jamesjohnu/project-nomad-translate:0.1.2'), 'ghcr.io/crosstalk-solutions/project-nomad-translate:0.1.2')
})
```

- [ ] **Step 2: Run to verify it fails.** `cd admin && npm run test:unit` → FAIL (`catalogImageForSync` not exported).
- [ ] **Step 3: Make all the edits listed above.**
- [ ] **Step 4: Verify.** `cd admin && npm run typecheck && npm run test:unit` → clean. Task 6's guard test is the reference check for leftover literals.
- [ ] **Step 5: Manual check.**
  1. Start a dev instance with `NOMAD_GITHUB_REPO_OVERRIDE=acme/nomad`.
  2. Settings > Update > "Check for updates" logs a request to `api.github.com/repos/acme/nomad/releases/latest`.
  3. Support links point to `github.com/acme/nomad`.
  4. After `node ace db:seed`, a not-installed Translate row shows `ghcr.io/jamesjohnu/project-nomad-translate:0.1.2`.
- [ ] **Step 6: Commit.**

```bash
git add admin/app/services admin/app/utils/service_catalog_merge.ts admin/tests/unit/service_catalog_merge.spec.ts admin/database/seeders/service_seeder.ts admin/config/inertia.ts admin/inertia Dockerfile
git commit -m "feat(dist): point update discovery, manifests, links and images at the fork"
```

---

### Task 3: Installer, compose and updater use the identity

**Files:**
- Modify: `install/install_nomad.sh:31-36`
- Modify: `install/management_compose.yaml:21,45-71,128,140`
- Modify: `install/sidecar-updater/update-watcher.sh:46-47`
- Modify: `install/run_updater_fixes.sh:48-49`, `install/migrate-disk-collector.sh:164`
- Modify: `install/tests/install_nomad_preflight_test.sh:59`. This test fails on `main` today: it greps for `[[ "${BASH_SOURCE[0]}" == "$0" ]]`, but the installer's guard at `install_nomad.sh:790` is `[ "${BASH_SOURCE:-$0}" = "$0" ]`. Make the grep match the installer. Phase 2 no longer fixes this.
- Create: `install/tests/distribution_test.sh`

**Interfaces (bash):**
- `install_nomad.sh` constants:

```bash
NOMAD_GITHUB_REPO="${NOMAD_GITHUB_REPO:-jamesjohnu/project-nomad_usplusaiV2}"
NOMAD_REF="${NOMAD_REF:-main}"
NOMAD_RAW_BASE_URL="${NOMAD_RAW_BASE_URL:-https://raw.githubusercontent.com/${NOMAD_GITHUB_REPO}/refs/heads/${NOMAD_REF}}"
NOMAD_IMAGE_PREFIX="${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}"
MANAGEMENT_COMPOSE_FILE_URL="${NOMAD_RAW_BASE_URL}/install/management_compose.yaml"
```

  - The start, stop and update script URLs use the same base.
  - Add `raw_url_for_tag <tag> <path>`, which prints `https://raw.githubusercontent.com/${NOMAD_GITHUB_REPO}/refs/tags/<tag>/<path>`.
  - Phase 3 reuses `NOMAD_RAW_BASE_URL` and `raw_url_for_tag`; it must not define them again.
- `set_compose_env_key <file> <KEY> <value>`: replaces the key's line if present and appends it otherwise. An empty value deletes the line. The file is created with mode 0600.
- `write_compose_env_file`, called after `create_nomad_directory`, manages `${NOMAD_DIR}/.env` on every run:
  - If `NOMAD_IMAGE_PREFIX` (lower-cased) or `NOMAD_GITHUB_REPO` differs from its default, it sets `NOMAD_IMAGE_PREFIX` / `NOMAD_GITHUB_REPO`.
  - If a value equals its default, it removes the key, so no stale prefix survives a re-install.
- Compose:
  - Images use the form `image: ${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}/project-nomad:latest`, and the same for the updater and disk-collector.
  - The admin `environment:` gains `- NOMAD_GITHUB_REPO_OVERRIDE=${NOMAD_GITHUB_REPO:-}` and `- NOMAD_IMAGE_PREFIX_OVERRIDE=${NOMAD_IMAGE_PREFIX:-}`. When blank, they fall through to the baked values (Task 1).
- `update-watcher.sh`:
  - Add `rewrite_admin_tag <file> <tag>`. It counts lines matching `^[[:space:]]*image:[[:space:]]*"?[^[:space:]"]*/project-nomad:[^[:space:]"]+"?[[:space:]]*$` and returns 1 with a logged error unless the count is exactly 1.
  - It then replaces only the tag with `sed -E 's#^([[:space:]]*image:[[:space:]]*"?[^[:space:]"]*/project-nomad):[^[:space:]"]+("?)#\1:<tag>\2#'`, keeping an optional closing quote. It never changes the prefix.
  - Replace the success log at `:47` with the function's status.
  - Guard the main loop with `[ "${BASH_SOURCE:-$0}" = "$0" ]`.
- `run_updater_fixes.sh` and `migrate-disk-collector.sh` use the same `${VAR:-default}` lines. Task 6 checks that every default agrees.

- [ ] **Step 1: Write the failing test** `install/tests/distribution_test.sh`. Use the preflight test's `pass`/`fail` helpers, but not its sentinel grep. Each assertion is independent and the script exits 1 at the end if any failed. Assertions:
  - With no env, `MANAGEMENT_COMPOSE_FILE_URL` = `https://raw.githubusercontent.com/jamesjohnu/project-nomad_usplusaiV2/refs/heads/main/install/management_compose.yaml`. With `NOMAD_GITHUB_REPO=acme/nomad NOMAD_REF=dev`, it is `…/acme/nomad/refs/heads/dev/…`.
  - `raw_url_for_tag v1.36.0 install/x.sh` gives `…/refs/tags/v1.36.0/install/x.sh`.
  - `rewrite_admin_tag` with tag `1.36.0`:
    - literal upstream `image: ghcr.io/crosstalk-solutions/project-nomad:latest` becomes `…crosstalk-solutions/project-nomad:1.36.0` (prefix kept);
    - the variable form keeps `${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}` and changes only the tag;
    - `image: "ghcr.io/x/project-nomad:latest"` becomes `image: "ghcr.io/x/project-nomad:1.36.0"` (quote kept);
    - a digest-pinned `image: ghcr.io/x/project-nomad@sha256:abc` returns 1 and leaves the file unchanged;
    - a file with no admin image line returns 1;
    - `-sidecar-updater` and `-disk-collector` lines are untouched.
  - `write_compose_env_file`:
    - with `NOMAD_IMAGE_PREFIX=ghcr.io/AcMe` it writes `NOMAD_IMAGE_PREFIX=ghcr.io/acme`;
    - a second run with the default removes the line;
    - a pre-existing unrelated key is kept.
  - If `docker` is present, `NOMAD_IMAGE_PREFIX= docker compose -f install/management_compose.yaml config --images` lists `ghcr.io/jamesjohnu/project-nomad:latest`. Otherwise this check is skipped.
- [ ] **Step 2: Run to verify it fails.** `bash install/tests/distribution_test.sh` → `not ok` on the URL and rewrite assertions. The cause must not be a harness abort.
- [ ] **Step 3: Implement**, including the preflight sentinel fix.
- [ ] **Step 4: Run every installer test.**

```bash
for t in install/tests/*_test.sh; do bash "$t" || exit 1; done
shellcheck install/install_nomad.sh install/sidecar-updater/update-watcher.sh
```

  Expected: all `ok` and no new shellcheck findings.
- [ ] **Step 5: Commit.**

```bash
git add install/install_nomad.sh install/management_compose.yaml install/sidecar-updater/update-watcher.sh install/run_updater_fixes.sh install/migrate-disk-collector.sh install/tests/distribution_test.sh install/tests/install_nomad_preflight_test.sh
git commit -m "feat(dist): installer, compose and updater follow the fork; updater never crosses registries"
```

---

### Task 4: Data-safe switch of an existing host to the fork

**Files:**
- Create: `install/switch_to_fork.sh`, `install/tests/switch_to_fork_test.sh`

**Why:** re-running `install_nomad.sh` is not a switch path. It deletes `${NOMAD_DIR}/mysql` (`install_nomad.sh:452-455`) and regenerates `APP_KEY` and the passwords (`:445-447`).

**Interfaces (bash):**
- `switch_to_fork.sh [--tag vX.Y.Z] [--prefix ghcr.io/owner] [--repo owner/name] [--rollback] [--dry-run]`. Defaults are the same three constants as the installer.
- `resolve_target_tag`: uses `--tag` if given. Otherwise it reads `tag_name` from `curl -fsSL https://api.github.com/repos/${repo}/releases/latest`, using `jq -r` (installed if missing) and requiring `^v[0-9]+\.[0-9]+\.[0-9]+$`. It fails if neither yields a tag. It never uses `latest`: the host must land on a real release so the admin's update check has a baseline.
- `backup_compose <dir>`: copies `compose.yml` and `.env` (if present) to `<dir>/backup-<UTC timestamp>/`.
- `rewrite_images_to_fork <compose> <tag>`: for each basename (`project-nomad`, `project-nomad-sidecar-updater`, `project-nomad-disk-collector`), it replaces the whole image reference with `${NOMAD_IMAGE_PREFIX:-<default>}/<basename>:<tag-or-latest>`. Sidecars use `latest`; the admin uses `<tag>`. It returns 1 unless each basename matched exactly once.
- `ensure_admin_override_env <compose>`: adds the two `*_OVERRIDE` lines to the admin `environment:` list only if absent. It inserts them after the `- NODE_ENV=production` line and fails if that anchor is missing.
- The main flow:
  1. backup;
  2. rewrite images and add the override lines;
  3. set the `.env` keys through the installer's `set_compose_env_key`, sourced via the raw URL or kept as a shared copy;
  4. `docker compose -p project-nomad -f compose.yml pull admin updater disk-collector`;
  5. `up -d admin updater disk-collector`;
  6. wait for `nomad_admin` to become healthy (up to 5 min);
  7. on failure, restore the backup and `up -d` again.

  It never touches `mysql/`, `redis/` or `storage/`, and never changes `APP_KEY` or the DB variables.
- `--rollback`: restores the newest backup, then pulls and runs `up -d`.
- `--dry-run`: prints the diff and exits 0.

- [ ] **Step 1: Write the failing test.** Use the upstream `install/management_compose.yaml` from `git show HEAD:install/management_compose.yaml` (the pre-Phase-0 version) as the fixture, with `docker` and `curl` stubbed. Assert:
  - after the run, the images are `${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}/project-nomad:v1.36.0` and the sidecars are `…:latest`;
  - the `APP_KEY=`, `DB_PASSWORD=` and `MYSQL_PASSWORD=` lines are byte-identical to the fixture;
  - the `mysql` volume line is unchanged;
  - a backup directory exists;
  - the override lines appear once, and running the script twice does not duplicate them;
  - `--rollback` restores the original file byte-for-byte;
  - a stubbed releases response with `tag_name: "latest"` makes the script fail before any file changes.
- [ ] **Step 2: Run to verify it fails.** `bash install/tests/switch_to_fork_test.sh` → `not ok`.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run.** `bash install/tests/switch_to_fork_test.sh && shellcheck install/switch_to_fork.sh` → all `ok`.
- [ ] **Step 5: Commit.**

```bash
git add install/switch_to_fork.sh install/tests/switch_to_fork_test.sh
git commit -m "feat(dist): add data-safe switch of an existing host to the fork's images"
```

---

### Task 5: CI publishes to the fork, checks visibility, and tests every PR

**Files:**
- Modify: `.github/workflows/build-primary-image.yml`, `build-disk-collector.yml`, `build-sidecar-updater.yml`, `build-translate-proxy.yml`, `release.yml`, `build-admin-on-pr.yml`
- Modify: `.github/ISSUE_TEMPLATE/config.yml` (links point to the fork)

Decisions:
- **Build jobs.**
  - Each build job starts with step `id: dist`, which runs `echo "prefix=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}" >> "$GITHUB_OUTPUT"`. Tags use `${{ steps.dist.outputs.prefix }}/<basename>:…`.
  - The primary image gets the build-args `NOMAD_GITHUB_REPO=${{ github.repository }}` and `NOMAD_IMAGE_PREFIX=${{ steps.dist.outputs.prefix }}`.
  - `check_authorization` stays; it needs the repo secret `DEPLOYMENT_AUTHORIZED_USERS`.
- **Visibility check.** The last step of every build job runs `docker logout ghcr.io; docker manifest inspect <prefix>/<basename>:<version> >/dev/null || { echo "::error::Image is not anonymously pullable. Set the GHCR package to Public."; exit 1; }`.
- **`release.yml`.**
  - Token: `secrets.COSMISTACKBOT_ACCESS_TOKEN || secrets.GITHUB_TOKEN` in all three places.
  - Identity: `vars.RELEASE_BOT_NAME || 'github-actions[bot]'` and `vars.RELEASE_BOT_EMAIL || '41898208+github-actions[bot]@users.noreply.github.com'`, used for the semantic-release env (`:36-39`) and for `git config` (`:68-69`).
  - `permissions: contents: write, issues: write, pull-requests: write`.
- **PR job `tests` in `build-admin-on-pr.yml`.** It runs `actions/checkout@v6` and `setup-node` (22.23.5), then `npm ci` and `npm run test:unit` in `admin/`, then `for t in install/tests/*_test.sh; do bash "$t" || exit 1; done` from the repo root. This makes Tasks 3, 4 and 6 gate every PR.

- [ ] **Step 1: Edit the workflows.**
- [ ] **Step 2: Lint.** `actionlint .github/workflows/*.yml` → no errors.
- [ ] **Step 3: Verify the PR gate.** Open a draft PR from a branch that adds `'https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/x'` to any `.ts` file. The `tests` job must fail. Then revert the change.
- [ ] **Step 4: Check branch protection (unverified hypothesis).** Run `gh api repos/jamesjohnu/project-nomad_usplusaiV2/branches/main/protection`. A 404 means `main` is unprotected and `GITHUB_TOKEN` can push the release commit. If `main` is protected, add the release bot to the bypass list, or supply `COSMISTACKBOT_ACCESS_TOKEN` as a fine-grained PAT.
- [ ] **Step 5: Commit.**

```bash
git add .github/workflows .github/ISSUE_TEMPLATE/config.yml
git commit -m "ci: publish to the fork's GHCR namespace, check public pulls, run unit and installer tests on PRs"
```

---

### Task 6: Guard test against upstream references and drifting defaults

**Files:**
- Create: `admin/tests/unit/distribution_guard.spec.ts`

**Interfaces:** Consumes the defaults from Task 1.

- [ ] **Step 1: Write the test.**
  - **File set:** `git ls-files --cached --others --exclude-standard` from the repo root, excluding `package-lock.json`, `docs/superpowers/**`, `reports/**`, `research_notes/**` and `admin/docs/release-notes.md` (release history).
  - **Code rule** (`.ts .tsx .js .py .sh .yml .yaml .json` and `Dockerfile`):
    - Strip every allowed substring from each line, then fail if `/crosstalk-?solutions/i` still matches.
    - `ALLOWLIST: Array<{ files: RegExp; substring: RegExp; why: string }>`:
      - `/project-nomad-maps/`, any file: "upstream-hosted PMTiles".
      - `/ghcr\.io\/crosstalk-solutions\/nomad-sysbench@sha256:[0-9a-f]{64}/` in `benchmark_service.ts`, and `/Crosstalk-Solutions\/nomad-sysbench/` in comments: "digest allowlisted by the leaderboard".
      - `/"(resource_)?id": "crosstalk-solutions"/` in `collections/creator-packs.json`: "creator id".
      - `/https:\/\/github\.com\/Crosstalk-Solutions\/project-nomad\/blob\/main\/collections\/creator-pack-license\.md/` in `CreatorPacksSection.tsx`: "upstream licence".
      - `/\/\/.*Crosstalk-Solutions\/project-nomad#\d+/` and `/\*.*Crosstalk-Solutions\/project-nomad#\d+/` (comment-only issue refs).
      - `/ghcr\.io\/crosstalk-solutions\/project-nomad(-[a-z-]+)?:[^\s"']*/` in `install/tests/*_test.sh` only: "back-compat fixtures".
  - **Markdown rule** (`*.md`): fail only on `/raw\.githubusercontent\.com\/crosstalk-?solutions/i` and `/ghcr\.io\/crosstalk-?solutions\/project-nomad/i`. Credit links (`github.com/Crosstalk-Solutions/...`) are allowed.
  - **Defaults rule:**
    - Every `NOMAD_GITHUB_REPO:-…}` and `NOMAD_IMAGE_PREFIX:-…}` default in any scanned file equals `DEFAULT_GITHUB_REPO` / `DEFAULT_IMAGE_PREFIX`. This covers the installer, compose, `run_updater_fixes.sh`, `migrate-disk-collector.sh`, `switch_to_fork.sh` and any later file.
    - The literal strings `jamesjohnu/project-nomad_usplusaiV2` and `ghcr.io/jamesjohnu` appear in code files only inside `admin/app/utils/distribution.ts` or on a `${…:-…}` default line.
  - **Failure output:** each failure names `file:line` and the offending text.
- [ ] **Step 2: Run.** `cd admin && npm run test:unit` → PASS after Tasks 2-4.
- [ ] **Step 3: Red checks.** Each of the following must FAIL, one at a time, and each is reverted afterwards:
  - an upstream raw URL followed by a `// …project-nomad#12` comment on the same line;
  - `CrosstalkSolutions` in a `.ts` string;
  - an upstream raw URL in `admin/docs/faq.md`;
  - an untracked `install/new.sh` containing `ghcr.io/crosstalk-solutions/project-nomad:latest`;
  - a hard-coded `ghcr.io/jamesjohnu` in a `.ts` file.
- [ ] **Step 4: Commit.**

```bash
git add admin/tests/unit/distribution_guard.spec.ts
git commit -m "test(dist): guard against upstream references and drifting fork defaults"
```

---

### Task 7: Version baseline, first release, docs, end-to-end

**Files:**
- Modify the following files to remove the upstream references listed:
  - `README.md:24-35`, `:38` (compose template link), `:198` (uninstall command);
  - `admin/docs/faq.md:308`;
  - `admin/docs/community-add-ons.md:5` (issues link points to the fork);
  - `admin/docs/about.md:16` (keep the upstream credit and add "This build is maintained at `<fork>`");
  - `install/migrate-disk-collector.md:31`;
  - `FAQ.md` (update the arm/fork note only where it points to upstream raw files).
- Modify: `CONTRIBUTING.md` (new "Publishing from this fork" section) and `admin/docs/release-notes.md`.
- Create: `admin/docs/switching-to-this-fork.md`. Add it to `DocsService.DOC_ORDER` after `updates`.

- [ ] **Step 1: Repo setup (manual, owner).**
  - Create the secret `DEPLOYMENT_AUTHORIZED_USERS` = owner login.
  - Optionally add `CREATOR_PACKS_APP_KEY`. Without it, the Creator Packs UI is hidden on fork images.
  - Push the version baseline: `git tag -a v1.35.2 932d2a5 -m "Baseline: upstream 1.35.2" && git push origin v1.35.2`. semantic-release reads the last release from git tags and the fork has none, so without this baseline it would cut `1.0.0`.
- [ ] **Step 2: First release.**
  1. Merge Phase 0 to `main` and run `release.yml`.
  2. Expected: `gh api repos/jamesjohnu/project-nomad_usplusaiV2/releases/latest --jq .tag_name` returns `v1.36.0`, the next minor after the `feat` commits since the baseline, and root `package.json` is `1.36.0`.
  3. Run `build-sidecar-updater` and `build-disk-collector` with version `1.36.0`, then `build-translate-proxy` with `0.1.2` (matches the seeder), then `build-primary-image` with `1.36.0`, each with `tag_latest=true`.
  4. Set the four GHCR packages to **Public**. Whether this is irreversible is an unverified hypothesis; check the GitHub UI warning before confirming.
  5. Re-run the primary build once. Its visibility step (Task 5) must pass.
- [ ] **Step 3: Verify the registry.**
  - `docker logout ghcr.io && docker pull ghcr.io/jamesjohnu/project-nomad:1.36.0` succeeds. Repeat for the three sidecars.
  - `docker image inspect ghcr.io/jamesjohnu/project-nomad:1.36.0 --format '{{.Config.Env}}'` contains `NOMAD_GITHUB_REPO=jamesjohnu/project-nomad_usplusaiV2`.
- [ ] **Step 4: End-to-end, fresh install (clean x86 VM).**
  1. Run `curl -fsSL https://raw.githubusercontent.com/jamesjohnu/project-nomad_usplusaiV2/refs/heads/main/install/install_nomad.sh -o i.sh && sudo bash i.sh`.
  2. `docker ps --format '{{.Image}}'` shows only `ghcr.io/jamesjohnu/*` for admin, updater and disk-collector.
  3. Settings > Update shows current `1.36.0` with no update available.
  4. Land a `fix:` commit, run `release.yml` (→ `v1.36.1`) and `build-primary-image` with `1.36.1`.
  5. "Check for updates" now offers `1.36.1`. Apply it: `grep image: /opt/project-nomad/compose.yml` shows `…/project-nomad:v1.36.1` under the fork prefix, and Settings shows `1.36.1`.
  6. Enable auto-update with cool-off 0 and confirm it would pick the next same-major fork release (`node ace auto_update --dry-run` if available, else the Settings status line).
- [ ] **Step 5: End-to-end, switch an upstream host.**
  1. On a VM installed with upstream's installer, create a note in Flatnotes and download one ZIM.
  2. Run `sudo bash switch_to_fork.sh` (fetched from the fork's raw URL).
  3. The admin comes up on `ghcr.io/jamesjohnu/project-nomad:v1.36.1`.
  4. The note, the ZIM and the MySQL data (e.g. installed services) are intact.
  5. `--rollback` returns the host to upstream images with the data intact.
- [ ] **Step 6: Docs.** Edit the README, admin docs and CONTRIBUTING as listed under Files:
  - **README:** install, compose-template and uninstall links point to the fork. The override example uses `sudo NOMAD_GITHUB_REPO=… NOMAD_IMAGE_PREFIX=… bash install_nomad.sh` (variables after `sudo`; `env_reset` would strip them otherwise, an unverified hypothesis on target hosts but harmless either way).
  - **`switching-to-this-fork.md`:**
    - what changes: images, the update source, and Creator Packs being hidden without the key;
    - the command, plus backup and rollback;
    - "do not re-run the installer, it erases the database".
  - **CONTRIBUTING:** the secret, making packages public, the baseline tag, and how another fork overrides the identity.
  - **Release notes:** add a line.
- [ ] **Step 7: Run the guard.** `cd admin && npm run test:unit` → PASS (the markdown rule now holds).
- [ ] **Step 8: Commit.**

```bash
git add README.md FAQ.md CONTRIBUTING.md admin/docs install/migrate-disk-collector.md admin/app/services/docs_service.ts
git commit -m "docs(dist): install, switch to and publish from this fork"
```

---

## Review disposition

Source: `docs/superpowers/reviews/2026-12-06-0-fork-distribution-review.md`. I re-checked each cited file and line before deciding.

- **F1, accepted.**
  - Evidence confirmed: `system_service.ts:715,722`, `auto_update_service.ts:257`, `.releaserc.json` (`@semantic-release/npm` + git), and zero fork tags (`git tag` is empty locally).
  - Fix: the baseline tag `v1.35.2` on `932d2a5` (Task 7 Step 1), the first release `v1.36.0`, images built with that version, and an end-to-end check that offers `1.36.1`. The releases URL was already routed through `releasesApiUrl` (Task 2).
- **F2, accepted.** Confirmed at `install_nomad.sh:445-455`. Added the data-safe `switch_to_fork.sh` (Task 4) with backup, rollback, a test that secrets and MySQL lines are unchanged, and an end-to-end switch (Task 7 Step 5). The updater keeps the registry prefix, tested in Task 3.
- **F3, accepted.** Confirmed: `build-admin-on-pr.yml` only runs `npm ci` and the build. Added a PR `tests` job running unit and installer tests (Task 5), with a red-PR check.
- **F4, accepted.** Added `rawFileUrlAtTag`, `releaseTagForVersion` and the bash `raw_url_for_tag`, so Phase 3 can pin downloads to `refs/tags/v<version>`.
- **F5, accepted.** Confirmed: the sync update at `service_seeder.ts:644-650` never writes `container_image`. Added the tested `catalogImageForSync`: rows that are not installed move to the fork image, and installed rows keep their image.
- **F6, accepted.** Confirmed: the admin `environment:` (`management_compose.yaml:45-71`) has no `NOMAD_*` values. Added `*_OVERRIDE` env lines, fed from `.env`, with override > baked > default precedence. Tested in Task 1.
- **F7, accepted.** Confirmed: the preflight test is red today. Phase 0 fixes the sentinel. The new tests do not copy the sentinel, and Step 4 runs every installer test.
- **F8, accepted, converted to tests.** The guard now:
  - strips allowed substrings instead of whole lines;
  - matches `/crosstalk-?solutions/i`;
  - scans `.md` and `.py`, with a narrower markdown rule;
  - includes untracked files;
  - no longer allowlists the updater's sed.

  Task 6 Step 3 adds five red checks. The Dockerfile `CrosstalkSolutions` labels are re-pointed in Task 2.
- **F9, accepted.** All six cited doc locations are now in Task 7's file list.
- **F10, accepted.** Removed the impossible grep step; the guard test is the check.
- **F11, accepted, converted to tests.** `rewrite_admin_tag` requires exactly one match and keeps quotes. Digest-pinned and missing admin lines fail loudly.
- **F12, accepted.** Documented in Global Constraints and in the switch doc. The optional secret is listed in Task 7 Step 1.
- **F13, accepted.** The bot identity now comes from repo vars with a `github-actions[bot]` fallback. Branch protection stays an unverified hypothesis, with a check step in Task 5 Step 4.
- **F14, accepted.** `.env` keys are now set, replaced or removed on every run. Tested in Task 3.
- **F15, accepted as documentation.** The docs use `sudo VAR=… bash` (correct whatever the sudoers policy is). Whether `env_reset` strips the variables remains an unverified hypothesis.
- **F16, accepted.** The defaults rule now covers every `${NOMAD_*:-…}` in the repo and forbids hard-coded fork literals outside `distribution.ts`.
- **F17, accepted.** Every build job now runs an anonymous `docker manifest inspect` after pushing. Whether making a package public is irreversible stays an unverified hypothesis, flagged in Task 7.
