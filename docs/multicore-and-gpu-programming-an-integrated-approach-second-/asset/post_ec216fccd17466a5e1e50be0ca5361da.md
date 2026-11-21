
Table 6.8 Average and standard deviation of kernel execution times over 100 runs, for different histogram-calculating kernels. Input data consisted of a 3264 × 2448, 8-bit, grayscale image. Reported times exclude the data transfer to/from the GPU.

| Kernel (Listing #) | Launch conf. (grid, block) | Execution time (msec) |
|---|---|---|
| GPU_histogram_V1 (6.23) | 34, 32 | 0.9003 ± 0.0035 |
| GPU_histogram_V2 (6.25) | 123, 256 | 4.40 ± 0.21 |
| GPU_histogram_atomic (6.26) | 34, 256 | 0.2539 ± 0.0037 |

of memory, starting at an address which is a multiple of this size. It is as if memory is segmented and one can access only one of these segments at any point in time.

When a warp executes an instruction involving access to global memory, the GPU coalesces/groups the individual thread requests into operations involving these blocks. This creates two challenges:

- (a) Warp threads should better access items within the same block of memory. Otherwise, they will be forced to execute in as many groups as the blocks being accessed.

- (b) Data should be arranged/aligned in memory so that they do not cross between two consecutive memory blocks if possible. Also, in order to maximize the number of threads that can access items in a collection in a “coalesced” manner, that collection should begin at the starting point of a block.

But what exactly is the size of a block so that a kernel can be designed to meet the first challenge? Current generation GPUs access memory by generating 128-byte requests. How these requests are fulfilled depends on the memory subsystem that will carry them out: L1 cache, L2 cache, or global memory. The L1 cache is SM-localized, as it is part of the shared memory, while L2 is GPU-wide.

The rules that apply for compute capability 3.x and higher devices, and in the context of a warp’s execution, are:

- If the data that the warp threads request exist in the L1 cache, then a single 128-byte wide access operation is performed. The L1 cache is organized into 128-byte segments that map to global memory segments. Otherwise, data go through the L2 cache in 32-byte operations. This reduction in the cache line size aims to improve the utilization of the L2 memory by avoiding over-fetching. Obviously, in the case of a cache hit, the access is performed at the speed of the corresponding cache. Otherwise, access is performed at the speed of global memory. L2 is used for caching global memory, while L1 is used for caching local memory or global data that are read-only for the lifetime of a kernel. The exact behavior of L1 depends on the compute capability of the device.17 By making the L1 cache read-only, the SM-shared L2 serves the purpose of keeping all SMs up-to-date with data modifications. The compiler automatically selects which data items will be cached in the L1 cache by issuing different instructions for fetching the data from global memory. A programmer can provide hints to the compiler for L1 use by decorating variables with the const keyword and pointers with the __restrict__ keyword. The __restrict__ qualifier declares that the corresponding pointer is the only way to access the referenced data, i.e., there is no pointer aliasing, or two pointers pointing to overlapping memory regions. For example:

```
__global__ void foo(const int * __restrict__ data, int n) {
    ...
}
```

- Data may be accessed in any order within the range of a 32-byte (uncached or cached in L2) or 128-byte (cached in L1) block. This includes requests for the same memory location by multiple threads.

- If the collective size of the data exceeds the block size (e.g., when the size of each item is more than 4 bytes), then the requests are split into separate 32-byte or 128-byte operations, again depending on cache residency.

Fig. 6.17 illustrates the effects of coalesced memory access using a variety of scenarios.

Meeting the second challenge is a matter of properly aligning and/or padding data structures. To this end, the __align__ qualifier can be used, so that the compiler can perform the alignment/padding automatically. The __align__ qualifier expects a parameter corresponding to the size in bytes of the memory reserved for the structure. An example is shown in Listing 6.27.

Listing 6.27: An example of a padded and aligned data structure. It occupies 16 bytes in memory, so that when it is used in an array, all array elements start at an address which is a multiple of 16.

```
struct __align__(16) point {
    int x, y;
    unsigned char color[3];
};
point *d_p;
cudaMalloc((void **)&d_p, sizeof(point) * DATASIZE);
```

The above example would reserve a global memory block as shown in Fig. 6.18, with cudaMalloc returning a block suitable for coalesced access.

Things get more “interesting” when a 2D array is required. For memory requests to be coalesced, we must have both a thread-block size and a matrix width, which

![](img/3bb2d26f75394d1c5a3c31f11b290faf_486_0.png)

| Case | Data in L1 cache | Data in L2 cache or in global memory |
|---|---|---|
| (a) | 1 128-byte at addr. 128 | 4 32-byte at addr. 128, 160, 192 and 224 |
| (b) | 2 128-byte at addr. 128 and 256 | 5 32-byte at addr. 128, 160, 192, 224 and 256 |
| (c) | 1 128-byte at addr. 128 | 4 32-byte at addr. 128, 160, 192 and 224 |

**FIGURE 6.17** An example of how different global memory access patterns are serviced according to cache residency for compute capability 3.x higher devices. It is assumed that each thread is trying to access a 4-byte data item.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_486_1.png)

**FIGURE 6.18** Memory layout produced from the allocation of the “aligned” data structure of Listing 6.27.

are a multiple of the warp size. To ensure the second requirement, the cudaMallocPitch() function can be used:

```
cudaError_t cudaMallocPitch(
    void **devPtr,    // Address of allocated memory (OUT)
    size_t *pitch,    // Actual size of row in bytes (OUT)
    size_t width,     // Requested table width in bytes (IN)
    size_t height);   // Requested table height in rows (IN)
```

The pitch parameter, which is returned upon a successful allocation, can be used for calculating the offset of individual matrix elements. If for example, the following code segment is executed on the host:

```
int *d_mat, pitch;
cudaMallocPitch((void **)&d_mat, &pitch, 200, 100);
```

then the total device memory allocated would be pitch * 100 bytes. A kernel trying to access d_p elements should receive an additional parameter the pitch value and calculate the address of a matrix element (i, j) using one of the following two alternatives:

```
// (a) Start by getting how many elements are in one row
// Assuming int is the type of each element:
pitch /= sizeof(int); // works only if there is no remainder
...
int *p = d_mat + (i * pitch + j);
// (b) Or without a division that changes the value of pitch by
// casting to a type char:
int *p = (int *)((char *)d_mat + (j*pitch + i*sizeof(int)));
```

However, this is not the end of the story as far as coalesced access to data structures is concerned. There is nothing wrong with defining an Array of Structures (AoS) and passing it as a parameter to a kernel, until it is time to access its members. Alignment and padding may be fine, but when the following kernel is applied to an array of point structures, as the one defined in Listing 6.27:

```
// Euclidean distance calculation
__global__ void distance( point *data, float *dist, int N)
{
    int myId = blockIdx.x * blockDim.x + threadIdx.x; // assuming a 1-D grid of blocks
    if (myId >= N) return;
    dist[myId] = sqrt( data[myId].x * data[myId].x + data[myId].y * data[myId].y );
}
```

then upon accessing data[myId].x, the threads of a warp will cause the initiation of 16 successive global memory operations (assuming warpSize is 32), since only two structures fit within a 32-byte block. The same goes for the y-part of the formula.
