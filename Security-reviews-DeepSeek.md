# Multica (paswolf fork) Security Review — v0.17.0 Upgrade Delta

Review date: 2026-12-19
Revision: `3c8d3653952f3a0fed4acdf571e2fb887cb8d364` (`local/stable`, tag `v0.17.0-paswolf.1`)
Previous release: `v0.15.0-paswolf.3` (`06a5343c6`)
Scope: tree delta from `v0.15.0-paswolf.3` to `HEAD`: 319 upstream commits (`v0.15.0` → `v0.17.0`) plus 19 fork commits on `v0.17.0` (2,183 files changed, ~148k insertions).
Method: static review of changed code paths, outbound clients, auth/access-control changes, SSRF surfaces, Electron/IPC changes, installer/update/release tooling, CI/workflow changes, dependency overrides, and prior findings. Receiver services (e.g. PostHog, `telemetry.multica.ai`) are not in this repository.

---

## 1. Verdict

The **fork's default self-hosted deployment** (compose overlay or packaged Helm chart) remains privacy-safe: first-party telemetry is off, client-usage and member-delegation collection are off, PostHog is disabled server- and browser-side, VCS integration and theme store are off, and Next.js build telemetry is disabled.

The **upstream v0.17.0 code included in this stack** contains several well-implemented security improvements (VCS SSRF guard, API rate limiter, remote-login PKCE flow, skill visibility checks, Lark proxy allowlists, GitHub token scoping). No new high-severity code-execution or data-exfiltration issue was found in the application runtime.

The main risks in this release are in the **fork's release/install/update channel**, not the app runtime:

- The fork's CLI update path still routes Homebrew-prefix installs to **upstream's** `multica-ai/tap/multica`.
- Unix and Windows installers do not fail closed on missing checksums, and the updater verifies against an unsigned checksum file in the same release.
- The fork's `install.sh --with-server` / PowerShell local mode still deploy **upstream** images and `.env` defaults, bypassing the fork's compose-overlay privacy defaults.
- Docker `:latest` tags are pushed by `push-images` before the runbook's manual promotion/smoke-test step.

All previous findings except F4 and F8 remain unchanged.

---

For a default self-hosted deployment:

| Channel | Endpoint | Default in fork stack | Payload | Disable |
|---|---|---|---|---|
| First-party deployment snapshot | `https://telemetry.multica.ai/v1/telemetry/events` | **OFF** in fork compose default and packaged chart; upstream default is ON | version + bucketed counts, no content | `DO_NOT_TRACK=1` (`server/internal/selfhosttelemetry/config.go:18`) |
| Client usage rows | local DB only (`/api/client-usage`) | **OFF** in fork (`DisableClientUsage: !telemetryConfig.Enabled`) | none when disabled; endpoint returns 204 | `DO_NOT_TRACK=1` (`server/cmd/server/main.go:770`, `server/cmd/server/router.go:2078`) |
| Member delegation rows | local DB only | **OFF** without telemetry | none | `DO_NOT_TRACK=1` (`server/cmd/server/main.go:774`) |
| CLI daemon self-update | GitHub Releases | **OFF** for `-paswolf.N` tags (`IsReleaseVersion` only accepts `X.Y.Z`); fork repo configured for non-brew downloads | version tags/artifacts | not auto-updated for fork tags |
| CLI `multica update` via Homebrew | `multica-ai/tap/multica` | **BUG:** still routes Homebrew-prefix binaries to upstream tap | upstream binary | see N1 |
| Desktop app update | GitHub Releases `multica-ai/multica` | unchanged (runbook says don't distribute Desktop yet) | update manifest | do not distribute until repointed |
| Theme store browse | `raw.githubusercontent.com/multica-ai/multica-themes/...` | **OFF** in fork compose/chart (`MULTICA_THEME_REGISTRY_URL=off`) | theme index | `off` (`values-paswolf.yaml:44`, `docker-compose.paswolf.yml:36`) |
| PostHog product analytics | `POSTHOG_HOST` (`us.i.posthog.com`) | **OFF** unless `POSTHOG_API_KEY` set; fork overlays force `ANALYTICS_DISABLED=true` | browser events (`$exception`, billing funnel events, manual events); server billing funnel events | `ANALYTICS_DISABLED=1` / empty key (`server/internal/analytics/client.go:65-75`, `server/internal/handler/config.go:177`) |
| Google Analytics 4 | `googletagmanager.com` | **OFF** unless `GOOGLE_ANALYTICS_ID` set | allowlisted URL pageviews | unset `/` config |
| Assist LLM | `MULTICA_LLM_BASE_URL` (default OpenAI) | **OFF** unless key/base URL set | chat title / quick-action content | unset `MULTICA_LLM_API_KEY` + `MULTICA_LLM_BASE_URL` |
| Lark/Feishu CLI tool | `open.feishu.cn` / `open.larksuite.com` only via server proxy | **OFF** unless enabled and connected by user | user-authorized OpenAPI requests; real token stays on server | don't connect app |

Evidence for fork defaults: `deploy/helm/multica/values-paswolf.yaml:25-44`, `docker-compose.paswolf.yml:17-36`, `Dockerfile.web:57,79`, `server/cmd/server/main.go:770-774`.

---

## 2. Findings

### N1 — Fork CLI update path still sends Homebrew installs to upstream tap (Medium)

The fork switched `FetchLatestRelease` / tag fetch to `releaseRepo = "paswolf/multica"` (`server/internal/cli/update.go:36-39,262,288`), but the update executor still chooses Homebrew whenever the running binary lives under a Homebrew prefix:

- `server/cmd/multica/cmd_update.go:48-51`: `if cli.IsBrewInstall() { cli.UpdateViaBrew() }`
- `server/internal/cli/update.go:354-361`: `exec.Command("brew", "upgrade", "multica-ai/tap/multica")`
- `server/internal/cli/stable_exe.go:76-82`: `brewInstallForPath` returns true for any path under the Homebrew prefix (`/opt/homebrew`, `/usr/local`, etc.), not just a tap-managed keg.
- `server/internal/daemon/daemon.go:5883-5893`: daemon/server-triggered updates share the same `UpdateViaBrew()` branch.

Consequences:

- A fork binary installed under a Homebrew prefix (or any user who installed the advertised Homebrew package) will be replaced by the **upstream** CLI on `multica update` or a server-triggered update.
- The fork landing page still advertises `brew install multica-ai/tap/multica` (`apps/web/features/landing/site/cli-page.tsx:65`), the docs in all locales still point at upstream raw scripts and tap (`apps/docs/content/docs/cli.mdx:17,23,32`), and `scripts/selfhost-wait.sh:122` prints the upstream brew command. `scripts/install.sh` even contains dead upstream-brew install/upgrade functions (`scripts/install.sh:234-259,380-388`) and explicitly rejects an existing upstream tap only in one upgrade branch (`scripts/install.sh:418-420`).
- This contradicts [fork upgrade guide](https://github.com/paswolf/multica/wiki/Upgrade-guide) ("Upstream's Homebrew tap is never used. ... `multica update` ... read `releaseRepo`").

Recommendation: remove or disable the `IsBrewInstall` → `UpdateViaBrew` branch in both `cmd_update.go` and `daemon.go` when `releaseRepo` is the fork (either fail with an explicit "reinstall from fork release" message or always use `UpdateViaDownload`), and remove upstream Homebrew/tap/scripts from fork UI, docs, and install scripts.

### N2 — Installer/updater verification is missing or fail-open (Medium)

The fork now publishes its own CLI artifacts and directs installers at `paswolf/multica`, so this becomes the trust anchor for fork users. Current behavior:

- **Unix installer has no checksum verification at all.** `scripts/install.sh:271-282` downloads `multica-cli-...tar.gz` with `curl -fsSL`, extracts `multica` with `tar`, and installs it. No `checksums.txt` fetch or SHA-256 check.
- **Windows installer fails open.** `scripts/install.ps1:394-425` verifies SHA-256 only if `checksums.txt` downloads and contains a matching entry. If the manifest is missing/unreachable or the entry is absent, it prints a warning ("skipping verification") and proceeds to `Expand-Archive`/install at line 427.
- **CLI updater verifies only an unsigned in-release checksum.** `server/internal/cli/update.go:416-454` downloads `checksums.txt` and the archive from the same GitHub release and compares SHA-256. This catches corruption/CDN mismatch but gives no protection if the GitHub release/account/asset set is compromised. There is no signature (minisign/cosign/Sigstore) verification.
- `install.sh` also still has an unused `install_cli_brew` path that would install the upstream tap if wired back in (`scripts/install.sh:234-259`).

Recommendation: make checksum fetch/entry mandatory (fail closed) in `install.sh` and `install.ps1`; sign `checksums.txt` (or release archives) and verify a pinned public key in the updater and installers. For fork releases, at minimum hash-pin `checksums.txt` in the release workflow or sign it separately.

### N3 — Self-host installer bypasses fork privacy defaults (Low–Medium)

The fork's privacy defaults live only in the compose overlay and Helm overlay. The bootstrap installers still provision upstream artifacts:

- `scripts/install.sh:17-25,492-520`: clones `https://github.com/multica-ai/multica.git`, copies upstream `.env.example`, then runs `docker compose -f docker-compose.selfhost.yml up -d` without `docker-compose.paswolf.yml` or fork images.
- `scripts/install.ps1:15-18,550-578`: same (`$RepoUrl = multica-ai/multica.git`, copies `.env.example`, runs `docker-compose.selfhost.yml`).
- Upstream `.env.example` leaves `DO_NOT_TRACK=`, `ANALYTICS_DISABLED=`, `MULTICA_VCS_INTEGRATION_ENABLED=`, and `MULTICA_THEME_REGISTRY_URL=` unset/empty (`.env.example:710,717,879-894`), and `docker-compose.selfhost.yml:132` passes `DO_NOT_TRACK:` empty, `:228` defaults VCS integration to `true`, `:233` leaves theme registry empty.

Result: a user who self-hosts through `install.sh --with-server` or PowerShell local mode gets **upstream defaults (first-party telemetry ON, VCS integration ON by default, theme store configurable)** rather than the fork's privacy defaults, even though the fork's runbook/chart/compose claim privacy defaults. This is documented as upstream behavior in the runbook, but it remains a risky mismatch for users following the fork's own installer.

Recommendation: when `CLI_REPO_WEB_URL` is the fork (or always), have `--with-server` fetch/use `docker-compose.paswolf.yml` and fork images, or at minimum inject `DO_NOT_TRACK=1`, `ANALYTICS_DISABLED=true`, `MULTICA_VCS_INTEGRATION_ENABLED=false`, `MULTICA_THEME_REGISTRY_URL=off` into the generated `.env`; alternatively remove the self-host mode from the fork installer and point to the fork compose overlay.

### N4 — Docker `:latest` tags are pushed before verification (Low)

[fork upgrade guide](https://github.com/paswolf/multica/wiki/Upgrade-guide) states releases use `make_latest: false` semantics and promotion happens explicitly after verifying every artifact. But `just push-images` tags and pushes every fork image as `:latest` in the same command as the version tag:

- `justfile:224,227,229`: `-t ghcr.io/paswolf/multica-*:$tag -t ghcr.io/paswolf/multica-*:latest`
- `justfile` `release` runs `push-images` before the manual smoke test/promotion step (`justfile:267-283`).

Anyone pulling `:latest` gets an unverified build before promotion. The fork compose/chart pin exact tags, so default fork consumers are protected, but the published `:latest` alias is not gated.

Recommendation: push only the immutable version tag in `push-images`; publish `:latest` only in an explicit post-verification/promotion recipe.

### N5 — Workflows use movable action tags despite `actions.lock` (Low)

Upstream commit `ab7c17f17` added `.github/workflows/actions.lock` and `persist-credentials: false` / read-only permissions, which is an improvement. However, workflow `uses:` entries still reference version tags, not commit SHAs:

- `.github/workflows/ci.yml:39,44,57,78,83,116,121,124` (`actions/checkout@v6.1.0`, `dorny/paths-filter@v3.0.4`, etc.)
- `.github/workflows/release.yml:27,54,93,99,111,141,147,155,158,166,187,202` (including `goreleaser/goreleaser-action@v6.4.0`, `docker/*` actions)

The lockfile is advisory unless GitHub's workflow-dependency enforcement is configured outside the repo; a moved tag still resolves to whatever that tag points at when a workflow runs. Fork workflows are manual-only (verified by `scripts/paswolf-workflow-triggers.test.mjs`), which limits exposure, but release/manual runs still have write scopes and `GITHUB_TOKEN`.

Recommendation: pin `uses:` to the SHA recorded in `actions.lock` (or enable/enforce the lockfile in repository settings) and keep workflow tokens scoped per job.

### N6 — Upstream billing funnel events are intentionally PostHog-eligible (Low / privacy documentation)

The new commercialization funnel events are explicitly excluded from `metricsOnlyEvents` and shipped to both PostHog and Prometheus (`server/internal/analytics/events.go:32-37`; test asserts `IsMetricsOnly` is false). They include `workspace_id`, user IDs/distinct IDs, plan, interval, seat/pack counts, currency, amount, and trigger source (`server/internal/analytics/events.go:806-960`, `server/internal/handler/cloud_billing_analytics.go:131-335`). Frontend events also send `workspace_id` (`packages/core/billing/analytics.ts`).

Fork compose/chart set `ANALYTICS_DISABLED=true`, so this is off on the documented fork deployment path; it becomes active whenever an operator sets `POSTHOG_API_KEY` (and `ANALYTICS_DISABLED` is not true). The prior review's PostHog findings (F1/F3) still apply to the browser client, and now operators enabling PostHog also get billing funnel metadata from server events.

Recommendation: document in `.env.example` / self-host docs that `POSTHOG_API_KEY` enables browser exception telemetry plus billing funnel events with workspace/user identifiers, and consider dropping or hashing `workspace_id`/user IDs if not needed in analytics.

---

## 3. Carry-over findings from the 2026-12-10 review

Status against this revision:

| Prior finding | Status | Evidence |
|---|---|---|
| F1 — PostHog receives full URLs including credential query strings | **Unchanged / open** | `packages/core/analytics/index.ts:113-161` has no `property_denylist` or URL sanitizer; GA allowlist remains separate |
| F2 — Web freeze telemetry sends raw paths | **Unchanged / open** | `packages/core/diagnostics/freeze-watchdog.ts:83-86` still falls back to `location.pathname` |
| F3 — PostHog `identify` sends email + name | **Unchanged / open** | `packages/core/platform/auth-initializer.tsx:253` still calls `identifyAnalytics(user.id, { email, name })` |
| F4 — `DO_NOT_TRACK` stops delivery but not collection | **Fixed in fork** | `server/cmd/server/main.go:770,774`; `server/cmd/server/router.go:2078-2087`; returns 204 when disabled |
| F5 — Electron `webSecurity: false` | **Unchanged / accepted risk** | `apps/desktop/src/main/renderer-web-preferences.ts:30-58` |
| F6 — session `Secure` flag depends on `FRONTEND_ORIGIN` | **Unchanged / open** | `server/internal/auth/cookie.go:173-181` |
| F7 — compose DB password defaults to `multica` | **Unchanged / open** | `docker-compose.selfhost.yml:43`, `docker-compose.yml:9` |
| F8 — Next.js build telemetry | **Fixed in fork** | `Dockerfile.web:57,79` sets `NEXT_TELEMETRY_DISABLED=1` |
| F9 — telemetry ingestion unauthenticated | **Unchanged / info** | receiver-side issue only |

---

## 4. Controls verified as solid in the v0.15.0 → v0.17.0 delta

- **VCS SSRF fix (`321198559`)**: `ValidateInstanceURL` rejects non-http(s), userinfo, forbidden hostnames, loopback/link-local/metadata, multicast/unspecified, zoned IPv6, and IPv6 transition ranges; validates resolved addresses; re-checks at dial time and on redirects (`server/internal/integrations/vcs/instance_url.go:34-271`). RFC1918/ULA remain allowed intentionally for self-hosted Git; a workspace admin can still reach private LAN Git endpoints (`instance_url.go:16-20,162-171`), an accepted functional tradeoff.
- **API rate limiter (`a21a96676`)**: route walker test enforces every Auth/plugin-bridge route has `AuthFailures` and `Middleware` (`server/cmd/server/api_ratelimit_router_test.go`); bucket key uses verified credential, workspace bucket checks membership and excludes guests from cache, client IP extraction trusts `X-Forwarded-For` only from configured proxies (`server/internal/middleware/ratelimit.go:201-245`), limits default to 0/unlimited, Redis failure fails open with 100 ms budget.
- **CORS preflight caching (`9a9445667`)**: only raises `Max-Age` to 7200; actual responses still enforce allowlist; no wildcard or credential widening.
- **Remote CLI login (`MUL-11130`)**: PKCE S256, 160-bit code, SHA-256 stored, atomic single-use `DELETE ... RETURNING`, 5-minute TTL, per-IP auth rate limit, 4 KiB body cap, human-only (`requireSessionMintingUser`), email allowlist rechecked, `Cache-Control: no-store`, no code/verifier logging (`server/internal/handler/cli_login_code.go`; routes `server/cmd/server/router.go:1808,2071`).
- **Skill member visibility (`MUL-6205`)**: central `loadSkillForUser` calls `requireSkillVisible`; list filtering; agent-run principals resolved with server-stamped task headers; realtime broadcasts for restricted skills carry id only; member removal prunes `visible_to`; archive/import paths resolve access (tests in `server/internal/handler/skill_access_test.go`).
- **Lark/Feishu CLI sidecar and proxy (`MUL-11014`)**: loopback-only sidecar, task-ephemeral CA/leaf for the four allowlisted hosts, placeholder bearer token only; server proxy verifies task token, rechecks task status/principals/email allowlist, allowlists exact brand origin/path, blocks `/open-apis/auth/`, traversal/encoding tricks, MCP calls, and restricts methods/body size (`server/internal/connectedapps/lark.go:1568-1740`, `lark_classify.go:31-132`); lark-cli download uses embedded SHA-256 manifest, 64 MiB archive / 128 MiB binary caps (`server/internal/daemon/lark_cli_installer.go`, `lark_cli_manifest.json`).
- **GitHub star prompt relay (`MUL-11437`)**: hardcoded repository/host, no caller-supplied repo/flags; human-only server routes; only owner's online local runtime with active workspace membership and matching PAT binding; `gh` runs non-interactively with timeouts and no telemetry (`server/internal/daemon/github_star.go`, `apps/desktop/src/main/github-star.ts`, `server/internal/handler/github_star_relay.go`).
- **Redaction improvements (`887620323`)**: credential assignments preserve variable names, only exact emitted markers are preserved across repeated redaction passes, marker-like values still masked; Go/TypeScript parity tests.
- **Preview sandboxing**: HTML block iframe uses `sandbox="allow-scripts"` without `allow-same-origin` (`packages/views/editor/code-block-iframe.tsx:58`); Mermaid previews use `sandbox=""` (`mermaid-diagram.tsx:594`, `mermaid-viewer.tsx:282`); binary preview responses use `application/octet-stream`, `nosniff`, and preview security headers (`server/internal/handler/file.go:1607-1613`).
- **Workflow trigger contract**: `scripts/paswolf-workflow-triggers.test.mjs` verifies all workflows are `workflow_dispatch` only, with `workflow_call` only on `promote-release.yml`; checkouts set `persist-credentials: false` in most jobs and top-level `permissions: contents: read`.
- **Fork release artifacts/config**: `just package-chart` verifies packaged chart contains fork images and privacy defaults (`justfile:240-260`); `docker-compose.paswolf.yml` requires explicit `PASWOLF_IMAGE_TAG`; chart appVersion/image tag alignment is enforced by packaging checks.

---

## 5. Recommended fixes, in order

1. **Cut the Homebrew/upstream path from the fork** (N1): make `multica update`, daemon/server-triggered updates, landing page, docs, and `selfhost-wait.sh` never reference `multica-ai/tap/multica`; remove dead brew functions from `install.sh`.
2. **Make installer/updater verification fail closed and sign releases** (N2): require checksums in both installers, verify a signature on `checksums.txt` in installers and `update.go`.
3. **Apply fork privacy defaults in installer self-host mode or remove that mode** (N3): use the fork compose overlay/images or write the privacy env defaults into `.env`.
4. **Stop pushing `:latest` before promotion** (N4): push version tags only until the explicit promotion step.
5. **Pin workflow actions to SHAs / enforce `actions.lock`** (N5).
6. **Document PostHog billing-event scope** (N6) and carry over the pre-existing PostHog URL/identity sanitization work from the previous review (F1–F3).

---

## 6. Limitations

- Static review only; no live traffic capture and no runtime test execution.
- The receiver side of `telemetry.multica.ai` and PostHog is not in the repository; only sender contracts and configuration were verified.
- The delta is 319 upstream commits across ~2,183 files; review prioritized security-relevant code paths and commit messages, not every line of UI/docs changes.
- GitHub repository settings (ruleset enforcement of `actions.lock`, required review, branch protection) are outside the tree and were not audited.

---

# Multica Security Review — Telemetry, Exfiltration, and Broader Posture

Review date: 2026-12-10
Revision: `a0f19877db6c2af8be60d0c3f8fe25326277646f` (main)
Scope: current working tree of the Multica monorepo (server, daemon/CLI, web, desktop, mobile, collab, docs, build/release scripts).
Method: static review of code paths, outbound HTTP clients, dependency inventory, auth/session/CSRF/CORS/CSP, SSRF surfaces, Electron hardening, and documented privacy claims. No live traffic capture; the receiver at `telemetry.multica.ai` is not part of this repository, so the sender contract was verified, not the receiver's logging.

---

## 1. Verdict

For a **default self-hosted deployment**, there is **no code path that exfiltrates agent conversations, prompts, transcripts, or issue content** to Multica or any other hardcoded remote. Agent output flows daemon → your API → your Postgres. The only always-on outbound payload is a small daily count snapshot.

The phone-home surface for a default self-hosted deployment:

| Channel | Endpoint | Default | Payload | Disable |
|---|---|---|---|---|
| First-party deployment snapshot | `https://telemetry.multica.ai/v1/telemetry/events` | **ON** | version + bucketed counts; no content/PII | `DO_NOT_TRACK=1` |
| CLI daemon self-update | GitHub Releases API | **OFF** for self-host (ON for `api.multica.ai` daemons) | version tags only | `MULTICA_DAEMON_AUTO_UPDATE=false` |
| Desktop app update | GitHub Releases (`electron-builder` `provider: github`) | ON | update manifest only | user/OS-level |
| Theme store browse | `raw.githubusercontent.com/multica-ai/multica-themes/...` | on demand | theme index (GET only) | `MULTICA_THEME_REGISTRY_URL` |
| PostHog product analytics | `POSTHOG_HOST` (default `us.i.posthog.com`) | **OFF** (`POSTHOG_API_KEY` empty) | browser exceptions/IDs; server events are metrics-only | `ANALYTICS_DISABLED=1` / empty key |
| Google Analytics 4 | `googletagmanager.com` | **OFF** | page views via allowlisted URL | unset `GOOGLE_ANALYTICS_ID` |
| AI-crawler visit reporting | PostHog, only on `multica.ai`/`www.multica.ai` | inactive off-official-host | UA/path/status | `ANALYTICS_DISABLED`/empty key |
| Assist LLM (auto-title, quick actions) | `MULTICA_LLM_BASE_URL` (default OpenAI) | **OFF** | **chat content** — see §3 | unset `MULTICA_LLM_API_KEY` + `MULTICA_LLM_BASE_URL` |

Evidence: `server/internal/selfhosttelemetry/client.go:11`, `server/internal/selfhosttelemetry/config.go:12`, `server/internal/selfhosttelemetry/event.go:23-44`, `server/internal/selfhosttelemetry/collector.go:11-70`; `.env.example:841-863`; `SELF_HOSTING.md:16-24`; `server/internal/daemon/config.go:686-692`; `CLI_AND_DAEMON.md:33-44`; `server/internal/themestore/store.go:37-40`; `server/internal/analytics/events.go:44-95`; `apps/desktop/electron-builder.yml:136-140`.

---

## 2. What the first-party snapshot actually contains

Closed wire schema (`server/internal/selfhosttelemetry/event.go:23-44`):

- `event_name`, `schema_version`, `instance_id` (random UUID created in Postgres), `occurred_at`
- `server_version`
- Bucketed counts: workspaces, distinct human members, active agents, 24h active daemons
- Aggregate 24h counts: runs started/completed/failed/cancelled
- Bucketed 1/7/28-day counts of members who opened the signed-in web/desktop app and of members who personally started an agent run

The collection query is only `count(*)` / `count(DISTINCT ...)` over `workspace`, `member`, `agent`, `agent_runtime`, `agent_task_queue`, `client_usage_daily`, and `member_delegation_day` (`server/internal/selfhosttelemetry/collector.go:11-70`). A golden test pins the exact JSON and key count (`server/internal/selfhosttelemetry/event_test.go:88-140`).

No prompts, outputs, names, emails, domains, IPs, repo names, hostnames, device details, model/plugin data, or free text are in the payload.

Hardening in the sender:

- Endpoint is compiled in and cannot be configured (`client.go:11`).
- Redirects are refused (`client.go:45-47`).
- Payload is capped at 16 KiB.
- Disabled mode constructs no store, collector, or HTTP client (`worker.go:41-53`; test at `event_test.go:65-86`).
- Worker logs failures without errors, bodies, or identity (`worker.go:186-196`).
- `DO_NOT_TRACK=1`/`true` disables delivery (`config.go:12-20`).

Caveats:

- The snapshot is **default-on**.
- The receiving edge inevitably observes the source IP as TLS/network metadata; the payload itself does not contain it.
- `instance_id` persists in `instance_telemetry_state`, so snapshots are linkable over time. This is documented.
- Ingestion is unauthenticated; the `instance_id` is client-supplied and spoofable. This is a receiver-side data-integrity concern, not a risk to the deployment.

---

## 3. Agent conversation data flow

Traced every outbound `http.Client` / `fetch` in the server, daemon, desktop, web, mobile, and collab packages.

### 3.1 Normal path — stays in your infrastructure

1. Daemon claims a task from the configured `MULTICA_SERVER_URL`.
2. Agent CLI runs locally under its own credentials (`server/internal/daemon`, `server/pkg/agent`).
3. Output/events go to your API over the configured URL.
4. Chat messages, task messages, and run journals are stored in your Postgres and broadcast over your WebSocket hub.

No server code references `api.multica.ai`; the only Multica Cloud URL is an env-driven `MULTICA_CLOUD_URL` used for billing/entitlement policy when explicitly configured (`server/internal/handler/handler.go:127-133`, `server/cmd/server/router.go:538-549`).

### 3.2 Server-side PostHog is retired

Every server-side event is listed in `metricsOnlyEvents` (`server/internal/analytics/events.go:44-95`). `metrics.RecordEvent` skips `Capture` for all of them and only increments Prometheus (`server/internal/metrics/business_events.go:276-279`). Therefore server-side prompts/chat content never reach PostHog.

### 3.3 The assist LLM layer is real, opt-in, and documented

When `MULTICA_LLM_API_KEY` / `MULTICA_LLM_BASE_URL` are set, the API process calls an OpenAI-compatible endpoint (`server/pkg/llm/client.go`):

- **Chat auto-titling**: the first user message of a new chat session, verbatim and uncapped. Attachments are never included. (`server/internal/handler/chat_title.go:92-165`)
- **Chat follow-up questions**: the tail of the conversation — up to 6 messages, latest reply capped at 3000 chars (2000 head + 1000 tail), older messages at 800. (`server/internal/service/chat_quick_actions_generate.go:40-47,343-470`)

With both variables empty, the client is disabled and makes zero upstream requests. This is enforced by `Enabled()` checks (`chat_title.go:96`, `chat_quick_actions_generate.go:184,255`, `server/pkg/llm/client.go:333+`) and asserted by tests. The exact data sent is documented in `.env.example:143-166` and `apps/docs/content/docs/environment-variables.mdx`.

### 3.4 Explicit egress channels (user/operator configured)

These can carry task or chat content, but only after configuration:

- Slack / Lark / WeCom / DingTalk / Telegram integrations
- HTTP plugin hooks (`server/internal/handler/plugin_*`)
- Outbound webhooks
- Remote MCP servers / broker (`server/internal/daemon/remote_mcp_broker.go`)
- GitHub/VCS sync (PR metadata)
- Connected apps (Composio/Qoder) when enabled
- Email delivery (verification/login emails via Resend or SMTP), not conversation content

None of these are hidden or hardcoded to Multica.

---

## 4. Findings

### F1 — PostHog receives full page URLs, including credential-bearing query strings (Medium)

`initAnalytics` disables autocapture/pageviews and redacts `$exception` messages, but it does **not** set `property_denylist` or a URL sanitizer (`packages/core/analytics/index.ts:108-161`). posthog-js attaches `$current_url`, `$pathname`, `$host`, and `$referrer` to every event by default (PostHog docs: default event properties; `property_denylist` defaults to `[]`).

The app carries live secrets in URLs:

- `/login?cli_state=…&cli_callback=…` (`apps/web/app/(auth)/login/page.tsx:78-79`)
- `/auth/callback?code=…&state=…` (`apps/web/app/auth/callback/page.tsx:132-136`)

`identifyAnalytics(user.id, { email, name })` fires immediately after auth succeeds (`packages/core/platform/auth-initializer.tsx:253`) while those query params are still in the URL. Any `$exception` or `client_unresponsive` event on those pages also carries the full URL, because `before_send` only rewrites the exception message and `$exception_list[].value` (`packages/core/analytics/redact-exception.ts:31-57`).

The GA path already solves this with a route/query allowlist (`apps/web/config/google-analytics.ts:28-45`, `apps/web/lib/google-analytics.ts`); PostHog needs the same.

Impact: dormant on stock self-host (empty key); active on Cloud and on any self-host that sets `POSTHOG_API_KEY`. OAuth codes are single-use/short-lived; `cli_state` is replayable within its window.

Fix: use `property_denylist: ["$current_url", "$pathname", "$referrer", "$referring_domain"]`, or rewrite these in `before_send` using the same allowlist as GA.

### F2 — Web freeze telemetry sends raw workspace path (Low)

The desktop route reporter buckets paths (`apps/desktop/src/renderer/src/platform/diagnostic-route-reporter.tsx:24-35`), but the shared watchdog falls back to raw `location.pathname` on web (`packages/core/diagnostics/freeze-watchdog.ts:83-86`). A freeze on `/{workspace-slug}/issues/{uuid}` sends the slug and issue UUID to PostHog.

Fix: apply `bucketDiagnosticPath(location.pathname)` in the web fallback.

### F3 — PostHog person profile receives email + name (Low / privacy)

`identify(user.id, { email: user.email, name: user.name })` (`packages/core/platform/auth-initializer.tsx:253`) sends PII as person properties. The self-host docs' "telemetry never includes email" refers to the first-party snapshot; this is the separate PostHog path. An operator enabling a PostHog key may not expect PII.

Fix: drop or hash `email`/`name`; document that `POSTHOG_API_KEY` enables browser-side telemetry, not just aggregate server events.

### F4 — `DO_NOT_TRACK` stops delivery but not all collection (Low; docs mismatch)

`DO_NOT_TRACK=1` makes `selfhosttelemetry.New` return nil and gates `RecordMemberActivity` (`server/cmd/server/main.go:727-728`), but the `POST /api/client-usage` route is always mounted (`server/cmd/server/router.go:2005`) and still writes `client_usage_daily` rows (user ID, install ID, client type/version/OS, optional workspace ID, desktop runtime probe) via `server/internal/handler/client_usage.go:49-160`.

`client_usage_daily` is consumed only by the telemetry collector (`server/internal/selfhosttelemetry/collector.go:52-70`; account-deletion cleanup aside). So `SELF_HOSTING.md:22`'s "stop both collection and network delivery" is inaccurate for visiting activity.

Fix: gate `UpsertClientUsage` (or the client reporter) on the same telemetry config; alternatively correct the docs to say delivery and delegation-ledger collection are stopped.

### F5 — Electron renderer runs with `webSecurity: false` (Medium; accepted risk)

`apps/desktop/src/main/renderer-web-preferences.ts:30-58` keeps `webSecurity: false` and `plugins: true`, with sandbox on and `contextIsolation`/`nodeIntegration` at secure defaults. The code documents why (file:// origin → privileged custom protocol migration) and that only signed PDF URLs reach the plugin iframe. Still, any renderer XSS gains cross-origin read access.

Mitigations present: strict `will-navigate` guard (`apps/desktop/src/main/navigation-guard.ts`), http/https-only `openExternal`/`downloadURL` wrappers (`apps/desktop/src/main/external-url.ts`), markdown sanitization with `rehype-sanitize` (`packages/ui/markdown/Markdown.tsx`, `sanitize.ts`).

Recommendation: complete the custom-protocol migration and restore `webSecurity: true`; until then treat as the top desktop hardening debt.

### F6 — Session `Secure` flag depends on `FRONTEND_ORIGIN` (Low)

`isSecureCookie()` returns false when `FRONTEND_ORIGIN` is unset (`server/internal/auth/cookie.go:169-181`), while the self-host compose defaults it to `http://localhost:3000` (`docker-compose.selfhost.yml:84`). Behind HTTPS without that variable, the auth cookie is `HttpOnly` + `SameSite=Strict` but not `Secure`.

CSRF is covered by the session-bound HMAC double-submit (`server/internal/auth/cookie.go:362-388`); the residual is cookie transmission over plaintext if both schemes are reachable.

Fix: derive the flag from the request/trusted proxy, or require `FRONTEND_ORIGIN` with an https scheme in production.

### F7 — Compose DB password defaults to `multica` (Low)

`docker-compose.selfhost.yml:43` and `docker-compose.yml:9`. The installer generates a random password (`scripts/install.sh:496-507`), but a raw `docker compose up` keeps the default. Postgres appears internal-only; still, require the variable or document the exposure.

### F8 — Build-time Next.js telemetry (Info)

`Dockerfile.web` runs `next build` with no `NEXT_TELEMETRY_DISABLED`; CI sets it only for the frontend job (`.github/workflows/ci.yml:336`). Next's build telemetry is anonymous build/machine info with no project data, and affects only source/Docker builds, not operators using prebuilt images. Add `ENV NEXT_TELEMETRY_DISABLED=1` to the builder stage. `next/font/google` also fetches fonts at build time only (`apps/web/app/layout.tsx:3`).

### F9 — Telemetry ingestion is unauthenticated (Info)

The snapshot POST carries no sender authentication; `instance_id` is client-supplied. Anyone can forge snapshots. Receiver-side integrity concern only.

---

## 5. Controls verified as solid

- **JWT secret**: boot fails in production on the known dev default (`server/internal/auth/jwt.go:14,44-55`; `server/cmd/server/main.go:340-350`); compose requires a strong value (`docker-compose.selfhost.yml:81`).
- **Sessions**: HttpOnly + `SameSite=Strict`; session-bound CSRF HMAC with legacy double-submit compatibility (`server/internal/auth/cookie.go:248-388`); 30-day sliding TTL (`cookie.go:47`).
- **Auth abuse limits**: 5/min auth, 20/min verify (`server/cmd/server/router.go:1756-1757`); 5-attempt code cap and 15m email lockout (`server/internal/handler/auth.go:502-520`).
- **CORS**: explicit allowlist, no wildcard, localhost-only defaults, credentials allowed only for listed origins (`server/cmd/server/router.go:65-69,1648-1657`).
- **CSP**: `default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'` (`server/internal/middleware/csp.go:7-25`).
- **SSRF guards**: attachment proxy refuses loopback/private/link-local hosts (`server/internal/handler/file.go:1067-1092`); Qoder catalog restricts to public regional APIs; plugin surface origin is isolated; cloud/entitlement clients refuse redirects.
- **Secret handling**: exception redaction for emails/tokens/URL query strings (`packages/core/analytics/redact-exception.ts`); webhook path token redaction in logs (`server/internal/middleware/request_logger.go`); plugin/prompt secrets never logged; client-supplied actor headers stripped (`server/internal/middleware/auth.go:100-130`).
- **Telemetry privacy engineering**: fixed endpoint, redirects disabled, 16 KiB cap, closed schema, no error/body logging, disabled mode constructs no HTTP client (`server/internal/selfhosttelemetry/client.go`, `worker.go`).
- **GA**: opt-in, URL sanitizer, route-only page titles, and stop-on-sensitive-URL logic (`apps/web/config/google-analytics.ts`, `apps/web/lib/google-analytics.ts`).

---

## 6. Recommended fixes, in order

1. Sanitize PostHog URL properties (`property_denylist` or `before_send` rewrite with the GA allowlist). Closes F1/F2.
2. Bucket the web freeze path with `bucketDiagnosticPath`. Closes F2.
3. Drop or hash `email`/`name` from `identify`; document that `POSTHOG_API_KEY` enables browser telemetry. Closes F3.
4. Honor `DO_NOT_TRACK` in `UpsertClientUsage` (and/or client reporter), then align `SELF_HOSTING.md`. Closes F4.
5. Restore `webSecurity: true` via the privileged custom-protocol migration. Closes F5.
6. Require `FRONTEND_ORIGIN` (https) or derive `Secure` from the request/trusted proxy; tighten the compose DB default. Closes F6/F7.
7. Add `NEXT_TELEMETRY_DISABLED=1` to the web builder stage. Closes F8.

---

## 7. Limitations

- Static review only; no runtime network capture.
- The `telemetry.multica.ai` receiver is not in this repository, so receiver-side logging/retention was not auditable.
- This is not a full penetration test: authorization matrices, business-logic flaws, and the entire plugin/integration surface were reviewed only at the points relevant to telemetry, egress, and the controls above.
