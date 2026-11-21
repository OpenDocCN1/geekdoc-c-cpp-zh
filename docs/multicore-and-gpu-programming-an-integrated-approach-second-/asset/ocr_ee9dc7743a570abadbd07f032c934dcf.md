```
extern __shared__ int count[];
int myId = blockIdx.x * blockDim.x + threadIdx.x;
int totalThr = blockDim.x * gridDim.x;
int localId = threadIdx.x;
count[localId] = 0;
for (int i = myId; i < N; i += totalThr)
    count[localId] += (d[i] % 2);
__syncthreads ();
for (int stride = blockDim.x / 2; stride > 0; stride >>= 1)
    if (localId < stride)
        count[localId] += count[localId + stride];
__syncthreads ();
// reduction phase: sum up the block
// ...
/*
int main (int argc, char **argv)
{
    ...
    cudaDeviceProp pr;
    cudaGetDeviceProperties (&pr, 0); // replace 0 with
    appropriate ID in case of a multi-GPU system
    int SM = pr.multiProcessorCount;
    int blockSize = 256;
    int blockPerSM, gridSize;
    cudaOccupancyMaxActiveBlocksPerMultiprocessor(&blockPerSM, (void *) countOdds, blockSize, sharedSize(blockSize));
    gridSize = min ( (int)cell (1.0 * N / blockSize), blockPerSM * SM);
    countOdds <<< gridSize, blockSize, blockSize * sizeof (int) >>> (d, N, dres);
    ...
}
```

The kernel modifications are on lines 122 and 123, where threads go through the input data using a loop. The block size is fixed on line 136 and the optimum number of blocks per SM is calculated on line 138.

In order to calculate the size of the grid, we need the number of SMs available (retrieved on lines 132–134) and the maximum number of blocks that can be used to tackle the given problem ( ⌈N/blockSize⌉ ). Using these two numbers, we can calculate the grid size on line 140.

In summary, this section provides an initial approach to solving the execution configuration problem via a custom function and via the library functions provided by NVidia for the same purpose. Neither is perfect. The best execution configuration can only be determined by experimentation, as performance depends on many factors and not just occupancy (e.g., register consumption). Thus it is imperative that the application is tested for various configurations and inputs. Nvidia’s Visual Profiler is an indispensable tool in this quest (see Section 6.13).