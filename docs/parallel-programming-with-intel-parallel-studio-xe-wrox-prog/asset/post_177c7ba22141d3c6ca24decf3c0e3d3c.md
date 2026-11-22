
| Function | Description |
| :--- | :--- |
| `ippIP` | Image processing |
| `ippJP` | Image compression |
| `ippMX` | Small matrix operations |
| `ippRR` | Rendering and 3D |
| `ippSC` | Speech coding |
| `ippSP` | Signal processing |
| `ippSR` | Speech recognition |
| `ippVC` | Video coding |
| `ippVM` | Vector math |

The functions in IPP are optimized for different architectures. A top-level, architectural-neutral function determines at runtime which instruction set the host supports, and then calls the appropriate architectural-specific, low-level function. This technique, known as *software dispatching*, is done automatically at run time. Where dispatching is not required, it is possible to link directly to the lower-level optimized libraries. You can link applications with the IPP library either statically or dynamically.

## An Application Example

Figure 2-6 gives an example of where the Fast Fourier Transform (FFT) functions of the IPP library are the real-time manipulation of a sound stream.

![](img/6cf231bd95f5ddb5207149d4a602ff55_74_0.png)

FIGURE 2-6: Real-time sound manipulation

The design was part of a program that changes the characteristics of a wave file as it is being played. The reading and playing of the sound uses Windows DirectSound, with an FFT being applied in real time.

A block of data Block Stream is read from a wave file. As each block is read, the play and write pointers are maintained as a circular buffer.

The address of the circular buffer is passed to the FFT function, after which the sound is modified using the manipulate block; finally, the modified sound data is inverse FFT’d and written back to the circular buffer.

Listing 2-6 shows how the IPP FFT function is called. The code is not complete, but it shows how FFT is achieved using IPP. The FFT function ippsFFTFwd_RToPerm_32f does the actual FFT. Initialization is performed with the ippsFFTInitAlloc_R_32f and ippsZero_32fc functions.

```
// Function that will call IPP FFT
int FFT(float in[], const float out[], int len)
{
    int power = 12;
    Ipp32f* pFilterCCS;
    IppsFFTSpec_R_32f *pFFTSpec;
    // allocate space for FFT
    pFilterCCS = (Ipp32f*)ippsMalloc_32f(len+2);
    // FFT configure
    Ipp32fc one = (1.0, 0.0);
    // zero initialize the FFT space
    ippsZero_32fc( pFilterCCS, len/2+1 );
    // initialize the FFT
    ippsFFTInitAlloc_R_32f( &pFFTSpec,
        power, IPP_FFT_DIV_BY_SQRTN, ippAlgHintFast );
    // do the FFT
    ippsFFTFwd_RToPerm_32f(in, (Ipp32f*)out, pFFTSpec, 0 );
    // free up the FFT space
    ippsFree(pFFTSpec);
    return 0;
}
```

## IPP and Threading

Some library functions are already parallelized. A nonparallelized version of the library is also provided. You can find the list of threaded functions by looking at the file ThreadedFunctionsLists.txt in the documentation directory of your IPP installation.

All the functions in IPP are thread-safe, which means you can safely use them in your parallel code, knowing that the functions will be race-free.

The IPP library provides a series of performance tests for each application domain.

> When using any library in a threaded or parallel application, it is important that you use thread-safe libraries. All IPP libraries are thread-safe.

## Intel Parallel Debugger Extension

The Intel Parallel Debugger Extension (PDE) provides:

- Thread Data-Sharing analysis
- Cilk Plus and OpenMP awareness
- SSE register viewing/debugging

The PDE works alongside the standard Visual Studio debugger and provides additional functionality to help debug parallel applications. Figure 2-7 shows an example of some of the PDE windows.

![](img/6cf231bd95f5ddb5207149d4a602ff55_76_0.png)

FIGURE 2-7: Some of the windows in the Parallel Debugger Extension

> You can find more details about PDE in Chapter 11, “Debugging Parallel Applications.”

## Intel Debugger

The Intel Debugger (IDB) is a standalone debugger available on the Linux platform. It has all the features you would expect of a debugger, including breakpoints, watchpoints, single-stepping, source code, and disassembler views.

IDB has its own graphical user interface as well as a command-line interface. All the parallel debugging features mentioned in the previous section are available in IDB.

## Math Kernel Library

The Math Kernel Library (MKL) is a collection of math routines for use in science, engineering, and financial applications. The library is well optimized and often gives superior results over hand-crafted code or other comparable libraries. The libraries and functions in MKL are well known in the HPC community, so they are not described further here.

MKL offers the following functionality:

- Dense linear algebra
  - Basic Linear Algebra Subprograms (BLAS)
  - Linear Algebra PACKage (LAPACK)
  - Trust Region Solver
- Sparse linear algebra
  - Sparse BLAS
  - Sparse format converters
- Sparse solvers
  - PARDISO direct sparse solver
  - Iterative sparse solvers
  - Preconditioners
- Fast Fourier transforms
- Optimized LINPACK benchmark
- Vector math library
- Vector random number generators
- Cluster support
  - Scalable LAPACK (ScaLAPACK)
  - Cluster FFT

You can use the library functions in either Fortran or C/C++ code. Some of the functions have variants that have parallelism implemented internally. All the functions are thread-safe.

Listing 2-7 shows how to perform a matrix multiplication using the MKL. Two matrices, A and B, and are filled with random numbers. The function cblas_sgemm is used to multiply A and B and write the results in c.

```
LISTING 2-7: Using the MKL to perform a matrix multiplication
#include <stdlib.h>
#include <time.h>
#include "mkl_blas.h"
#define MATRIX_SIZE 100
#define BUFFER_SIZE MATRIX_SIZE * MATRIX_SIZE
int main(void)
{
    float A[BUFFER_SIZE];
    float B[BUFFER_SIZE];
    float C[BUFFER_SIZE];

    // seed the random number generator
    srand( (unsigned)time( NULL ) );

    // initialize the matrices with random values
    for (int i = 0; i < BUFFER_SIZE; i++)
    {
        A[i] = rand();
        B[i] = rand();
        C[i] = 0;
    }

    // matrix multiply using MKL
    cblas_sgemm(
        CblasRowMajor,
        CblasNoTrans,
        CblasNoTrans,
        MATRIX_SIZE, MATRIX_SIZE, MATRIX_SIZE, 1.0,
        A, MATRIX_SIZE,
        B, MATRIX_SIZE, 0.0,
        C, MATRIX_SIZE
    );
}
```

code snippet Chapter2\2-7.cpp

Because the MKL is designed to work with a number of different combinations of compilers and operating systems, several variants of the libraries ship with Parallel Studio XE. You can use the online wizard at http://software.intel.com/en-us/articles/intel-mkl-link-line-advisor/ to help decide which MKL library to use.

## VTUNE AMPLIFIER XE

VTune Amplifier XE is a profiling tool to find bottlenecks in your application. You can conduct the analysis at the algorithm level, where the focus is on the code, or at a more advanced level, where the performance of code on the processor microarchitecture is considered:

- Algorithm analysis
  - Hotspots
  - Concurrency
  - Locks and Waits
- Advanced analysis
  - General Exploration
  - Memory Access
  - Bandwidth
  - Cycles and uOps
  - Front-End Investigation

The profiling results are displayed graphically. A comparison of several results can be displayed side by side.

Advanced-level analysis relies on _event-based sampling_, which uses counters in the processor to measure how well your code performs. Read more in Chapter 12, “Event-Based Analysis with VTune Amplifier XE.”

The first stage of the four-step tuning methodology (see Chapter 3) uses Amplifier to find code hotspots. In the final tuning step, Amplifier detects any parallel overhead and determines how parallel the code is.

All analyses should be carried out on the optimized version of your application.

> Use Amplifier on the optimized version of your application.

## Hotspot Analysis

Hotspot analysis is used to find parts of the code that consume the most CPU activity. Hotspots are prime candidates for running in parallel (see Figure 2-8). The top part of the window gives a summary of the hotspots, the biggest being at the top of the list. To the far right is the call stack of the highlighted hotspot. The bottom of the window is a timeline view.

## Concurrency Analysis

The Concurrency analysis gives a summary of how parallel an application runs. _Concurrency_ is a measure of how many threads were running in parallel. The colored bars are a summary of how much time each function took, and the color of the bars indicates how much concurrency there is. You can filter the information in the graph by module, thread, processor, and utilization (see Figure 2-9).

## Locks and Waits Analysis

The Locks and Waits analysis shows where a program is waiting for synchronization. Two groups of synchronization objects are supported: objects used for synchronization between threads, and objects used with waits on I/O operations.
