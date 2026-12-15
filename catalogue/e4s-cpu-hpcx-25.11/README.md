# E4S CPU with HPC-X 25.11

## Overview and purpose

E4S CPU environment with embedded HPC-X for HPC workloads.

GitHub is the catalogue and configuration source of truth. SharePoint is the
approved SIF archive and backup; deployed images reside in cluster storage.
This image remains experimental and is not approved.

## System information

- Architecture: x86_64
- Operating system: Ubuntu 24.04.3 LTS (Ubuntu 24.04 series)

## Software inventory

- E4S 25.11 (CPU variant)
- Spack 1.0.2
- MPICH 4.3.1 and Open MPI 5.0.8 (Spack inventory)
- HPC-X 2.25.1 (embedded)
- Open MPI 4.1.9a1 (HPC-X variant)
- UCX 1.20.0 (HPC-X variant)

## Declared capabilities

CPU, HPC-X Open MPI, and RDMA over InfiniBand are validated and supported.
GPU capability is unassessed. Capability values mean:
`true` is validated and supported, `false` is assessed and unavailable or
unsupported, and `null` is unassessed or not established. Two-node MPI over
TCP/IPoIB validation is distinct from the RDMA validation summarized below.

## Validation evidence

Two ranks on separate compute nodes exchanged and validated data using the
HPC-X Open MPI 4.1.9a1 and UCX 1.20.0 stack under Apptainer 1.5.3. UCX was
constrained to the Mellanox InfiniBand transport for these tests, preventing
silent fallback to TCP or shared memory. Payload validation passed at 1 KB and
1 MB.

OSU Micro-Benchmarks passed over the two-node InfiniBand/UCX path:

| Test | Measurement | Result |
|---|---|---:|
| `osu_latency` | 1-byte latency | 1.59 µs |
| `osu_latency` | 1 MB latency | 49.64 µs |
| `osu_bw` | 4 MB one-way bandwidth | 24.65 GB/s |
| `osu_bibw` | 4 MB bidirectional bandwidth | 47.15 GB/s |

These are measured results from the reported configuration, not a general
performance guarantee. GPU capability remains unassessed.

## Cluster launch configurations

`launch/azure-cyclecloud/` documents the established Azure CycleCloud
environment validation context, including two-node MPI over TCP/IPoIB and
RDMA over InfiniBand. It does not provide a launch script or runtime
configuration.
See [Azure CycleCloud validation context](launch/azure-cyclecloud/README.md).

## Known limitations

The appropriate host NUMA library is not exposed inside the container, so
NUMA-aware behavior has not been assessed. This did not prevent MPI
communication or data validation. Multi-node MPI over TCP/IPoIB and RDMA over
InfiniBand have both been validated; they are distinct transport results.

## Artifact and revision

The SIF filename is `e4s-cpu-hpcx-25.11.sif`; the catalogue revision is r1.
Its SHA256 is
`02ca53f053b7ee786ee961b031c5fd44d0c0e2f48afef152b6974b525e9a16d1` and its
size is 16,746,573,824 bytes. The approved SharePoint archive location has not
been provided. Catalogue status is experimental and support is RCCG-supported.

## Provenance

Derived from `e4s-cpu-25.11`; the reported OCI base digest is
`sha256:0adb68a212b46def99d93582693b3ec72134328511643633e5b6c5a129fa7a9b`.
The HPC-X build definition was supplied, but it contains environment-specific
filesystem paths and is not suitable for this public repository as provided.
The provenance reference remains pending a public-safe, reproducible recipe.
Spack 1.0.2 was confirmed by sourcing its setup environment and querying its
version. The separately installed Spack MPI packages are inventory facts; they
do not change the validated HPC-X MPI capability or establish support for
those alternate MPI implementations.

## Usage

Researcher-facing usage instructions are not yet available in this repository.
