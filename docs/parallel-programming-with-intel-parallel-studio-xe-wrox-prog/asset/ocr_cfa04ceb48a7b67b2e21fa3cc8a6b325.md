# ## Domain-Specific Libraries

All the functions in fixed-function libraries are thread-safe and can be used in parallel programs. Some functions are already threaded and can be used to add parallelism to a program.

+   - Intel Integrated Performance Primitives (IPP) is a large collection of functions spread across multiple domains, including cryptography, compression, signal processing, and multimedia.

+   - Intel Math Kernel Library (MKL) is a collection of math functions used by the high-performance computing (HPC) community. The library includes BLAS, LAPACK, ScaLAPACK1, sparse solvers, fast Fourier transforms, and vector math functionality.

# ## Established Standards

The following standards can be used to make programs parallel:

+   - Intel Message Passing Interface (MPI) is a well-established standard that uses a send/receive protocol for running programs in parallel on a cluster of workstations.

+   - Open Multi-Processing (OpenMP) is a pragma-based language extension for incrementally adding parallelism to C, C++, and Fortran code.

+   - Coarray Fortran is part of the Fortran 2008 standard and provides a standardized way of doing parallel processing in Fortran.

+   - Open Computing Language (OpenCL) is a standard for use on heterogeneous computing environments. The language is based on C99.

# ## Research and Development

The following parallel models are experimental and to be used for research only — that is, not for producing a commercial product. They reside on the whatif.intel.com website.

+   - Intel Concurrent Collections (CnC) is a parallel programming model that enables programmers to write parallel programs without being concerned about the low-level detail. Based on C++, CnC is also available for use with Haskell.

+   - Intel Array Building Blocks (ArBB) is a library that provides data-centric parallelization for use on arrays. The run time involves a just-in-time (JIT) compiler.

+   - Intel SPMD Parallel Compiler is an open-source compiler for single program multiple data (SPMD) programs. At run time, multiple program instances execute in parallel on the CPU's SIMD execution units.

# ## Choosing the Right Parallel Constructs

When writing parallel programs, it is not necessary to stick to one particular set of constructs; you can mix and match constructs. This is not a new phenomenon, but the idea of mixing and matching may be new to those who are not experienced in parallel programming. For some years the HPC community has been mixing OpenMP and MPI constructs; and Windows programmers quite often use the Win32 API InterlockedIncrement function rather than the #pragma omp critical construct within their OpenMP programs.