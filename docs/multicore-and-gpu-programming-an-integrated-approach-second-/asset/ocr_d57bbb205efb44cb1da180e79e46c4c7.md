```
{
extern __shared__ int count[];
int myID = blockIdx.x * blockDim.x + threadIdx.x;
int localID = threadIdx.x;
count[localID] = 0;
if (nyID < N)
    count[localID] = c[myID] % 2;
__syncthreads ();
// reduction phase: sum up the block
int step = 1;
int otherId = localID + step;
while ((otherId < blockDim.x) && ((localID & step) == 0) )
{
    count[localID] += count[otherId];
    step <<= 1;
    otherId = localID | step;
    __syncthreads ();
}
// add to global counter
if (localID == 0)
    atomicAdd (&count[0], count[0]);
}
```

The reduction phase can be accomplished by utilizing the “shuffle down” __shfl_down_sync function to perform the reduction in two phases: one for collecting the result within a warp and two for accumulating the partial warp results:

# Listing 6.33: A kernel for counting odd numbers using warp primitives.

```
// File : odd_warpPrim.cu
__global__ void countOdds (int *d, int N, int *odds)
{
extern __shared__ int count[];
int myID = blockIdx.x * blockDim.x + threadIdx.x;
int totalThr = blockDim.x * gridDim.x;
int localID = threadIdx.x;
count[localID] = 0;
for(int i = myID; i < N; i+= totalThr)
    count[localID] += c[i] % 2;
__syncthreads ();
// reduction phase 1: sum up the warp results
unsigned mask = 0xffffffff;
int val = count[localID];
for(int offset=16; offset>0; offset/=2)
{
    val += __shfl_down_sync(mask, val, offset);
    if(localID % 32 ==0) // lane 0 in all warps
```