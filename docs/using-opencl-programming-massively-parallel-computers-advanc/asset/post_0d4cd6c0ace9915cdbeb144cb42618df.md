
#ifdef cl_khr_fp64
#pragma OPENCL EXTENSION cl_khr_fp64 : enable
#define FLOATTYPE double
#else
#warning "The cl_khr_fp64 extension is not available, using float"
#define FLOATTYPE float
#endif
```

Listing 3.11: Checking for an available extension from an OpenCL program source code

## 3.2. Debugging OpenCL codes

Debugging OpenCL programs is complicated in terms of non-portability of debugging software and the massive parallelism during execution of OpenCL programs. There are multiple solutions available. Some of them will be presented here.

### 3.2.1. Printf

```
int printf ( const char * restrict format, ... );
The printf built-in function writes output to an implementation-defined stream such as stdout under control of the string pointed to by format that specifies how subsequent arguments are converted for output.
```

The function printf became one of the standard OpenCL C functions along with introduction of OpenCL version 1.2. Even though it is now standard, there are still many implementations that are not compatible with the newest OpenCL version. This is the reason to treat the function printf as an extension in this section. When OpenCL 1.2 is implemented on a wide variety of hardware, this section will still be valid.

One of the useful extensions is defined on some implementations prior to OpenCL 1.2 is the function printf. This extension allows for printing text to the console directly from OpenCL kernels. This extension is available as cl_intel_printf or cl_amd_printf on Intel and AMD CPUs. Its usage is very similar to the debugging using the ordinary printf C function. This is the simplest approach for solving simple problems. This extension, however, is not currently available for GPUs because of the place of execution of the kernel. The introduction of OpenCL 1.2 standard will encourage platform vendors to implement the printf function in such a way that it will be possible to compile OpenCL programs that contain this function even if it will not produce any output. Probably it will even be possible to retrieve some output from future GPUs.

The printf is very convenient, and many programmers prefer this style of debugging. Using printf in an OpenCL program, however, brings some pitfalls that the programmer must be aware of. On older OpenCL implementations, before using the function printf, there is need of enabling the appropriate extension. The program code that performs this can be seen in listing 3.12. This code also takes into account the situation when there is no printf extension available; then, it just defines an empty macro that allows for flawless compilation of code, but the output does not display anything on the console.

Please note that it is really easy to generate enormous amounts of output using this extension. Imagine executing a kernel in the NDRange of size 32 x 32. Assume that the kernel contains one printf instruction. Every work-item in this situation will produce just one line of output, but for one kernel run it will be 1024 lines. It is really complicated to obtain valuable information from this amount of data. The best solution for this is to execute the kernels with very limited NDRange sizes or using conditional blocks to print debugging information only from interesting work-items.

```
#ifdef cl_amd_printf
#pragma OPENCL EXTENSION cl_amd_printf : enable
#endif
#ifdef cl_intel_printf
#pragma OPENCL EXTENSION cl_intel_printf : enable
#endif

#ifndef printf
#define printf(...) {}
#endif
```

Listing 3.12: The OpenCL program fragment that turns on the printf extension for AMD and Intel platforms.

```
kernel void dbg_add_v1(global float *B, global float *A) {
    uint i = get_global_id(0);
    uint j = get_global_id(1);
    uint w = get_global_size(0);
    uint h = get_global_size(1);

    printf("%d, %d\n", i, j);
    printf("%2.1f,%2.1f=", B [i * w + j], A [i * w + j]);
    B [i * w + j] = B [i * w + j] + A [i * w + j];
    printf("%2.1f\n", B [i * w + j]);
}
```

Listing 3.13: Kernel using printf to output some information about its internal operation. The incorrect approach.

It is also possible to use some automatic approach by parsing the output and presenting it in a graphical way.

Another obstacle is parallel execution of work-items. It is impossible to determine the exact order of printf invocation. The execution model is also reason that using many consecutive printf calls to produce only one line of output is useless. Consider the situation presented in listing 3.13. If it were a sequential program, then the output would be readable, in just one line per kernel instance and informative enough. Execution of this code on a parallel machine, however, gives the output shown in listing 3.14 for a work size of 4 x 4. This is because of the race between different work-items.

There are methods to cope with this problem. One is by printing debugging information in one printf call per output line. This is the simplest solution and works in most cases. The result can be seen in listing 3.16 for work size 4 x 4. The kernel that produces this output is shown in listing 3.15. Note that the order of execution of the printf command is nondeterministic, so the order of output can vary.

The last approach that allows for output that is always in the same order is by using a loop and synchronization. This method simulates serialized execution of the code. Note that this works only for kernels run in one workgroup, because there is

```
1  (...)
2  [2, 3] adding 2.000000 + -1.000000 = 1.000000
3  [3, 3] adding 4.000000 + -2.000000 = adding -4.000000 + 2.000000 = -2.000000
4  [2, 0] 2.000000
5  [0, 0] adding 4.000000 + -2.000000 = 2.000000
6  adding -2.000000 + 1.000000 = -1.000000
7  [3, 0] adding -0.000000 + 0.000000 = 0.000000
8  (...)

```

Listing 3.14: The fragment of output for the kernel shown in listing 3.13.

```
1  kernel void dbg_add_v2(global float *B, global float *A) {
2      uint i = get_global_id(0);
3      uint j = get_global_id(1);
4      uint w = get_global_size(0);
5      uint h = get_global_size(1);
6      printf("(%d, %d) %2.1f+%2.1fi=%2.1f+%2.1fi\n", i, j,
7              B[i * w + j], A[i * w + j]
8      );
9      B[i * w + j] += A[i * w + j];
10 }

```

Listing 3.15: Kernel using printf to output some information about its internal operation.

```
1  (...)
2  [3, 2] 0.0+2.0=2.0
3  [3, 0] 2.0+0.0=2.0
4  [0, 2] 1.0+2.0=3.0
5  (...)

```

Listing 3.16: The fragment of output for the kernel shown in listing 3.15.

no officially supported method to synchronize different work-groups. This kernel is shown in listing 3.17, and the example output can be seen in listing 3.18.

### 3.2.2. Using GDB

Some CPU implementations of OpenCL allow for usage of the GNU debugger for debugging a program. The method described here works for AMD OpenCL implementation. It works for the Linux and Windows versions of GDB along with code generated by GCC or minGW (as of third quarter of 2011).

The first step to be done is to append debugging options for the OpenCL compiler. These options must be appended to the options list passed to the function clBuildProgram. It can be done by editing the source code of the application or by

```
kernel void dbg_add_v3(global float *B, global float *A) {
    uint i = get_global_id(0);
    uint j = get_global_id(1);
    uint w = get_global_size(0);
    uint h = get_global_size(1);
    uint k, l;
    for (k = 0; k < h; k++) {
        for (l = 0; l < w; l++) {
            barrier(CLK_GLOBAL_MEM_FENCE);
            if (i == j && k == l) {
                printf("(%d)(%d) %d %2.1f+%.2f-2.1f %f ", i, j,
                B[i * w + j], A[i * w + j],
                B[i * w + j] + A[i * w + j]);
            }
            if (k == w - 1) {
                printf("\n", i, j,
                B[i * w + j], A[i * w + j],
                B[i * w + j] + A[i * w + j]
            );
        }
    }
    B[i * w + j] += A[i * w + j];
}
```

Listing 3.17: Kernel using printf to output some information about its internal operation.

```
[0, 0] 0.0+0.0=0.0 [0, 1] 2.0+1.0=3.0 [0, 2] 1.0+2.0=3.0 [0, 3] 0.0+0.0=0.0
[1, 0] 2.0+1.0=3.0 [1, 1] 2.0+2.0=4.0 [1, 2] 1.0+0.0=1.0 [1, 3] 0.0+1.0=1.0
[2, 0] 2.0+2.0=4.0 [2, 1] 1.0+0.0=1.0 [2, 2] 1.0+1.0=2.0 [2, 3] 0.0+2.0=2.0
[3, 0] 2.0+0.0=2.0 [3, 1] 1.0+1.0=2.0 [3, 2] 0.0+2.0=2.0 [3, 3] 0.0+0.0=0.0
```

Listing 3.18: The output for the kernel shown in listing 3.17.

setting the environment variable CPU_COMPILER_OPTIONS in the way shown in listing 3.19. The "-g" activates inclusion of debugging symbols into the binary program representation, and the "-O0" disables optimizations of code.

```
export AMD_OCL_BUILD_OPTIONS = "-g -O0"
```

Listing 3.19: Setting the parameters to be appended to the options list for compilation of OpenCL program using command line.

The next step is to order the OpenCL implementation to use only one thread. This is also set using an environmental variable, CPU_MAX_COMPUTE_UNITS, and setting it to 1. The command to achieve this is shown in listing 3.20.
