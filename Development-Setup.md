# Development Setup

How to add or modify an add-on in [rezusnet/hassio-addons](https://github.com/rezusnet/hassio-addons). The in-repo [CONTRIBUTING.md](https://github.com/rezusnet/hassio-addons/blob/master/CONTRIBUTING.md) is the short version of this page.

## Workflow

### 1. Plan

Open or find an issue describing the add-on:

- upstream Docker image (e.g. `lscr.io/linuxserver/sonarr`)
- web UI port, ingress support, required devices/permissions
- config options and schema

### 2. Branch

```bash
git checkout master && git pull
git checkout -b add-<addon-name>
```

### 3. Implement

Create the add-on directory with the full file set (see [Add-on Structure](Add-on-Structure)). Follow the jellyfin add-on as the canonical LSIO reference. LSIO-based pattern: [Dockerfile Pattern](Dockerfile-Pattern) + [Startup Scripts and Templates](Startup-Scripts-and-Templates) + [Add-on Manifest Reference](Add-on-Manifest-Reference).

### 4. Lint first (fast feedback)

Commit and push — the lint workflow runs on all PRs and is much faster than the build:

- **shellcheck** — bash script analysis
- **shfmt** — `shfmt -i 4 -ci -bn -sr` (4-space indentation)
- **hadolint** — Dockerfile best practices
- **prettier** — JSON (2-space), YAML (2-space), Markdown (padded tables)
- **gitleaks** — secret detection

Run locally before pushing:

```bash
shellcheck <script>.sh
shfmt -i 4 -ci -bn -sr -d <script>.sh
npx prettier@3 --check <files>
```

### 5. Build test

The PR workflow test-builds the image on the self-hosted runner (native architecture, no push). Add-on changes must include a version bump if Home Assistant should pull them (see [Updater Pipeline](Updater-Pipeline)).

### 6. Merge

Once lint + build pass, merge the PR. The builder on `master` builds multi-arch images and pushes them to `ghcr.io/rezusnet/<addon>-{arch}` (see [CI Workflows](CI-Workflows)).

### 7. Verify

Install the add-on from the HA add-on store and verify: it starts without errors, the web UI is reachable (ingress or port), configuration options work, and the health check passes.

## Adding an LSIO-based add-on

Most add-ons here wrap a [LinuxServer.io](https://linuxserver.io) image — the pattern is identical across them; the differences are port number, S6 service name, health-check endpoint and config options. Checklist:

1. Directory with the [standard file set](Add-on-Structure) (manifest: `config.yaml`).
2. `build.json` pinned to the LSIO image (or `{arch}-latest` with `tag_strategy: lsio-latest`).
3. 6-section Dockerfile ([Dockerfile Pattern](Dockerfile-Pattern)) with health check.
4. `99-run.sh` startup script ([Startup Scripts and Templates](Startup-Scripts-and-Templates)) — use the `env_vars` TSV pattern.
5. `updater.json` with the right [tag strategy](Updater-Pipeline).
6. `translations/en.yaml` covering every schema key and port.
7. `apparmor.txt` if the add-on uses privileged/device/mount features (profile name = slug!).
8. `README.md` (intro), `DOCS.md` (full docs incl. Configuration table), `icon.png` 128×128, `banner.svg`.

## Adding a non-LSIO add-on

Non-LSIO add-ons either use the native Home Assistant base image or the `ha_entrypoint.sh` CMD pattern. Key differences from LSIO:

- no `ha_lsio.sh` patch
- `init` in `config.yaml` must match the process model: `true` when the startup script `exec`s a foreground daemon, `false` when `ha_entrypoint.sh` backgrounds it and keeps the container alive (see [Startup Scripts and Templates](Startup-Scripts-and-Templates))
- pin non-HA base stages (never floating `alpine:3`)

## Commit convention

- descriptive commit messages, one add-on per commit preferred
- `[nobuild]` prefix skips CI builds (reserved for CI bot)
- changes flow through PRs — no direct pushes to `master`
