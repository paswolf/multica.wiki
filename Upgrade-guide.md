# Upgrading this fork to a new upstream release

`local/stable` is the only branch built from. It carries every fork change as
ordinary commits stacked on the newest upstream **release tag**, so a build is
reproducible and a moving `upstream/main` never leaks into a release.

The [paswolf changelog](https://github.com/paswolf/multica/wiki/Changelog) records changes per fork tag.
This fork builds locally. GitHub Actions is disabled at the repository level;
upstream workflow files are kept unchanged.

Keep fork-specific instructions and release notes in this wiki, and environment
examples in [`.env.example.paswolf`](https://github.com/paswolf/multica/blob/local/stable/.env.example.paswolf).
Leave the upstream READMEs and `.env.example` unchanged.

## What lives where

| ref | what it is |
| --- | --- |
| `upstream/main` | upstream branch; `just sync` refreshes it |
| `main` | pristine upstream mirror. Never commit here; `just reset-main` resets it |
| `local/stable` | **the stack**: every fork patch in order on the newest upstream release tag. Fork default branch and the only build source |
| `backup/pre-<release>` | free rollback ref; create one before every upgrade |
| fork tags | `v<upstream-release>-paswolf.<n>` on the stack tip |
| `../multica-patches` | generated `git format-patch` series. Never hand-edit |

The base is the newest tag reachable from `upstream/main`
(`git describe --tags --abbrev=0 upstream/main`), not `main`. When upstream has
unreleased fixes you need, cherry-pick them as a named local commit and note it
in the changelog instead of moving the base.

## Version scheme and updates

Fork tags look like `v0.15.0-paswolf.1` (base release + fork revision). The
suffix avoids colliding with fetched upstream tags. It also keeps the fork
isolated from upstream update feeds:

- The daemon's automatic self-update treats only `vX.Y.Z` as a release
  version, so a `-paswolf.N` build never self-updates.
- The CLI installs and updates from this fork's releases only: the app's
  install command, `scripts/install.sh` and `scripts/install.ps1` fetch the
  scripts from `local/stable` and the binary from the fork's Latest release,
  and `multica update` and server-triggered updates read
  `releaseRepo` in `server/internal/cli/update.go`. Upstream's Homebrew tap is
  never used. Installer changes go live on `just push`; the app's command
  changes with the next web image.
- The CLI updater, both installers, and Desktop's CLI bootstrap require a
  signed `checksums.txt` and verify the versioned archive before extracting it.
  The Unix installer requires OpenSSL.
- `install.sh --with-server` and the PowerShell self-host modes still provision
  upstream's server and images, but new `.env` files disable first-party
  telemetry, PostHog, VCS integration, and the theme store. Existing `.env`
  files are preserved. Use the compose overlay below for fork server images.
- Desktop's update feed points at the fork. Do not distribute Desktop builds
  until their own signed updates have been published and tested. The renderer
  still needs a custom-protocol migration before `webSecurity` can be enabled.
- Releases are created with `make_latest: false` semantics. Publish Docker
  `:latest` and promote the GitHub release explicitly after smoke-testing the
  versioned artifacts.

## Installing the fork CLI

Use the [fork's Latest release](https://github.com/paswolf/multica/releases/latest)
or the commands below, not the upstream README's installer or Homebrew tap.
Omit `--with-server` (or omit `MULTICA_MODE` in a fresh PowerShell session)
to install only the CLI. To deploy **fork** server images, follow
[Docker and Helm consumers](#docker-and-helm-consumers) instead of using the
installers' self-host mode.

macOS / Linux (requires OpenSSL):

```bash
curl -fsSL https://raw.githubusercontent.com/paswolf/multica/local/stable/scripts/install.sh | bash -s -- --with-server
multica setup self-host
```

Windows PowerShell:

```powershell
$env:MULTICA_MODE="with-server"
irm https://raw.githubusercontent.com/paswolf/multica/local/stable/scripts/install.ps1 | iex
multica setup self-host
```

## The justfile

`just` with no arguments lists them. `<tag>` defaults to the newest
`*-paswolf.*` tag.

| recipe | what it does |
| --- | --- |
| `status` | branch, newest upstream release tag, stack size, tags, dirty flag |
| `bootstrap` | adds the `upstream` remote on a fresh clone |
| `sync` | `bootstrap` + fetch upstream with tags |
| `rebase` | rebase the stack onto the newest upstream release tag (refuses a dirty tree) |
| `test` | frontend typecheck/lint/tests + `pnpm test:scripts` |
| `test-full` | `make check` (Go tests, Playwright, needs the dev DB) |
| `audit` | dependency gate: no critical anywhere, no high in runtime deps, `govulncheck` |
| `tag` | create `v<upstream>-paswolf.<n>` on the stack tip |
| `export-series` | regenerate the series into `../multica-patches` |
| `verify` | apply the series to the release tag and assert the tree equals the stack |
| `upgrade` | `sync → rebase → test → tag → export-series → verify` |
| `push` | force-with-lease `main` + `local/stable` and tags to the fork |
| `publish` | commit + push the regenerated series repo |
| `build-cli` / `release-cli` | GoReleaser archives, then sign and upload them |
| `sign-cli <manifest>` | Sign a local checksum manifest and verify the signature against the pinned key |
| `build-images` / `push-images` | Docker images locally / publish only the version tag to `ghcr.io/paswolf` |
| `promote-images` | Point Docker `:latest` at the smoke-tested version tag |
| `package-chart` / `push-chart` | chart with fork version + appVersion, pushed to `oci://ghcr.io/paswolf/charts` |
| `release` | CLI + GitHub release + multi-arch images + chart |

## Applying a new upstream release

### 0. Pre-flight

```bash
cd ~/Projects/multica
git switch local/stable
git status -sb                 # clean tree — `just rebase` refuses otherwise
git branch backup/pre-<new>    # free rollback ref
just verify                    # the series currently matches the stack
```

### 1. Fetch and size up the change

```bash
just sync
just status
git log --oneline "$(git describe --tags --abbrev=0 upstream/main)^".."$(git describe --tags --abbrev=0 upstream/main)"
```

### 2. Rebase

```bash
just rebase
```

Conflicts are the normal mechanism: resolve, `git add`, `git rebase --continue`;
`git rebase --abort` returns to the pre-rebase state. After the rebase, confirm
nothing vanished:

```bash
git log --oneline <new-tag>..local/stable
just status
```

The source survey and the GitHub star card stay off only while the app mounts
them through the `packages/views/onboarding` and `packages/views/star-prompt`
barrels. This must print nothing; a hit means upstream mounts a real component
another way:

```bash
rg -n 'from "([^"]*source-backfill-modal|\./star-prompt|[^"]*/star-prompt/star-prompt)"' packages apps -g '!*.test.*'
```

The workflow files must match upstream. This must print nothing either:

```bash
git diff --stat <new-tag> local/stable -- .github
```

Conflict hotspots:

| File / area | Why it conflicts |
| --- | --- |
| `.github/workflows/` | an early commit disables the triggers and a later one restores upstream's files, so both can conflict or silently drop new upstream lines; the result must equal the release tag |
| `pnpm-lock.yaml` | dependency fixes; never hand-merge — take upstream's file, re-apply the manifest edits, then `pnpm install --lockfile-only` |
| `server/go.mod`, `server/go.sum` | Go dependency bumps; regenerate with `go mod tidy` |
| future telemetry / update patches | code changes on upstream-owned files; keep one concern per commit |
| `packages/views/onboarding/index.ts` | exports a `SourceBackfillModal` stub that renders nothing, so the source survey never opens; keep the stub when upstream edits the barrel. `packages/views/billing/launch-offer-coordination.test.tsx` imports the real modal from its own file |
| `packages/views/star-prompt/index.ts` | exports a `StarPrompt` stub that renders nothing, so the GitHub star card never opens; keep the stub when upstream edits the barrel |
| `docs/PRODUCTION_*.md`, `docs/assets/production/` | fork-only files; no upstream counterpart, normally conflict-free |

Keep **Settings → Actions → General → Actions permissions → Disable actions**
selected on the fork. This blocks automatic and manual workflows without editing
`.github/workflows/`. With an admin GitHub CLI login, verify it with
`gh api repos/paswolf/multica/actions/permissions --jq .enabled` (expected `false`).

### 3. Test, tag, export

```bash
just test
just audit
just tag                       # v<new>-paswolf.<n>
just export-series
just verify
```

Do not publish unless `just verify` prints `series == stack: OK`.

### 4. Build and release locally

Push the verified tag before creating its GitHub release. Leave `local/stable`
on the remote unchanged until a signed release is Latest.

```bash
tag=v0.17.1-paswolf.1          # replace with the tag you verified in step 3
git push origin "refs/tags/$tag"
just build-cli "$tag"          # dist/paswolf/cli
just release-cli "$tag"        # signed CLI assets, not Latest
just push-images "$tag"        # versioned backend, web, and collab images
just package-chart "$tag"
just push-chart "$tag"
# after smoke-testing the tagged artifacts:
just promote-images "$tag"
gh release edit "$tag" --repo paswolf/multica --latest
```

Or replace the build and upload commands with `just release "$tag"`; promotion
is still separate. `goreleaser` publishes nothing
but the archives (`--skip=publish`), so upstream's Homebrew tap is never
touched.

Docker images require `docker login ghcr.io` with a token that can write
packages. GoReleaser and Helm need no upstream credentials.

`just release-cli` reads the private key from `PASWOLF_SIGNING_KEY` or
`${XDG_CONFIG_HOME:-$HOME/.config}/multica/release/paswolf-signing.pem`.
Keep the key out of the repo and back it up securely. The pinned public key
is in `server/internal/cli/paswolf-release.pem` and in both standalone
installers. If rotating the key, update all trust roots together and plan
how existing installations will receive the new key.

Before pushing the signature-enforcing installers in step 5, make sure Latest
has `checksums.txt.sig`. Promoting the new signed release in step 4 satisfies
this. If keeping an existing unsigned release as Latest, verify its published
manifest and archives against your trusted local build, run
`just sign-cli /path/to/checksums.txt` on that local manifest, and upload the
resulting `checksums.txt.sig` to the same tag. Do not sign a manifest obtained
from the release channel itself. The new installers and updater reject
unsigned releases.

### 5. Push and publish

```bash
just push                      # main + stack + tags, force-with-lease
just publish                   # ../multica-patches
```

The fork's default branch is `local/stable`. `main` is only a mirror; pushing
it is forced because it is reset to `upstream/main`.

## Dependency and security policy

The gate is `just audit`:

- **0 critical** in any dependency.
- **0 high** in runtime (`--prod`) dependencies.
- Go vulnerabilities fail `govulncheck`.

Dev-only highs and mediums are accepted explicitly in
the [paswolf changelog](https://github.com/paswolf/multica/wiki/Changelog) with the reason and the next review point. Prefer the
smallest patch-level bumps; use `pnpm.overrides` only for transitive packages
that no direct dependency can move. Regenerate lockfiles, never hand-edit them.

Baseline at the first fork tag: 286 open Dependabot alerts (4 critical, 105
high, 143 medium, 34 low); 285 npm, 1 Go (`chi`).

## Docker and Helm consumers

For a fresh Compose installation, copy `.env.example.paswolf` to `.env`. Set
`PASWOLF_IMAGE_TAG` to a published fork tag and fill in `JWT_SECRET` and
`POSTGRES_PASSWORD` with distinct random values (`openssl rand -hex 32` for
each). For an existing installation, merge the settings you need into `.env`;
do not replace it or change the password of an initialized database by editing
`.env` alone.

```bash
docker compose -f docker-compose.selfhost.yml -f docker-compose.paswolf.yml up -d
```

Kubernetes, from the packaged OCI chart (`just release` publishes it). Its
appVersion is the fork tag and every image tag follows it, so only a new chart
version changes images. `just package-chart` merges `values-paswolf.yaml` into
the packaged chart's `values.yaml`, so the published chart carries the fork
images and privacy defaults itself; the recipe renders the package and fails if
they are missing. Don't install from `deploy/helm/multica` directly: its
`Chart.yaml` carries appVersion `latest` and its `values.yaml` is upstream's.

```bash
helm upgrade --install multica oci://ghcr.io/paswolf/charts/multica \
  --version <fork-tag without the leading v>
```

Both overlays also set the fork's privacy defaults: `DO_NOT_TRACK=1`, VCS
integration off, `ANALYTICS_DISABLED=true`, and the community theme store off
(`MULTICA_THEME_REGISTRY_URL=off`). To enable the store, set the registry URL
to the official index (or a mirror's) in `.env` or the Helm values.

`docker-compose.paswolf.yml`, `values-paswolf.yaml` and
`scripts/paswolf-chart-values.py` (needs Python's `ruamel.yaml`) are fork-only
new files; they never conflict with upstream. The chart's
`templates/configmap.yaml` carries one fork line (`ANALYTICS_DISABLED`), since
the chart has no generic env hook.

## Rollback

```bash
git switch local/stable
git reset --hard backup/pre-<release>
git tag -d v<bad-tag>
# republish the series after confirming the old stack:
just export-series && just verify && just publish
```

Rebase and reset rewrite history; `just push` uses `--force-with-lease`.
