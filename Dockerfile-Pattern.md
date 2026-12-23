# Dockerfile Pattern

All LSIO-based add-ons share a single 6-section Dockerfile. The builder injects `BUILD_*` arguments (arch, name, description, version, date, ref, repository) — see the [builder workflow](https://github.com/rezusnet/hassio-addons/blob/master/.github/workflows/onpush_builder.yaml).

## build.json

Maps architectures to pinned base images:

```json
{
  "build_from": {
    "aarch64": "lscr.io/linuxserver/<name>:arm64v8-<version>",
    "amd64": "lscr.io/linuxserver/<name>:amd64-<version>"
  }
}
```

- `tag_strategy: lsio-latest` add-ons keep `{arch}-latest` tags (never modified by the updater) — the tags **must** match the strategy (a pinned tag under `lsio-latest` silently freezes the app at that version).
- Other strategies are updated automatically by the [Updater Pipeline](Updater-Pipeline).
- Prefer pinned tags; floating tags (`:latest`) make builds unreproducible (the official docs also recommend pinning non-HA base stages, e.g. `alpine:3.22` instead of `alpine:3`).

## The 6 sections

```dockerfile
ARG BUILD_FROM
ARG BUILD_VERSION
FROM ${BUILD_FROM}

ARG BUILD_ARCH
ARG BUILD_VERSION

USER root

# --- Section 2: Modify Image ---
# S6 env vars + ha_lsio.sh patch + sed patches to svc-<name>/run

ENV S6_CMD_WAIT_FOR_SERVICES=0 \
    S6_CMD_WAIT_FOR_SERVICES_MAXTIME=0 \
    S6_SERVICES_GRACETIME=0

COPY --from=templates ha_lsio.sh /ha_lsio.sh
ARG CONFIGLOCATION="/config"
RUN chmod 744 /ha_lsio.sh && if grep -qr "lsio" /etc; then /ha_lsio.sh "$CONFIGLOCATION"; fi && rm /ha_lsio.sh

RUN \
    sed -i "s|contenv bash|contenv bashio|g" /etc/s6-overlay/s6-rc.d/svc-<NAME>/run && \
    sed -i "1a if [[ \"\$LOCATION\" = \"null\" || -z \"\$LOCATION\" ]]; then LOCATION=/config; fi" /etc/s6-overlay/s6-rc.d/svc-<NAME>/run && \
    sed -i "1a LOCATION=\$(bashio::config 'data_location')" /etc/s6-overlay/s6-rc.d/svc-<NAME>/run && \
    sed -i "s|/config|\$LOCATION|g" /etc/s6-overlay/s6-rc.d/svc-<NAME>/run && \
    sed -i "1a set +u" /etc/s6-overlay/s6-rc.d/svc-<NAME>/run

# --- Section 3: Install Apps ---
COPY rootfs/ /
RUN find . -type f \( -name "*.sh" -o -name "run" -o -name "finish" \) -print -exec chmod +x {} \;

ARG MODULES="00-banner.sh 01-custom_script.sh 00-local_mounts.sh 00-smb_mounts.sh"
COPY --from=templates ha_automodules.sh /ha_automodules.sh
RUN chmod 744 /ha_automodules.sh && /ha_automodules.sh "$MODULES" && rm /ha_automodules.sh

COPY --from=templates ha_autoapps.sh /ha_autoapps.sh
RUN chmod 744 /ha_autoapps.sh && /ha_autoapps.sh "" && rm /ha_autoapps.sh

# --- Section 4: Entrypoint ---
ENV S6_STAGE2_HOOK=/ha_entrypoint.sh
COPY --from=templates ha_entrypoint.sh /ha_entrypoint.sh
RUN chmod 755 /ha_entrypoint.sh
COPY bashio-standalone.sh /usr/local/lib/bashio-standalone.sh
RUN chmod 0755 /usr/local/lib/bashio-standalone.sh

# --- Section 5: Labels ---
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION
ENV BUILD_VERSION="${BUILD_VERSION}"
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="rezusnet (https://github.com/rezusnet)" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Add-ons" \
    org.opencontainers.image.authors="rezusnet (https://github.com/rezusnet)" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://github.com/rezusnet" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/master/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version="${BUILD_VERSION}"

# --- Section 6: Healthcheck ---
ENV HEALTH_PORT="<PORT>" \
    HEALTH_URL="/"
HEALTHCHECK \
    --interval=30s \
    --retries=5 \
    --start-period=60s \
    --timeout=25s \
    CMD curl -A "HealthCheck: Docker/1.0" -s -f "http://127.0.0.1:${HEALTH_PORT}${HEALTH_URL}" &>/dev/null || exit 1
```

Section contract:

| Section | Content | Contract |
| --- | --- | --- |
| 1 — Base image | `FROM ${BUILD_FROM}` via `build.json` | No hardcoded registry path that bypasses `build.json` |
| 2 — Modify image | LSIO S6 tweaks; the `sed` block makes the LSIO service read `data_location` | The fallback insertion precedes the `LOCATION=` insertion, otherwise the fallback rewrites itself |
| 3 — Install apps | `rootfs/` copy + shared template modules | Module list selected via `ARG MODULES` ([Startup Scripts and Templates](Startup-Scripts-and-Templates)) |
| 4 — Entrypoint | `ha_entrypoint.sh` as S6 stage-2 hook | `chmod 755` — a world-writable stage-2 hook is a lint smell |
| 5 — Labels | `io.hass.*` metadata + OCI labels | `io.hass.type=addon` (official examples use `app`; both accepted) |
| 6 — Healthcheck | `HEALTH_PORT`/`HEALTH_URL` probe | Must match the app's real listen address; `--interval=30s`. CI's container harness probes the same `HEALTH_PORT`/`HEALTH_URL` values |

The CI lint gate (hadolint) runs on every Dockerfile; see [Development Setup](Development-Setup).

## Non-LSIO add-ons

Add-ons not wrapping an LSIO image either use the native Home Assistant base image (`ghcr.io/home-assistant/{arch}-base`, pinned) with S6 services, or the `ha_entrypoint.sh` CMD pattern — key differences:

- no `ha_lsio.sh` patch
- `CMD ["/ha_entrypoint.sh"]` when using the entrypoint pattern
- the startup script manages the process lifecycle (foreground `exec` → `init: true`, background + keep-alive → `init: false`)
