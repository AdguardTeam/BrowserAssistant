# Deployment — AdGuard Browser Assistant

AdGuard Browser Assistant is deployed via GitHub Actions. There is no
server infrastructure — deployment means publishing build artifacts
(signed CRX/XPI/ZIP files) to static file servers, submitting to browser
stores, creating the private GitHub Release of record, and preparing a
GitHub Release draft on the public `AdguardTeam/BrowserAssistant` mirror for
manual publication.

> **Channel model:** Tags containing `-beta` (e.g. `v1.2.0-beta.1`) go
> through the **beta** pipeline. Tags without a pre-release suffix
> (e.g. `v1.2.0`) go through the **release** pipeline. This matches the
> former Bamboo beta vs release plans.

## Table of Contents

- [Deployment Targets](#deployment-targets)
- [CI/CD Infrastructure](#cicd-infrastructure)
  - [CI Workflow](#ci-workflow)
  - [Release Preparation](#release-preparation)
  - [Publish Workflow](#publish-workflow)
  - [Mirror](#mirror)
  - [Merged Branch Cleanup](#merged-branch-cleanup)
- [Pipeline Flow](#pipeline-flow)
- [Docker Image](#docker-image)
- [Build Artifacts](#build-artifacts)
- [Version Tagging](#version-tagging)
- [Secrets](#secrets)
- [Follow-ups](#follow-ups)
- [Additional Resources](#additional-resources)

## Deployment Targets

| Target | What is deployed | Channels |
| --- | --- | --- |
| **static.adtidy.org** (Chrome) | `chrome.crx`, `chrome.zip`, `update.xml` | beta only |
| **static.adtidy.org** (Firefox) | `firefox.xpi`, `firefox.zip`, `update.json` | beta only |
| **Chrome Web Store** | `chrome.zip` | beta, release |
| **Firefox AMO** (listed) | `firefox.zip` + `source.zip` | release only |
| **Edge Add-ons** | `edge.zip` | release only |
| **GitHub Release (this repository)** | Channel build assets, published automatically after the shipping jobs | beta, release |
| **GitHub Release draft** (`AdguardTeam/BrowserAssistant`) | Channel build assets (published manually) | beta, release |
| **Opera add-ons** | Manual upload (no store API) | release |

Static uploads use the internal **deployer** service
(`vars.DEPLOYER_BASE_URL`). Modules:

- `browser-assistant-webext-chrome-beta`
- `browser-assistant-webext-firefox-beta`

Store listing IDs (public; same as Bamboo):

- Chrome Web Store beta: `hhaeiccdiaojoofohjiennalnphobkaf`
- Chrome Web Store release: `fbohpolgemkbfphodcfgnpjcmedcjhpn`
- Edge Add-ons product: `20976acd-ba42-4cbe-a4f2-250ca870c696`
- Firefox AMO id: `browserassistant@adguard.com`

## CI/CD Infrastructure

All CI/CD is managed via **GitHub Actions**. Workflow definitions live in
`.github/workflows/`. Jobs run on the `team-extensions` self-hosted
runner group.

### CI Workflow

**File:** `.github/workflows/ci.yml`

Runs on pull requests and pushes to `master`. Stamps a `-dev` version
via `ext-shared-actions/set-dev-version`, then builds, lints, and tests
via Docker `test-output`:

```text
DOCKER_BUILDKIT=1 docker build --target test-output --output ./output .
```

Uploads unsigned dev archives (`chrome.zip`, `firefox.zip`, `edge.zip`)
as workflow artifacts.

### Release Preparation

**File:** `.github/workflows/prepare-release.yml`

Triggered manually via `workflow_dispatch` with a `tag` input
(`v1.2.0` or `v1.2.0-beta.1`). Calls
`create-release-pr.yml` to open a release PR that finalizes
`CHANGELOG.md`. The Actions run list shows the requested tag with the
workflow name, for example `Prepare release v1.2.0-beta.1`.

When the release PR is merged to `master`, `publish-release.yml` takes
over.

### Publish Workflow

**File:** `.github/workflows/publish-release.yml`

Triggered when a `release-bump/*` PR from the release bot is merged, or
manually via `workflow_dispatch`.

1. **Tag** — `tag-from-changelog.yml` reads the version from
   `CHANGELOG.md` and creates `v<version>` / `v<version>-beta.N`.
2. **Build** — Injects the version into `package.json`, fetches the
   channel CRX certificate from Vault, builds
   `build-{beta|release}-output`, and ends with the release contents
   preview (see [Release contents preview](#release-contents-preview)).
3. **Beta static Chrome** — `deploy-to-static.yml` →
   `browser-assistant-webext-chrome-beta`.
4. **Chrome Web Store** — `deploy-to-chrome-web-store.yml` (beta or
   release item id).
5. **Release AMO** — `deploy-to-firefox-addons.yml` (listed) with
   `firefox.zip` + `source.zip` + approval notes.
6. **Release Edge** — `deploy-to-edge-addons.yml`.
7. **GitHub Release draft** — `create-gh-release.yml` on
   `AdguardTeam/BrowserAssistant` (Octopass), published manually after
   review.
8. **Private GitHub Release** — `create-gh-release.yml` in this
   repository, the release of record. It runs after the store/static jobs
   succeeded, independently of the approval-gated public draft; it is
   published (not a draft), so the team always has the released version
   attached to the source commit. Forward-only: earlier versions are not
   backfilled.
9. **Beta Firefox (isolated)** — Docker `build-beta-firefox-output`
   signs via `go-webext`, then static deploy
   `browser-assistant-webext-firefox-beta`, then attaches assets to the
   GitHub Release draft and to the private release.
10. **Slack** — `#adguard-extension-vcs`.
11. **Manual publication** — review the notes and assets in the
    `AdguardTeam/BrowserAssistant` GitHub Release draft and publish it
    manually. The public draft stays unpublished until this step; the private
    release of record (step 8) is already published. Attaching the signed
    Firefox beta assets preserves the draft state.

#### Release contents preview

The `build` job ends with the shared
`AdGuardSoftwareLimited/ext-shared-actions` action at
`.github/actions/show-release-contents@master` (maintained there; the
workflow tracks `master` by project convention), fed by a `Resolve
release preview` step. It prints the
`Release contents` / `Release notes` / `Changelog` annotations and the
`Release contents` job summary before the deploy jobs that ship these
files run. The approvals sit on the deploy environments: `beta-static`
(the Chrome half; the beta Firefox half comes from `build-firefox-beta`),
`chrome-webstore-beta` / `chrome-webstore-release`, `firefox-amo-release`,
`edge-addons-release`, and `github-release` for the public draft.
`gh-release` (the private release of record) has no environment.

Inputs:

- `version` — the numeric manifest version read from
  `artifacts/files/update.xml`. The tag hides the store version on beta:
  `1.4.27-beta.1` becomes `1.4.27.1`, with the beta number as a fourth
  component (see [Version Tagging](#version-tagging)). A missing or
  unparsable manifest fails the preview: falling back to the tag version
  would show a version no store receives.
- `tag`, `notes` — outputs of the `tag` job. The changelog link uses the
  tag: it exists before the build starts, because the build needs it.
- `files` — a hand-maintained list of the files the channel publishes, one
  selector per file. The action warns for a selector that does not exist,
  so a missing artifact is reported before the approval; a directory scan
  would hide it. A one-way check fails the preview when `artifacts/files`
  holds a file that no selector lists. Beta lists the three Chrome files.
  Release lists all seven, including `approval-notes.txt`, which is
  attached to the private release of record and to the public draft and is
  sent to AMO as the approval notes, so it is a real release asset. The
  beta Firefox files come from the parallel `build-firefox-beta` job,
  cannot be selected from the build workspace, and are named in the
  `Coverage` summary row instead.
- `extra-summary-rows` — the channel, the approval gates, the ungated
  jobs, and the coverage text. The action renders these rows raw, so they
  stay trusted configuration.

The preview is fail-closed for every deploy that depends on `build`: if it
cannot produce the summary, those jobs are skipped and no approval is
requested for them. The parallel beta Firefox path (`build-firefox-beta` →
`deploy-static-firefox`) does not depend on this job and still requests
its `beta-static` approval.

### Failure recovery

- Prefer **Re-run failed jobs**, not **Re-run all jobs**. Re-running
  everything force-retags and re-uploads store packages (CWS/AMO/Edge
  reject duplicate versions).
- AMO listed/sign can stay pending after a job timeout. Re-run the
  Firefox job later; a duplicate-version rejection usually means the
  first submission is still in review.
- If the release-contents preview fails (`Resolve release preview` or the
  shared `Show release contents` action), every deploy that needs `build`
  is skipped and no approval is requested for it. The parallel beta
  Firefox path still deploys and asks for its `beta-static` approval. Fix
  the reported error and start a new run at the fixed ref: a re-run reuses
  the original commit and workflow file, so it only helps with transient
  failures or a fix in the shared action. The tag already exists, and no
  store received the build files.
- Publish runs are serialized (`cancel-in-progress: false`). A hung
  Firefox sign holds the next publish until it finishes or times out
  (job cap 180 minutes).
- The green “published” Slack message waits for Firefox beta static +
  GitHub Release assets on beta tags; release-channel Firefox jobs are
  skipped.

### Mirror

**File:** `.github/workflows/mirror.yml`

On every push to `master` and on `v*` tags, mirrors to the public
`AdguardTeam/BrowserAssistant` repository.

### Merged Branch Cleanup

**File:** `.github/workflows/cleanup-merged-branch.yml`

Triggered when a pull request is closed. Calls the reusable
`delete-merged-branch.yml` workflow from
`AdGuardSoftwareLimited/ext-shared-actions`. A merged pull request's head
branch is deleted unless it matches the keep-list (`release*`, `hotfix*`,
`master`); a closed-unmerged pull request keeps its branch. The
`delete_branch_on_merge` repository setting stays disabled, because it is
all-or-nothing and cannot preserve release branches.

## Pipeline Flow

```text
PR opened / push to master
  └─► ci.yml — set-dev-version + test-output

Manual: prepare-release.yml (tag input)
  └─► release PR (CHANGELOG.md)

Release PR merged to master
  └─► publish-release.yml
        ├─ tag-from-changelog.yml
        ├─ build (Chrome [+ Edge/Firefox zip on release])
        │    └─ release contents preview (before the approvals for these files)
        ├─ beta: deploy-static chrome
        ├─ Chrome Web Store
        ├─ release: AMO listed + Edge Add-ons
        ├─ create-gh-release.yml (public draft, approval-gated)
        ├─ gh-release (private release of record, runs after stores/static)
        └─ beta only (parallel, may be slow):
              build-firefox-beta → static firefox → GH release assets
```

## Docker Image

Build and test jobs use the image in the Dockerfile `FROM … AS base`
line. AMO approval notes parse that same line so the reviewer pin cannot
drift.

The pnpm store is a BuildKit cache
(`--mount=type=cache,target=/pnpm-store`). Signing secrets are BuildKit
`--secret` mounts so they never appear in image layers.

CI helper scripts live under `scripts/ci/` (source archive, AMO approval
notes, gitignore excludes for Docker).

## Build Artifacts

Exact file lists live in the Dockerfile `*-output` stages, the
`publish-release.yml` upload steps, and the `Resolve release preview`
selectors. Conceptually:

- **Beta Chrome** — `chrome.crx`, `chrome.zip`, `update.xml`
- **Beta Firefox** — `firefox.xpi`, `firefox.zip`, `update.json`
- **Release** — `chrome.crx`, `chrome.zip`, `edge.zip`, `firefox.zip`,
  `source.zip`, `update.xml`, `approval-notes.txt` (the same seven files
  the preview lists)
- **CI** — unsigned `chrome.zip`, `firefox.zip`, `edge.zip`

## Version Tagging

- **Beta:** `v<version>-beta.N` (e.g. `v1.2.0-beta.1`)
- **Release:** `v<version>` (e.g. `v1.2.0`)
- Version is parsed from `CHANGELOG.md`. Stores reject `-beta.N`, so
  release builds use the numeric core and beta builds map the beta number
  to a fourth numeric component (`1.2.0-beta.1` → `1.2.0.1`) in the
  manifest and update metadata. AMO rejects letters in MV3 manifest
  versions, so the Firefox beta XPI uses the numeric form too; successive
  betas still auto-update.

## Secrets

CI secrets are **organization-level** (HashiCorp Vault). Org variable:
`VAULT_URL`.

### Extension-specific Vault secrets

- Path: `secret/data/ci-secrets/extensions-private-adguard-assistant`
- Role: `extensions-private-adguard-assistant`

| Key | Used by | Purpose |
| --- | --- | --- |
| `UNTRUSTED_certificate-beta` | `publish-release.yml` (beta build) | Chrome CRX signing PEM |
| `UNTRUSTED_certificate-release` | `publish-release.yml` (release build) | Chrome CRX signing PEM |

These replace the former Bamboo `extensions-private` checkout +
`bamboo_extensionsPassphrase` flow. **DevOps must create the Vault role
and keys before the first publish.**

### Shared store Vault secrets

| Role / path | Keys | Used by |
| --- | --- | --- |
| `firefox-amo-deployer` | `client-id`, `client-secret` | Beta Firefox `go-webext` sign; release `deploy-to-firefox-addons` |
| `edge-addons-deployer` | (via reusable workflow) | `deploy-to-edge-addons` |
| Chrome Web Store deployer | (via reusable workflow) | `deploy-to-chrome-web-store` |

The public GitHub Release uses Octopass (`id-token: write`) against
`AdguardTeam/BrowserAssistant`, not `GITHUB_TOKEN` on this private repo. The
private release uses `GITHUB_TOKEN` with `contents: write`; its job also grants
`id-token: write`, which `create-gh-release.yml` declares.

### Former Bamboo secret names (reference)

| Bamboo | Replacement |
| --- | --- |
| `bamboo_extensionsPassphrase` + `extensions-private` repo | Vault CRX PEMs |
| `bamboo_firefoxAmoClientId` / `bamboo_firefoxAmoClientSecret` | `firefox-amo-deployer` |
| Chrome Web Store client id/secret/refresh | shared CWS deployer in Vault |
| `bamboo_edgeClientId` / `bamboo_edgeSecretApiKey` | `edge-addons-deployer` |

## Follow-ups

- Provision Vault path/role
  `extensions-private-adguard-assistant` with
  `UNTRUSTED_certificate-beta` and `UNTRUSTED_certificate-release`.
- Ensure GitHub Environments exist with protection rules:
  `beta-static`, `chrome-webstore-beta`, `chrome-webstore-release`,
  `firefox-amo-release`, `edge-addons-release`, `github-release` (and any
  team terraform gates you use for required approvals).
- Octopass / deployer OIDC grants for the static modules if not already
  present for this repository.
- Confirm public mirror credentials for `AdguardTeam/BrowserAssistant`.
- After the first beta static deploy, confirm existing update URLs still
  resolve (`https://static.adtidy.org/extensions/browserassistant/beta/update.xml`
  and `update.json`). Deployer module names changed; paths must not.
- Disable the old Bamboo plans only after a green GHA CI run and a
  successful beta publish.

## Additional Resources

- [DEVELOPMENT.md](DEVELOPMENT.md) — local development
- [FIREFOX_BETA.md](FIREFOX_BETA.md) — Firefox beta install link
- [AGENTS.md](AGENTS.md) — agent / contributor guidelines
- [README.md](README.md) — product overview
