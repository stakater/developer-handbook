# ADR-001: One OLM catalog for Stakater's public operators

- **Status:** Proposed, 2026-12-30. Direction set by the owner on 2026-12-30: one repository and one catalog for every Stakater operator, starting with the public operators; the private operators follow as a second step if it makes sense.
- **Date:** 2026-12-30
- **Owner:** `rasheedamir` (Stakater)
- **References:** OperatorHub's two community catalogs, [`redhat-openshift-ecosystem/community-operators-prod`](https://github.com/redhat-openshift-ecosystem/community-operators-prod) (behind OpenShift's OperatorHub) and [`k8s-operatorhub/community-operators`](https://github.com/k8s-operatorhub/community-operators) (behind OperatorHub.io), read on 2026-12-30: one directory per operator version, `operators/<name>/<version>/` holding `manifests/` and `metadata/`, a `ci.yaml` per operator that sets its upgrade graph (`updateGraph: replaces-mode` or `semver-mode`) and its reviewers, and CI that builds the bundle images and the catalog from them.

## Context

OpenShift installs operators through Operator Lifecycle Manager (OLM), the engine behind OperatorHub. OLM needs three kinds of image for an operator:

| Image | What it holds | Runs? |
|---|---|---|
| The operator | The controller | Yes, as the operator's pod |
| A bundle, one per operator version | `FROM scratch` and YAML: the ClusterServiceVersion, the CRDs, RBAC and annotations | No: OLM reads it |
| A catalog | An index of every bundle version, by package and channel, with the upgrade edges between versions | Yes: a `CatalogSource` in the cluster serves it with `opm serve`, and OperatorHub lists what it holds |

Today each Stakater operator repository builds its own bundle and its own catalog, with its own `bundle.Dockerfile`, `catalog.Dockerfile` and `generate-catalog-index.sh`. On 2026-12-30 that was so in `UptimeGuardian`, `IPShield`, `expiring-secret-operator`, `sops-operator`, `rhbk-operator`, `Hestia`, `openbao-config-operator` and `azure-workload-identity-operator`, with bundles in `IngressMonitorController` and `grafana-cloud-ansible-operator` too.

What that costs:

1. **A customer adds one `CatalogSource` per operator.** Every Stakater operator is a separate catalog to trust, mirror and keep up to date, where most vendors offer one.
1. **Air-gapped installs mirror one catalog per operator.** `oc-mirror` copies what each catalog references, so every operator is a separate mirror entry.
1. **Each repository repeats the same build.** The catalog scripts are copies of each other, and a fix to one does not reach the others.
1. **The catalog image runs third-party code nobody hardens.** `UptimeGuardian`'s catalog, for example, is `FROM quay.io/operator-framework/opm:v1.55.0`, by tag, and that `opm` binary runs in every customer's cluster.
1. **No single place checks an operator before it reaches customers.** Nothing proves, across operators, that a new version upgrades from the previous one, or that its images are pinned.

## Decision

1. **One repository, `stakater/stakater-operators`**, holds the OLM metadata of every Stakater operator it lists, in the layout of OperatorHub's community catalogs:

    ```text
    stakater-operators/
      operators/
        <operator>/
          ci.yaml              upgrade-graph mode and reviewers
          <version>/
            manifests/         ClusterServiceVersion, CRDs, RBAC
            metadata/          annotations.yaml
      catalog/                 the file-based catalog, built from operators/
    ```

1. **One catalog image, `stakater-operators`**, lists every operator in the repository. Customers add one `CatalogSource` and see every Stakater operator in OperatorHub; `oc-mirror` copies one catalog.
1. **Bundles stay, built centrally.** OLM installs and upgrades from one bundle per operator version, so bundle images remain. The repository's CI builds them; operator repositories no longer do.
1. **An operator release opens a pull request** to `stakater-operators` that adds `operators/<name>/<version>/`. Its ClusterServiceVersion names the operator image, and every image it lists under `relatedImages`, by digest.
1. **Each pull request is checked before it merges**: the bundle is valid (`operator-sdk bundle validate`), its images are referenced by digest, its upgrade edge to the previous version holds, and the operator installs and upgrades through OLM on a test cluster.
1. **The catalog image runs on a supported `opm` base**, not `quay.io/operator-framework/opm` by tag: Red Hat's `opm` image for OpenShift, pinned by digest. ⚠️ Its exact name and its support terms are to read at Red Hat's catalog before the first build.
1. **First the public operators**, those whose source is a public repository in the `stakater` organisation, starting with the ones that already build a bundle (the list in the context). An operator joins once its repository carries an open-source licence: on 2026-12-30, `expiring-secret-operator`, `IPShield`, `openbao-config-operator`, `rhbk-operator`, `Hestia` and `azure-workload-identity-operator` had none.
1. **The private operators are a second step**, decided on its own once the public catalog runs: whether they join the same catalog, or a second one for paying customers.

## Alternatives considered

| Option | Why not |
|---|---|
| Keep one catalog per operator | Keeps every cost in the context, and grows with each new operator. |
| One catalog, built from each operator's published bundle images, with no shared repository | Leaves the bundle build and its checks spread over every operator repository, with nothing that checks upgrades across releases. |
| Publish to OperatorHub's community catalogs instead of our own | They would list Stakater operators beside everyone else's, under the community's review and schedule, and could not carry our private operators later. They are the model to copy, not the place to publish. |
| Put the catalog in each product's own repository | The same split as today, one level up. |

## Consequences

- \+ One `CatalogSource` for customers, and one catalog to mirror for air-gapped installs.
- \+ Every Stakater operator version is checked the same way before customers see it, upgrade included.
- \+ The catalog image is built on a supported, pinned base.
- − Each operator repository changes its release: a pull request to `stakater-operators` in place of its own bundle and catalog build, and its bundle and catalog files are removed.
- − Customers who use today's per-operator catalogs move once to the new `CatalogSource`. The existing catalog images stay where they are, so nothing installed breaks; they receive no new versions after the move.
- − `stakater-operators` becomes a release path for every listed operator: its reviewers and CI must be as reliable as the operators' own.

## Not doing

- Changing how any operator is built: its own image stays the operator repository's, or a hardened build of it, whichever applies.
- Deleting or re-tagging any existing bundle or catalog image.
- Deciding the private operators' catalog (decision 8).
