![](bbox=[0.22, 0.11, 0.72, 0.32])

FIGURE 6.2 The GS/GP CUDA execution model. The host machine may continue execution (default behavior) or may block, waiting for the completion of the GPU threads.

![](bbox=[0.15, 0.4, 0.78, 0.56])

FIGURE 6.3 An example of the grid/block hierarchy used to describe a set of threads that will be spawned by CUDA. The figure illustrates a 4 x 3 x 2 grid, made by 3 x 2 blocks. The grid connections are there only for illustrative purposes.

CUDA solves this problem by organizing the threads in a 6D structure (lower dimensions are also possible)! Each thread is aware of its position in the overall structure, via a set of intrinsic variables/structures. With this information a thread can map its position to the subset of data that it is assigned to.

Threads are organized in a hierarchy of two levels as shown in Fig. 6.3. At the lower level threads are organized in blocks that can be of one, two, or three dimensions. Blocks are then organized in grids of one, two, or three dimensions. The sizes of the blocks and grids are limited by the capabilities of the target device. The rationale behind this organization, which lies partly in hardware issues and partly in software engineering issues, is revealed in Sections 6.3 and 6.6.

NVidia uses the compute capability (CC) specification to encode what each family of GPU chips is capable of. The part that is related to grid and block sizes is shown in Table 6.1. Devices of compute capability 1.x & 2.x are no longer