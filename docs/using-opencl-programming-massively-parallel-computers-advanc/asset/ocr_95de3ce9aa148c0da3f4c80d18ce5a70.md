The first number in triangle braces is the number of work groups. In CUDA vocabulary, this means the number of blocks. The block is a thread organization unit, similar to a work group in OpenCL. The number of blocks which can be run at once also has some limits, but it is much higher than the maximal number of threads in a single block. Usually, common GPUs are able to run up to 65535 blocks. The block set scheduled for a run is called a grid.

The simple example discussed here is far too small to fully occupy the whole GPU. It uses only 8 threads organized linearly in one block only. Bigger problems require a more complicated organization of threads and blocks, and their configuration does not have to be expressed by integer numbers. Blocks and threads can be organized in multidimensional areas by the usage of the dim3 type (which is a C structure with three fields: x, y, and z, denoting three dimensions in 3D space). Blocks in the grid can be run either as a linear or a two-dimensional area of blocks. Threads can be run either as one-, two- or three-dimensional blocks. Let's see some examples.

The run where there are two blocks of threads (maximum value of n is 1024 for the Tesla C1060 or 2048 for the Tesla C2070):

```
saxpy <<< 2, n/2 >>>(devZ, a, devX, devY, n);
```

Because of the two blocks, the number of threads in one block has to be divided by two. In this configuration, the same number of threads will be run as for <<<1,n>>>, but in two smaller blocks. It is even possible to run one single thread per block, with n blocks:

```
saxpy <<< n, 1 >>>(devZ, a, devX, devY, n);
```

This setup allows computation of SAXPY for vectors of 65535 elements. Two-dimensional grid configuration requires the usage of special variables of the type dim3.

```
dim3 grid(2,2);
dim3 block(2);
saxpy <<< grid, block >>>(dev_a, devX, devY, n);
```

In this case, the grid is defined as a two-dimensional area of size 2x2 and the variable grid has field x equal to 2, y equal to 2 and z equal to 1. The whole grid contains 4 blocks. The block itself is defined by the block variable, which has the same structure, so the x dimension has the value of 2 and the remaining fields are equal to 1. Because the dim3 type is a 3D structure internally, the whole shape for the grid has dimensions of {2,2,1} and each block in the grid has dimensions of {2,1,1}. Such configuration of a launch also computes 8 elements of the vector. In real applications, the grid and block sizes have to be computed. For 2048 elements in the vector, this computation can look like this:

```
dim3 grid( n/32, 1, 1);
dim3 block( 32, 1, 1);
```