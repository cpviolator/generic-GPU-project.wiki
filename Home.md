## Building QUDA

The following pages give information on QUDA's build system and dependencies
* [[QUDA Quick Start Guide]]
    1. [Installation](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#installation)
    2. [Internal Testing](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#internal-tests)
    3. [Kernel Autotuning](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#kernel-autotuning)
    4. [Debugging](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#debugging)
    5. [Manually Running Basic Tests](https://github.com/lattice/quda/wiki/Running-some-internal-tests-(blas,-dslash,-invert))
    
* [[QUDA Build With CMake]]
    1. [QUDA and CMake](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#debugging)
    2. [Obtaining CMake](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#obtaining-cmake)
    3. [Building QUDA using CMake](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#building-quda-using-cmake)
    4. [Reducing QUDA build time](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#reducing-qudas-build-time)
    5. [Building QUDA with clang-cuda](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#building-quda-with-clang-as-cuda-compiler)
    6. [Building QUDA with HIP/ROCm](https://github.com/lattice/quda/wiki/Building-QUDA-With-HIP)

* [[QUDA Environment Variables]]

## Multi-GPU QUDA

These pages give information on how to build QUDA using MPI, including some machine-specific instructions
* [[Multi GPU Support]]
    1. [Compiling for Multi-GPU](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#compiling-for-multi-gpu)
    2. [Running](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#running)
    3. [Running QUDA's Tests](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#running-qudas-tests)
    4. [Multi-GPU Emulation](https://github.com/lattice/quda/wiki/Multi-GPU-Support#multi-gpu-emulation)
    5. [Peer-to-peer Communication](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#peer-to-peer-communication)
    6. [GPU Direct RDMA and CUDA-aware MPI](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#gpu-direct-rdma-and-cuda-aware-mpi)
    7. [Maximizing GDR Performance](https://github.com/lattice/quda/wiki/Multi-GPU-Support#maximizing-gdr-performance)
    8. [Dependence on CUDA_DEVICE_MAX_CONNECTIONS](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#dependence-on-cuda_device_max_connections)
    9. [Low-level Details](https://github.com/lattice/quda/wiki/Multi-GPU-Support/low-level-details)
    10. [Dslash Policy Tuning](https://github.com/lattice/quda/wiki/Multi-GPU-Support#dslash-policy-tuning)
    11. [Dslash Component Benchmarking](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#dslash-component-benchmarking)
* [[Installing MVAPICH2 GDR]]
* [Split Grid](https://github.com/lattice/quda/wiki/Split-Grid)

## Using QUDA In Your applications
* [[QUDA Interface]]
* [[QUDA Parameter Structures]]
* [[QUDA Data Structures And Types]]
* [[Best Practices]]

## QUDA Development
### Contributing to QUDA
* [[Updating the QUDA Interface]]
* [[Adding new QUDA features]]
* [[Writing QUDA Kernels]]
* [[Coding Conventions and Style]]

### Resources
* [[QUDA Development model]] Some Rules and Best Practices for writing code and use of git
* [[Continuous Integration]]
* [[QUDA Release Procedure]]
* [[QUDA Release Testing]]
* [[QUDA Debugging]]
* [[Timing QUDA build]]
* [[External QUDA mods]]

## Case Studies: Pedagogical Instructions On Using Some of QUDA's Key Features

Below we have included some important case studies, designed to be guides on how to get the most out of QUDA solvers for different use cases in modern LQCD.


* [[Tensor Cores]]