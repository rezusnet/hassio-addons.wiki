# Add-on Manifest Reference

`config.yaml` is the add-on manifest the Supervisor consumes. The complete official key list is in the [app configuration reference](https://developers.home-assistant.io/docs/add-ons/configuration/); this page documents the fields this repository uses and its consistency rules.

## Key fields used in this repo

| Field            | Value                                           | Notes                                               |
| ---------------- | ----------------------------------------------- | --------------------------------------------------- |
| `arch`           | `[aarch64, amd64]`                              | LSIO supports both                                  |
| `homeassistant`  | `2026.7.0`                                      | Minimum supported Home Assistant version. `2026.7.0` is the floor for the app-based mapping types (`app_config` / `all_app_configs` / `local_apps` need Supervisor 2026.07) |
| `init`           | `false` when `ha_entrypoint.sh` is the PID-1 keep-alive loop; `true` only when the startup script `exec`s a foreground process (docker-init then reaps/forwards signals) | Match the actual process model — see [Startup Scripts and Templates](Startup-Scripts-and-Templates) |
| `host_network`   | `true`                                          | For apps needing LAN discovery/raw sockets. **Disables the `ports`/`ports_description` blocks** — all ports sit directly on the host and cannot be remapped in the UI; document the fixed ports in DOCS.md |
| `ingress`        | `true`                                          | Web UI apps get a sidebar entry                     |
| `ingress_port`   | actual listen port                              | Must match the internal web port; never `0`         |
| `ingress_stream` | `true` only when a proxy layer needs TCP streaming | Omit when the app handles ingress directly      |
| `image`          | `ghcr.io/rezusnet/<name>-{arch}`                | GHCR image path (`{arch}` placeholder)              |
| `map`            | `[app_config:rw, media:rw, share:rw, ssl]`      | Standard HA folder mappings; without `:rw` a mapping is read-only. Current types: `app_config`, `all_app_configs`, `local_apps`, `homeassistant_config`, `media`, `share`, `ssl`, `backup`, `data`. Unknown types are silently ignored by the Supervisor |
| `panel_icon`     | `mdi:<icon-name>`                               | Top-level key for the sidebar icon (ingress add-ons) |
| `panel_admin`    | `true`                                          | Top-level key: restrict the panel to admin users    |
| `privileged`     | `[SYS_ADMIN, DAC_READ_SEARCH]`                  | Only the capabilities actually used; mount features need SYS_ADMIN + DAC_READ_SEARCH **and** a matching `apparmor.txt` |
| `watchdog`       | `true`                                          | For web-UI add-ons so the Supervisor restarts a hung service |

## Consistency rules

The manifest, scripts, and docs must agree:

- every option referenced by startup scripts must exist in both `options` and `schema`
- every `schema` key must be documented in `DOCS.md` → `## Configuration`
- `url` should point to the upstream project or official site, not this repository
- set `ingress_port` to the actual internal port the ingress proxy targets; never `0`
- `panel_icon` and `panel_admin` are **top-level** keys (same indent as `name`/`options`), not nested inside `options`
- set `homeassistant` explicitly to the minimum supported Home Assistant version
- `version` follows the [Updater Pipeline](Updater-Pipeline) rules: plain upstream semver, or upstream + `build_suffix` for local rebuilds

## Legacy map type note

`addon_config`, `all_addon_configs` and `addons` are the legacy names for `app_config`, `all_app_configs` and `local_apps` (deprecated in Supervisor 2026.07 — the Supervisor logs a warning but still accepts them). **This repo has migrated every add-on to the app-based names and pins `homeassistant: 2026.7.0`**, so repo lint rejects the legacy names; do not mix legacy and new names.

## Versioning specifics

- Standard upstream releases: 3-part semver (`1.2.3`), written by the updater.
- Local rebuilds: append the `build_suffix` counter (`1.2.3.1`, `2.19.12-r2`) — see [Updater Pipeline](Updater-Pipeline).
- `config_extract: semver` strips compound LSIO tags (`10.11.8ubu2404-ls30` → `10.11.8`).
