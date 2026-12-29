# Catalog JSON reference

The catalog JSON defines the functional layers, software packages, and
artifact sources used across the Omnia deployment workflow. Repository Manager uses
the catalog to prepare software repositories, while Image Build Manager and
Orchestrator use it to build images and provision the cluster.

By default, Omnia uses the following catalog:

```text
${OMNIA_DATA_PATH}/catalog/catalog_rhel.json
```

When `OMNIA_DATA_PATH` is not customized, the catalog is available at
`/opt/omnia/catalog/catalog_rhel.json`.

The source copy of the default catalog is available at:

```text
src/main/samples/catalog_rhel.json
```

Additional catalog samples are available under `src/main/samples`.

## Catalog structure

Use the lowercase field names and structure in the samples provided with the
same Omnia release.

| Field | Description |
|---|---|
| `catalog.name` | Customer-readable catalog name. |
| `catalog.version` | Revision of the catalog content. Use a two-part or three-part numeric value, such as `1.0` or `1.0.1`. |
| `catalog.schema_version` | Catalog structure version. New Omnia 2.3 catalogs use `2`. |
| `catalog.identifier` | Stable identifier for a catalog family. Use lowercase letters, numbers, underscores, and hyphens. |
| `catalog.description` | Description of the catalog's intended cluster configuration. |
| `catalog.functionallayer` | Functional layers and the groups included in each layer. |
| `catalog.groups` | Package groups referenced by functional layers. |
| `catalog.packages` | Package definitions and their architecture-specific sources. |

BuildStreaM forms the catalog revision identity as:

```text
<identifier>-v<version>
```

Keep `identifier` unchanged when creating another revision of the same
catalog family and increment `version`. Use a new `identifier` for a
different catalog family. The composite revision identity must be unique for a
new build.

`schema_version` describes the catalog structure and does not change for a
package-only update. The cadence workflow increments `version` when successful
RPM reconciliation reports package additions or removals. For example, the
current implementation changes `1.0` to `1.1`.

## BuildStreaM catalog files

The managed GitLab project uses two root catalog files with different
automatic routes:

| File | Automatic pipeline |
|---|---|
| `catalog_rhel.json` | Independent build pipeline |
| `cadence_catalog_rhel.json` | Unified cadence build and deployment pipeline |

Cadence is enabled in `build_stream_config.yml`; no cadence enablement field
belongs in either catalog JSON file. A periodic cadence cycle commits the
cadence catalog only after catalog-scoped RPM reconciliation succeeds and
reports package changes. A successful no-change cycle does not modify the
catalog.

## Functional-layer relationships

Catalog content follows this reference chain:

```text
functional layer -> group -> package -> source
```

Each functional layer lists group keys in `components`. Each group lists
package keys in its own `components`. Every referenced key must exist in the
corresponding `groups` or `packages` object.

Every functional layer must reference exactly one group whose `type` is
`baseos`. A `baseos` group must declare both `os` and `os_version`.

## Package definitions

The catalog supports these package types:

| `packagetype` | Required catalog metadata |
|---|---|
| `rpm` | Architecture and repository name |
| `rpm_repo` | Architecture and repository name |
| `tarball` | Architecture and URL |
| `image` | Package tag, architecture, and registry |
| `git` | Architecture and URL |
| `manifest` | Architecture and URL |
| `pip_module` | Package name and at least one architecture-specific source |

A package can provide separate sources for each architecture. Repository names
must match entries for the selected OS version and architecture in
`repo_manager_config.yml`. In non-subscription mode, each referenced RPM
repository requires an explicit URL. Configure private image registries in
`repo_manager_config.yml`; public registries do not require a private-registry
entry.

## Validation

Validate a generated or edited catalog before selecting it for synchronization
or committing it as the root BuildStreaM `catalog_rhel.json`. Validation
checks:

- required fields and value formats;
- functional-layer-to-group and group-to-package references;
- one `baseos` group per functional layer;
- `os` and `os_version` on base-OS groups;
- duplicate component references;
- package types and their required source fields;
- unreferenced groups or packages; and
- operator review approval of a generated catalog. See
  [Operator review metadata for generated catalogs](#operator-review-metadata-for-generated-catalogs).

See [Add or Remove Packages](../../HowTo/repo_manager/adding_additional_packages.md#verification)
for the catalog validation workflow.

In the managed BuildStreaM GitLab project, a committed change to the root
`catalog_rhel.json` selects the independent build pipeline, while a committed
change to the root `cadence_catalog_rhel.json` selects the unified cadence
pipeline. Catalogs under `catalog/` are reference copies and do not
automatically trigger either pipeline.

## Operator review metadata for generated catalogs

Validation requires evidence of a completed operator review for every generated
catalog. Without it, validation fails with an error, whether or not the catalog
contains flexible functional groups.

### What identifies a generated catalog

Validation treats a catalog as generated when the `catalog` object contains any
one of the following:

- `generated: true`
- `authoring.generated: true`
- a `generation` key
- an `operator_review` key
- a `review` key

The AI-assisted catalog-generation skill creates drafts that contain an
`operator_review` object with `approved: false` and `status: pending`. A catalog
that contains `operator_review` is treated as generated even when it is not
approved.

### Approval metadata

Place the `operator_review` object inside the `catalog` object. The following
excerpt shows the approval metadata. The other catalog fields are unchanged.

```json title="File: catalog_rhel.json (excerpt)"
{
  "catalog": {
    "operator_review": {
      "approved": true,
      "status": "approved",
      "reviewer": "<reviewer_name>",
      "review_date": "<review_date>"
    }
  }
}
```

| Field | Type | Requirement | Description |
|---|---|---|---|
| `approved` | boolean | Required | Must be `true` for the review to be valid. |
| `status` | string | Required | Must be `approved`. The comparison ignores letter case. |
| `reviewer` | string | Optional | Identifies the operator who completed the review. |
| `review_date` | string | Optional | Date of the review. |
| `authoring_contract` | string | Optional | Authoring contract that the review refers to. |
| `notes` | string | Optional | Free-text review notes. |

Validation accepts `review` as an alternative key when `operator_review` is not
set.

### Accepted approval states

| `approved` | `status` | Result |
|---|---|---|
| `true` | `approved` | Accepted |
| `true` | Any other value, for example `pending` | Rejected |
| `false`, empty, or missing | Any value | Rejected |
| Review object missing, or not an object | Not applicable | Rejected |

!!! warning

    Set `approved` to `true` and `status` to `approved` only after an operator
    has completed a real review of the catalog. The metadata represents that
    review and is not a formality to satisfy validation.

### Validation error

When the approval evidence is missing or invalid, validation reports the
following error:

```text
Generated catalog lacks valid operator review approval (ER-BSM-001 authoring
gate); review evidence is required before catalog is authoritative
```

To resolve the error, review the catalog, set the approval metadata as shown, and
validate the catalog again. See
[Validate a reviewed catalog](../../HowTo/build_stream/ai_catalog_authoring.md#verification).
