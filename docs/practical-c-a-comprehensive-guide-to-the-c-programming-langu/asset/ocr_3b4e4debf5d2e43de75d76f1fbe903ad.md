# 3.15.4 MATRIX MULTIPLICATION WITH OPENCL

In this chapter, we will walk through a simple OpenCL program written in C that performs matrix multiplication. This is a fundamental operation in many scientific and engineering applications and serves as a good starting point for understanding how to use OpenCL for parallel computation.

C:

```
// Include the OpenCL header file
#include <CL/cl.h>
// Include the standard I/O header file for printf
#include <stdio.h>
// Define the OpenCL kernel as a constant character string
const char *kernelSource =
"__kernel void matMul(__global float* A, __global float* B, __global float* C, const unsigned int N) {"
" int row = get_global_id(0); // Get the row index"
" int col = get_global_id(1); // Get the column index"
" float sum = 0.0f;" // Initialize the sum
" for (int i = 0; i < N; i++)" // Loop over each element in the row/column
" sum += A[row * N + i] * B[i * N + col]; // Multiply and accumulate"
" }"
" C[row * N + col] = sum; // Write the result to the output matrix"
"}";
```