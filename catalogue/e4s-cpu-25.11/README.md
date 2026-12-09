# E4S CPU 25.11

## Overview and purpose

E4S CPU image variant, version 25.11.

GitHub is the catalogue and configuration source of truth. SharePoint is the
approved SIF archive and backup; deployed images reside in cluster storage.
This image remains experimental and is not approved.

## System information

- Architecture: x86_64
- Operating system: Ubuntu 24.04

## Software inventory

- E4S 25.11 (CPU variant)
- Spack 1.0.2

## Declared capabilities

CPU is recorded as supported. GPU, MPI and RDMA capabilities are unassessed
and use `null`; this does not establish that those features are unavailable.
In capability metadata, `true` means validated and supported, `false` means
assessed and unavailable or unsupported, and `null` means unassessed or not
established.

## Cluster launch configurations

No cluster-specific launch configurations are documented. The `launch/` root
is retained for future configurations. Add a `launch/<cluster>/` directory only
when it contains an actual configuration or useful documentation of a validated
cluster-specific implementation.

## Known limitations

Not yet documented.

## Artifact and revision

The SIF filename and revision are recorded in `image.yaml`. SHA256 checksum,
artifact size and SharePoint archive location remain placeholders. The entry is
experimental and unsupported.

## Provenance

Source image: `ecpe4s/e4s-cpu:25.11`. A build recipe is not recorded.

## Usage

Researcher-facing usage instructions are not yet available.
