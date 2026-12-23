# Updater Pipeline

Facts about the auto-update system — schema, strategies and versioning rules. To run the updater or diagnose an update problem, see [Troubleshooting](Troubleshooting).

The auto-update system is a **universal, config-driven pipeline**. The CI script (`.github/scripts/updater.sh`) contains **zero add-on-specific logic** — every add-on customizes its behavior exclusively through its `updater.json` file. The full pipeline documentation previously lived in `.github/scripts/UPDATER.md` and in CONTRIBUTING.md; both are now consolidated on this page.

## How it works

| Stage | Actor | Trigger | What happens |
| --- | --- | --- | --- |
| 1 | `addons_updater.yaml` | Daily 03:00 UTC cron or manual dispatch | Runs `updater.sh` |
| 2 | `updater.sh` | Per `*/updater.json` | Fetches the latest upstream version, compares with the tracked version, writes `updater.json`, `config.yaml`, `build.json`, `CHANGELOG.md` (with the upstream application's actual release notes) |
| 3 | `peter-evans/create-pull-request` | Detected changes | PR on branch `updater/bump-YYYYMMDD`, auto-merged via `gh pr merge --squash --admin` once CI passes |
| 4 | `onpush_builder.yaml` | Merged `config.*` changes | Builds new images, pushes to GHCR (see [CI Workflows](CI-Workflows)) |

## updater.json schema

All fields optional unless marked **required**.

### Identity

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | string | `""` | Add-on directory name. Used in log messages and PR body (optional; the script falls back to the empty string). |
| `repository` | string | `""` | Cosmetic only — not read by the script. |

### Source configuration

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` **(required)** | string | `"github"` | Where to fetch the latest version: `github`, `github_tags`, or `dockerhub`. |
| `upstream_repo` **(required)** | string | `""` | Upstream repo in `owner/repo` format (GitHub) or `org/name` (Docker Hub). |
| `paused` | bool | `false` | `true` skips this add-on entirely. |

### Source-specific options

| Field | Type | Source | Description |
| --- | --- | --- | --- |
| `github_beta` | bool | `github`, `github_tags` | `true` fetches the single most recent tag **including pre-releases**. `false` (default) filters tags containing `rc`, `beta`, `alpha`, `dev`, `pre`, and tags starting with `nightly`, `develop` or `dev`. |
| `dockerhub_tag_filter` | string | `dockerhub` | Required substring in the Docker Hub tag name (e.g. `-alpine`). |

### Version pinning

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tag_strategy` **(required)** | string | `""` | How the Docker image tag is constructed — see below. |
| `tag_keep_v` | bool | `false` | Keep the `v` prefix from the upstream tag. |
| `tag_suffix` | string | `""` | Suffix appended to the tag (e.g. `-alpine`, `-s6`); used by the `suffix` strategy. |
| `major_version` | string | `""` | Pin to a major line (e.g. `"8"` → only `8.x.y`). |
| `minor_version` | string | `""` | Pin to a major.minor line (e.g. `"3.2"` → only `3.2.x`). **Use this for multi-branch projects** (HAProxy, Valkey): Docker Hub's `last_updated` ordering hops between actively maintained branches otherwise. Note the trade-off: releases outside the pinned line are skipped; moving to a different line is a deliberate `minor_version` change. |
| `config_extract` | string | `""` | `"semver"` extracts only `MAJOR.MINOR.PATCH` from a compound tag (`10.11.8ubu2404-ls30` → `10.11.8`). |
| `build_suffix` | string | `""` | Appended to the config version for local rebuilds — see below. |

### Metadata & changelog

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `upstream_version` | string | *(written)* | Last known upstream version (written by the updater). |
| `last_update` | string | *(written)* | ISO date of the last update check (written by the updater). |
| `app_repo` | string | `upstream_repo` | GitHub repo of the **application** the add-on packages — where release notes come from. Required for LSIO-based add-ons (their `upstream_repo` points at the image repo, which has no release notes). |
| `app_name` | string | repo name | Human-readable name for changelog entries. |
| `changelog_url` | string | *(none)* | Link template for apps without GitHub releases; `{version}` is replaced. |

## Tag strategies

| Strategy | `build.json` updated? | Tag format | Use case |
| --- | --- | --- | --- |
| `lsio-latest` | No (uses `:latest`) | `lscr.io/<repo>:{arch}-latest` | LSIO add-ons tracking the latest image. **`build.json` must say `{arch}-latest`** — a pinned tag under this strategy freezes the app at that version. |
| `lsio-pinned` | Yes | `lscr.io/<repo>:{arch}-<ver>` | LSIO add-ons with pinned version tags (pair with `config_extract: semver`). |
| `direct` | Yes | `<repo>:<ver>` | Direct multi-arch image reference. |
| `suffix` | Yes | `<repo>:<ver><suffix>` | Tags needing a suffix (`-alpine`, `-s6`). |
| `dockerfile` | No | N/A | Version embedded via the `BUILD_VERSION` build-arg. |

## Version computation

For each `tag_strategy` the updater derives two values from `upstream_version`:

| Strategy      | config.yaml version    | build.json tag                              | Example                                       |
| ------------- | ---------------------- | ------------------------------------------- | --------------------------------------------- |
| `lsio-latest` | Strip `v` prefix       | No change (`{arch}-latest`)                 | `4.0.17.2952` → config `4.0.17.2952`          |
| `lsio-pinned` | Extract semver `X.Y.Z` | `{prefix}:{arch}-{semver}`                  | `10.11.8ubu2404-ls30` → config `10.11.8`      |
| `direct`      | Strip `v` prefix       | `{prefix}:{tag_version}`                    | `v2.33.2` → config `2.33.2`, tag `2.33.2`     |
| `suffix`      | Strip `v` prefix       | `{prefix}:{tag_version}{tag_suffix}`        | `v2.63.2` → config `2.63.2`, tag `v2.63.2-s6` |
| `dockerfile`  | Strip `v` prefix       | No change (version via `BUILD_VERSION` arg) | `v1.14.28` → config `1.14.28`                 |

## Local build versioning (`build_suffix`)

A **local change** (script fix, config tweak) that requires Home Assistant to pull a new image needs a config version newer than the current one — while `upstream_version` stays untouched (the updater compares it against the latest upstream release; overwriting it breaks detection).

The mechanism is `build_suffix` in `updater.json`:

```json
{ "build_suffix": ".1", "upstream_version": "1.2.3", ... }
```

For `dockerfile`-strategy add-ons the Dockerfile derives the upstream download from `BUILD_VERSION`, which carries the suffix — the Dockerfile must strip it (opencode: `2.6.6.1` → release tag `v2.6.6`).

This produces config version `1.2.3.1` — greater than `1.2.3` (so HAOS pulls the image) and no conflict when upstream `1.2.4` releases (the updater still sees `1.2.4 > 1.2.3` and overwrites the suffix).

Rules:

- Upstream releases: plain 3-part semver, written by the updater.
- Local builds: increment the counter (`1.2.3.1` → `1.2.3.2`).
- Suffix style like `-r1`/`-r2` is also used (e.g. `semaphore`); keep it consistent per add-on.
- Non-semver upstream tags (`RELEASE.2026-04-17T00-00-00Z`) append the suffix directly.
- **The updater clears `build_suffix` on the next upstream bump** — the next local change starts again at the first revision.

### The legacy `-rc{n}` convention

Older documentation suggested manually editing `config.yaml` to `{upstream}-rc{n}` without touching `updater.json`. That still works for a quick one-off (the updater only acts when `upstream_version` changes, so an RC in config persists until the next upstream release), but **prefer `build_suffix`** — it keeps the local-rebuild state visible in `updater.json` and is cleared automatically.

## Files updated per add-on

| File           | Fields changed                    | When                                              | Notes |
| -------------- | --------------------------------- | ------------------------------------------------- | --- |
| `updater.json` | `upstream_version`, `last_update` | Every version change                              | `build_suffix` is cleared |
| `config.yaml`  | `version`                         | Every version change                              | Clean upstream version |
| `build.json`   | `build_from` tags                 | `lsio-pinned`, `direct`, `suffix` strategies only | Untouched for `lsio-latest` / `dockerfile` |
| `CHANGELOG.md` | New `## version (date)` heading   | Every version change                              | Upstream release notes |

## Tag acceptance and version derivation

The rules that decide whether an upstream tag is an acceptable release (pre-release filters, `develop-`/`nightly` exclusion, `major_version`/`minor_version` pins, Docker Hub tag filters, slash-prefixed tag normalisation) and how a tag becomes `config.yaml` / image-tag versions (`config_extract: semver`, `tag_keep_v`, `build_suffix`) live in **`.github/scripts/tag_policy.py`**. `updater.sh` owns only the I/O — API calls, registry verification and file writes — and calls the module's `filter` / `derive` commands; `release_notes.py` imports its `app_version`.

## Tag verification

Before committing an update, the updater verifies the Docker image tag exists on the registry:

| Registry   | Preferred                                                | Fallback (no skopeo)                                    | Notes |
| ---------- | -------------------------------------------------------- | ------------------------------------------------------- | --- |
| Any        | `skopeo inspect docker://<image>:<tag>`                  | —                                                       | Used whenever skopeo is installed |
| GHCR       | Manifest API (`/v2/<repo>/manifests/<tag>`)              | Token-authenticated curl                                | All manifest Accept types offered |
| Docker Hub | Tag list API (`/v2/repositories/<repo>/tags/<tag>`)      | Same API                                                 | `docker.io/` prefix stripped; `library/` added for official images |

If the tag does not exist yet (source released, image not published), the add-on is **skipped** and retried the next day — this prevents build failures from missing base images.

## Changelog generation

On every version bump the updater writes a `CHANGELOG.md` entry containing the **upstream application's actual release notes** (fetched from GitHub releases, headings demoted, bodies trimmed at ~3500 chars, with a *Full release notes* link):

* Application version changed (e.g. `1.5.5-ls352` → `1.5.6-ls353`) — full upstream notes.
* LSIO image rebuild only (`-lsNNN` bump, same app version) — one-line "rebuild, no application changes" entry.
* No release notes available — mechanical line plus an *Upstream release notes* link (e.g. HAProxy, which announces on the mailing list).

**Initial releases and paused add-ons** are not covered by the updater (it only handles bumps): the initial release entry of a new add-on, and every bump of a `paused` add-on (e.g. authentik, pinned for version lockstep), embed the upstream notes manually in the same format — see [Add-on Structure](Add-on-Structure).

`CHANGELOG.md` files start with `<!-- markdownlint-disable -->`: entries mirror upstream notes verbatim, so markdown style rules are intentionally disabled (prettier skips them too via `.prettierignore`). `.github/scripts/release_notes.py` implements the lookup; `.github/scripts/backfill_changelog.py` is an idempotent one-shot that rewrites historical mechanical entries:

```bash
GH_TOKEN=$(gh auth token) python3 .github/scripts/backfill_changelog.py [--dry-run] [--only SLUG]
```
