# E4S CPU 25.11

## Overview and purpose

E4S CPU image variant, version 25.11.

GitHub is the catalogue and configuration source of truth. SharePoint is the
approved SIF archive and backup; deployed images reside in cluster storage.
This image remains experimental and is not approved.

## System information

- Architecture: x86_64
- Operating system: Ubuntu 24.04.3 LTS (Ubuntu 24.04 series)

## Software inventory

- E4S 25.11 (CPU variant)
- Spack 1.0.2
- MPICH 4.3.1 and Open MPI 5.0.8 (present in the Spack inventory; MPI
  capability remains unassessed)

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

No additional limitations have been established in the available catalogue
evidence. GPU, MPI and RDMA remain unassessed.

## Artifact and revision

The SIF filename is `e4s-cpu-x86_64-25.11.sif`; the catalogue revision is r1.
Its SHA256 is
`1d343157537be03f867ebb0a3a8144c396ee32fbdab625cdab5e1283ee3c9a5e` and its
size is 16,200,159,232 bytes. The approved SharePoint archive location has not
been provided. The entry is experimental and RCCG-supported.

## Provenance

Source image: `docker.io/ecpe4s/e4s-cpu:25.11`, with OCI base digest
`sha256:0adb68a212b46def99d93582693b3ec72134328511643633e5b6c5a129fa7a9b`.
No build recipe is recorded in the repository. Spack 1.0.2 was confirmed by
sourcing its setup environment and querying its version.

## Usage

Researcher-facing usage instructions are not yet available.
