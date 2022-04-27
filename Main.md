Welcome to the nim-hpx wiki!

# Why?

Nim-HPX provides Nim users the parallel and distributed computing functionality found in STE||AR HPX. Nim developers using this library can access the following functionality: run functions asynchronously, exercise parallel algorithms, create distributed vectors and coarrays, run blocks of code/functions/programs in SPMD (single-program many data), utilize futures, create chains of futures, create trees of asynchronous function calls (dataflow/await), and asynchronous remote method execution.

## How?

Nim-HPX requires the following dependencies:

* pkg-config
* cmake
* hwloc
* tcmalloc
* papi
* Boost
* APEX
* STE||AR HPX

It's recommended that everything but HPEX and STE||AR HPX be installed using your GNU/Linux distributions package manager. Here's a quick explanation of each dependency and what it offers.

### pkg-config

A software dependency management tool for build tools (GNU autotools, make, CMake, etc); Nim-HPX relies on this to point the Nim compiler to your STE||AR HPX installation.

### [CMake](https://cmake.org)

A software build tool used to compile and install STE||AR HPX

### [Hwloc](https://www.open-mpi.org/projects/hwloc/)

A software library that collects and organizes hardware information from the OS.

### [tcmalloc](https://github.com/google/tcmalloc)

A memory management library that supports multithreaded software. The library usually distributed as part of google-perftools or as tcmalloc-minimal.

### [PAPI](https://icl.utk.edu/papi/)

A software library that provides convenient access to hardware counters implemented in a processor.

### [Boost](https://www.boost.org)

A collection of C++ software libraries that have been vetted by several people involved in the ISO Standards Committee.

### [APEX](https://github.com/UO-OACISS/apex)

A performance monitoring and measurement library for asynchronous, many-task, runtime systems (AMR/AMT). It provides AMR/AMT the ability to adapt performance during execution.

## [STE||AR HPX](https://github.com/STEllAR-GROUP/hpx)

An asynchronous, many-task, runtime system.

* What?

Nim-HPX provides the current API (work-in-progress):

* Locality Information
* Futures, Promises
* Parallel Algorithms
* Local/Remote Asynchronous Function Support
* Local/Remote Asynchronous Method Support
* Distributed Sequences and Coarrays
* SPMD (single-program many-data) Support
* Await/Data-flow