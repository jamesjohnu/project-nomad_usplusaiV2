# Fork distribution (self-publishing fork) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make this fork publish, install, check for updates and update from its own GitHub repo and GHCR namespace, so a host installed with the fork's installer runs the fork's images, and keeps running them after updates.

**Architecture:** There is one distribution identity: a GitHub repo (`owner/name`), a git ref for raw files, and an image prefix (`ghcr.io/<owner>`). Each layer reads it from one place and falls back to the same default:
- **CI:** derives it from `github.repository` / `github.repository_owner` and bakes it into the admin image as `NOMAD_GITHUB_REPO` / `NOMAD_IMAGE_PREFIX` (ENV).
- **Admin:** resolves it through one pure module, `admin/app/utils/distribution.ts`.
- **Installer:** derives every URL from `NOMAD_GITHUB_REPO` + `NOMAD_REF`.
- **Compose:** uses `${NOMAD_IMAGE_PREFIX:-<default>}`.
- **Updater:** rewrites the admin tag by image basename, not namespace.

A unit test fails if `crosstalk-solutions` appears outside an allowlist, or if the defaults drift between layers.

**Tech Stack:** AdonisJS 6 / TypeScript, `node:test`, bash, Docker Compose v2 variable interpolation, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (not a numbered phase). This plan is a prerequisite that the adversarial review found missing (`docs/superpowers/reviews/2026-12-06-2-3-arm64-hotspot-review.md` B1, X1). Phases 2 and 3 depend on it.

## Global Constraints

- Default identity: repo `jamesjohnu/project-nomad_usplusaiV2`, ref `main`, image prefix `ghcr.io/jamesjohnu` (GHCR names must be lower-case). Image basenames stay `project-nomad`, `project-nomad-sidecar-updater`, `project-nomad-disk-collector` and `project-nomad-translate`.
- Every value can be overridden: env vars at install time (`NOMAD_GITHUB_REPO`, `NOMAD_REF`, `NOMAD_IMAGE_PREFIX`), and build args at image build time.
- Not re-pointed, because they are upstream-hosted data or services the fork consumes as-is (allowlist):
  - `Crosstalk-Solutions/project-nomad-maps` (PMTiles hosting);
  - `ghcr.io/crosstalk-solutions/nomad-sysbench@sha256:…` (the leaderboard allowlists this digest server-side);
  - the Creator Packs creator id and license link;
  - credits and history in `*.md`.
- Existing upstream installs must keep updating: the updater's new tag rewrite must still match `image: ghcr.io/crosstalk-solutions/project-nomad:<tag>`.
- Pure logic in `admin/app/utils/`, tests in `admin/tests/unit/*.spec.ts` (`npm run test:unit`).

## Review Focus

1. **Upgraded host whose compose file still has the literal upstream image:** the updater must still rewrite its tag. Pinned in Task 3 (sed test, literal form).
2. **Compose file with the `${NOMAD_IMAGE_PREFIX:-…}` form plus a tag:** the rewrite must keep the variable expression and change only the tag. Pinned in Task 3.
3. **Image prefix given in mixed case** (e.g. `ghcr.io/JamesJohnU`): must be lower-cased everywhere, or GHCR rejects the push and the pull. Pinned in Task 1 and Task 4 (CI shell lower-cases).
4. **Malformed override** (`NOMAD_GITHUB_REPO=foo`, empty, or containing `/../`): must fall back to the default with a logged warning, never build a broken URL. Pinned in Task 1.
5. **A new hard-coded upstream URL** added by a later phase: must fail CI. Pinned in Task 5.

---

### Task 1: Distribution identity module

**Files:**
- Create: `admin/app/utils/distribution.ts`, `admin/constants/distribution.ts`
- Test: `admin/tests/unit/distribution.spec.ts`

**Interfaces:**
- Produces:
  - `export const DEFAULT_GITHUB_REPO = 'jamesjohnu/project-nomad_usplusaiV2'`, `DEFAULT_REF = 'main'`, `DEFAULT_IMAGE_PREFIX = 'ghcr.io/jamesjohnu'` (in `utils/distribution.ts`)
  - `export type Distribution = { githubRepo: string; ref: string; imagePrefix: string }`
  - `export function buildDistribution(env: Record<string, string | undefined>): Distribution`. It validates `NOMAD_GITHUB_REPO` against `/^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+$/` (rejecting any `..` segment), `NOMAD_REF` against `/^[A-Za-z0-9_.\/-]+$/` (rejecting `..`), and `NOMAD_IMAGE_PREFIX` against `/^[a-z0-9.-]+(:\d+)?(\/[a-z0-9._-]+)+$/` after lower-casing. Each invalid or blank value falls back to its default on its own.
  - `export function rawFileUrl(d: Distribution, path: string): string` → `https://raw.githubusercontent.com/${repo}/refs/heads/${ref}/${path without leading /}`
  - `export function releasesApiUrl(d: Distribution, latestOnly: boolean): string` → `https://api.github.com/repos/${repo}/releases` (plus `/latest` when `latestOnly`)
  - `export function repoWebUrl(d: Distribution, suffix = ''): string` → `https://github.com/${repo}${suffix}`
  - `export function imageRef(d: Distribution, basename: string, tag?: string): string`
  - `admin/constants/distribution.ts`: `export const DISTRIBUTION = buildDistribution(process.env)`

- [ ] **Step 1: Write the failing tests**

```ts
import * as assert from 'node:assert/strict'
import { test } from 'node:test'
import { buildDistribution, rawFileUrl, releasesApiUrl, imageRef, repoWebUrl, DEFAULT_GITHUB_REPO, DEFAULT_IMAGE_PREFIX } from '../../app/utils/distribution.js'

test('defaults when env is empty', () => {
  assert.deepEqual(buildDistribution({}), { githubRepo: DEFAULT_GITHUB_REPO, ref: 'main', imagePrefix: DEFAULT_IMAGE_PREFIX })
})
test('valid overrides are used; prefix is lower-cased', () => {
  const d = buildDistribution({ NOMAD_GITHUB_REPO: 'acme/nomad', NOMAD_REF: 'release/2', NOMAD_IMAGE_PREFIX: 'ghcr.io/AcMe' })
  assert.deepEqual(d, { githubRepo: 'acme/nomad', ref: 'release/2', imagePrefix: 'ghcr.io/acme' })
})
test('each malformed value falls back independently', () => {
  const d = buildDistribution({ NOMAD_GITHUB_REPO: 'foo', NOMAD_REF: '../x', NOMAD_IMAGE_PREFIX: 'not a registry' })
  assert.deepEqual(d, buildDistribution({}))
  assert.equal(buildDistribution({ NOMAD_GITHUB_REPO: 'a/../b' }).githubRepo, DEFAULT_GITHUB_REPO)
  assert.equal(buildDistribution({ NOMAD_GITHUB_REPO: '  ' }).githubRepo, DEFAULT_GITHUB_REPO)
})
test('URL builders', () => {
  const d = buildDistribution({ NOMAD_GITHUB_REPO: 'acme/nomad', NOMAD_IMAGE_PREFIX: 'ghcr.io/acme' })
  assert.equal(rawFileUrl(d, '/install/management_compose.yaml'), 'https://raw.githubusercontent.com/acme/nomad/refs/heads/main/install/management_compose.yaml')
  assert.equal(releasesApiUrl(d, true), 'https://api.github.com/repos/acme/nomad/releases/latest')
  assert.equal(releasesApiUrl(d, false), 'https://api.github.com/repos/acme/nomad/releases')
  assert.equal(repoWebUrl(d, '/issues'), 'https://github.com/acme/nomad/issues')
  assert.equal(imageRef(d, 'project-nomad', '1.2.3'), 'ghcr.io/acme/project-nomad:1.2.3')
  assert.equal(imageRef(d, 'project-nomad'), 'ghcr.io/acme/project-nomad')
})
```

- [ ] **Step 2: Run to verify it fails.** `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/distribution.spec.ts` → FAIL (module not found).
- [ ] **Step 3: Implement** both files. Log a warning through `console.warn` for each fallback; the util must not import the Adonis logger.
- [ ] **Step 4: Run to verify it passes.** Same command → PASS.
- [ ] **Step 5: Commit**

```bash
git add admin/app/utils/distribution.ts admin/constants/distribution.ts admin/tests/unit/distribution.spec.ts
git commit -m "feat(dist): add single distribution identity for repo, raw files and images"
```

---

### Task 2: Admin app and image use the identity

**Files (each upstream literal → `DISTRIBUTION`):**
- Modify: `admin/app/services/auto_update_service.ts:21-22`. Use `imageRef(DISTRIBUTION,'project-nomad')`, and `releasesApiUrl` for the release feed.
- Modify: `admin/app/services/system_service.ts:716,723`. Use `releasesApiUrl(…, false/true)`.
- Modify: `admin/app/services/collection_manifest_service.ts:33-36`. Use `rawFileUrl(DISTRIBUTION,'collections/<file>.json')`. `maps.json` moves from the `github.com/.../raw/...` form to the same raw form.
- Modify: `admin/app/services/zim_service.ts:51` and `admin/app/services/docker_service.ts:1057` (`rawFileUrl(..., 'install/wikipedia_en_100_mini_2026-01.zim')`).
- Modify: `admin/database/seeders/service_seeder.ts:553`. Change it to `imageRef(DISTRIBUTION,'project-nomad-translate','0.1.2')`. The seeder sync then moves existing non-modified rows to the fork namespace.
- Modify: `admin/config/inertia.ts`. Add shared prop `distribution: { githubRepo: DISTRIBUTION.githubRepo }`.
- Modify: `admin/inertia/pages/settings/support.tsx:71,82` and `admin/inertia/components/DebugInfoModal.tsx:93`. Build the repo and issues links from the shared prop.
- Modify: `Dockerfile` production stage. Add `ARG NOMAD_GITHUB_REPO` and `ARG NOMAD_IMAGE_PREFIX`, then `ENV NOMAD_GITHUB_REPO=$NOMAD_GITHUB_REPO NOMAD_IMAGE_PREFIX=$NOMAD_IMAGE_PREFIX`. An empty value makes `buildDistribution` use the defaults. Set `org.opencontainers.image.source` and `.documentation` to `https://github.com/${NOMAD_GITHUB_REPO}` (GHCR links the package to the repo through `source`). Keep the vendor label.

**Interfaces:** Consumes Task 1 (`DISTRIBUTION`, builders). Produces shared prop `distribution.githubRepo: string`.

- [ ] **Step 1: Make the edits.**
- [ ] **Step 2: Verify.** `cd admin && npm run typecheck && npm run test:unit && grep -rnI -i "crosstalk-solutions/project-nomad[^-]" app config database inertia` → typecheck clean, tests pass, and grep prints nothing.
- [ ] **Step 3: Manual check.** On a dev instance with `NOMAD_GITHUB_REPO=acme/nomad`, Settings > Update → "Check for updates" logs a request to `api.github.com/repos/acme/nomad/releases/latest`, and Support links point to `github.com/acme/nomad`.
- [ ] **Step 4: Commit.**

```bash
git add admin/app/services admin/database/seeders/service_seeder.ts admin/config/inertia.ts admin/inertia Dockerfile
git commit -m "feat(dist): point update checks, manifests, links and images at the fork"
```

---

### Task 3: Installer, compose and updater use the identity

**Files:**
- Modify: `install/install_nomad.sh:31-36`
- Modify: `install/management_compose.yaml:21,128,140`
- Modify: `install/sidecar-updater/update-watcher.sh:46`
- Modify: `install/run_updater_fixes.sh:48-49`, `install/migrate-disk-collector.sh:164`
- Create: `install/tests/distribution_test.sh`

**Interfaces (bash):**
- In `install_nomad.sh`, replace the four upstream URL constants with:

```bash
NOMAD_GITHUB_REPO="${NOMAD_GITHUB_REPO:-jamesjohnu/project-nomad_usplusaiV2}"
NOMAD_REF="${NOMAD_REF:-main}"
NOMAD_RAW_BASE_URL="${NOMAD_RAW_BASE_URL:-https://raw.githubusercontent.com/${NOMAD_GITHUB_REPO}/refs/heads/${NOMAD_REF}}"
NOMAD_IMAGE_PREFIX="${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}"
MANAGEMENT_COMPOSE_FILE_URL="${NOMAD_RAW_BASE_URL}/install/management_compose.yaml"
```

  The start, stop and update script URLs use the same base. Phase 3 reuses `NOMAD_RAW_BASE_URL` for its hostctl files and must not define it again.
- `write_compose_env_file` (call it after `create_nomad_directory`): when `NOMAD_IMAGE_PREFIX` differs from the default, write `NOMAD_IMAGE_PREFIX=<lower-cased value>` to `${NOMAD_DIR}/.env`. Compose reads `.env` from the compose file's directory. Leave an existing `.env` key alone.
- Compose: `image: ${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}/project-nomad:latest`, and the same form for the updater and disk-collector.
- `update-watcher.sh`: `sed -i -E "s#^([[:space:]]*image:[[:space:]]*[^[:space:]]*/project-nomad):[^[:space:]]+#\1:${target_tag}#"`. This matches the basename `project-nomad` only, not `project-nomad-sidecar-updater`, and works for both the literal and the variable form. Wrap the sed in a function, `rewrite_admin_tag <file> <tag>`, so it can be tested. Guard the script's main loop with `[ "${BASH_SOURCE:-$0}" = "$0" ]` so tests can source it.
- `run_updater_fixes.sh` and `migrate-disk-collector.sh` use the same `NOMAD_GITHUB_REPO`/`NOMAD_RAW_BASE_URL`/`NOMAD_IMAGE_PREFIX` defaults.

- [ ] **Step 1: Write the failing test** `install/tests/distribution_test.sh`. It uses the same harness as `install_nomad_preflight_test.sh` and asserts:
  - After sourcing the installer with no env, `MANAGEMENT_COMPOSE_FILE_URL` is `https://raw.githubusercontent.com/jamesjohnu/project-nomad_usplusaiV2/refs/heads/main/install/management_compose.yaml`.
  - With `NOMAD_GITHUB_REPO=acme/nomad NOMAD_REF=dev`, it is `…/acme/nomad/refs/heads/dev/…`.
  - `rewrite_admin_tag` on a file containing `    image: ghcr.io/crosstalk-solutions/project-nomad:latest` gives `…/project-nomad:1.36.0`.
  - On `    image: ${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}/project-nomad:latest` it gives `${NOMAD_IMAGE_PREFIX:-ghcr.io/jamesjohnu}/project-nomad:1.36.0`.
  - The lines `image: …/project-nomad-sidecar-updater:latest` and `…-disk-collector:latest` are unchanged.
  - `write_compose_env_file` with `NOMAD_IMAGE_PREFIX=ghcr.io/AcMe` writes `NOMAD_IMAGE_PREFIX=ghcr.io/acme`. With the default, it writes no file.
  - `docker compose -f install/management_compose.yaml config --images` (skipped when `docker` is absent) prints `ghcr.io/jamesjohnu/project-nomad:latest`.
- [ ] **Step 2: Run to verify it fails.** `bash install/tests/distribution_test.sh` → `not ok` lines.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run.** `bash install/tests/distribution_test.sh && shellcheck install/install_nomad.sh install/sidecar-updater/update-watcher.sh` → all `ok`, with no new shellcheck findings.
- [ ] **Step 5: Commit.**

```bash
git add install/install_nomad.sh install/management_compose.yaml install/sidecar-updater/update-watcher.sh install/run_updater_fixes.sh install/migrate-disk-collector.sh install/tests/distribution_test.sh
git commit -m "feat(dist): installer, compose and updater follow the fork's repo and registry"
```

---

### Task 4: CI publishes to the fork's namespace

**Files:**
- Modify: `.github/workflows/build-primary-image.yml`, `build-disk-collector.yml`, `build-sidecar-updater.yml`, `build-translate-proxy.yml`, `release.yml`
- Modify: `.github/ISSUE_TEMPLATE/config.yml` (links point to the fork)

Decisions:
- Each build job starts with a step `id: dist` that runs `echo "prefix=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}" >> "$GITHUB_OUTPUT"`. Every tag uses `${{ steps.dist.outputs.prefix }}/<basename>:…`. The primary image also gets `build-args` `NOMAD_GITHUB_REPO=${{ github.repository }}` and `NOMAD_IMAGE_PREFIX=${{ steps.dist.outputs.prefix }}`.
- `check_authorization` stays. The fork owner must create the repo secret `DEPLOYMENT_AUTHORIZED_USERS` (containing their login); without it every publish job is skipped. Document this in Task 6.
- `release.yml`: replace `secrets.COSMISTACKBOT_ACCESS_TOKEN` with `secrets.COSMISTACKBOT_ACCESS_TOKEN || secrets.GITHUB_TOKEN` in all three uses. Add `permissions: contents: write, issues: write, pull-requests: write` to the `release` job so `GITHUB_TOKEN` can tag, create releases and push the notes commit.
- Platforms are not changed here. Phase 2 adds arm64.

- [ ] **Step 1: Edit the workflows.**
- [ ] **Step 2: Lint.** `actionlint .github/workflows/*.yml` → no errors.
- [ ] **Step 3: Commit.**

```bash
git add .github/workflows .github/ISSUE_TEMPLATE/config.yml
git commit -m "ci: publish images to the fork owner's GHCR namespace"
```

---

### Task 5: Guard test against upstream references

**Files:**
- Create: `admin/tests/unit/distribution_guard.spec.ts`

**Interfaces:** Consumes the defaults from Task 1.

- [ ] **Step 1: Write the test.** It runs `git ls-files` from the repo root, using `execFileSync('git', ['ls-files'], { cwd: <repo root> })`. It scans files matching `\.(ts|tsx|js|sh|ya?ml|json)$|(^|/)Dockerfile$`, skipping `package-lock.json` and `docs/superpowers/**`, for `/crosstalk-solutions/i`. Each matching line must hit an entry in an `ALLOWLIST: Array<{ file: string; pattern: RegExp; why: string }>`:
  - `collections/maps.json` and `admin/app/services/{map_service,kiwix_catalog_service}.ts` and `admin/inertia/pages/settings/maps.tsx`: `/project-nomad-maps/` ("upstream-hosted PMTiles").
  - `admin/app/services/benchmark_service.ts`: `/nomad-sysbench/` ("digest allowlisted by the leaderboard").
  - `collections/creator-packs.json`: `/"(resource_)?id": "crosstalk-solutions"/` ("creator id").
  - `admin/inertia/components/CreatorPacksSection.tsx`: `/creator-pack-license\.md/` ("upstream content licence").
  - Any `.ts` file: `/Crosstalk-Solutions\/project-nomad#\d+/` ("issue reference in a comment").
  - `install/sidecar-updater/update-watcher.sh` and `install/tests/distribution_test.sh`: `/ghcr\.io\/crosstalk-solutions\/project-nomad:/` ("back-compat fixture/comment").
  - `Dockerfile`: `/vendor=/` ("vendor credit").

  A second test asserts that the defaults agree across layers. The installer's `NOMAD_GITHUB_REPO` default (regex `/NOMAD_GITHUB_REPO:-([^}]+)\}/`) must equal `DEFAULT_GITHUB_REPO`. The installer's and compose's `NOMAD_IMAGE_PREFIX:-…` defaults must equal `DEFAULT_IMAGE_PREFIX`.
- [ ] **Step 2: Run.** `cd admin && npm run test:unit` → PASS. As a red check, temporarily add `'https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/x'` to any `.ts` file and confirm the test FAILS naming that file and line, then revert.
- [ ] **Step 3: Commit.**

```bash
git add admin/tests/unit/distribution_guard.spec.ts
git commit -m "test(dist): fail on new hard-coded upstream image or raw URLs"
```

---

### Task 6: Bootstrap publish, docs, end-to-end install

**Files:**
- Modify: `README.md:24-35` (install command uses the fork's raw URL), `CONTRIBUTING.md` (add a "Publishing from this fork" section), `admin/docs/release-notes.md`

- [ ] **Step 1: Repo setup (manual, owner).** Create secret `DEPLOYMENT_AUTHORIZED_USERS` = owner login. Run `build-sidecar-updater`, `build-disk-collector` and `build-translate-proxy` (version `0.1.2` for translate, which matches the seeder), then `build-primary-image`, each with `tag_latest=true`. In GitHub > Packages, set all four packages to **Public** so a Pi can pull them anonymously.
- [ ] **Step 2: Verify the registry.** `docker pull ghcr.io/jamesjohnu/project-nomad:latest` succeeds without logging in (same for the three sidecars). `docker image inspect … --format '{{.Config.Env}}'` shows `NOMAD_GITHUB_REPO=jamesjohnu/project-nomad_usplusaiV2`.
- [ ] **Step 3: End-to-end on a clean x86 VM.**
  1. Run `curl -fsSL https://raw.githubusercontent.com/jamesjohnu/project-nomad_usplusaiV2/refs/heads/main/install/install_nomad.sh -o i.sh && sudo bash i.sh`.
  2. `docker ps --format '{{.Image}}'` lists only `ghcr.io/jamesjohnu/*` images for admin, updater and disk-collector.
  3. Publish a newer test tag, then run Settings > Update. Afterwards `grep image: /opt/project-nomad/compose.yml` shows the new tag under the fork prefix and the admin restarts on it.
- [ ] **Step 4: Docs.**
  - README install command → the fork URL.
  - CONTRIBUTING: the required secret, making packages public, and how to override `NOMAD_GITHUB_REPO`/`NOMAD_IMAGE_PREFIX` for another fork.
  - Add a release-notes line.
- [ ] **Step 5: Commit.**

```bash
git add README.md CONTRIBUTING.md admin/docs/release-notes.md
git commit -m "docs(dist): install and publish from this fork"
```
