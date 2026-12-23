# Home Assistant Add-on Patterns

The rules an add-on in this repository must satisfy, mapped to the current Home Assistant add-on ("apps") conventions from the [official app developer documentation](https://developers.home-assistant.io/apps/) (Home Assistant now calls add-ons **apps**; the YAML keys, folders and Supervisor internals are unchanged). This page is the checklist every add-on here must satisfy; [Development Setup](Development-Setup) explains how to implement each item in this repo's LSIO-based style. The publishing decisions behind some of these rules are discussed in [publishing and build-time trade-offs](Background-Publishing).

## Repository level

| Pattern | Requirement | Status in this repo |
| --- | --- | --- |
| Repository config | `repository.yaml` at the repo root (`name` required; `url`, `maintainer` optional). `repository.json` is legacy but still read by the Supervisor. | ✅ `repository.yaml` |
| Pre-built images | Publish pre-built images to a registry and reference them via `image:` in each add-on's `config.yaml` — never ship locally built images for daily use. | ✅ `ghcr.io/rezusnet/<slug>-{arch}` |
| Image naming | The official docs prefer a **generic multi-arch manifest** image name (`ghcr.io/org/app`) resolved via a manifest list; the `{arch}` placeholder name (`ghcr.io/org/{arch}-app`) is documented as a supported compatibility fallback. | ⚠️ Uses the supported `{arch}` fallback (per-arch images). Migrating to multi-arch manifests requires switching the builder to the official [`home-assistant/builder` actions](https://github.com/home-assistant/builder) (`prepare-multi-arch-matrix` → `build-image` → `publish-multi-arch-manifest`); tracked as a recommendation in [CI Workflows](CI-Workflows). |
| Image signing | Official publishing workflow signs images with Cosign (OIDC `id-token`). | ❌ Not signed; recommendation only. |

## Add-on folder level

Required/expected files per the official [file reference](https://developers.home-assistant.io/apps/reference/files/):

| File | Requirement | Notes |
| --- | --- | --- |
| `config.yaml` | Required. Full key reference in [Add-on Manifest Reference](Add-on-Manifest-Reference). | |
| `Dockerfile` | Required when building images. | See [Dockerfile Pattern](Dockerfile-Pattern). |
| `build.json` | Optional; used here for base-image pinning and arch mapping. | |
| `README.md` | Short introduction shown on the store page — what the app does and why. No operational content. | |
| `DOCS.md` | The documentation shown on the **Documentation** tab. Must cover install/setup, **every option**, external integrations, known limitations, support and license info, and justify extra privileges (`host_network`, `privileged`, …). | Stays **in the repo** — Supervisor reads it from the add-on folder; extended repository-level docs live on this wiki instead. |
| `CHANGELOG.md` | Changes per version, newest on top. | Auto-written by the [Updater Pipeline](Updater-Pipeline) and builder; upstream release notes verbatim. |
| `icon.png` | PNG, square, **128×128** recommended. `icon.svg` is **not** read by the Supervisor. | |
| `logo.png` | Optional, ~250×100. | |
| `apparmor.txt` | Custom AppArmor profile; **name the profile after the add-on slug** (the Supervisor rewrites mismatched names on load, but keep them aligned). Required whenever the add-on uses `privileged`, `host_network`, devices or mount capabilities. | |
| `translations/en.yaml` | **Current pattern.** Gives the Configuration tab readable names/descriptions for every option and port label. Keys must match `schema` option keys and `ports` keys (`<port>/<proto>`, lowercase); list-of-map options expose their sub-keys via `fields:`. | ✅ Present in every add-on |

### translations/en.yaml format

```yaml
configuration:
  log_level:
    name: Log level
    description: How much detail to write to the log.
network:
  8080/tcp: Web interface (not needed with ingress)
```

## `config.yaml` patterns worth calling out

- `image:` set to the registry image; `version:` is the image tag (semver-ish, 3-part, or 4-part with a local `build_suffix` — see [Updater Pipeline](Updater-Pipeline)).
- `homeassistant:` pins the minimum supported Home Assistant version — `2026.7.0` for the app-based `map` types (`app_config`, `all_app_configs`, `local_apps` need Supervisor 2026.07).
- `host_network: true` **disables** the `ports`/`ports_description` blocks — never document port remapping for host-network add-ons; all ports are directly on the host.
- `ingress: true` + `ingress_port:` (the real internal port, never `0`); `ingress_stream` only when a proxy layer needs TCP streaming.
- `map:` uses the current mapping types (`app_config`, `all_app_configs`, `local_apps`, `homeassistant_config`, `media`, `share`, `ssl`, `backup`, …) — never the legacy `addon_config` / `all_addon_configs` / `addons` names. Invalid entries are **silently dropped** by the Supervisor — a typo'd mapping is a no-op.
- Privileges are minimal and justified in `DOCS.md`: prefer `devices` over `full_access`; `privileged` lists only the capabilities actually used (mount workflows need `SYS_ADMIN` + `DAC_READ_SEARCH` and a matching `apparmor.txt`).
- `watchdog: true` for web-UI add-ons so the Supervisor restarts a hung service.

## Ingress and `X-Forwarded-Prefix` (HA 2026.12+)

Since Home Assistant 2026.12, ingress requests carry `X-Forwarded-Prefix` (same value as the deprecated `X-Ingress-Path`, which is removed in 2027.12). This matters for add-ons whose web server or proxy builds **absolute URLs** from the ingress header:

- If your app reads `X-Ingress-Path` (or `HTTP_X_INGRESS_PATH`, `$http_x_ingress_path`), prefer `X-Forwarded-Prefix` and fall back for older HA releases; require `homeassistant: 2026.12.0` before trusting it.
- Watch for frameworks that auto-apply `X-Forwarded-Prefix` when a proxy is in the chain (Werkzeug `ProxyFix`, Spring Boot `framework` strategy, Laravel/Symfony trusted proxies) — behind an app-local nginx that rewrites paths, the new header can double the prefix. See the [official migration post](https://developers.home-assistant.io/blog/2026/12/09/ingress-path-deprecation/).
- Current status: no add-on in this repo reads `X-Ingress-Path`; the LSIO nginx layers here do not build absolute ingress URLs. Keep it that way; check on ingress-related bug reports after HA 2027 releases.

## Runtime patterns

- **Base images**: LSIO S6-overlay v3 images for LSIO add-ons; `ghcr.io/home-assistant/{arch}-base-*` for native add-ons. Never pin the floating `latest` HA base tag in committed Dockerfiles.
- **Bashio** for option parsing, logging and Supervisor API calls in startup scripts (bundled via `bashio-standalone.sh` on LSIO images).
- **S6 services** run the long-lived process from `rootfs/etc/services.d/<name>/run` (or the LSIO service), so the S6 restart loop applies; do **not** `exec` the daemon from a `cont-init.d` script.
- **No `X-Ingress-Path`/absolute-URL coupling** in web servers (see above).
- Runtime HA integration (option/env export, `env_vars`, `TZ`, secrets, required options) lives in the shared runtime module `ha_common.sh` — see [Startup Scripts and Templates](Startup-Scripts-and-Templates).

## Presentation patterns

- README = store introduction (badges, banner, one-paragraph upstream description, key features, pointer to the Documentation tab).
- DOCS.md = full operational reference (`Getting Started`, `Configuration` table for **every** schema option, `File Access`, `Ports`, `Troubleshooting`, `Upstream Documentation`).
- CHANGELOG.md = upstream release notes per version, newest first, backward-incompatible changes called out.

## References

- [Official apps documentation index](https://developers.home-assistant.io/apps/)
- [App configuration reference](https://developers.home-assistant.io/docs/add-ons/configuration/) (every `config.yaml` key)
- [App security](https://developers.home-assistant.io/docs/add-ons/security/) and the [security rating](https://developers.home-assistant.io/docs/add-ons/security-rating/)
- [Publishing apps](https://developers.home-assistant.io/docs/add-ons/publishing/)
- [Create and share a repository](https://developers.home-assistant.io/docs/add-ons/repository/)
