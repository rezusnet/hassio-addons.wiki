# Background: publishing and build-time trade-offs

Why this repository publishes add-on images the way it does, which alternatives were considered, and what a migration away from those choices would involve. For the current facts, see [CI Workflows](CI-Workflows) and the [patterns checklist](Home-Assistant-Patterns).

## Why per-arch image names (`{arch}`) instead of a multi-arch manifest?

The official Home Assistant docs now prefer a generic multi-arch manifest image (`ghcr.io/org/app`) resolved via a manifest list; the `{arch}` placeholder form (`ghcr.io/org/{arch}-app`) remains a documented, fully supported compatibility fallback. This repository ships the fallback form.

The reason is historical and mechanical: the builder is a custom `docker buildx` pipeline on self-hosted runners, deeply integrated with the changelog automation, the manifest lint and the template-copy steps. Migrating to the official flow means replacing the build job with the `home-assistant/builder` actions — `prepare-multi-arch-matrix`, then per-arch `build-image`, then `publish-multi-arch-manifest` — and flipping every `config.yaml` `image:` to the generic name. Nothing about the add-on manifests themselves changes; users keep receiving updates because the per-arch tags keep being published alongside the new manifest.

What the migration would buy: the docs-preferred image reference, native-runner builds instead of QEMU emulation for the second architecture, and Cosign image signing via the actions' OIDC `id-token` (an OpenSSF Scorecard signal). Why it hasn't happened yet: the current pipeline works, is tested daily by real updates, and the fallback naming is explicitly supported — the change is an infrastructure rewrite in exchange for conformance and signing, not for user-visible features.

## Why `io.hass.type=addon` and not `app`

The official example repositories label images `io.hass.type=app`, reflecting the add-on → apps rename. The Supervisor does not validate this label for add-on containers (it only uses the label to recognize its own landing-page container), so the established `addon` value keeps working. All 23 Dockerfiles here still set `addon`; changing it is cosmetic and has been deliberately deferred to avoid churn across every image for zero user-visible effect.

## Why `.templates` scripts are fetched from `master` at image-build time

The shared template modules install themselves by downloading the remaining scripts from `raw.githubusercontent.com/.../master` during the image build. This is an intentional rolling behavior: template improvements propagate to every add-on on its next rebuild without touching 23 Dockerfiles. The trade-off is reproducibility — a rebuild is not guaranteed to produce the same image as the same commit did last month, and the supply chain depends on the repository's own branch state rather than a pinned revision. The alternative is vendoring the scripts into each build context (the CI already copies the five entry scripts); that trades the rolling convenience for reproducibility. Neither is wrong; the current choice optimizes for maintenance cost across 23 add-ons.
