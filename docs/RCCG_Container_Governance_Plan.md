# RCCG Container Governance Plan
## Strategy, policy, catalogue, metadata and operating model

**Document status:** Consolidated working baseline reconstructed from RCCG container-governance discussions  
**Reconstruction date:** 17 December 2026  
**Governance baseline:** Governance proposal accepted in principle on 3 December 2026, with subsequent refinements  
**Scope:** RCCG-managed HPC container catalogue, image lifecycle, metadata, validation, deployment, access and runtime delivery

> **Status note:** This document consolidates decisions and implementation context recovered from prior RCCG container conversations. It is not, by itself, evidence of institutional policy approval or a formal production release. Explicitly agreed decisions, implemented facts, proposals and unresolved items are labelled separately. Where the complete original schema or decision record could not be recovered, the gap is stated rather than silently filled.

---

## 1. Executive summary

RCCG is establishing a governed, centrally managed container capability for HPC researchers. The objective is to make scientific software environments reproducible, discoverable and supportable without turning shared container storage into an unmanaged user-software area.

The governance model separates four concerns:

1. **Catalogue and configuration source of truth** — a public GitHub repository containing image definitions, metadata, recipes/configuration and user-facing catalogue information.
2. **Image artefacts and archival copy** — centrally managed SIF files deployed to cluster storage, with SharePoint serving as the approved-image archive/backup location.
3. **Runtime delivery** — Apptainer, Environment Modules and RCCG helper wrappers provide a controlled researcher interface.
4. **Evidence and governance** — provenance, checksums, validation results, known limitations, ownership, support level and lifecycle state are recorded and traceable.

The central principle is that a container image is a managed software asset. Researchers may be granted read and execution access to centrally provided images, but must not be able to modify the shared release artefacts.

The initial implementation baseline uses E4S 25.11 CPU and an RCCG HPC-X-enabled variant. These variants must retain separate identities and validation records. Experimental availability must not be confused with formal production approval.

## 2. Objectives and scope

### 2.1 Objectives

- Provide a curated and discoverable catalogue of HPC container environments.
- Establish clear RCCG ownership and lifecycle governance.
- Preserve provenance and traceability from source/configuration to deployed SIF.
- Make image status, intended use, support level and known limitations visible.
- Validate packages and capabilities at a level appropriate to the intended use.
- Protect centrally managed images from researcher modification.
- Provide a consistent module/helper interface for users.
- Keep public user information separate from internal administrative evidence.
- Support future image revisions without silently replacing artefacts that users may depend on.

### 2.2 In scope

- RCCG-maintained base, application and custom images.
- Image metadata and catalogue conventions.
- Build/configuration provenance.
- Package-level and capability-level validation evidence.
- Experimental, approved and deprecated lifecycle states.
- Cluster staging, golden and release storage concepts.
- SharePoint archive/backup role.
- Apptainer runtime and Environment Modules/helper integration.
- Researcher read/use access and protection of shared image artefacts.
- Public catalogue documentation and private administrative governance records.

### 2.3 Out of scope unless separately approved

- Replacing the wider RCCG software-management policy.
- Treating containers as a reason to bypass centrally managed software controls.
- Unapproved changes to cluster networking, RDMA, fabric or system configuration.
- Claiming application scientific correctness, performance or production suitability from lightweight command checks.
- Automatically promoting experimental images to approved status.
- A fully automated CI/build/signing/scanning platform: no complete toolchain for these functions was established in the recovered decisions.
- Institutional policy approval or service-level commitments not explicitly agreed.

## 3. Governance principles

The following principles were accepted as the foundation of the governance proposal.

1. **RCCG governance:** RCCG governs the centrally provided container catalogue and its shared release infrastructure. Individual images may be RCCG-maintained or researcher-maintained, as recorded by their ownership and maintenance metadata.
2. **Managed software assets:** centrally provided images are managed software assets, not user-managed shared software installations.
3. **Traceability:** catalogue entry, source/configuration, build provenance, SIF artefact, checksum, validation evidence and user instructions must be traceable to one another.
4. **Immutability:** do not silently overwrite or modify an image revision that users may already depend on. Create a new revision instead.
5. **Clear lifecycle:** experimental, approved and deprecated states must be distinguishable.
6. **Explicit support:** image status and support level are separate concepts.
7. **Transparent limitations:** catalogue entries record known limitations in the `limitations` field. Documented limitations do not automatically prevent approval; they must be understood and accepted in the approval decision.
8. **Variant separation:** materially different software/runtime variants must have separate catalogue identities and validation records.
9. **Evidence-led claims:** only claim a capability when the relevant test evidence supports it. Component presence, compilation, local execution, multi-node execution and RDMA data transfer are different validation claims.
10. **Public/private separation:** publish useful user guidance publicly, but keep internal evidence reports and administrative details in the private administrator documentation.
11. **No implied compatibility:** a cluster launch configuration or an empty directory does not, by itself, establish compatibility.
12. **No implied approval:** experimental availability, technical success or an `rccg-supported` support label is not equivalent to institutional approval.

## 4. Architecture and system of record

### 4.1 Agreed architecture

| Layer | System/component | Governance role |
|---|---|---|
| Catalogue and configuration | GitHub — `ResearchComputingTeam/rccg-hpc-containers` | Source of truth for catalogue metadata, image configuration, recipes and related documentation |
| Approved image archive/backup | SharePoint | Archive/backup location for approved SIF artefacts |
| Cluster image storage | Centrally managed cluster filesystem | Holds staging, golden and release artefacts |
| Container runtime | Apptainer | Executes SIF images on HPC systems |
| User environment | Environment Modules and RCCG helper wrappers | Exposes supported image/helper interfaces to researchers |
| Validation/evidence | Repository evidence and private administrator documentation | Records what was tested, the result, limitations and governance interpretation |

The architecture intentionally separates the catalogue/configuration from binary image artefacts and from runtime delivery.

### 4.2 Repository

The public catalogue repository is:

`ResearchComputingTeam/rccg-hpc-containers`

The repository is intended to hold version-controlled image configuration, catalogue metadata, recipes/templates and user-facing information. It is not the place to publish private administrative evidence or internal reports.

The repository structure observed during implementation includes catalogue entries such as:

- `catalogue/e4s-cpu-25.11`
- `catalogue/e4s-cpu-hpcx-25.11`

The exact current repository tree should be inspected before adding or moving directories. Do not infer that a directory or file exists merely because it is mentioned in this strategy.

### 4.3 SharePoint

SharePoint is the designated archive/backup location for approved SIF images. It is not the catalogue source of truth and should not replace GitHub's role for metadata and configuration.

The exact SharePoint library structure, retention rules, access model and archival automation were not fully recoverable and remain to be confirmed.

### 4.4 Cluster storage tiers

The agreed logical storage model uses three tiers:

| Tier | Intended purpose | Governance expectation |
|---|---|---|
| `staging` | Temporary incoming/build/test artefacts | Not a researcher-facing release location; subject to cleanup and validation workflow |
| `golden` | Protected canonical image revisions | Immutable once accepted as a golden artefact; derivatives must remain traceable |
| `releases` | Researcher-facing published image revisions | Controlled read/use access; researchers must not modify image files or release hierarchy |

The logical tier names are part of the agreed architecture. Exact final filesystem paths, retention periods, cleanup automation and promotion mechanics should be taken from current operational configuration, not invented from this document.

### 4.5 Storage implementation facts recovered

The implementation context included:

- `/shared` backed by Azure NetApp Files over NFSv4.1.
- `/scratch` backed by Azure Managed Lustre.
- `/tmp` is node-local and is not a persistent image archive.
- The `/shared` capacity was subsequently confirmed at 6 TiB in the project context.
- `/scratch` was recorded as 4 TiB in the earlier deployment snapshot.

These are deployment facts, not a substitute for checking the current filesystem configuration. Do not use `/tmp` for canonical image storage. Do not treat scratch as an archive/backup location.

## 5. Image identity, classification and naming

### 5.1 Classification

The agreed classification vocabulary is:

- `base` — foundational image intended to provide a reusable software/runtime base.
- `application` — image oriented around a particular application or application suite.
- `custom` — an image tailored for a defined environment, workflow or user requirement.

Classification describes the image's role. It is not the same as its software capabilities, support level or lifecycle status.

### 5.2 Naming convention

The agreed naming pattern is:

`<software-or-purpose>-<variant>-<upstream-version>`

Examples from the implementation:

- `e4s-cpu-25.11`
- `e4s-cpu-hpcx-25.11`

Use lowercase, hyphenated identifiers.

### 5.3 Revisions

Revisions are distinct from upstream software versions. The agreed revision style uses identifiers such as:

- `r1`
- `r2`

Do not overwrite an existing revision to make a change. Create a new revision and retain traceability to the previous one. The exact point at which a revision suffix appears in the image ID, directory name or metadata should follow the repository's finalized convention; the complete final syntax was not recoverable here.

## 6. Metadata model

### 6.1 Agreed metadata content

The discussions established that each catalogue entry should capture the following information:

| Metadata area | Agreed content |
|---|---|
| Identity | Image ID |
| Classification | `base`, `application` or `custom` |
| Versioning | Upstream/software version and image revision |
| Description | Description and intended use |
| Ownership and maintenance | `owner` identifies organisation, group or researcher; `maintenance.model` is `rccg-maintained` or `researcher-maintained`. |
| Lifecycle status | `experimental`, `approved` or `deprecated` |
| Support | `rccg-supported`, `community-supported` or `unsupported` |
| Platform | CPU architecture and operating system |
| Software inventory | Installed software and versions |
| Variant | Software/runtime variant where relevant |
| Capabilities | Explicit capability indicators |
| Cluster launch configuration | Per-cluster configuration under `launch/<cluster>/` |
| Artefact | SIF filename and file size |
| Integrity | SHA256 checksum |
| Provenance | Build source and provenance/configuration information |
| Archive | SharePoint location |
| Limitations | `limitations`, with an explanation where applicable |

The repository template and catalogue records establish the current field names and nesting. The maintenance model is an additional agreed field. The schema is documented by the template, not by a separate machine-validated specification.

- Keep owner identity separate from maintenance responsibility. `maintenance.model` accepts `rccg-maintained` or `researcher-maintained`.
- Include a software `variant` field.
- Use the established `limitations` field for known limitations. Known limitations do not automatically block approval.

### 6.2 Vocabulary and semantics

**Classification**

`base | application | custom`

**Lifecycle status**

`experimental | approved | deprecated`

**Support level**

`rccg-supported | community-supported | unsupported`

Ownership, classification, lifecycle status and support level are independent dimensions. For example, an RCCG-owned image can be experimental and community-supported; the values must not be conflated.

**Capability values**

The agreed capability representation uses:

- `true` — capability validated for the defined scope.
- `false` — capability is known not to be available or is not supported for the defined scope.
- `null` — unknown, not tested, or not established by available evidence.

The precise meaning of `false` versus `null` should be retained in the schema documentation. Do not use `false` merely because a test was not performed.

**Cluster configuration**

Use `launch/<cluster>/` for cluster-specific launch/configuration material. The earlier idea of relying on a supported-clusters or compatibility list was superseded. The existence of a launch directory does not prove compatibility; compatibility claims require evidence.

### 6.3 Metadata schema

The canonical repository template is `templates/image.yaml`. It nests `status` and `support` under `catalogue`, uses nested `capabilities` (including `mpi.enabled` and `mpi.implementation`), records known limitations in `limitations`, and includes `software[].variant`, `artifact` and `provenance` structures. `maintenance.model` distinguishes maintenance responsibility from `owner`.

### 6.4 Illustrative metadata shape — aligned with the repository template

The template is the canonical example; copy its structure when preparing an entry. Its maintenance block is:

```yaml
owner: rccg
maintenance:
  model: rccg-maintained
```

For researcher-maintained images, record the responsible group or researcher under `owner` and set `maintenance.model: researcher-maintained`. Existing E4S entries use `owner: rccg` and are documented as RCCG-managed; both are set to `rccg-maintained`.

## 7. Lifecycle and release governance

### 7.1 Lifecycle states

The agreed lifecycle vocabulary is:

1. **Import / Build** — identify the source image and create or import a candidate.
2. **Experimental** — make a candidate available for controlled evaluation, clearly labelled as experimental.
3. **Validation** — collect the required technical and operational evidence.
4. **Approved** — image has passed the defined governance review for its declared purpose and scope.
5. **Deprecated** — image remains identifiable but is no longer the preferred/current image.
6. **Archived / retained** — preserve the artefact and records according to the applicable retention approach.

The metadata status values explicitly agreed were `experimental`, `approved` and `deprecated`. Import/build, validation and archived/retained describe lifecycle stages and should not automatically be added as metadata status values unless the repository schema is deliberately updated.

### 7.2 Experimental versus approved

Experimental images may be made available for early access and feedback. They must remain visibly experimental.

The following do not, by themselves, constitute production approval:

- successful SIF creation;
- successful checksum verification;
- researcher read access;
- a successful command-line smoke test;
- presence in the public catalogue;
- an `rccg-supported` support label.

Approval must be based on the declared image purpose, required validation evidence, documented limitations and the applicable governance decision.

### 7.3 Immutability and promotion

- Do not silently replace a published image revision.
- Preserve the golden artefact as a stable, traceable revision.
- Derivatives must identify their source and changes.
- Promote a candidate through the defined tiers only after the applicable checks.
- Retain checksums and provenance so that the deployed artefact can be matched to its catalogue record.
- Obtain the required approval before production promotion.

A detailed formal approval authority, sign-off workflow and retention schedule were not fully established in the recovered material. Do not invent named approvers or institutional approval steps.

### 7.4 Suggested update workflow

The following sequence was discussed as the future image-update process. Treat it as a governance workflow to formalize, not proof that every step is currently automated:

1. Identify the source image and intended variant.
2. Record source provenance and build configuration.
3. Build or import a candidate into staging.
4. Perform the agreed validation checks.
5. Record package-level outcomes and capability limitations.
6. Review compatibility and known gaps.
7. Protect the resulting artefact and its release location.
8. Update catalogue metadata and documentation.
9. Obtain the required approval before production promotion.
10. Archive the approved artefact and associated evidence.

## 8. Validation and evidence model

### 8.1 Validation must be scoped

A validation result applies to the exact image revision, software version, executable, command, environment and test scope recorded. It must not be generalized beyond that scope.

Examples of distinct evidence levels:

- package or executable is present;
- executable starts and responds to a version/help command;
- package compiles;
- local single-node execution works;
- multi-node execution works;
- MPI/PMIx communication works across nodes;
- RDMA data transfer works;
- application-specific scientific correctness is established;
- performance is characterized.

Passing one level does not imply that higher levels passed.

### 8.2 Package-level evidence

The package-validation register should identify individual packages, rather than grouping them into broad claims. It should retain, where available:

- package name and version;
- status;
- test command or method;
- observed result;
- error or limitation;
- administrator interpretation or follow-up.

The current E4S documentation work has adopted the statuses `PASS`, `FAIL`, `PARTIAL`, `CHECK`, `SKIP` and `TODO` for package-level reporting. Their definitions should remain consistent with the authoritative evidence files used for that documentation update.

The package register and detailed internal reports belong in the private administrator evidence area. Public documentation should expose a useful package-level status view without disclosing private logs or internal administrative details.

### 8.3 Capability-level evidence

Capabilities such as MPI, GPU, CUDA, RDMA, parallel I/O and cluster integration must be represented independently and with an explicit scope.

For example, distinguish:

- libraries/components visible inside the container;
- provider discovery;
- successful compilation;
- local MPI execution;
- two-node Slurm/PMIx communication;
- actual inter-node HDR/RDMA payload transfer.

Do not infer RDMA support from the presence of HPC-X or UCX libraries alone.

### 8.4 Known limitations

The metadata records known limitations in `limitations`, with explanations. Limitations should be specific and evidence-based.

A limitation is not automatically a reason to reject an image. It may be acceptable for an image's intended purpose if it is documented, understood and considered in the approval decision.

## 9. Software tool suite and operational components

### 9.1 Components established in the architecture

The following tools/components were explicitly part of the agreed operating architecture:

| Component | Role | Decision status |
|---|---|---|
| GitHub | Version-controlled catalogue, configuration and recipes | Agreed |
| SharePoint | Archive/backup location for approved SIF artefacts | Agreed |
| Cluster storage | Staging, golden and release image tiers | Agreed logical architecture |
| Apptainer | SIF runtime on HPC systems | Agreed |
| Environment Modules | Expose centrally managed image environments | Agreed |
| RCCG helper wrappers | Simplify image/package invocation and runtime integration | Agreed; exact interface is implementation-specific |

### 9.2 E4S 25.11 helper implementation

The implementation includes an Environment Modules entry:

- Module: `e4s/25.11`
- Modulefile: `/shared/software/modules/e4s/25.11.lua`
- Module description: `E4S 25.11 HPC-X container environment (experimental)`
- PATH addition: `/shared/software/containers/e4s/25.11/bin`

The helper interface documented by the modulefile is:

```bash
e4s list
e4s run PKG[,PKG...] CMD [ARGS...]
e4s shell [PKG[,PKG...]]
```

Package activation inside the container is handled through Spack.

A researcher shell session verified that `e4s` was unavailable before loading the module and became available after `module load e4s`. The following were exercised:

```bash
module purge
module avail e4s
module load e4s
e4s list

e4s run lammps lmp -h
e4s run gromacs gmx_mpi -version
e4s run quantum-espresso pw.x -help
```

LAMMPS and GROMACS command-line checks returned application information. Quantum ESPRESSO started and initialized MPI but waited for application input; this was not a completed calculation.

The modulefile documents `e4s shell`, but the interactive shell workflow was not established as tested by this session. A complete Slurm batch workload through the helper must not be claimed as validated solely from these commands.

The module explicitly labels the environment experimental. Preserve that status in user and administrator documentation.

### 9.3 Tool-suite gaps

The recovered decisions do **not** establish final selections for dedicated tools or services for:

- automated image builds;
- CI orchestration;
- vulnerability scanning;
- software licence/compliance scanning;
- SIF signing and signature verification;
- SBOM generation;
- automated package inventory;
- image promotion automation;
- automated retention/cleanup;
- automated catalogue-to-deployed-artifact reconciliation.

These may be useful future capabilities, but they should remain open design items until RCCG selects and approves specific tools and workflows. Do not imply that GitHub, SharePoint or Apptainer alone provide all of these controls.

## 10. Deployment and access-control model

### 10.1 Intended access outcome

Researchers should be able to:

- traverse the required parent and release directories;
- list available experimental/approved image directories as permitted;
- read centrally managed SIF files;
- execute images through the supported runtime interface.

Researchers should not be able to:

- modify the release hierarchy;
- overwrite or delete centrally managed SIF artefacts;
- create files in protected image directories;
- alter the canonical golden artefacts.

### 10.2 Verified experimental E4S deployment

The implementation records include the experimental HPC-X image at:

`/shared/software/containers/release/experimental/e4s-cpu-hpcx-25.11/e4s-cpu-hpcx-25.11.sif`

The helper path recorded during the work is:

`/shared/software/containers/e4s/25.11/bin/e4s`

A researcher-account test using membership in `rccg-researchers` verified directory traversal and listing, reading both E4S SIF files, and denial of write attempts against the release hierarchy and image files, including actual file creation in the image directories.

The implementation evidence also recorded both experimental E4S images as checksum-verified, researcher-readable and protected against researcher modification. This is evidence for the tested deployment and account context; it is not a claim that permissions have been re-verified after that test.

Do not put individual researcher account identifiers in general operational documentation. Record the group and the access-control outcome where useful.

### 10.3 Experimental does not mean approved

The deployment path and successful access test do not promote the images to production-approved status. Keep the lifecycle status explicit in the catalogue and documentation.

## 11. E4S image family and variant governance

The initial E4S family contains distinct image identities:

- `e4s-cpu-25.11`
- `e4s-cpu-hpcx-25.11`

The HPC-X-enabled image is a separately maintained variant. It must not be treated as interchangeable with the upstream E4S CPU image or inherit all of its validation claims.

Keep the following distinct:

- upstream image and provenance;
- RCCG-maintained variant and configuration;
- software inventory;
- package-level validation;
- MPI/runtime capabilities;
- cluster-specific launch configuration;
- known limitations.

The original upstream E4S SIF should remain distinct from RCCG-maintained variants. The separate MPI-enabled image is not a reason to modify the upstream image in place.

Any claim about MPI or RDMA must be tied to the exact image variant and test scope. Prior project evidence included successful two-node payload and OSU benchmark validation for a defined HPC-X path, while standalone E4S MPI/RDMA capability indicators were retained as unknown (`null`). The precise scope and evidence should be taken from the current validation records; do not turn this into a blanket claim that all MPI/RDMA workloads are supported.

## 12. Documentation and evidence locations

### 12.1 Public user documentation

Public documentation should explain:

- what centrally provided container images are available;
- image purpose, version and variant;
- lifecycle status and support level;
- how to load the relevant module and use the helper;
- package-level status where useful to researchers;
- known limitations and important caveats.

Do not publish internal evidence reports, private paths or sensitive administrative details in the public user documentation.

### 12.2 Private administrator documentation

The private `acc-admin-docs` repository should hold the administrative governance and operational record, including:

- catalogue and lifecycle governance;
- deployment and access-control model;
- package-level validation register or stable reference to it;
- internal evidence report and closure summary;
- MPI/RDMA and cluster integration limitations;
- maintenance, validation and change-management procedures;
- administrator commands and troubleshooting guidance.

Avoid duplicating the full package register in multiple chapters. Keep one authoritative register or appendix and link to it.

### 12.3 Evidence traceability

For every published image revision, maintain a traceable relationship between:

1. catalogue metadata;
2. source image and build/configuration inputs;
3. resulting SIF filename and checksum;
4. deployment location;
5. package and capability validation evidence;
6. known limitations;
7. user and administrator documentation.

The precise repository paths for all internal evidence artefacts should be established by inspecting the current repository structure.

## 13. Support model

The agreed support vocabulary is:

- `rccg-supported`
- `community-supported`
- `unsupported`

Support level is independent of lifecycle status. It communicates the level of support associated with an image, not whether it is experimental or approved.

The detailed operational commitments attached to each support level—such as response expectations, maintenance frequency, package update responsibility and end-of-life handling—were not fully recovered. These should be defined before being used as service-level promises.

## 14. Open decisions and items requiring confirmation

The following items should not be silently treated as finalized:

1. **Exact metadata schema:** compare the recovered field list with the current repository YAML and templates; confirm exact keys, nesting, required/optional rules and validation.
2. **Tool suite:** decide whether dedicated build automation, CI, scanning, SBOM, signing, inventory and promotion tools are required, and select tools only through an explicit decision.
3. **Storage implementation:** confirm exact staging/golden/release paths, promotion mechanics, retention and cleanup.
4. **SharePoint archive:** confirm library structure, permissions, retention and whether archival is manual or automated.
5. **Approval authority:** define who can approve production status and what evidence/sign-off is mandatory.
6. **Support commitments:** define what each support level means operationally.
7. **Validation profiles:** define minimum validation profiles by image classification and intended capability.
8. **Cluster compatibility:** define how launch configurations and tested compatibility are recorded without implying support from directory presence alone.
9. **Signing and integrity controls:** decide whether checksums are sufficient for the current scope or whether signed artefacts and verification are required.
10. **Release index completeness:** verify that each deployed image has the expected catalogue/release index record.
11. **Quota and capacity governance:** define any storage quota, retention and capacity-management rules for container artefacts.
12. **Policy status:** distinguish the accepted RCCG governance proposal from any wider institutional software/container policy requiring formal approval.

## 15. Current implementation snapshot

This section records the implementation context recovered by 17 December 2026. It is a snapshot, not a permanent architectural guarantee.

| Area | Recovered state |
|---|---|
| Public catalogue | `ResearchComputingTeam/rccg-hpc-containers` |
| Image family | E4S CPU 25.11 and RCCG HPC-X-enabled E4S CPU 25.11 |
| Runtime | Apptainer |
| User interface | Environment Module `e4s/25.11` and `e4s` helper |
| Helper functions | `e4s list`, `e4s run`, documented `e4s shell` |
| Package activation | Spack inside the container |
| Lifecycle state | E4S deployment explicitly described as experimental |
| Storage governance | Logical `staging`, `golden`, `releases` model |
| Archive | SharePoint designated for approved SIF archive/backup |
| Researcher access | Read/use permitted; modification of tested release paths denied |
| Integrity | Both experimental E4S images recorded as checksum-verified |
| Package evidence | Individual package-level evidence consolidated in the current documentation effort |
| Formal production approval | Not established by the experimental deployment evidence |

## 16. How to maintain this strategy

This document should evolve as a governance record, not as a duplicate of every operational command or test log.

When changing the governance model:

1. Identify whether the change is a policy decision, implementation change, validation result or documentation update.
2. Record the decision and its rationale.
3. Identify affected metadata, catalogue entries, images, evidence and user/admin documentation.
4. Preserve old image revisions and their evidence.
5. Update this strategy only when the governing model changes or a previously open decision is resolved.
6. Keep detailed test output in the appropriate evidence artefacts.
7. Record unresolved questions explicitly rather than turning assumptions into policy.

### Suggested companion records

Maintain links to these records when their canonical locations are confirmed:

- Public catalogue: `ResearchComputingTeam/rccg-hpc-containers`
- Private administrator guide: `acc-admin-docs`
- Internal package-validation register
- Internal evidence report
- Validation closure summary
- Project record: `04_projects/rccg_hpc_container_platform.md`
- Achievement record: `03_evidence/achievements/hpc_container_platform.md`

---

## Appendix A — Decision provenance and confidence

| Topic | Recovered conclusion | Confidence |
|---|---|---|
| GitHub catalogue/configuration as source of truth | Explicitly agreed | High |
| SharePoint archive/backup for approved SIFs | Explicitly agreed | High |
| Cluster `staging` / `golden` / `releases` tiers | Explicitly agreed logical architecture | High |
| Apptainer runtime | Established architecture and implementation | High |
| Modules and wrappers as researcher interface | Established architecture and implementation | High |
| Classification values | `base`, `application`, `custom` | High |
| Lifecycle metadata values | `experimental`, `approved`, `deprecated` | High |
| Support values | `rccg-supported`, `community-supported`, `unsupported` | High |
| Owner and maintenance fields | `owner` identifies the responsible organisation, group or researcher; `maintenance.model` records `rccg-maintained` or `researcher-maintained` | High |
| Software variant field | Explicitly accepted | High |
| `limitations` field and explanation | Implemented template key for known limitations; limitations do not automatically block approval | High |
| Capability values | `true`, `false`, `null` | High |
| Revision identifiers | `r1`, `r2`; revisions are not silently overwritten | High |
| Cluster launch configuration | `launch/<cluster>/`; directory presence alone does not prove compatibility | High |
| Canonical metadata template | `templates/image.yaml` defines the repository's metadata fields and nesting | High |
| Dedicated scanner/build/signing/CI products | No final selections recovered | Open |
| Formal approval authority and sign-off process | Not fully recovered | Open |
| Exact storage paths and retention automation for all tiers | Logical tiers agreed; full operational details need confirmation | Partial |

## Appendix B — Important terminology

- **Catalogue:** version-controlled index and configuration describing managed images.
- **Image artefact:** the built SIF file.
- **Golden image:** protected canonical image revision retained as a stable source for traceable releases or derivatives.
- **Release image:** centrally managed artefact made available to researchers.
- **Variant:** a deliberate distinction in software/runtime composition, such as the HPC-X-enabled E4S variant.
- **Revision:** an RCCG-controlled iteration of an image identity, distinct from the upstream software version.
- **Lifecycle status:** experimental, approved or deprecated.
- **Support level:** RCCG-supported, community-supported or unsupported.
- **Capability:** a technical feature whose availability must be represented and validated within a defined scope.
- **Known limitation:** a documented constraint or gap, with an explanation and operational implication.
- **Validation evidence:** the specific test, environment, command, observed result and scope supporting a claim.
