# Startup Scripts and Templates

Add-ons in this repo share a template system (`.templates/` at the repository root). The CI workflows pass `.templates/` as a named build context (`templates`) and the Dockerfile installs the scripts with `COPY --from=templates <script>`; at image build time `ha_automodules.sh` / `ha_autoapps.sh` install the configured init modules and packages.

## ha_entrypoint.sh — the PID-1 model

`ha_entrypoint.sh` (set as `S6_STAGE2_HOOK` on LSIO images or as `CMD` on non-LSIO ones) behaves differently depending on whether it is PID 1:

- **PID 1** (`init: false` in `config.yaml`): runs every `/etc/cont-init.d/*` script, then starts every `rootfs/etc/services.d/*/run` and `/etc/s6-overlay/s6-rc.d/*/run` in parallel restart loops (max 5 restarts), then keeps the container alive in a `sleep infinity` loop with a SIGTERM trap.
- **Not PID 1** (`init: true`, i.e. docker-init is PID 1): runs the cont-init scripts and then exits — the container lives only if one of those scripts **execs a foreground process**.

Consequences to design around:

- **`init: true` is only correct when `99-run.sh` ends in `exec <daemon>`** (foreground). A backgrounded daemon followed by a script return leaves the container without a keep-alive owner — the correct setting is `init: false` in that case.
- **`export` inside a cont-init script does not propagate** to S6 services (each script runs in its own child process). To hand variables to the service, write them where the service reads them (`/run/s6/container_environment/`), or export inside the service `run` file itself.
- A failing init script logs an error but does not stop the entrypoint — for fatal bootstrap errors use `bashio::exit.nok` **and** make the service `run` file detect the missing prerequisites. Consider `watchdog: true` in `config.yaml` for web-UI add-ons.

## 99-run.sh — the standard startup script

```bash
#!/usr/bin/env bashio
set -e

bashio::log.info "Starting <Name> add-on initialization"

LOCATION="$(bashio::config 'data_location')"

if bashio::config.has_value 'TZ'; then
  TZ_VAL="$(bashio::config 'TZ')"
  export TZ="${TZ_VAL}"
  bashio::log.info "Timezone set to ${TZ}"
fi

mkdir -p "${LOCATION}/data"

bashio::log.info "Data location: ${LOCATION}"
```

### The runtime module: `ha_common.sh`

`ha_common.sh` (installed at `/usr/local/lib/ha_common.sh`) is the add-on's Home Assistant runtime integration — one module instead of per-script copies. `ha_entrypoint.sh` sources it, runs `ha::export_options` before cont-init, and loads `/run/ha.env` for every cont-init script and restarted service; each `99-run.sh` sources it too (`# shellcheck source=/dev/null` above the `.` line) and calls the helpers it needs:

| Helper | Purpose |
| --- | --- |
| `ha::export_options` | Export scalar manifest options and `env_vars` entries as environment variables (with `!secret` resolution), publish them to the s6 container environment, `/.env`, `/etc/environment` and `/run/ha.env`, and set `/etc/localtime` from `TZ`. No-op outside Supervisor-managed execution |
| `ha::apply_tz` | Export the `TZ` option and point `/etc/localtime` at it |
| `ha::env_vars` | Apply the `env_vars` option list with the TSV pattern (never word-split the pretty-printed JSON) |
| `ha::secret ENV OPTION [--length N] [--min N] [--file PATH]` | Resolve a secret: option value > persisted file > generated and persisted (600). Exports `ENV` |
| `ha::require OPTION "message"` | Abort startup when a required option is unset |
| `ha::option ENV OPTION [--bool1]` | Export one option under a chosen environment variable name (`--bool1` maps booleans to `1`/`0`) |
| `ha::load_env` | Source `/run/ha.env` (used by `ha_entrypoint.sh`) |

`99-run.sh` should contain only app-specific logic: no `env_vars` loops, no TZ blocks, no secret-generation functions.

## Template modules

The `ARG MODULES="..."` line in the Dockerfile selects which cont-init modules are installed:

| Module | Purpose |
| --- | --- |
| `00-banner.sh` | Prints the add-on banner at startup |
| `01-custom_script.sh` | Runs user scripts from the add-on config folder |
| `00-local_mounts.sh` | Mounts `localdisks` (block devices; needs SYS_ADMIN/DAC_READ_SEARCH + AppArmor + devices) |
| `00-smb_mounts.sh` | Mounts `networkdisks` via CIFS (same capability requirements) |
| `00-smb_mounts.sh` / `00-local_mounts.sh` requirements | `privileged: [SYS_ADMIN, DAC_READ_SEARCH]`, matching `apparmor.txt` with `mount` rights, and the device nodes in `config.yaml` |

Other helpers: `ha_common.sh` (runtime module, installed by the Dockerfile rather than a module), `90-dns_set.sh`, `91-universal_graphic_drivers.sh`, `99-custom_script.sh`, and `bashio-standalone.sh` (a bashio shim for images that ship no bashio library — note its `bashio::net.wait_for` argument order differs from real bashio).

> **Supply-chain note:** the modules fetch remaining scripts from `raw.githubusercontent.com/rezusnet/hassio-addons/master` at image-build time. That makes builds track the repository branch (intentional rolling behavior, but mutable). For reproducible builds the scripts would need to be vendored into the build context instead — tracked as a repository improvement. See [publishing and build-time trade-offs](Background-Publishing).

## apparmor.txt

Add-ons using `privileged`, `host_network`, devices or mounts ship a custom profile at the add-on root. Rules:

- **Name the profile after the add-on slug** (line 3). The Supervisor rewrites the profile name to the slug when loading, but a mismatched name is confusing and error-prone — keep it correct.
- Grant only what the add-on uses: mount features need `mount, umount, remount` + `capability sys_admin` + `capability dac_read_search`; network raw/bans need `capability net_admin`/`net_raw`.
- Start from an existing profile (e.g. `jellyfin/apparmor.txt`) and trim it to the add-on's real needs.
