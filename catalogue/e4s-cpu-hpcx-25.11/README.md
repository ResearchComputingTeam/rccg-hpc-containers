# E4S CPU with HPC-X 25.11

## Overview and purpose

E4S CPU environment with embedded HPC-X for HPC workloads.

GitHub is the catalogue and configuration source of truth. SharePoint is the
approved SIF archive and backup; deployed images reside in cluster storage.
This image remains experimental and is not approved.

## System information

- Architecture: x86_64
- Operating system: Ubuntu 24.04

## Software inventory

- E4S 25.11 (CPU variant)
- Spack 1.0.2
- HPC-X 2.25.1 (embedded)
- Open MPI 4.1.9a1 (HPC-X variant)
- UCX 1.20.0 (HPC-X variant)

## Declared capabilities

CPU and HPC-X Open MPI are validated and supported. GPU capability is
unassessed. RDMA over InfiniBand is assessed as unsupported in the current
Apptainer user-namespace execution configuration. Capability values mean:
`true` is validated and supported, `false` is assessed and unavailable or
unsupported, and `null` is unassessed or not established. Two-node MPI over
TCP/IPoIB validation does not establish RDMA support.

## Cluster launch configurations

`launch/acc/` documents the established ACC validation context: two-node MPI
over TCP/IPoIB. It does not provide a launch script or runtime configuration.
See [ACC validation context](launch/acc/README.md).

## Known limitations

RDMA over InfiniBand is not supported in the current Apptainer user-namespace
execution configuration because it prevents access to RDMA device nodes.
Multi-node MPI over TCP/IPoIB has been validated and is working.

## Artifact and revision

The SIF filename and revision are recorded in `image.yaml`. SHA256 checksum,
artifact size and SharePoint archive location remain placeholders. Catalogue
status and support are experimental and unsupported.

## Provenance

Derived from `e4s-cpu-25.11`; build recipe is recorded in `image.yaml`.

## Usage

Researcher-facing usage instructions are not yet available in this repository.
