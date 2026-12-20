# How to install the repository

## Prerequisites

- A Home Assistant OS / Supervised installation with the Supervisor (Home Assistant Container has no add-on support).

## Add the repository (one click)

[![Add repository on my Home Assistant](https://img.shields.io/badge/Add%20repository%20to%20my-Home%20Assistant-41BDF5?logo=home-assistant&style=for-the-badge)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Frezusnet%2Fhassio-addons)

## Add the repository manually

1. Open **Settings** > **Add-ons** > **Add-on Store** in Home Assistant.
2. Click the **⋯** menu (top right) and choose **Repositories**.
3. Paste the repository URL:

   ```text
   https://github.com/rezusnet/hassio-addons
   ```

4. Click **Add** — the repository add-ons appear in the store.
5. Install an add-on, configure its options (see its **Documentation** tab), and start it.

## Requirements

- Home Assistant OS / Supervised installation with the Supervisor (Home Assistant Container alone has no add-on support).
- Most add-ons are built for `amd64` and `aarch64`.
- Add-ons are published to `ghcr.io/rezusnet/<addon>-<arch>`; installation pulls pre-built images (no local build).

## Accessing an add-on

- **Ingress add-ons** get a sidebar entry in Home Assistant (recommended — no port exposure).
- Add-ons exposing `ports` are reachable at `<your-ip>:<host-port>`; check the add-on's **Documentation** tab.
