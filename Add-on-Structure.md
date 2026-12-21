# Add-on Structure

Every add-on lives in its own folder at the repository root. The canonical file set (LSIO-based add-ons):

```text
<addon-name>/
├── config.yaml          # HA add-on manifest — see [Add-on Manifest Reference](Add-on-Manifest-Reference)
├── build.json           # Arch → base image mapping
├── Dockerfile           # 6-section build — see [Dockerfile Pattern](Dockerfile-Pattern)
├── updater.json         # Upstream version tracking — see [Updater Pipeline](Updater-Pipeline)
├── apparmor.txt         # Security profile (when the add-on needs privileged/device/mount access)
├── icon.png             # Add-on icon, 128×128 PNG (Supervisor does not read .svg)
├── banner.svg           # README hero banner (required unless a committed upstream banner asset is reused)
├── translations/
│   └── en.yaml          # Readable option/port labels for the Configuration tab
├── rootfs/
│   └── etc/
│       └── cont-init.d/
│           └── 99-run.sh   # Startup: dirs, env vars, data_location
├── DOCS.md              # Full documentation (Documentation tab) — see guidance below
├── README.md            # Short store introduction (Info tab) — see guidance below
└── CHANGELOG.md         # Version history (Changelog tab; written by CI)
```

| File | Role |
| --- | --- |
| `config.yaml` | Manifest consumed by the Supervisor |
| `build.json` | Base image per architecture |
| `Dockerfile` | 6-section image build |
| `updater.json` | Auto-update configuration |
| `translations/en.yaml` | Configuration-tab labels |
| `icon.png` / `banner.svg` | Store icon (128×128 PNG) / README banner |
| `apparmor.txt` | Security profile (privileged/device/mount add-ons) |
| `rootfs/etc/cont-init.d/99-run.sh` | Startup script |
| `README.md` / `DOCS.md` / `CHANGELOG.md` | Store intro / Documentation tab / version history |

This mirrors the official Home Assistant [file reference](https://developers.home-assistant.io/apps/reference/files/). CI enforces the set: the PR workflow runs the add-on linter and rejects missing files or unparsable manifests.

## README.md guidance

Keep `README.md` short, product-facing, and consistent across add-ons. Include:

- status badges: `Version`, `Ingress` when applicable, `Arch`, `Builder`, `Lint`
- a visual banner near the top (`banner.svg` is the default; reuse a committed upstream banner asset only when it is stable and redistributable)
- a one-paragraph description naming both the upstream project and the upstream Docker image
- a **Key features** list that leads with upstream app capabilities, then HA-specific wrapper features
- short installation/access steps plus a pointer to the **Documentation** tab for configuration details

Avoid README feature lists that only describe the HA wrapper, and never duplicate operational content here — it belongs in `DOCS.md`.

## DOCS.md guidance

`DOCS.md` is the full operational reference shown in the Home Assistant **Documentation** tab (Supervisor reads it straight from the add-on folder, so it stays in the repository — extended repository-level docs live on this wiki instead). Include, when applicable:

- `## Getting Started` with first-launch steps
- `## Configuration` with a full options table documenting **every** `schema` key, plus an example
- `## File Access`, `## Ports`, and app-specific setup sections
- a note on networking/privileges when the add-on uses `host_network`, `privileged`, devices or AppArmor (users see the warnings — explain them)
- `## Troubleshooting`
- `## Upstream Documentation`

`README.md` and `DOCS.md` complement each other: the README explains what the app is, `DOCS.md` explains how to run it in Home Assistant.

## icon.png

Every add-on **must** include an `icon.png`:

- the **native project artwork**, sourced from an authoritative upstream asset: the project's official site/press asset, the icon the upstream application itself serves (favicon/app icon), or a file from the upstream repository (e.g. `Logo/128.png` for \*arr apps). Never a placeholder, a redraw or a lookalike — when a running instance is available, verify provenance (e.g. pixel-compare against the icon it serves).
- **PNG format** — `icon.svg` is not rendered by the Home Assistant frontend, so it does not show in the store/app pages; rasterize to PNG.
- square, **128×128 minimum** (the fleet ships 128, 256 and 512; 256×256 RGBA is the preferred size for new icons).
- committed next to `config.yaml` and referenced as `icon: icon.png`.

## CHANGELOG.md

Newest version on top. Every release entry — **including the initial release of a new add-on** — embeds the **upstream application's actual release notes verbatim** (highlights, breaking changes, fixes, security notes, links), never a summary-with-link. The updater writes these on bumps (see [Updater Pipeline](Updater-Pipeline)); initial releases and **paused-updater add-ons** (e.g. authentik) embed the notes manually in the same format.

House format for an entry:

```markdown
## <version> (<date>)

Updated to upstream <APP> **<version>**:

<upstream release notes, verbatim — headings kept, links preserved>

[Full release notes](<upstream link>)

### Add-on packaging

<add-on-specific changes only, as a separate section>
```

The file starts with `<!-- markdownlint-disable -->` because entries mirror upstream notes verbatim; prettier skips it via `.prettierignore`. Do not hand-edit historical entries; run `backfill_changelog.py` to regenerate mechanical entries when needed.
