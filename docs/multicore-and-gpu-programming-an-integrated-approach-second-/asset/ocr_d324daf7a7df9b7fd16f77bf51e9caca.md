# Listing 6.2: Calculation of a unique ID for a thread in a grid of blocks.

```
int myID = ( blockIdx.z * gridDim.x * gridDim.y +
                 blockIdx.y * gridDim.x +
                 blockIdx.x ) * blockDim.x * blockDim.y * blockDim.z +
                 threadIdx.z * blockDim.x * blockDim.y +
                 threadIdx.y * blockDim.x +
                 threadIdx.x;
```

There are two distinct components in the above expression: the first three lines correspond to the number of threads contained in the blocks preceding the current one; the last three lines correspond to the local ID of the thread within its block.

An alternative way for the calculation of a thread's global ID is to assume that each thread is an element of a 3D array with dimensions:

```
Thread t [ gridDim.z * blockDim.z
             gridDim.y * blockDim.y
             gridDim.x * blockDim.x ];
```

A thread's global coordinates would be:

```
// start of block + local component
int x = blockIdx.x * blockDim.x + threadIdx.x;
int y = blockIdx.y * blockDim.y + threadIdx.y;
int z = blockIdx.z * blockDim.z + threadIdx.z;
```

The following ID calculation based on the above formulation produces the same results as Listing 6.2:

```
int altMyID = threadIdx.x + blockIdx.x * blockDim.x +
                (blockIdx.y * blockDim.y + threadIdx.y) * gridDim.x * blockDim.x +
                (blockIdx.z * blockDim.z + threadIdx.z) * gridDim.x * gridDim.y * blockDim.x * blockDim.y;
```

The first three lines in Listing 6.2 relate to the interblock offset (i.e., getting to the beginning of the block a thread belongs to) and the last three to the intrablock offset (i.e., the distance from the beginning of the block).

Fortunately, in most cases the layout of the threads uses a small subset of dimensions, allowing the simplification of this formula (treating missing grid/block dimensions as equal to 1 and the corresponding coordinates as 0), or there is a direct association between the thread and data-to-be-processed layouts (e.g., processing points in a 3D lattice by an equal-size grid of threads), making the calculation of a scalar ID unnecessary. A more convenient way of getting a thread's scalar ID is discussed in Section 6.10.1, using the thread_rank method of a thread_block object.

Based on the above, we can modify the program of Listing 6.1 so that each thread prints out its ID: