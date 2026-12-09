# <Image name> (<image-id>)

GitHub is the catalogue and configuration source of truth. SharePoint is the
approved SIF archive and backup; cluster storage holds deployed images.
Experimental entries are not approved images.

## Overview and purpose

Describe the image's intended workloads and audience.

## Software inventory

List the installed software and versions recorded in `image.yaml`.

## Declared capabilities

Summarize declared CPU, GPU, MPI and RDMA functionality. Use `true` only for
validated and supported capabilities, `false` only for assessed unavailable or
unsupported capabilities, and `null` when unassessed or no claim has been
established. Capability validation is independent of cluster launch
configuration.

## Cluster launch configurations

List documented configurations under `launch/<cluster>/`, and link to the
relevant files. Keep the `launch/` root even when it is otherwise empty. Add a
cluster subdirectory only when it contains an actual configuration or useful
documentation of a validated implementation; do not use an empty placeholder.

## Known limitations

Describe each limitation, its impact and any relevant explanation. State
`None documented` only when that has been confirmed.

## Artifact and revision

Record the SIF filename, revision, checksum, size, catalogue status and support
level from `image.yaml`. Record the approved archive location where available.

## Provenance

Link the source image and build recipe where known; summarize validation
evidence without claiming checks that have not been performed.

## Usage

Document available researcher-facing usage and link to the applicable launch
configuration. If usage support is planned but not implemented, label it
`Planned` and do not invent commands, modules or paths.
