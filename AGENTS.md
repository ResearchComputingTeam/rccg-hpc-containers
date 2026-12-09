# Repository instructions

These instructions apply to all work in this repository.

## Public repository assumption

This repository is intended to be publicly accessible under the ResearchComputingTeam GitHub organization. Treat all tracked files, documentation, metadata, recipes, launch configurations and Git commits as potentially visible externally. Never assume repository content is private.

## Sensitive information

Do not add or commit:

- Passwords, API keys, access tokens, private keys, certificates or credentials.
- Internal IP addresses, private network ranges or detailed network topology.
- Internal hostnames, scheduler/login hostnames or infrastructure-specific DNS names.
- Firewall rules, security group rules or detailed access-control configurations.
- Filesystem mount points, internal storage paths or sensitive storage implementation details.
- Usernames, account identifiers or personal information.
- Private SharePoint URLs, authenticated links or other non-public internal URLs.
- Cloud subscription identifiers, tenant identifiers, resource IDs or other sensitive cloud configuration.
- Debug logs or command output that may expose sensitive operational information.

Use placeholders or generic descriptions where concrete values are not approved for public disclosure.

## Infrastructure disclosure boundaries

The following may appear in public documentation when technically accurate and approved for release:

- General platform architecture.
- Generic references to Azure CycleCloud, Slurm, Apptainer and HPC technologies.
- Conceptual storage lifecycle areas such as staging, golden and release.
- General image validation results and supported capabilities.
- General limitations and known compatibility constraints.
- Governance principles concerning cleanup, quotas and retention, without unpublished operational values.

Do not turn these general descriptions into detailed infrastructure implementation documentation.

## Container security and validation claims

- Never claim a capability is supported without validation evidence.
- Preserve the distinction between TCP/IPoIB and RDMA over InfiniBand.
- Do not describe unsupported capabilities as working.
- Do not publish instructions for bypassing cluster security restrictions.
- Do not recommend changes to host security configuration without explicit authorization and a separately approved task.
- Do not introduce privileged Apptainer execution or changes to user namespace configuration as incidental work.

## Artifact and provenance protection

- Never invent checksums, file sizes, artifact locations or build provenance.
- Do not publish private SharePoint links.
- Keep SIF binaries out of Git unless explicitly authorized through a separate decision.
- Preserve artifact immutability and revision history.
- Do not overwrite existing approved artifacts.

## Change discipline

Before modifying files:

1. Inspect the relevant existing content.
2. Understand the established architecture and governance decisions.
3. Make the smallest change that satisfies the task.
4. Preserve unrelated content and existing working configurations.
5. Do not introduce new metadata fields, compatibility lists or architectural concepts without explicit approval.

Before recommending a commit:

1. Review changed files and the Git diff.
2. Check newly added or modified content against these security rules.
3. Check for accidentally included secrets, internal infrastructure details and private URLs.
4. Report concerns clearly.
5. Never claim that an automated check guarantees repository safety.

Do not commit or push unless explicitly instructed by the user.

## Architecture decisions to preserve

- GitHub is the catalogue and configuration source of truth.
- SharePoint is the approved SIF archive and backup.
- Cluster storage holds deployed images.
- SIF artifacts and cluster-specific launch configurations are separate.
- Every catalogue entry has a `launch/` directory.
- Cluster-specific subdirectories exist only when actual configuration or useful documented implementation exists.
- Do not reintroduce a separate `compatibility` field or supported-clusters list.
- Keep `true`, `false` and `null` capability semantics consistent with the approved schema.
- Keep classification, ownership, catalogue status and support level independent.
- Approved images are immutable; modifications create new revisions.
