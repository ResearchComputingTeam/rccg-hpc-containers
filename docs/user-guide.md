# Researcher user guide

## Finding an image

GitHub is the catalogue and configuration source of truth. SharePoint is the
approved SIF archive and backup, while cluster storage contains deployed
images.

Browse [`catalogue/`](../catalogue/) and read an image's README and `image.yaml`
before use. Check its catalogue status, support level, declared capabilities
and limitations. A catalogue entry alone does not mean an image is approved or
available on a cluster.

An **experimental** image has passed initial technical checks but has not
completed RCCG's full approval and validation process. Selected experimental
images may be available for early access and real-workload testing. Review the
image documentation and known limitations before use, and assess whether it is
suitable for your work. Researchers are encouraged to report bugs,
compatibility problems, performance issues and other unexpected behaviour
through the existing RCCG support/reporting channel. Protect important research
data and assess suitability independently for critical workloads.

An **approved** image has completed the applicable RCCG approval criteria and
is available for general researcher use with the validation and support
commitments documented in the catalogue. Experimental means approval is
incomplete; it does not mean the image is broken or untrusted.

Capability values mean `true` is validated and supported, `false` is assessed
and unavailable or unsupported, and `null` is unassessed or not established.
An experimental image is not an approved image.

Cluster-specific launch configuration, when implemented, is kept under that
image's `launch/<cluster>/` directory. Only a directory containing a
configuration or documented implementation indicates a configured target.
An empty directory is not evidence of compatibility.

## Using an image

The repository currently documents no researcher-facing module names, wrapper
commands or deployment paths. The modules and wrappers described in the
platform architecture are the planned user interface; consult RCCG guidance for
current access instructions.

When verified artifact details are available, compare the deployed SIF's
SHA256 checksum with the catalogue metadata before use. Placeholder or missing
metadata cannot be used for verification.

## Proposing an image

Use the files in [`templates/`](../templates/) as a starting point for a
catalogue proposal. Record verified software, capabilities, limitations,
artifact details and provenance. Add a `launch/<cluster>/` directory only
with a real configuration or documented implementation. Follow the
[governance policy](governance-policy.md) for validation and approval; do not
present an experimental entry as approved for use.
