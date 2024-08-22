## Building GGP

The following pages give information on GGP's build system and dependencies
* [[GGP Quick Start Guide]]
    1. [Installation](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Quick-Start-Guide#installation)
    2. [Internal Testing](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Quick-Start-Guide#internal-tests)
    3. [Kernel Autotuning](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Quick-Start-Guide#kernel-autotuning)
    4. [Debugging](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Quick-Start-Guide#debugging)
    5. [Manually Running Basic Tests](https://github.com/cpviolator/generic-GPU-project/wiki/Running-some-internal-tests-(blas,-dslash,-invert))
    
* [[GGP Build With CMake]]
    1. [GGP and CMake](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Quick-Start-Guide#debugging)
    2. [Obtaining CMake](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Build-With-CMake#obtaining-cmake)
    3. [Building GGP using CMake](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Build-With-CMake#building-ggp-using-cmake)
    4. [Reducing GGP build time](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Build-With-CMake#reducing-ggps-build-time)
    5. [Building GGP with clang-cuda](https://github.com/cpviolator/generic-GPU-project/wiki/GGP-Build-With-CMake#building-ggp-with-clang-as-cuda-compiler)
    6. [Building GGP with HIP/ROCm](https://github.com/cpviolator/generic-GPU-project/wiki/Building-GGP-With-HIP)

* [[GGP Environment Variables]]

## Multi-GPU GGP

These pages give information on how to build GGP using MPI, including some machine-specific instructions
* [[Multi GPU Support]]
    1. [Compiling for Multi-GPU](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/#compiling-for-multi-gpu)
    2. [Running](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/#running)
    3. [Running GGP's Tests](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/#running-ggps-tests)
    4. [Multi-GPU Emulation](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support#multi-gpu-emulation)
    5. [Peer-to-peer Communication](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/#peer-to-peer-communication)
    6. [GPU Direct RDMA and CUDA-aware MPI](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/#gpu-direct-rdma-and-cuda-aware-mpi)
    7. [Maximizing GDR Performance](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support#maximizing-gdr-performance)
    8. [Dependence on CUDA_DEVICE_MAX_CONNECTIONS](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/#dependence-on-cuda_device_max_connections)
    9. [Low-level Details](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/low-level-details)
    10. [Dslash Policy Tuning](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support#dslash-policy-tuning)
    11. [Dslash Component Benchmarking](https://github.com/cpviolator/generic-GPU-project/wiki/Multi-GPU-Support/#dslash-component-benchmarking)
* [[Installing MVAPICH2 GDR]]
* [Split Grid](https://github.com/cpviolator/generic-GPU-project/wiki/Split-Grid)

## Using GGP In Your applications
* [[GGP Interface]]
* [[GGP Parameter Structures]]
* [[GGP Data Structures And Types]]
* [[Best Practices]]

## GGP Development
### Contributing to GGP
* [[Updating the GGP Interface]]
* [[Adding new GGP features]]
* [[Writing GGP Kernels]]
* [[Coding Conventions and Style]]

### Resources
* [[GGP Development model]] Some Rules and Best Practices for writing code and use of git
* [[Continuous Integration]]
* [[GGP Release Procedure]]
* [[GGP Release Testing]]
* [[GGP Debugging]]
* [[Timing GGP build]]
* [[External GGP mods]]

## Case Studies: Pedagogical Instructions On Using Some of GGP's Key Features

Below we have included some important case studies, designed to be guides on how to get the most out of GGP solvers for different use cases in modern LQCD.


* [[Tensor Cores]]
