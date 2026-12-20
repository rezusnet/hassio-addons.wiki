# HA Add-ons by rezusnet — Wiki

Welcome to the documentation wiki for the [rezusnet/hassio-addons](https://github.com/rezusnet/hassio-addons) Home Assistant add-on repository.

This wiki carries the **extensive documentation** for the repository: the add-on catalog, development guides, the auto-update pipeline, CI workflows, and the Home Assistant patterns the add-ons follow. The repository itself stays lean: each add-on folder keeps only the files Home Assistant needs (`README.md`, `DOCS.md`, `CHANGELOG.md`, manifests) plus a pointer here.

## Quick links

**Adding or modifying an add-on? Start here → [Development Setup](Development-Setup)** — the single entrypoint covering the whole path: integration pattern, scaffold, features, autoupdate recipe, lint, merge.

| Reference | Go to |
| --- | --- |
| Browse the available add-ons | [Add-on Catalog](Add-on-Catalog) |
| Install the repository | [Installation](Installation) |
| Fix a problem with an add-on | [Troubleshooting](Troubleshooting) |
| Understand the add-on folder layout | [Add-on Structure](Add-on-Structure) |
| Write `config.yaml` | [Add-on Manifest Reference](Add-on-Manifest-Reference) |
| Write a Dockerfile | [Dockerfile Pattern](Dockerfile-Pattern) |
| Work with startup scripts / `.templates` | [Startup Scripts and Templates](Startup-Scripts-and-Templates) |
| Understand version auto-updates | [Updater Pipeline](Updater-Pipeline) |
| Understand CI | [CI Workflows](CI-Workflows) |
| Check the HA patterns checklist | [Home Assistant Patterns](Home-Assistant-Patterns) |

## Contributing

Development happens on GitHub via pull requests. The **single entrypoint for development documentation is [Development Setup](Development-Setup)** — everything else is reference material behind it. The in-repo [CONTRIBUTING.md](https://github.com/rezusnet/hassio-addons/blob/master/CONTRIBUTING.md) is a short summary pointing back to the wiki.
