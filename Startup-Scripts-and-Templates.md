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

### Applying `env_vars` correctly

The shared `env_vars` option (list of `{name, value}`) is applied with the TSV pattern — do **not** word-split the whole JSON list into a `for` loop (bashio/`bashio-standalone` return pretty-printed JSON, so each token like `{` or `"name":` gets fed to `jq` and under `set -e` the script aborts):

```bash
if bashio::config.has_value 'env_vars'; then
    bashio::log.info "Setting custom environment variables"
    while IFS=$'\t' read -r VAR_NAME VAR_VALUE; do
        [ -z "${VAR_NAME}" ] && continue
        export "${VAR_NAME}=${VAR_VALUE}"
        bashio::log.info "Set env var: ${VAR_NAME}"
    done < <(jq -r '(.env_vars // []) | .[] | [(.name // ""), (.value // "")] | @tsv' /data/options.json)
fi
```

(Reference implementations: `openbao`, `audiobookshelf`, `lightrag`, `opencode`, `rreading-glasses`.)

## Template modules

The `ARG MODULES="..."` line in the Dockerfile selects which cont-init modules are installed:

| Module | Purpose |
| --- | --- |
| `00-banner.sh` | Prints the add-on banner at startup |
| `01-custom_script.sh` | Runs user scripts from the add-on config folder |
| `00-global_var.sh` | Converts every add-on option (incl. `env_vars`) into environment variables, writes `/run/s6/container_environment`, `/..env`, injects exports into scripts |
| `00-local_mounts.sh` | Mounts `localdisks` (block devices; needs SYS_ADMIN/DAC_READ_SEARCH + AppArmor + devices) |
| `00-smb_mounts.sh` | Mounts `networkdisks` via CIFS (same capability requirements) |
| `00-smb_mounts.sh` / `00-local_mounts.sh` requirements | `privileged: [SYS_ADMIN, DAC_READ_SEARCH]`, matching `apparmor.txt` with `mount` rights, and the device nodes in `config.yaml` |

Other helpers: `90-dns_set.sh`, `91-universal_graphic_drivers.sh`, `99-custom_script.sh`, and `bashio-standalone.sh` (a bashio shim for images that ship no bashio library — note its `bashio::net.wait_for` argument order differs from real bashio).

> **Supply-chain note:** the modules fetch remaining scripts from `raw.githubusercontent.com/rezusnet/hassio-addons/master` at image-build time. That makes builds track the repository branch (intentional rolling behavior, but mutable). For reproducible builds the scripts would need to be vendored into the build context instead — tracked as a repository improvement. See [publishing and build-time trade-offs](Background-Publishing).

## apparmor.txt

Add-ons using `privileged`, `host_network`, devices or mounts ship a custom profile at the add-on root. Rules:

- **Name the profile after the add-on slug** (line 3). The Supervisor rewrites the profile name to the slug when loading, but a mismatched name is confusing and error-prone — keep it correct.
- Grant only what the add-on uses: mount features need `mount, umount, remount` + `capability sys_admin` + `capability dac_read_search`; network raw/bans need `capability net_admin`/`net_raw`.
- Start from an existing profile (e.g. `jellyfin/apparmor.txt`) and trim it to the add-on's real needs.
