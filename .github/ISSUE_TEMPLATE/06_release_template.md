---
name: "Release"
about: "Checklist for creating a new OpenRiti release"
title: "Release: v<MAJOR>.<MINOR>.<PATCH>"
labels: "type/release"
type: Task
---

### Prerequisites

- [ ] `VERSION` file is set to the target release version in both **backstage-plugins** and **openriti** repos on the target branch (i.e., main/release-vMAJOR.MINOR) — if not, run **Prepare Next Version** ([backstage-plugins](https://github.com/openriti-platform/backstage-plugins/actions/workflows/prepare-next-version.yml) / [openriti](https://github.com/openriti-platform/openriti/actions/workflows/prepare-next-version.yml)) with `MAJOR`, `MINOR`, `PATCH` set to the target release version to create the bump PR
- [ ] `CHANGELOG.md` updated with all changes for this version on the target branch
- [ ] `build-and-test` passing on the target branch
- [ ] **Major/minor, or a prerelease that creates a release branch:** the observability community-module versions this release ships are published (bump `<module>/VERSION` in [ecosystem-modules](https://github.com/openriti-platform/ecosystem-modules)) and noted for the openriti `Release Orchestrator` module version inputs

All workflow dispatch triggers should be run from the **default branch (`main`)** of the respective repository. The workflows auto-resolve the correct target branch at runtime.

> **Module version inputs (openriti):** the observability module `*_version` inputs apply **only** to a run that creates the release branch. Passing them on a later `full` or `tag` run against an existing branch fails validation — to change pins, open a PR against the release branch that runs `hack/pin-observability-modules.sh`.

> **E2E gate (openriti):** every `Release Orchestrator` run is gated on the full e2e suite (~30 min) before the tag is created. To gate up front, cut the branch first with `action: branch`, then run `action: tag` — the gate is reused when the run targets the same commit, so it is not re-run; any new commit (a fix or backport) is gated afresh. `skip_e2e: true` bypasses the gate for declared emergencies only. See the [release guide](https://github.com/openriti-platform/openriti/blob/main/docs/contributors/release.md#e2e-release-gate).

> **Backstage image dependency:** the gate's UI leg installs Backstage from the `openriti-ui` image built by **backstage-plugins**, tagged with that repo's commit SHA. The gate resolves the backstage-plugins release branch (its name mirrors the openriti release branch) and pulls its branch-tip image. So **branch backstage-plugins first** (and let its `build-and-test` publish the image) before releasing openriti, but **tag backstage-plugins last** — only after the openriti tag succeeds — so the backstage-plugins release tag is only cut for a release that passed the gate. When no mirror branch exists (prereleases tag on `main`), the gate falls back to `latest-dev`. Note the gate only ever exercises a SHA-tagged image, whereas a real install resolves `.image.tag | default .Chart.AppVersion` — the semver tag created by backstage-plugins' `retag-image` job. A green gate therefore does not prove `openriti-ui:vMAJOR.MINOR.PATCH` exists, which is why the **Tag backstage-plugins** step verifies it explicitly.

> **Observability module versions (openriti):** `main` installs `0.0.0-latest-dev` community modules. Whenever the `Release Orchestrator` creates a release branch, pass `logs_opensearch_version`, `tracing_opensearch_version`, `metrics_prometheus_version`, `events_otel_collector_version`, `logs_openobserve_version`, and `finops_opencost_version` — the branch job pins them on the new branch and the e2e gate tests those pins. Patch releases keep the branch's pins; to change one, follow the module step under **Patch Release → Release openriti** before running the orchestrator. See the [release guide](https://github.com/openriti-platform/openriti/blob/main/docs/contributors/release.md#default-observability-module-versions).

---

### Major/Minor Release

1. **Branch backstage-plugins**
   - [ ] Run [**Release Orchestrator**](https://github.com/openriti-platform/backstage-plugins/actions) — `action: branch`, `MAJOR`, `MINOR`, `PATCH` (creates the release branch only — no tag yet)
   - [ ] Wait for `build-and-test` on the new branch to finish publishing the `openriti-ui` image — the openriti e2e gate's UI leg pulls this branch-tip image

2. **Release openriti**
   - [ ] Run [**Release Orchestrator**](https://github.com/openriti-platform/openriti/actions) — `action: full`, `MAJOR`, `MINOR`, `PATCH`, and the observability module `*_version` inputs (creates the release branch with the module versions pinned, runs the e2e gate against the backstage-plugins branch image, and tags the release)
   - [ ] Verify the [draft release](https://github.com/openriti-platform/openriti/releases) is created

3. **Tag backstage-plugins** — only after the openriti tag succeeds
   - [ ] Run [**Release Orchestrator**](https://github.com/openriti-platform/backstage-plugins/actions) — `action: tag`, `MAJOR`, `MINOR`, `PATCH` (tags the release branch cut in step 1)
   - [ ] **Approve the `npm-publish` environment** when the [release run](https://github.com/openriti-platform/backstage-plugins/actions/workflows/release.yml) reaches _Waiting_ — roughly 15 min after the tag, since `build` runs first. Nothing is published, and no OIDC token is minted, before a required reviewer approves.
   - [ ] Confirm the run went green through `retag-image`, then verify the portal image exists: `docker buildx imagetools inspect ghcr.io/openriti-platform/openriti-ui:vMAJOR.MINOR.PATCH` — `retag-image` needs `publish-npm`, so an unapproved or failed publish leaves the already-tagged openriti release pulling an image that does not exist.

4. **Update docs** (on [website](https://github.com/openriti-platform/website))
   - [ ] Ensure the upgrade guide for this release (`docs/platform-engineer-guide/upgrades/v<PREV_MINOR>-to-vMAJOR.MINOR.mdx`) documents all breaking changes and migration steps — it is frozen into the snapshot in the next step
   - [ ] Create a new doc version snapshot: `npm run docusaurus docs:version vMAJOR.MINOR.x`
   - [ ] Scaffold the next version's upgrade guide in `docs/`: `npm run docs:init-upgrade-guide` (creates `docs/platform-engineer-guide/upgrades/vMAJOR.MINOR-to-vMAJOR.MINOR+1.mdx` from a template and wires it into the sidebar/overview; runs only for stable minors, so it is a no-op for prereleases)
   - [ ] Update version constants in the new `versioned_docs/version-vMAJOR.MINOR.x/_constants.mdx`, including the observability module keys (`logsOpensearchModule`, `tracingOpensearchModule`, `metricsPrometheusModule`, `eventsOtelCollectorModule`, `finOpsOpenCostModule`) set to the versions pinned on `release-vMAJOR.MINOR` — print them with `hack/pin-observability-modules.sh --check --ref upstream/release-vMAJOR.MINOR` from an openriti `main` checkout
   - [ ] Update `docusaurus.config.ts` (lastVersion, announcementBar, versions map)
   - [ ] Update `docs/changelog.md` and `versioned_docs/version-vMAJOR.MINOR.x/changelog.md`
   - [ ] Update `docs/releases/release-and-support-process.md` (supported versions, latest patch)
   - [ ] If prereleases were done for this version, remove any prerelease doc version snapshots (e.g., `versioned_docs/version-vMAJOR.MINOR.x-rc.*`)
   - [ ] Prune old doc versions to the latest four — `./scripts/clean-versions.sh`, then remove the pruned entries from the `versions` map in `docusaurus.config.ts` by hand ([Removing Old Versions](https://github.com/openriti-platform/website#removing-old-versions))
   - [ ] Submit a PR to `website` with all changes (keep open)

5. **Publish release and merge docs PR**
   - [ ] Publish the [draft release](https://github.com/openriti-platform/openriti/releases)
   - [ ] Merge the docs PR in `website`

---

### Patch Release

The release branches already exist in both repos, so backstage-plugins is not re-branched — but it is still tagged **after** openriti, and its branch-tip `openriti-ui` image is what the openriti e2e gate pulls.

Release lines cut before the rename (v1.3 and older) still publish the portal image as `ghcr.io/openchoreo/openchoreo-ui`. Use that name in the image check below when patching one of those lines.

1. **Prepare backstage-plugins release branch**
   - [ ] Confirm the patch commits are on the backstage-plugins `release-vMAJOR.MINOR` branch and its `build-and-test` is green (its branch-tip `openriti-ui` image is what the openriti e2e gate pulls)

2. **Release openriti**
   - [ ] If an observability module version must change for this patch, first merge a PR against `release-vMAJOR.MINOR` (the orchestrator rejects module version inputs for an existing release branch). From an openriti checkout:

     ```sh
     git fetch upstream
     git switch -c pin-observability-modules-vMAJOR.MINOR upstream/release-vMAJOR.MINOR
     # Rewrites every file that pins the module (--help lists them)
     hack/pin-observability-modules.sh --<module>-version X.Y.Z
     # Fails if anything is unpinned, otherwise prints the pinned versions
     hack/pin-observability-modules.sh --check
     git commit -s -am "chore: pin observability-<module> X.Y.Z on release-vMAJOR.MINOR"
     ```

     Release lines cut before the script existed (v1.2 and older) don't have it — use the `git grep` commands in the [release guide](https://github.com/openriti-platform/openriti/blob/main/docs/contributors/release.md#default-observability-module-versions) to list the lines to edit by hand.

   - [ ] Run [**Release Orchestrator**](https://github.com/openriti-platform/openriti/actions) — `action: full`, `MAJOR`, `MINOR`, `PATCH` (runs the e2e gate against the backstage-plugins branch image, then pushes a tag to the existing release branch)
   - [ ] Verify the [draft release](https://github.com/openriti-platform/openriti/releases) is created

3. **Tag backstage-plugins** — only after the openriti tag succeeds
   - [ ] Run [**Release Orchestrator**](https://github.com/openriti-platform/backstage-plugins/actions) — `action: tag`, `MAJOR`, `MINOR`, `PATCH` (pushes a tag to the existing release branch)
   - [ ] **Approve the `npm-publish` environment** when the [release run](https://github.com/openriti-platform/backstage-plugins/actions/workflows/release.yml) reaches _Waiting_ — roughly 15 min after the tag, since `build` runs first. Nothing is published, and no OIDC token is minted, before a required reviewer approves.
   - [ ] Confirm the run went green through `retag-image`, then verify the portal image exists: `docker buildx imagetools inspect ghcr.io/openriti-platform/openriti-ui:vMAJOR.MINOR.PATCH` — `retag-image` needs `publish-npm`, so an unapproved or failed publish leaves the already-tagged openriti release pulling an image that does not exist.

4. **Update docs** (on [website](https://github.com/openriti-platform/website))
   - [ ] Update version constants in `versioned_docs/version-vMAJOR.MINOR.x/_constants.mdx` (including the observability module keys, if their pins changed — print them with `hack/pin-observability-modules.sh --check --ref upstream/release-vMAJOR.MINOR` from an openriti `main` checkout)
   - [ ] Update `docusaurus.config.ts` (announcementBar)
   - [ ] Update `docs/changelog.md` and `versioned_docs/version-vMAJOR.MINOR.x/changelog.md`
   - [ ] Update `docs/releases/release-and-support-process.md` (latest patch for this minor line)
   - [ ] Submit a PR to `website` with changes (keep open)

5. **Publish release and merge docs PR**
   - [ ] Publish the [draft release](https://github.com/openriti-platform/openriti/releases)
   - [ ] Merge the docs PR in `website`

---

### Prerelease (e.g., v1.1.0-rc.1)

This section is for a prerelease of a new minor, where `release-vMAJOR.MINOR` does not exist yet. If that branch exists, both orchestrators tag the prerelease on it: no temporary branch is created, and the module `*_version` inputs must be left out.

A temporary `release-vMAJOR.MINOR.PATCH-PRE_RELEASE_ID` branch is created for the **openriti** repo (via `action: full`). The **backstage-plugins** repo tags directly on `main` (via `action: tag`). Because no mirror release branch is cut, the openriti e2e gate's UI leg falls back to the `latest-dev` `openriti-ui` image. The temporary branch can be cleaned up after the final release is done.

1. **Release openriti**
   - [ ] Run [**Release Orchestrator**](https://github.com/openriti-platform/openriti/actions) — `action: full`, `MAJOR`, `MINOR`, `PATCH`, `pre_release_id`, and the observability module `*_version` inputs (creates a temporary prerelease branch with the module versions pinned — the inputs are required whenever the run creates that branch; the e2e gate uses the `latest-dev` backstage image)
   - [ ] Verify the [draft release](https://github.com/openriti-platform/openriti/releases) is created (will be marked as a prerelease)

2. **Tag backstage-plugins** — only after the openriti tag succeeds
   - [ ] Run [**Release Orchestrator**](https://github.com/openriti-platform/backstage-plugins/actions) — `action: tag`, `MAJOR`, `MINOR`, `PATCH`, `pre_release_id`, and `commit_sha` set to the `VERSION` bump commit on `main` (tags directly on `main`)
     > `commit_sha` is **required here**. `action: tag` otherwise fails validation with `action=tag requires an existing release branch (release-vMAJOR.MINOR)`. No branch of that name exists for a prerelease: backstage-plugins cuts none at all, and openriti's temporary prerelease branch is named `release-vMAJOR.MINOR.PATCH-PRE_RELEASE_ID` — `release-vMAJOR.MINOR` is only cut at the stable release. Pass the `main` commit whose `VERSION` already reads the release version — the `chore: bump version to ...` commit merged by **Prepare Next Version** — which is what validation checks.
   - [ ] **Approve the `npm-publish` environment** when the [release run](https://github.com/openriti-platform/backstage-plugins/actions/workflows/release.yml) reaches _Waiting_ — roughly 15 min after the tag, since `build` runs first. Nothing is published, and no OIDC token is minted, before a required reviewer approves.
   - [ ] Confirm the run went green through `retag-image`, then verify the portal image exists: `docker buildx imagetools inspect ghcr.io/openriti-platform/openriti-ui:vMAJOR.MINOR.PATCH-PRE_RELEASE_ID` — `retag-image` needs `publish-npm`, so an unapproved or failed publish leaves the already-tagged openriti release pulling an image that does not exist.

3. **Update docs** (optional — only if docs changes are needed for this prerelease)
   - [ ] Follow the major/minor or patch docs steps above as applicable
   - [ ] Submit a PR to `website` with changes (keep open)

4. **Publish release and merge docs PR**
   - [ ] Publish the [draft release](https://github.com/openriti-platform/openriti/releases) (mark as prerelease)
   - [ ] Merge the docs PR in `website`

---

### Post-Release

Run [**Prepare Next Version**](https://github.com/openriti-platform/backstage-plugins/actions) / [**Prepare Next Version**](https://github.com/openriti-platform/openriti/actions) with the params below — the pipeline auto-creates a PR bumping `VERSION` to the next development version. Review and merge the generated PRs.

| Release type | `MAJOR` | `MINOR` | `PATCH` | `PRE_RELEASE_ID` |
|---|---|---|---|---|
| Major/minor | `MAJOR` | `MINOR+1` | `0` | |
| Major/minor (prerelease) | `MAJOR` | `MINOR` | `PATCH` | `pre_release_id` |
| Patch | `MAJOR` | `MINOR` | `PATCH+1` | |

**backstage-plugins**
- [ ] Run [**Prepare Next Version**](https://github.com/openriti-platform/backstage-plugins/actions) with the params above
- [ ] Merge the generated PR updating `VERSION`

**openriti**
- [ ] Run [**Prepare Next Version**](https://github.com/openriti-platform/openriti/actions) with the params above
- [ ] Merge the generated PR updating `VERSION`
