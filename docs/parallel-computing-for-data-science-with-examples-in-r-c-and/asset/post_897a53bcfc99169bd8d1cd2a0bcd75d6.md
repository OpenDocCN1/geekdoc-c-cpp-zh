
case. Moreover, as noted above, the long latency of global memory may be solvable by having a lot of threads that the hardware can timeshare to hide that latency; while one warp is fetching data from memory, another warp can be executing, thus not losing time due to the long fetch delay. For these reasons, CUDA programmers typically employ a large number of threads, each of which does only a small amount of work—again, quite a contrast to something like OpenMP.

## 6.4.2.5 Grid Configuration Choices

In choosing the number of blocks and the number of threads per block, one typically knows the number of threads one wants (recall, this may be far more than the device can physically run at one time, due to the desire to ameliorate memory latency problems), so configuration mainly boils down to choosing the block size. This is a delicate art, again beyond the scope of this book, but here is an overview of the considerations:

- The device will have limits on the block size, number of threads on an SM, and so on. (See Section 6.4.2.9 below.)
- Given that scheduling is done on a warp basis, block size should be a multiple of the warp size, currently 32.
- One wants to utilize all the SMs. If one sets the block size too large, not all will be used, as a block cannot be split across SMs.
- As noted, barrier synchronization can be done effectively only at the block level. The larger the block, the more the barrier delay, so one might want smaller blocks.
- On the other hand, if one is using shared memory, this can only be done at the block level, and efficient use may indicate using a larger block.
- Two threads doing unrelated work, or the same work but with many if/elses, would cause a lot of thread divergence if they were in the same block. In some cases, it may be known in advance which threads will do the “ifs” and which will do the “elses,” in which case they should be placed in different blocks if possible.
- A commonly-cited rule of thumb is to have between 128 and 256 threads per block.

## 6.4.2.6 Latency Hiding in GPUs

In our code example in Section 6.4.1, we had one thread per row of the matrix. That degree of fine-grained parallelism may surprise those who are used to classical shared-memory programming. Section 2.7 did note that it may be beneficial to have more threads than cores, due to cache effects and so on, but in the multicore setting this would mean just a *few* more. By contrast, in the GPU world, it’s encouraged to have lots of threads,⁴ in order to circumvent the memory latency problems in GPUs: If the GPU operating system senses that there may be quite a delay in the memory access needed by a given thread, that thread is suspended and another is found to run; by having a large number of threads, we ensure that the OS will succeed in finding a new thread for this. Here we are using *latency hiding* (Section 2.5).

Note too that while the previous paragraph spoke of the OS sensing that *a* thread faces a memory delay, that was an oversimplification. Since threads are scheduled in warps, if just one thread faces a memory delay, then the entire warp must wait.

On the other hand, this is actually a plus, as follows. The global memory in GPUs uses *low-order interleaving*, which means that consecutive memory addresses are physically stored in simultaneously accessible places. And furthermore, the memory is capable of *burst mode*, meaning that one can request accesses to several consecutive locations at once.

This means we can reap great benefits if we can design our code so that consecutive threads access consecutive locations in memory. In that case, you can see why the NVIDIA designers were wise to schedule thread execution in warp groups, giving us excellent latency hiding.

⁴There are limits, however, and a request to set up too many threads may fail.

## 6.4.2.7 Shared Memory

As noted earlier, the GPU has a small amount of *shared memory*, the term *shared* meaning that threads in a block share that storage. Access to shared memory is both low-latency and high-bandwidth, compared to access of global memory, which is off-chip. As noted, the size is small, so the programmer must anticipate what data, if any, is likely at any given time to be accessed repeatedly by the code. If data exists, the code can copy it from global memory to shared memory, and access the latter, for a performance win. In essence, shared memory is a programmer-managed cache.

The shared memory is allocated in the kernel launch, as a third configuration parameter, e.g.

```
sieve <<<dimGrid, dimBlock, psize>>>(dprimes, n, nth);
```

It needs declaration within a kernel, e.g.

```
extern __shared__ int sprimes[];
```

## 6.4.2.8 More Hardware Details

Details of the use of shared memory are beyond the scope of this book. Indeed, there is so much more than what could be comfortably included here.

All this illustrates why our discussion in Section 6.2 recommended that most users either (a) settle for writing “pretty fast but simple” CUDA code, and/or (b) rely mainly on libraries of either preoptimized CUDA code or R code that interfaces to high-quality CUDA code.

## 6.4.2.9 Resource Limitations

Any CUDA device has limits on the number of blocks, threads per block and so on. For safety, calls to cudaMalloc() should be accompanied by error checking, something like

```
if (cudaSuccess != cudaMalloc(...)) {...}
```

Here is code that prints out some selected resource limits:

```
#include <cuda.h>
#include <stdio.h>

int main()
{
    cudaDeviceProp Props;
    cudaGetDeviceProperties(&Props, 0);
    printf("shared mem: %d\n", Props.sharedMemPerBlock);
    printf("max threads/block: %d\n", Props.maxThreadsPerBlock);
    printf("max blocks: %d\n", Props.maxGridSize[0]);
    printf("total Const mem: %d\n", Props.totalConstMem);
}
```

I compiled and ran the program on my machine:

```
% nvcc -o cudaprops CUDAProperties.cu
% cudaprops
shared mem: 49152
max threads/block: 1024
max blocks: 65535
total Const mem: 65536
```

Consult the documentation for cudaGetDeviceProperties() to determine other resource limits.

## 6.5 Example: Mutual Inlinks Problem

Once again, our example involves our mutual Web outlinks problem, first introduced in Section 1.4. Here is one approach to the calculation on a GPU, but with the same change made in Section 5.9.1: We now look at inbound links. Thus we are looking for matches of 1s between pairs of columns of the adjacency matrix, as opposed to rows in the outlinks examples. (Or equivalently, suppose we are interested in outlinks but are storing the matrix in transpose form.)

The reason for this change is that the example will illustrate the principle of GPU latency hiding discussed in Section 6.4.2.6. Consider threads 3 and 4, say. In the "i" (i.e., outermost) loop in the code below, these two threads will be processing consecutive columns of the matrix. Since the GPU is running the two threads in lockstep, and because storage is in row-major order, thread 4 will always be accessing an element of the matrix in the same row as thread 3, but with the two accesses being to adjacent elements. Thus we can really take advantage of burst mode in the memory chips.

### 6.5.1 The Code

```
// MutIn.cu: finds mean number of mutual inlinks,
// among all pairs of Web sites in our set; in
// checking (i,j) pairs, thread k will handle all i
// such that i mod toth = k, where toth is
// the number of threads
//
// usage:
//    mutin numvertices numblocks

#include <cuda.h>
#include <stdio.h>
#include <stdlib.h>

// block size is hard coded as 192
#define BLOCKSIZE 192

// kernel: processes all pairs assigned to
// a given thread
__global__ void procpairs(int *m, int *tot, int n)
{
    // total number of threads =
    // number of blocks * block size
    int toth = gridDim.x * BLOCKSIZE,
        // my thread number
        me = blockIdx.x * blockDim.x + threadIdx.x;
    int i, j, k, sum = 0;
    // various columns i
    for (i = me; i < n; i += toth) {
        for (j = i + 1; j < n; j++) { // all columns j > i
            for (k = 0; k < n; k++)
                sum += m[n * k + i] * m[n * k + j];
        }
    }
    atomicAdd(tot, sum);
}

int main(int argc, char **argv)
{
    int n = atoi(argv[1]),    // number of vertices
        nblk = atoi(argv[2]); // number of blocks
    // the usual initializations
    int *hm,    // host matrix
        *dm,    // device matrix
        htot,   // host grand total
        *dtot;  // device grand total
    int msize = n * n * sizeof(int);
```
