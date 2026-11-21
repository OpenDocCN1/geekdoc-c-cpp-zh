# Listing 6.13: A function for calculating the execution configuration of a kernel.

```
// File : executionConfHcu.cu
//
// In : numberOfThreads, registersPerThread , sharedPerThread
// Out : bestThreadsPerBlock, bestTotalBlocks
void calcExecConf (int numberOfThreads, int registersPerThread, int ->
sharedPerThread, int &bestThreadsPerBlock, int &bestTotalBlocks)
{
cudaDeviceProp pr;
cudaGetDeviceProperties (&pr, 0); // replace 0 with ->
appropriate ID in case of a multi-GPU system
int SMs = pr.multiProcessorCount;
int warpSize = pr.warpSize;
int warp = pr.warpSize;
int sharedMem = pr.sharedMemPerBlock;
int maxThreadsPerSM = pr.maxThreadsPerMultiProcessor;
int totalBlocks;
float imbalance, bestImbalance;
int threadsPerBlock;
int numwarpSchedulers = 4; // default for all CCs

bestImbalance = SM;

// Initially calculate the maximum possible threads per block. ->
// Incorporate limits imposed by:
// 1) SM hardware
threadsPerBlock = maxThreadsPerSM;
// 2) registers
threadsPerBlock = min(threadsPerBlock, maxRegs /registersPerThread->
);
// 3) shared memory size
threadsPerBlock = min(threadsPerBlock, sharedMem /sharedPerThread)->
;
// make sure it is a multiple of warpSize
int tmp = threadsPerBlock / warp;
threadsPerBlock = (tmp + 1)* warp;

for (; threadsPerBlock >= numwarpSchedulers * warp && ->
bestImbalance >= 0; threadsPerBlock -= warp)
{
totalBlocks = (int) ceil((1.0 * numberOfThreads / ->
threadsPerBlock);

if ((totalBlocks % SM == 0)
imbalance = 0;
else
{
int blocksPerSM = totalBlocks / SM; // some SMs get this ->
number and others get +1 block
imbalance = (SM - (totalBlocks % SM)) / (blocksPerSM + ->
1.0);
}
```