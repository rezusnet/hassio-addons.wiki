# CI Workflows

All CI lives in `.github/workflows/`. Builds run on the repository's self-hosted runners; publishing targets `ghcr.io/rezusnet/<slug>-{arch}`.

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `onpush_builder.yaml` | push to `master` touching `**/config.*`, plus `workflow_call`/`workflow_dispatch` | Detects changed add-ons → sanitizes (CRLF→LF, chmod) → manifest lint → builds multi-arch images (`docker buildx`, amd64 + arm64) → pushes to GHCR → integration tests → appends a CHANGELOG entry (`[nobuild]` commits) → reverts on failure. `[nobuild]` in the commit message skips builds. |
| `onpr_check-pr.yaml` | pull requests to `master` | Enforces changelog changes, runs the add-on linter, and test-builds images on the self-hosted runner (native architecture, no push). |
| `lint.yml` | push/PR/schedule | Super-Linter (`shellcheck`, `hadolint`, `markdownlint`, `gitleaks`) on changed files, plus a dedicated shfmt job; weekly autofix PRs for formatting. |
| `addons_updater.yaml` | daily 03:00 UTC cron / manual | Runs the [Updater Pipeline](Updater-Pipeline): bumps versions, opens an auto-merged PR. |
| `codeql.yml` | push/PR/schedule | CodeQL on GitHub Actions workflows. |
| `scorecard.yml` | push/schedule | OpenSSF Scorecard security posture. |
| `daily_stale.yml` | weekly | Stale issue/PR management. |
| `weekly_crlftolf.yaml` | `workflow_call` / manual dispatch | Repo-wide CRLF→LF normalization (invoked by other workflows). |
| `on_issues.yml` | issue events | Adds triage headers to add-on `README.md` files. |

## Builder mechanics worth knowing

- The builder copies the shared `.templates/` scripts into each add-on's build context before `docker buildx build` — see [Startup Scripts and Templates](Startup-Scripts-and-Templates).
- The build job pushes images to GHCR and the integration-test job then boots the freshly built images; `revert-on-failure` restores `master` if a stage fails.
- **Changed-add-on detection is driven by `config.*` paths** — changing only a `Dockerfile`, `rootfs/` file, or `build.json` alone will not trigger the builder; pair such changes with a `config.yaml` version bump (see [Updater Pipeline](Updater-Pipeline), "Local build versioning").

## Recommendation: migrate to the official multi-arch manifest flow

The official Home Assistant publishing docs now prefer a **generic multi-arch manifest** image (`image: ghcr.io/org/app`) over the per-arch `{arch}` placeholder naming (`ghcr.io/org/{arch}-app`). Both work — the `{arch}` form is documented as the compatibility fallback and is what this repo ships today.

Migrating means switching the builder from plain `docker buildx build` to the official [`home-assistant/builder` actions](https://github.com/home-assistant/builder) used by the [example app repository](https://github.com/home-assistant/apps-example/blob/main/.github/workflows/build-app.yaml):

1. `home-assistant/builder/actions/prepare-multi-arch-matrix` — derives the per-arch build matrix.
2. `home-assistant/builder/actions/build-image` — builds and pushes per-arch images (same tags as today, so nothing breaks).
3. `home-assistant/builder/actions/publish-multi-arch-manifest` — pushes the multi-arch manifest for the generic image name.

Then flip each `config.yaml` `image:` from `ghcr.io/rezusnet/<slug>-{arch}` to `ghcr.io/rezusnet/<slug>`. Benefits: the documented-preferred image reference, native-runner builds (no QEMU), and Cosign image signing via the actions' `id-token` (an OpenSSF Scorecard win). Not urgent — tracked as the recommended direction for the repository.
