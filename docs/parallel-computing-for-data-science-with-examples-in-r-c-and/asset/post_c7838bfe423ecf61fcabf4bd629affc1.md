
As we execute the innermost (“k”) loop above, we are traversing a row of A and a column of B. We thus have fairly good spatial locality for A and C, but poor locality for B. R of course uses column-major storage, but the same considerations apply.

Furthermore, as noted above, the rows executed by any given thread may not be contiguous, again adversely impacting spatial locality. We may wish to remedy this, for example, by using the chunking parameters presented in Section 5.3.

We can’t get good locality everywhere, so we might leave it as above, but there are other considerations. One issue is task granularity. As discussed before, e.g. in Section 5.3, with too large a task size we risk having poor load balance near the end of our computation. If we do our tiling only in A, it may be difficult to set a small enough task size.

So, efficient shared-memory software typically also parallelizes work on the columns of A and C above, so that we parallelize not only the “i” loop above but also the “j” one. In OpenMP, one could use the collapse clause. For example,

```
#pragma omp for collapse (2)
```

means, “parallelize the 2 nested loops that follow.”

There is yet another issue—having aligned data objects. Well, you wouldn’t want unaligned data, would you? But seriously, it actually is a big issue, as follows.

Let r denote the memory address at which our matrix A starts in memory. If r is not a multiple of the cache block size, say 64 bytes, then A will start in the middle of some memory block. Suppose part of the matrix B is also in that block. Then we may have the false sharing problem discussed in Section 5.8. This could put a significant damper on performance. We may be able to get the compiler to align objects for us, or we might simply place some “filler” zeroes at the beginning of A to arrange for the “real” part of A to begin at an address that is a multiple of 64.

As you can see, good parallel computation sometimes requires some low-level tweaking.

## 12.3.3 Matrix Multiplication on GPUs

Again think of a matrix product AB = C. Given that CUDA tends to work better if we use a large number of threads, a natural choice is for each thread to compute one element of the product _C_, like this:

```c
__global__ void matmul(float *a, float *b, float *c,
                       int nrowsa,int ncolsa,int ncolsb)
{
  int k, i, j; float sum;
  // this thread will compute c[i][j]; the values of
  // i and j will be determined according to thread
  // and block ID (not shown)
  sum = 0;
  for (k = 0; k < ncolsa; k++)
    // add a[i,k] * b[k,j] to sum
    sum += a[i*ncolsa+k] * b[k*ncolsb+j];
  // assign to c[i,j]
  c[i*ncolsb+j] = sum;
}
```

This should produce a good speedup. But we can do even better, much better, as discussed below.

### 12.3.3.1 Overhead Issues

As is typical on GPUs, memory issues are central. First, if the matrices to be multiplied are not already on the “device,” i.e., in the GPU memory, they must be copied there, causing a delay.

Second, note again that large matrices may not fit in the GPU memory. In this case we must resort to tiling as in Section 12.2 (in addition to whatever tiling is done in the GPU computation itself), which means we will incur the copying overhead multiple times.

Another memory issue is stride (Section 3.11). A big difference between programming on multicore machines and GPUs is that in the latter case, there is typically available highly detailed information on the hardware structure, such as the GPU memory-interleaving factor. In tweaking our algorithm for maximum performance, we want to design it with a stride that keeps all the banks busy.

Finally, there is the matter of GPU shared memory. Recall that the name is misleading; actually this memory is a programmer-managed cache.¹ One must write the code to copy data to and from the GPU global memory to the shared memory, to take advantage of the latter’s speed.

For instance, here is an excerpt of the CUDA matrix-multiply code presented in a talk given by Prof. Richard Edgar:

```c
for (int a = aBegin, b = bBegin; a <= aEnd; a += aStep, b += bStep) {
  __shared__ float As[BLOCK_SIZE][BLOCK_SIZE];
  __shared__ float Bs[BLOCK_SIZE][BLOCK_SIZE];
  // Load matrices from global memory to shared memory
  // Each thread loads one element of each sub-matrix
  As[ty][tx] = A[a + (dc.wA * ty) + tx];
  Bs[ty][tx] = B[b + (dc.wB * ty) + tx];
}
```

Here A and B are in the GPU global memory, and we copy chunks of them into shared memory arrays As and Bs. Since the code has been designed so that As and Bs are accessed frequently during a certain period of the execution, it is worth incurring the copying delay to exploit the fast shared memory.

Fortunately, the authors of the CUBLAS library have already done all the worrying about such matters for you. They have written very finely hand-tuned code for good performance, making good use of GPU shared memory and so on.

## 12.4 BLAS Libraries

In any discussion of high-performance matrix operations, the first question that arises is, “Which BLAS are you using?”

### 12.4.1 Overview

BLAS is an acronym for the Basic Linear Algebra Subprograms, a library of functions that perform very low-level operations such as matrix addition and multiplication. As will be discussed below, there are various BLAS implementations, all of them tailored (to varying degrees) to having good cache behavior and to otherwise have good performance.

R uses “vanilla” BLAS, CBLAS, which for instance comes standard with Ubuntu Linux. However, one may build R from source to include one’s own favorite BLAS, or to have the choice of BLAS done dynamically each time one runs R.

2. The same or similar code is available in full on the NVIDIA CUDA Samples website.

Thus even in ordinary serial computation, e.g. R's %*% operator, the speed of matrix operations may vary according to the version of BLAS that your implementation of R was built with.

In our context here of parallel computation, one version of BLAS of special interest is OpenBLAS, a multithreaded version that can bring performance gains on multicore machines, and also includes various efficiencies that greatly improve performance even in the serial case. We'll take a closer look at it in Section 12.5.

As noted, there is also CUBLAS, a version of BLAS for NVIDIA GPUs, highly tailored to that platform. A number of R packages, such as gputools and gmatrix, make use of this library, and of course you can write your own special-purpose R interfaces to it, say using Rcpp to interface it to R.

For message-passing systems (clusters or multicore), there is PBLAS, designed to run on top of MPI. The MAGMA library, with the R interface magma, aims to obtain good performance on hybrid platforms, meaning multicore systems that also have GPUs.

BLAS libraries also form the basis of libraries that perform more advanced matrix operations, such as matrix inversion and eigenvalue computation. LAPACK is a widely-used package for this, as is ScaLAPACK for PBLAS.

## 12.5 Example: Performance of OpenBLAS

OpenBLAS is relatively new, having taken over a discontinued project, GotoBLAS. It is not yet clear what its long-term prospects are, but it seems very promising indeed.

For the timing experiments below, I simply switched from the default BLAS to OpenBLAS. This required setting some file permissions, and since I was running on a machine on which I did not have root access, I installed my own copy of R, in a directory /home/matloff/MyR311. (I had to build R with the option --with-shared-blas.) I also downloaded and built OpenBLAS, installing it in /home/matloff/MyOpenBLAS. I then needed to replace the R standard BLAS library via a symbolic link, as follows.

I entered the directory /home/matloff/MyR311/lib/R/lib and did the operations

```
$ mv libRblas.so libRblas.so.SAVE
$ ln -s /home/matloff/MyOpenBLAS/lib/libopenblas.so \
libRblas.so
```

So, now whenever I run R, it loads OpenBLAS instead of the default BLAS.

OpenBLAS is a threaded application. It doesn’t use OpenMP to manage threads, but it does allow one to set the number of threads using the OpenMP environment variable, e.g. in the **bash** shell,

```
$ export OMP_NUM_THREADS=2
```

If the number of threads is not set, OpenBLAS will use all available cores.³ Note, though, that this may not be optimal, as we will see later.

3. If the machine has hyperthreading (Section 1.4.5.2), the number of “cores” will be the product of the number of cores and the degree of hyperthreading.

It is important to note that is all I had to do. From that point on, if I wanted to compute the matrix product AB in parallel, I just used ordinary R syntax:

```
> c <- a %*% b
```

I ran a scaling operation of random matrices of size 5000 × 5000 for 1, 2, 4, 6, 8, 10, 12, 14 and 16 cores on the 16-core machine described in this book’s preface. Let’s look at the timing, in Figure 12.1. Though there is quite a bit of sampling variability and we would need to do multiple runs for a smoother graph, the results are clear: We are achieving linear speedup (e.g. doubling the number of cores cuts the run time approximately in half) up to about six cores, after which the returns are diminishing, if positive.

Note that not all multicore systems are alike, in terms of how resources are shared, say within groups of cores. More than one core may share a cache, for instance. Thus it’s hard to predict at what point the “diminishing returns” effect will occur for any given application and any given hardware platform.

Performance of numerical algorithms is not just about speed; we must also consider accuracy. OpenBLAS derives its speed not just from making use of multiple cores, but also from various tweaks of the code, yielding a very fine degree of optimization. One can thus envision a development team so obsessed with speed that they might cut some corners regarding numerical accuracy. Thus the latter is a subject of legitimate concern.

I conducted a brief experiment to investigate this. I generated p × p correlation matrices, with all pairs of variables having correlation ρ, using the code

```r
covrho <- function(p, rho) {
m <- diag(p)
```
