## Building GPP

The following pages give information on GPP's build system and dependencies
* [[GPP Quick Start Guide]]
    1. [Installation](https://github.com/cpviolator/gpp/wiki/GPP-Quick-Start-Guide#installation)
    2. [Internal Testing](https://github.com/cpviolator/gpp/wiki/GPP-Quick-Start-Guide#internal-tests)
    3. [Kernel Autotuning](https://github.com/cpviolator/gpp/wiki/GPP-Quick-Start-Guide#kernel-autotuning)
    4. [Debugging](https://github.com/cpviolator/gpp/wiki/GPP-Quick-Start-Guide#debugging)
    5. [Manually Running Basic Tests](https://github.com/cpviolator/gpp/wiki/Running-some-internal-tests-(blas,-dslash,-invert))
    
* [[GPP Build With CMake]]
    1. [GPP and CMake](https://github.com/cpviolator/gpp/wiki/GPP-Quick-Start-Guide#debugging)
    2. [Obtaining CMake](https://github.com/cpviolator/gpp/wiki/GPP-Build-With-CMake#obtaining-cmake)
    3. [Building GPP using CMake](https://github.com/cpviolator/gpp/wiki/GPP-Build-With-CMake#building-gpp-using-cmake)
    4. [Reducing GPP build time](https://github.com/cpviolator/gpp/wiki/GPP-Build-With-CMake#reducing-gpps-build-time)
    5. [Building GPP with clang-cuda](https://github.com/cpviolator/gpp/wiki/GPP-Build-With-CMake#building-gpp-with-clang-as-cuda-compiler)
    6. [Building GPP with HIP/ROCm](https://github.com/cpviolator/gpp/wiki/Building-GPP-With-HIP)

* [[GPP Environment Variables]]

## Multi-GPU GPP

These pages give information on how to build GPP using MPI, including some machine-specific instructions
* [[Multi GPU Support]]
    1. [Compiling for Multi-GPU](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/#compiling-for-multi-gpu)
    2. [Running](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/#running)
    3. [Running GPP's Tests](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/#running-gpps-tests)
    4. [Multi-GPU Emulation](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support#multi-gpu-emulation)
    5. [Peer-to-peer Communication](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/#peer-to-peer-communication)
    6. [GPU Direct RDMA and CUDA-aware MPI](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/#gpu-direct-rdma-and-cuda-aware-mpi)
    7. [Maximizing GDR Performance](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support#maximizing-gdr-performance)
    8. [Dependence on CUDA_DEVICE_MAX_CONNECTIONS](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/#dependence-on-cuda_device_max_connections)
    9. [Low-level Details](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/low-level-details)
    10. [Dslash Policy Tuning](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support#dslash-policy-tuning)
    11. [Dslash Component Benchmarking](https://github.com/cpviolator/gpp/wiki/Multi-GPU-Support/#dslash-component-benchmarking)
* [[Installing MVAPICH2 GDR]]
* [Split Grid](https://github.com/cpviolator/gpp/wiki/Split-Grid)

## Using GPP In Your applications
* [[GPP Interface]]
* [[GPP Parameter Structures]]
* [[GPP Data Structures And Types]]
* [[Best Practices]]

## GPP Development
### Contributing to GPP
* [[Updating the GPP Interface]]
* [[Adding new GPP features]]
* [[Writing GPP Kernels]]
* [[Coding Conventions and Style]]

### Resources
* [[GPP Development model]] Some Rules and Best Practices for writing code and use of git
* [[Continuous Integration]]
* [[GPP Release Procedure]]
* [[GPP Release Testing]]
* [[GPP Debugging]]
* [[Timing GPP build]]
* [[External GPP mods]]

## Case Studies: Pedagogical Instructions On Using Some of GPP's Key Features

Below we have included some important case studies, designed to be guides on how to get the most out of GPP solvers for different use cases in modern LQCD.


* [[Tensor Cores]]
