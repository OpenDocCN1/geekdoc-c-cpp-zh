# 3.16.1 ADDING NUMBERS USING CUDA

CUDA (Compute Unified Device Architecture) is a parallel computing platform and application programming interface (API) model created by NVIDIA. In this chapter, we'll use CUDA to perform simple addition of two numbers. We'll then use the `printf` method in C to print the result.

# Step1: Declare the headers

C:

```
#include <stdio.h>
#include <assert.h>
#include <cuda.h>
#include <cuda_runtime.h>
```

# Step 2: Define the CUDA Kernel

A kernel is a function that is run on the GPU. In our case, it will perform the actual addition.

C:

```
// CUDA Kernel function to add the elements of two arrays on the GPU
__global__ void add(int n, float *x, float *y)
{
  // calculate the unique thread index within the grid
  int index = threadIdx.x;
  int stride = blockDim.x;
```