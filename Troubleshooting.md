# How to diagnose add-on problems

Goal-oriented fixes for the two audiences: add-on **users** (symptoms in Home Assistant) and add-on **developers** (the update pipeline and CI). Facts about the pipeline live in the [Updater Pipeline](Updater-Pipeline) reference.

## Prerequisites

- The add-on's log (**Log** tab in Home Assistant)
- The add-on version and your Home Assistant version

Every fix below assumes those are readable on demand.

## How to fix an add-on that misbehaves (users)

| Symptom | Where to look |
| --- | --- |
| Add-on exits seconds after "Everything started" | `init: true` with a backgrounded daemon and no PID-1 keep-alive — set `init: false`, or `exec` the daemon in foreground from `99-run.sh` (see [Startup Scripts and Templates](Startup-Scripts-and-Templates)) |
| `env_vars` crash (`Cannot index array with string`, exit 5) | Word-splitting the JSON list in a `for` loop — call `ha::env_vars` from the runtime module ([Startup Scripts and Templates](Startup-Scripts-and-Templates)) |
| Environment variables not visible in the service | `export` inside a cont-init script doesn't cross processes — write to `/run/s6/container_environment/` or export in the service `run` file |
| Configuration tab shows raw keys like `data_location` instead of labels | The add-on has no `translations/en.yaml` yet — translations ship with the current pattern; check for an update |
| Documentation tab content looks thin | Full per-add-on docs live in each add-on's `DOCS.md` (the Documentation tab); repository-wide guides are on this wiki |
| Port fields in the Network tab have no effect | The add-on runs with `host_network: true` — ports are fixed on the host; check the add-on's DOCS.md Ports section for the actual ports |
| Permission errors writing to `data_location` (e.g. `/share/...`) with non-zero `PUID`/`PGID` | `chown -R <PUID>:<PGID>` the target folder, or keep PUID/PGID at the defaults |

## How to fix update-pipeline problems (developers)

| Symptom                                         | Cause                                        | Fix                                                          |
| ----------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------- |
| Add-on not updated despite new upstream release | Docker tag not published yet                 | Will be retried next day; verify the tag on the registry       |
| Add-on not updated                              | `paused: true` in updater.json               | Set `paused: false`                                            |
| Add-on not updated                              | Missing `tag_strategy` in updater.json       | Add the required field (see the [Updater Pipeline](Updater-Pipeline) schema) |
| Version hops between release lines (e.g. 3.4 → 3.2 → 3.5) | Docker Hub `last_updated` ordering across branches | Set `minor_version` to the tracked line |
| `ls` counter appears to go *down* (e.g. `ls326` → `ls10`) | LinuxServer.io resets the `ls` suffix counter on major base-image switches | Cosmetic — Home Assistant offers the update (string comparison); the image is the current upstream build |
| `develop-*` version picked up for an LSIO add-on | Pre-2026-09 updater accepted `develop-` tags | Fixed in updater.sh; also filtered: `nightly-`, `-rc/-beta/-alpha/-dev/-pre`, python-style `rcN` suffixes |
| PR not created                                  | No version changes detected                  | Check `upstream_version` matches the latest upstream tag       |
| PR not created                                  | Workflow ran with `dry_run: true`            | Re-run without dry run                                         |
| Build not triggered after PR merge              | Commit message contains `[nobuild]`          | Remove `[nobuild]` prefix                                      |
| Build not triggered after PR merge              | Only non-config files changed                | Builder triggers on `config.*` path changes only               |
| Add-on users still on old version after your local fix | You forgot the version bump            | Increment `build_suffix` (see [Local build versioning](Updater-Pipeline)) |

## How to run the updater manually

Dry run (verbose, no changes pushed):

```bash
gh workflow run addons_updater.yaml -f dry_run=true -f verbose=true
```

For real:

```bash
gh workflow run addons_updater.yaml -f dry_run=false -f verbose=true
```

Locally (no GitHub Actions required):

```bash
DRY_RUN=true VERBOSE=true GITHUB_WORKSPACE=. GITHUB_OUTPUT=/dev/null \
    bash .github/scripts/updater.sh
```

Verification: the run prints one `Checking <slug>` line per add-on — `Already up to date`, an `Updating …` line, or a skip reason (paused / unpublished tag).

Still stuck? [Open an issue](https://github.com/rezusnet/hassio-addons/issues) — include the add-on version, the add-on log (from the **Log** tab), and your Home Assistant version.
