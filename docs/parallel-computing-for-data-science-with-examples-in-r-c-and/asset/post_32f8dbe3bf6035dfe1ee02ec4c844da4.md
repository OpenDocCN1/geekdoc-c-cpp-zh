
is atomic. (The fact that this prefix, a hardware operation, is named **lock** should not be confused with lock variables in software.)

Under the critical section approach, code to atomically add 1 to **y** would look something like this:

```
lock   the lock
add    $1, y
unlock the lock
```

By contrast, we could do all this with a single machine instruction:

```
lock add $1, y
```

OpenMP includes an **atomic** pragma, which we'd use in the above example via this code:

```
#pragma omp atomic
y++;
```

This instructs the compiler to try to find a hardware construct like the **lock** prefix above to implement mutual exclusion, rather than taking the less efficient critical section route.

Also, the C++ Standard Template Library contains related constructs, such as the function **fetch_add()**, which again instructs the compiler to attempt to find an atomic hardware solution to the update-total example above. This idea has been advanced even further in C++11.

## Chapter 6

## The Shared-Memory Paradigm: GPUs

### 6.1 Overview

The video game market is so lucrative that the industry has developed ever-faster graphics cards, in order to handle ever-faster and ever-more visually detailed video games. These actually are parallel processing hardware devices, so around 2003 some people began to wonder if one might use them for parallel processing of nongraphics applications. Such programming was called _GPGPU_, general programming on graphics processing units, later shortened to simply GPU programming.

Originally this was cumbersome. One needed to figure out clever ways of mapping one's application to some kind of graphics problem, i.e., ways of disguising one's problem so that it appeared as to be doing graphics computations. Though some high-level interfaces were developed to automate this transformation, effective coding required some understanding of graphics principles.

But current-generation GPUs separate out the graphics operations, and now consist of multiprocessor elements that run under the familiar shared-memory threads model. Granted, effective coding still requires an intimate knowledge of the hardware, but at least it's (more or less) familiar hardware, not requiring knowledge of graphics.

Moreover, unlike a multicore machine, with the ability to effectively run just a few threads at one time, e.g. four threads on a quad core machine, GPUs can run *hundreds or thousands* of threads well at once. There are various restrictions that come with this, but you can see that there is fantastic potential for speed here.

We will focus on NVIDIA's line of GPUs here. (For brevity, the presentation here will often refer to “GPUs” rather than “NVIDIA GPUs,” but the latter is implied.) They are programmed in an extension of C/C++ called CUDA, for which various R interfaces have been developed. So as with OpenMP in Chapter 5, we again have an instance of the R-X notion introduced in Section 1.1.

To run the examples here, you'll need a CUDA-capable video card, and the CUDA development kit. To check whether your GPU is CUDA-capable, first determine what type you have (e.g. under Linux run `/sbin/lspci` or possibly `/usr/bin/lspci`), and then check the NVIDIA website or CUDA Wikipedia entry.

The CUDA kit can be downloaded from the NVIDIA site. It is free of charge (though requires about a gigabyte of disk space).

### 6.2 Another Note on Code Complexity

Recall the discussion in Section 3.3, in which it was pointed out that efficient parallel programming often requires keen attention to detail. This is especially true for GPUs, which have a complex hardware structure, to be presented shortly. Thus, optimizing CUDA code is difficult.

Another issue is that NVIDIA is continuing to add more and more powerful features to that hardware. Thus we have a “moving target,” making optimization even more of a challenge (though backward compatibility has been maintained).

On the other hand, it was noted at the start of Chapter 4 that in the parallel processing world, there is always a tradeoff between speed and programming effort. In many cases, one is happy to have just “good enough” speed, attained without having to expend herculean efforts in programming.

In light of this latter point, the CUDA code presented here is meant to have good speed while staying simple. But there is more:

An important approach to addressing the above issues is to make use of libraries. For many applications, very efficient CUDA libraries have been developed, such as the CUBLAS library for matrix operations. In addition, some R packages that include good CUDA code have also been developed. A big advantage of these, tying in with the “moving target” metaphor above, is that as NVIDIA hardware evolves, the libraries will typically be updated. This obviates the need for you to update your own CUDA code.

### 6.3 Goal of This Chapter

Thus, this chapter will first present examples directly written in CUDA, with relatively simple complexity but with reasonably good speed. These will serve the dual purposes of introducing CUDA

- (a) for those who wish to write such code, and
- (b) to illustrate how the hardware works, vital even for those who only use libraries.

### 6.4 Introduction to NVIDIA GPUs and CUDA

As noted, NVIDIA hardware and CUDA programming are threads- and shared-memory oriented. So far, so good, but there are wrinkles to this, so first brace yourself for a barrage of specialized terms: Execution at the GPU (termed the device) is launched at the CPU (the host), via a call to a programmer-written kernel. Note that the term shared memory in this context now refers to memory here on the graphics card, not the memory accessed by the CPU; this graphics card memory is called global memory. And to make matters even more confusing, there actually is something called shared memory, which you’ll see really amounts to a cache. In the launch, the programmer also configures some special structures, grid and blocks, which determines how the threads are organized. All this will unfold in the next few pages.

The CUDA library includes routines to allocate space for data objects on the device, and to transfer data from the host to the device and vice versa. Note carefully: Such transfer can be a bottleneck in regard to efficiency of the code, and thus must be used carefully.

### 6.4.1 Example: Calculate Row Sums

Let's start with an easy one. Below is CUDA code that inputs a matrix and outputs an array consisting of the sums of the rows of the matrix.

```
// RowSums.cu: simple illustration of CUDA

#include <stdio.h>
#include <stdlib.h>
#include <cuda.h>

// CUDA example: finds row sums of an integer
// matrix m

// find1elt() finds the row sum of one row of the
// nxn matrix m, storing the result in the
// corresponding position in the rowsum array rs;
// matrix is in 1-dimensional, row-major order

// this is the "kernel", which each thread on the
// GPU executes
__global__ void find1elt(int *m, int *rs, int n)
{
   // this thread will handle row # rownum
   int rownum = blockIdx.x;

   int sum = 0;
   for (int k = 0; k < n; k++)
      sum += m[rownum*n+k];
   rs[rownum] = sum;
}

// the remaining code is executed on the CPU
int main(int argc, char **argv)
{
   // number of matrix rows/cols
   int n = atoi(argv[1]);
   int *hm, // host matrix
       *dm, // device matrix
       *hrs, // host rowsums
       *drs; // device rowsums
   // size of matrix in bytes
   int msize = n * n * sizeof(int);
   // allocate space for host matrix
   hm = (int *) malloc(msize);
   // as a test, fill matrix with consec. integers
   int t = 0, i, j;
   for (i = 0; i < n; i++) {
       for (j = 0; j < n; j++) {
           hm[i*n+j] = t++;
       }
   }
   // allocate matrix space at device
   cudaMalloc((void **)&dm, msize);
   // copy host matrix to device matrix
   cudaMemcpy(dm, hm, msize, cudaMemcpyHostToDevice);
   // allocate host, device rowsum arrays
   int rssize = n * sizeof(int);
   hrs = (int *) malloc(rssize);
   cudaMalloc((void **)&drs, rssize);
   // set up threads structure parameters
   dim3 dimGrid(1, 1); // n blocks in the grid
   dim3 dimBlock(1, 1, 1); // 1 thread per block
   // launch the kernel
   find1elt<<<dimGrid, dimBlock>>>(dm, drs, n);
   // wait until kernel finishes
   cudaThreadSynchronize();
   // copy row vector from device to host
   cudaMemcpy(hrs, drs, rssize, cudaMemcpyDeviceToHost);
   // check results
   if (n < 10)
       for (int i = 0; i < n; i++) printf("%d\n", hrs[i]);
   // clean up, very important
   free(hm);
   cudaFree(dm);
   free(hrs);
   cudaFree(drs);
}
```

Here is the overview:

- One needs to bring in the CUDA defines:

  `#include <cuda.h>`

- The main() function runs on the CPU, as usual.
