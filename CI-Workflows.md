# CI Workflows

All CI lives in `.github/workflows/`. Builds run on the repository's self-hosted runners; publishing targets `ghcr.io/rezusnet/<slug>-{arch}`.

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `onpush_builder.yaml` | push to `master`, plus `workflow_call`/`workflow_dispatch` | Detects changed add-ons (`scripts/addon.py --changed`) → sanitizes (CRLF→LF, chmod) → builds multi-arch images (`docker buildx`, amd64 + arm64) → pushes to GHCR → integration tests → appends a CHANGELOG entry (`[nobuild]` commits) → reverts on failure. `[nobuild]` in the commit message skips builds. |
| `onpr_check-pr.yaml` | pull requests to `master` | Runs repo lint (`scripts/lint.py --changed origin/master` — manifest, translations, icon, changelog, Dockerfile template references, build/updater metadata, AppArmor, version-bump + changelog rule) and test-builds images on the self-hosted runner (native architecture, no push). |
| `lint.yml` | push/PR/schedule | Super-Linter (`shellcheck`, `hadolint`, `markdownlint`, `gitleaks`, python tools) on changed files, the repository tooling tests (`pytest`), plus a dedicated shfmt job; weekly autofix PRs for formatting. |
| `addons_updater.yaml` | daily 03:00 UTC cron / manual | Runs the [Updater Pipeline](Updater-Pipeline): bumps versions, opens an auto-merged PR. |
| `codeql.yml` | push/PR/schedule | CodeQL on GitHub Actions workflows. |
| `scorecard.yml` | push/schedule | OpenSSF Scorecard security posture. |
| `daily_stale.yml` | weekly | Stale issue/PR management. |
| `weekly_crlftolf.yaml` | `workflow_call` / manual dispatch | Repo-wide CRLF→LF normalization (invoked by other workflows). |
| `on_issues.yml` | issue events | Adds triage headers to add-on `README.md` files. |

## Builder mechanics worth knowing

- Shared `.templates/` scripts reach an add-on build through a **named build context**: both workflows pass `templates=.templates` (`build-contexts:` on the PR build action, `--build-context templates=…/.templates` on the builder's `docker buildx build`), and the Dockerfiles `COPY --from=templates <script>` — see [Startup Scripts and Templates](Startup-Scripts-and-Templates). A local build uses the same flag: `docker buildx build --build-context templates=.templates -f <addon>/Dockerfile <addon>`.
- The build job pushes images to GHCR and the integration-test job then boots the freshly built images through the **container harness** (`.github/scripts/run_addon.py`): it stages the volume mappings and `options.json`, waits for the health endpoint declared by the image (`HEALTH_PORT`/`HEALTH_URL`, falling back to the first manifest port at `/`), asserts the mapped volumes exist, and prints container logs. The PR check runs it lenient (an unanswered health endpoint is a warning); the builder runs it `--strict` (health must answer when the image declares `HEALTH_PORT`, plus a 15 s stability check — add-ons whose default options cannot boot the app, mastodon and bookorbit, and the known-unverified qbittorrent endpoint are exempted in the harness and only need to stay up). `revert-on-failure` restores `master` if a stage fails.
- **Changed-add-on detection is driven by build-affecting files** (`config.*`, `Dockerfile*`, `build.*`, `rootfs/**`, `apparmor.txt`) via `scripts/addon.py --changed`; docs/translations-only edits do not trigger builds. A build-affecting change still needs a `config.yaml` version bump and a `CHANGELOG.md` entry — repo lint enforces both.
