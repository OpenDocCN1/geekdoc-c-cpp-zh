
or, with some often used constants and variables:

```
dim3 grid(size_x/TILE_DIM, size_y/TILE_DIM);
dim3 block(TILE_DIM, BLOCK_ROWS);
```

The configuration of the kernel run can be extended by adding two more parameters (shared memory size and stream execution number), but they will not be explained here. Suggested reading is in [4] and [30]. An example of the kernel launch with 1024 bytes of shared memory (shared in CUDA terminology; in OpenCL, it is called local memory), is shown below:

```
dim3 gridsize( n/TILE, 1, 1);
dim3 blocksize( TILE, 1, 1);
saxpy <<< gridsize, blocksize, 1024 >>>(. . .);
```

Using this calling method, an additional shared memory is allocated and accessible as an independent memory associated with each block. Threads can communicate with each other using this very memory.

The similar architecture and different names can lead to confusion. A comparison of nomenclature in OpenCL and CUDA is collected in table A.3 [4].

## Table A.3: Comparison between CUDA and OpenCL nomenclature.

| CUDA name | OpenCL name |
| :--- | :--- |
| global memory | global memory |
| constant memory | constant memory |
| shared memory | local memory |
| local memory | private memory |
| kernel | kernel |
| host program | host program |
| grid | NDRange (index space) |
| block | work group |
| thread | work item |

The CUDA kernel has to be properly defined. First, it can not return any type, thus it is a **void** function. The argument list can contain only data passed by the value or pointer to GPU allocated memory. Kernel function can launch only functions defined with the `__device__` prefix. It can not make recursive or far function calls. This makes debugging a bit harder, because no function from the standard C library can be called.

The shape of grids and blocks has significant influence on further calculation. They not only shapes the task to solve, but also may require additional calculations. For example, if there is a large vector to calculate and it has to be processed in a single-row manner, then the number of threads possible to run inside one block will not be sufficient. The usage of multiple blocks will require special addressing instructions, as shown in the full example kernel in the next sections.

In the example shown in listing A.1, the kernel function is simple (look also for the version in listing A.2, which has range control added):

| Variable | Description |
| :--- | :--- |
| threadIdx | 3-dimensional thread index inside the block. |
| blockDim | 3-dimensional size of the block |
| blockIdx | 3-dimensional block index inside the grid |
| gridDim | 3-dimensional grid size |

```
__global__ void saxpy(float *dev, float *a, float *devx, float *devy){
int i = threadIdx.x;
dev[i] = a * devx[i] + devy[i];
}
```

The most notable C extension is __global__, mentioned earlier in this section. The other one is the threadIdx variable, which in this scope is predefined. It contains the index number of each particular thread. In the case of vector size 8, the first thread ID has number 0 and the last one has number 7. Indexing of threads can be done using the dim3 type, so the whole index is 3-dimensional, with the fields of {x,y,z}. Each of these fields denotes the thread index in one dimension of the block. The maximal dimensions of the block used for calculation are stored in blockDim (also of type dim3).

Besides the threadIdx variable, there are a few other predefined variables, which exist in the scope of kernel function. They are collected in table A.4. Although the grid is described by a 3-dimensional variable, the device limits cause the size of the grid to be at most two dimensional. The last field, z, has just the value of 1.

The data index calculation is simple, as in line 20 of the listing A.1. Each vector element is processed in its own thread, and the thread index number is the same as the corresponding index of the vector element. For bigger problems, this is not sufficient. The threads inside the different blocks must also use other predefined variables, because the numbering with threadIdx is the same for each block and always starts from 0. Therefore, the proper data index is calculated from the general formula:

dataindex = threadIdx + blockIdx * blockDim (A.1)

In the case of one-dimensional data laid over the x-axis (which is often default), the x-field should be used and the formula becomes: threadIdx.x + blockIdx.x * blockDim.x. This gives the exact index number for each element of the long vector after a split into several blocks. For other runtime configurations, other formulas should be used; see section A.2.2.

The kernel function for SAXPY calculation has one serious flaw. It is far too simple to be operational without errors. Simplicity here is a bad thing, because there is no control of the data limits. In some circumstances, this function can write data beyond the allowed range by using too big an index value. Therefore, a valid function has to check if the index value does not exceed the allowed range stored and passed in by n:

```
// cuda kernel with index limited to n
__global__ void saxpy(float *z, float a, float *x, float *y, int n) {
    int i = threadIdx.x;
    if(i < n) // check for allowed index range
        z[i] = a * x[i] + y[i];
}
```

### Listing A.2: Repaired SAXPY kernel with range checking

The limit checking added to the kernel shown in listing A.2 is very important because without this, this kernel can cause data errors that are very difficult to find or even random runtime errors. For more complicated cases, tests can be launched from a dedicated device function defined elsewhere.

## A.2.2. Blocks and Threads Indexing Formulas

Depending on the different shape of the grid and blocks, there are a number of formulas to calculate the real, unique index of data.

There is a limited number of combinations of one- or two-dimensional grids with one-, two- or three-dimensional blocks of threads. In the formulas below, additional variables are introduced. Bindex is the unique block index, Tindex is a real, unique data index. Both variables are compatible with integers. Also, the 1D, 2D or 3D symbols mean the shape of space (1D - vector, 2D - matrix, 3D - cube matrix). If the value of 1 is given, that means there is an exact array of 1 element used. It is assumed that in the case of 1D shape, the x-axis is used. So, the formulas are the following:

- 1. One block in the grid, with one thread only (1:1). This is the simplest possible case and there is no parallelism at all.

```
Bindex = 1;
Tindex = 1;
```

- 2. One block in the grid, threads organized in a one-dimensional array (1:1D). This case works only if the number of threads does not exceed the GPU limits.

```
Bindex = 1;
Tindex = threadIdx.x;
```

- 3. One block in the grid, two-dimensional array of threads (1:2D). The GPU limit causes the threads to be limited to the rectangle with an area not bigger than the maximal thread count possible. For square blocks, this number is sqrt(GPU limit), usually (int)sqrt(512) or (int)sqrt(1024), which gives rather small numbers of 22 and 32, respectively.

```
Bindex = 1;
Tindex = blockDim.x * threadIdx.y + threadIdx.x;
```

- 4. One block in the grid, three-dimensional set of threads (1:3D). This case is even more limited by the total number of threads possible to run in a single block (for cubic shapes, it is 8 for the Tesla C1060 or 10 for the Tesla C2070).

```
Bindex = 1;
Index = blockDim.x * blockDim.y * threadIdx.z + blockDim.x * threadIdx.y + threadIdx.x;
```

- 5. One-dimensional array of blocks, one thread per block (1D:1). This configuration usually allows running usually up to 65535 threads and so is the maximum data size handled.

```
Bindex = blockIdx.x;
Index = Bindex;
```

- 6. One-dimensional array of blocks, one-dimensional array of threads (1D:1D). This setup is very often used. It is capable of handling 65535 blocks x 512 (or 1024) threads, which gives 33553920 (or 67107840) simple data elements.

```
Bindex = blockIdx.x;
Index = Bindex * blockDim.x + threadIdx.x;
```

- 7. One-dimensional array of blocks, two-dimensional array of threads (1D:2D).

```
Bindex = blockIdx.x;
Index = Bindex * threadIdx.y + threadIdx.x;
```

- 8. One-dimensional array of blocks, three-dimensional array of threads (1D:3D).

```
Bindex = blockIdx.x;
Index = blockIdx.x * blockDim.x * blockDim.y * blockDim.z + threadIdx.z * blockDim.y * blockDim.x + threadIdx.y * blockDim.x + threadIdx.x;
```

- 9. Two-dimensional array of blocks and one thread per block (2D:1).

```
Bindex = gridDim.x * blockIdx.y + blockIdx.x;
Index = Bindex;
```

- 10. Two-dimensional array of blocks and one-dimensional array of threads (2D:1D).

```
Bindex = blockIdx.y * gridDim.x + blockIdx.x;
Index = Bindex * blockDim.x + threadIdx.x;
```
