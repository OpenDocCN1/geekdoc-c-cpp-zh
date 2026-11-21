```
int deviceCount = 0;
cudaGetDeviceCount(&deviceCount);
if(deviceCount == 0)
    printf("No CUDA compatible GPU exists\n");
else
{
    cudaDeviceProp pr;
    for(int i=0;i<deviceCount;i++)
    {
        cudaGetDeviceProperties(&pr, i);
        printf("Dev #%i is %s\n", i, pr.name);
    }
}
```

The multiProcessorCount field can be used to derive the minimum number of blocks a grid should be made of if it is to use all the SMs in a GPU. Obviously we need at least as many blocks as the number of SMs, and ideally an integer multiple of this number, in order to get multiple resident blocks on each SM. The number of resident blocks depends on the block size and on how many resources (e.g., registers and shared memory) each block will need to consume.

If the number of blocks cannot reach the number of SMs, another kernel could possibly run on the remaining SMs by scheduling it on a separate stream (see Section 6.7.5).

One of the myths surrounding kernel deployment optimization is that the best approach is the one maximizing occupancy (defined in Eq. (6.1)). This probably came to be due to the importance NVidia documentation gave to said subject. However, it has been proven that lower occupancy can lead to better performance [60].

A key point here is that there are cases where lower occupancy and a smaller number of threads per block can provide better performance if the kernel is properly designed to take advantage of the more available resources per thread. Summarizing the general guidelines that one should follow:

+   • Do more parallel work per thread. Ideally, this should be composed by items that can be executed concurrently by the warp schedulers.
+   • The grid should be big enough to provide multiple (e.g., three or four) blocks per SM.
+   • Threads per block should be a multiple of warp size to avoid wasting computing resources on underpopulated warps. An initial choice of between 128 and 256 threads is a good one for experimentation.
+   • Use big enough blocks to take advantage of multiple warp schedulers. All devices since the introduction of compute capability 3.0 have four warp schedulers per SM, which means we should have at least 4 warp-size-sized blocks.
+   • Use more registers per thread to avoid access to shared memory. This may mean that the number of threads has to be smaller than suggested above if the register file is not big enough (e.g., 64). This contradiction can be resolved through testing.