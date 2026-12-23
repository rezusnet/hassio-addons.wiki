# How to add a new add-on (development walkthrough)

**Start here.** This page is the single entrypoint for adding an existing application to this repository as a Home Assistant add-on — the complete, compact path. Reference pages linked at the end only go deeper. Modifying an existing add-on? Jump to steps 6–9.

**Prerequisites:** a fork/clone of the repository, a GitHub account with push access, Docker available locally for testing, and an upstream application to package.

## 1. Pick the integration pattern

Decision rule: **never build from source when a maintained upstream image exists.**

| Upstream provides | Pattern | Examples | Update strategy |
| --- | --- | --- | --- |
| A [LinuxServer.io](https://docs.linuxserver.io/images/) image | LSIO wrap (S6 + template modules) | sonarr, jellyfin, qbittorrent | `lsio-latest` or `lsio-pinned` |
| Official **multi-arch** Docker images | direct wrap | audiobookshelf, openbao, bookorbit | `direct` |
| Official image with **variant-suffix** tags | suffixed wrap | valkey (`-alpine`), filebrowser (`-s6`) | `suffix` |
| Release **binaries only** (no image) | build in Dockerfile | opencode | `dockerfile` |

## 2. Plan

Open an issue specifying: upstream image (e.g. `lscr.io/linuxserver/sonarr`), web-UI port, ingress yes/no, required devices/privileges, config options, upstream release/tag conventions (does it cut RCs? multi-branch lines? suffix tags? — you'll need this in step 7).

## 3. Branch

```bash
git checkout master && git pull
git checkout -b add-<addon-name>
```

## 4. Scaffold

Create the folder with the standard file set (details & README/DOCS rules: [Add-on Structure](Add-on-Structure)):

```text
<addon>/
├── config.yaml        # manifest — step 5
├── build.json         # base image per arch — step 6
├── Dockerfile         # 6-section pattern — step 6
├── updater.json       # autoupdate — step 8
├── translations/en.yaml
├── icon.png (128×128) + banner.svg
├── apparmor.txt       # only if privileged/devices/mounts
├── rootfs/etc/cont-init.d/99-run.sh
├── README.md  DOCS.md  CHANGELOG.md
```

Copy the **jellyfin** add-on as the canonical starting point and rename.

## 5. Manifest (`config.yaml`)

Key fields (full reference: [Add-on Manifest Reference](Add-on-Manifest-Reference)):

```yaml
name: <Name>
version: "<upstream version>"      # tag the image is built from
slug: <addon-name>
description: >
  One paragraph: what the app does + what it packages.
arch: [aarch64, amd64]
homeassistant: 2024.1.0
image: ghcr.io/rezusnet/<slug>-{arch}
init: false                        # true ONLY if 99-run.sh execs a foreground daemon
ingress: true                      # web-UI apps; + ingress_port (real port, never 0)
panel_icon: mdi:<name>
panel_admin: true
watchdog: true                     # web-UI apps
map: [addon_config:rw, share:rw]   # valid types only; no :rw = read-only
options: {} / schema: {}           # every option in BOTH, documented in DOCS.md
```

Every `schema` key needs an `options` default, a `DOCS.md` Configuration row, and a `translations/en.yaml` label.

## 6. Build

Follow the 6-section Dockerfile ([Dockerfile Pattern](Dockerfile-Pattern)): `FROM ${BUILD_FROM}` via build.json → LSIO patches → modules → entrypoint → labels → **mandatory healthcheck** matching the app's real port. Pin every base image; never floating tags. Local build: `docker buildx build --build-context templates=.templates -f <addon>/Dockerfile <addon>` (the shared `.templates/` scripts arrive via the `templates` build context).

## 7. Feature picker

| App needs | Add |
| --- | --- |
| Sidebar web UI | `ingress: true` + `ingress_port` + `panel_icon`/`panel_admin` + `watchdog: true` |
| Direct port access | `ports` + `ports_description` (ignored under `host_network` — fixed ports then) |
| LAN discovery / raw sockets | `host_network: true` + justify in DOCS.md |
| User options | `options` + `schema` + DOCS.md table + translations labels |
| Secrets | schema type `password` |
| Data on disk | `data_location` option + `map: share:rw` (or `addon_config:rw` → `/config`) |
| Mount local disks / SMB | modules `00-local_mounts.sh`/`00-smb_mounts.sh` + `privileged: [SYS_ADMIN, DAC_READ_SEARCH]` + `apparmor.txt` (profile name = slug) + `devices` |
| Custom env vars | `env_vars` option, applied with the TSV pattern ([Startup Scripts](Startup-Scripts-and-Templates)) |
| GPU / media devices | `devices: [/dev/dri, …]` + `udev: true` + `video: true` |
| Timezone | `TZ: str?` option |

## 8. Seamless autoupdate (`updater.json`)

Three choices, one per line (full schema: [Updater Pipeline](Updater-Pipeline)):

```json
{
  "slug": "<addon>",
  "source": "github",
  "upstream_repo": "owner/repo",
  "tag_strategy": "direct",
  "upstream_version": "v1.2.3",
  "app_repo": "owner/app-repo",
  "app_name": "Human Name"
}
```

**Choice 1 — `source`** (where versions live): `github` (releases) · `github_tags` (plain tags) · `dockerhub` (`library/<name>` for official images; add `dockerhub_tag_filter`).

**Choice 2 — `tag_strategy`** (how image tags are built):

| Strategy | `build.json` behavior | Use when |
| --- | --- | --- |
| `lsio-latest` | stays `{arch}-latest` — never pin here | LSIO floating tags |
| `lsio-pinned` | `{arch}-<semver>`; add `config_extract: semver` for compound tags (`10.11.8ubu2404-ls30` → `10.11.8`) | LSIO versioned tags |
| `direct` | `<repo>:<version>` | upstream multi-arch images |
| `suffix` | `<repo>:<version><tag_suffix>` | variant tags (`-alpine`, `-s6`) |
| `dockerfile` | untouched; `BUILD_VERSION` build-arg | binaries built in the Dockerfile |

**Choice 3 — pins & flags** (all optional): `major_version: "8"` (major line) · `minor_version: "3.2"` (branch — multi-branch projects like haproxy/valkey NEED this) · `github_beta: true` only for deliberate pre-release tracking · `tag_keep_v: true` · `build_suffix: ".1"` for local rebuilds (auto-cleared on upstream bumps).

Guarantees you get: daily upstream check → tag-verified before commit → PR with real release notes → auto-merge → build + integration test. **Local fix?** Bump `build_suffix` (config version becomes e.g. `1.2.3.1`) so users actually receive it — never fake the upstream version.

## 9. Lint, PR, merge, verify

```bash
python3 scripts/lint.py                          # every add-on rule (manifest, translations, icon, changelog, Dockerfile, build/updater, AppArmor)
python3 scripts/lint.py --changed origin/master  # only touched add-ons, plus the version-bump / changelog-entry rule
python3 -m pytest -q                             # repository tooling tests (scripts/, tests/)
shellcheck <script>.sh                           # all bash
shfmt -i 4 -ci -bn -sr -d <script>.sh            # shell formatting
npx prettier@3 --check <changed files>           # yaml/json/md
```

The lint command is the same rules CI runs — a green `scripts/lint.py` plus the unit tests is the local pre-flight before pushing.

Push → CI lints + test-builds the image → merge → builder publishes `ghcr.io/rezusnet/<slug>-{arch}` (amd64 + aarch64) and appends the CHANGELOG entry → install from the store and verify: starts, UI reachable, options work, health check green.

Every config.yaml change must carry a version bump (your own edits: `build_suffix`). PRs only — never push to `master`.

## Commits

Descriptive messages, one add-on per commit preferred, `[nobuild]` prefix reserved for the CI bot.

## Deep dives

- [Add-on Structure](Add-on-Structure) — file set, README/DOCS rules, icons
- [Add-on Manifest Reference](Add-on-Manifest-Reference) — every field, legacy map types
- [Dockerfile Pattern](Dockerfile-Pattern) — full 6-section template
- [Startup Scripts and Templates](Startup-Scripts-and-Templates) — PID-1 model, `env_vars` pattern, modules, AppArmor
- [Updater Pipeline](Updater-Pipeline) — schema, strategies, versioning, troubleshooting
- [CI Workflows](CI-Workflows) — what runs when
- [Home Assistant Patterns](Home-Assistant-Patterns) — the current HA patterns checklist
- [Troubleshooting](Troubleshooting) — users' and developers' symptoms
