# RCCG HPC Container Platform — Governance Policy

**Version:** 1.0  
**Status:** Approved  
**Owner:** RCCG, HBKU

## 1. Purpose

Establish a consistent, maintainable governance framework for managing scientific container images across RCCG HPC clusters.

## 2. Image classification

Images are classified by their primary purpose:

- `base`: General-purpose scientific environments.
- `application`: Specific scientific applications.
- `custom`: Specialized research environments.

Technical capabilities (CPU, GPU, MPI, CUDA, RDMA, etc.) are recorded separately as metadata.

Cluster compatibility is also independent of image classification.

## 3. Naming and versioning

Use lowercase, descriptive, hyphen-separated identifiers.

Format:

`<software-or-purpose>-<variant>-<upstream-version>`

Examples:
- `e4s-cpu-25.11`
- `e4s-cpu-hpcx-25.11`

RCCG revisions distinguish internally maintained modifications or rebuilds:

- `r1`, `r2`, etc.

Every revision represents a distinct artifact with its own checksum. Released artifacts must never be overwritten.

## 4. Catalogue status

Three statuses are defined:

- **Experimental:** Passed initial technical checks but has not completed the
  applicable RCCG approval and validation process. RCCG may publish selected
  images for researcher early access and real-workload testing. Experimental
  status does not mean an image is broken or untrusted.
- **Approved:** Completed the applicable RCCG approval criteria and is
  available for general researcher use under the validation and support
  commitments documented in the catalogue.
- **Deprecated:** Retained for reproducibility but no longer recommended for new work.

An image may return to Approved following revalidation.

## Experimental Image Early Access

Early access lets researchers use selected experimental images with genuine
research workloads and provide feedback before the full approval process is
complete. Researcher access does not itself constitute formal approval.

RCCG may publish an experimental image when it has passed initial technical
checks and its intended use, known limitations, incomplete validation and
available evidence are documented. Only deliberately published candidates are
made visible for early access; incoming or unfinished staging files are not
published.

Before use, researchers should review the image documentation and known
limitations, assess whether the image is suitable for their workload, and
protect important research data. Researchers are encouraged to report bugs,
compatibility problems, performance issues and other unexpected behaviour
through the existing RCCG support/reporting channel. They should assess
suitability independently for critical workloads.

RCCG documents known limitations and incomplete validation, reviews feedback,
and determines whether fixes, a new revision, additional validation or
withdrawal are appropriate. If the image completes the applicable approval
criteria, RCCG may transition it to Approved. Until then, its experimental
status and documented support classification remain distinct; experimental
does not mean broken or untrusted.

## 5. Ownership and maintenance

`owner` identifies the responsible organisation, research group or researcher.
`maintenance.model` records who maintains the image:

- `rccg-maintained`: RCCG manages documentation, validation, updates and lifecycle.
- `researcher-maintained`: The named researcher or group is responsible for the image and its reproducibility.

Ownership, maintenance responsibility and approval status are independent.
Researcher-maintained images may be approved for shared use following the
appropriate validation process and agreement on maintenance responsibilities.

## 6. Approval criteria

Mandatory validation:

- Image integrity and SHA256 checksum.
- Successful container execution.
- Documentation and software inventory.
- Source and build provenance.
- Compatibility with at least one target cluster, documented through
  `launch/<cluster>/` when a cluster-specific configuration or implementation
  is required.
- Appropriate permissions and filesystem access.
- Identified owner and revision.

Additional validation is required according to declared capabilities, including MPI, GPU, CUDA, RDMA, application functionality and parallel I/O.

Only capabilities explicitly claimed by an image need to be validated.

## 7. Support model

Three support levels:

- **RCCG Supported:** RCCG maintains the image and provides reasonable technical support.
- **Community Supported:** Available for use, but maintenance and application-level support are not guaranteed by RCCG.
- **Unsupported:** No operational support commitment.

Support does not imply responsibility for scientific correctness or every application's internal behavior.

## 8. Lifecycle and immutability

The standard lifecycle is:

`Import/Build → Experimental → Validation → Approved → Deprecated → Archived`

Key rules:

- Approved images are immutable.
- Modifications produce new revisions or versions.
- Derivatives are separate images; parent images remain untouched.
- Deployment requires checksum verification.
- Deprecated images are retained for reproducibility.
- Experimental images are subject to temporary-storage cleanup.
- Researcher derivatives are subject to agreed storage quotas and retention policies.

Actual retention periods and storage arrangements are defined separately.

## 9. Catalogue metadata

Every catalogue entry should identify:

- Image ID, classification and version.
- Description and intended use.
- Ownership, status and support level.
- Maintenance model (`maintenance.model`).
- Architecture and operating system.
- Installed software and versions.
- MPI, GPU and other technical capabilities.
- Cluster-specific runtime configurations under `launch/<cluster>/`, when they exist.
- SIF artifact filename, size and SHA256 checksum.
- Build source and provenance.
- SharePoint artifact location.
- Known limitations and explanations, recorded in `limitations`.

Known limitations must be explicitly documented. Limitations do not automatically prevent approval if the image's declared functionality is correctly validated.

There is no separate supported-clusters or compatibility list in `image.yaml`. The `launch/` directory is the standard location for cluster-specific runtime configurations. A `launch/<cluster>/` subdirectory represents a documented configuration or implementation, not an empty placeholder. Capability validation is recorded separately from cluster-specific launch configuration.

## 10. Architectural principles

- GitHub is the catalogue and configuration source of truth.
- SharePoint stores approved SIF artifacts and historical backups.
- Cluster storage holds deployed images.
- Golden images are immutable.
- Modules and wrappers provide the user-facing interface.
- Image artifacts and cluster-specific launch configurations remain separate.
- RCCG maintains shared images without assuming responsibility for every researcher-created environment.

---

**Governance approval:** RCCG Phase 1 baseline, December 2026.
