# Troubleshooting

## Add-on users

| Symptom | Where to look |
| --- | --- |
| AppArmor load errors at start | Invalid profile syntax or denied operations in `apparmor.txt` | The Supervisor rewrites mismatched profile names to the slug; check the profile rules, not the name |
| Configuration tab shows raw keys like `data_location` instead of labels | The add-on has no `translations/en.yaml` yet — translations ship with the current pattern; check for an update |
| Documentation tab content looks thin | Full per-add-on docs live in each add-on's `DOCS.md` (the Documentation tab); repository-wide guides are on this wiki |
| Add-on never updates | See the [Updater Pipeline](Updater-Pipeline) troubleshooting table (paused flags, unpublished tags, `[nobuild]`) |
| Port fields in the Network tab have no effect | The add-on runs with `host_network: true` — ports are fixed on the host; check the add-on's DOCS.md Ports section for the actual ports |
| Permission errors writing to `data_location` (e.g. `/share/...`) with non-zero `PUID`/`PGID` | `chown -R <PUID>:<PGID>` the target folder, or keep PUID/PGID at the defaults |

## Add-on developers

| Symptom | Cause | Fix |
| --- | --- | --- |
| Add-on exits seconds after "Everything started" | `init: true` with a backgrounded daemon and no PID-1 keep-alive | Set `init: false`, or `exec` the daemon in foreground from `99-run.sh` (see [Startup Scripts and Templates](Startup-Scripts-and-Templates)) |
| `env_vars` crash (`Cannot index array with string`, exit 5) | Word-splitting the JSON list in a `for` loop | Use the TSV pattern from [Startup Scripts and Templates](Startup-Scripts-and-Templates) |
| Environment variables not visible in the service | `export` inside a cont-init script doesn't cross processes | Write to `/run/s6/container_environment/` or export in the service `run` file |
| Local change not reaching installed add-ons | No version bump — HAOS only pulls newer versions | Increment `build_suffix` in `updater.json` + `config.yaml` version (see [Updater Pipeline](Updater-Pipeline)) |
| Build not triggered by your push | Builder watches `config.*` paths only | Include a `config.yaml` change (the version bump covers this) |
| Supervisor logs "uses legacy map type 'addon_config'" | Deprecated mapping names (2026.07) | Harmless warning; new add-ons should use `app_config` (see [Add-on Manifest Reference](Add-on-Manifest-Reference)) |
| Lint failures in CI | Style drift | Run the lint commands from [Development Setup](Development-Setup) locally before pushing |

Still stuck? [Open an issue](https://github.com/rezusnet/hassio-addons/issues) — include the add-on version, the add-on log (from the **Log** tab), and your Home Assistant version.
