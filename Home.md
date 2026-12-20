# HA Add-ons by rezusnet — Wiki

Welcome to the documentation wiki for the [rezusnet/hassio-addons](https://github.com/rezusnet/hassio-addons) Home Assistant add-on repository.

This wiki carries the **extensive documentation** for the repository. The repository itself stays lean: each add-on folder keeps only the files Home Assistant needs (`README.md`, `DOCS.md`, `CHANGELOG.md`, manifests) plus a pointer here. The in-repo [CONTRIBUTING.md](https://github.com/rezusnet/hassio-addons/blob/master/CONTRIBUTING.md) is a short summary that points back to these pages.

The docs are organized by [Diátaxis](https://diataxis.fr/) type — what you are **doing** vs **understanding**, and whether you are **learning** or **applying**:

## How-to guides — get a task done

*Adding or modifying an add-on? **[How to add a new add-on](Development-Setup)** — the single entrypoint: integration pattern, scaffold, features, autoupdate recipe, lint, merge.*

- [How to install the repository](Installation)
- [How to add a new add-on (development walkthrough)](Development-Setup)
- [How to diagnose add-on problems](Troubleshooting)

## Reference — look up the facts

- [Add-on Catalog](Add-on-Catalog) — what's in the repository
- [Add-on Structure](Add-on-Structure) — the required file set and doc-file rules
- [Add-on Manifest Reference](Add-on-Manifest-Reference) — every `config.yaml` field this repo uses
- [Dockerfile Pattern](Dockerfile-Pattern) — the 6-section build template
- [Startup Scripts and Templates](Startup-Scripts-and-Templates) — PID-1 model, template modules, AppArmor
- [Updater Pipeline](Updater-Pipeline) — `updater.json` schema, tag strategies, versioning
- [CI Workflows](CI-Workflows) — what runs, when, on which trigger
- [Home Assistant Patterns](Home-Assistant-Patterns) — the rules an add-on must satisfy

## Explanation — understand the why

- [Background: publishing and build-time trade-offs](Background-Publishing) — why per-arch images, why rolling templates, what a multi-arch migration involves

## Where to go first

- **Using an add-on?** [Installation](Installation), then the add-on's **Documentation** tab in Home Assistant; problems → [Troubleshooting](Troubleshooting).
- **Packaging an app?** [How to add a new add-on](Development-Setup).
- **Wondering why something is the way it is?** [Background: publishing and build-time trade-offs](Background-Publishing) and [Home Assistant Patterns](Home-Assistant-Patterns).
