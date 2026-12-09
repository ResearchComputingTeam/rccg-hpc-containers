# Azure CycleCloud validation context

The E4S CPU with HPC-X image has been validated in a generic Azure CycleCloud
environment for two-node MPI over TCP/IPoIB and RDMA over InfiniBand. The RDMA
tests constrained UCX to the Mellanox transport and passed payload validation
at 1 KB and 1 MB. OSU latency, one-way bandwidth, and bidirectional bandwidth
tests also passed; measured results are summarized in the image README.

This records the validated transport capabilities without documenting
cluster-specific launch commands or configuration details.
