# Listing 6.36: A cooperative groups-based filtering program for removing the even numbers from an array.

```
// File : odd_CGfilter.cu
#include <cooperative_groups.h>
using namespace cooperative_groups;

__global__ void countOdds (int *wd, int N, int *oddBlockCount)
{
    __shared__ int count;

    int myID = blockIdx.x * blockDim.x + threadIdx.x;
    int localID = threadIdx.x;
    bool isOdd=false;
    if (localID==0)
        count=0;
    __syncthreads ();

    if (myID < N)
        isOdd = wd[myID] % 2;

    if(isOdd)
    {
        coalesced_group active = coalesced_threads();
        if(active.thread_rank()==0)
            atomicAdd(&count, active.size());
    }
    __syncthreads ();

    if (localID == 0)
        oddBlockCount[blockIdx.x] = count;
}

// global__ void moveOdds (int *src, int N, int *dest, int *-> oddBlockCount)
{
    int myID = blockIdx.x * blockDim.x + threadIdx.x;
    bool isOdd=false;
    if (myID < N)
        isOdd = src[myID] % 2;

    if(isOdd)
    {
        coalesced_group active = coalesced_threads();
        int offset;
        if(active.thread_rank() == 0)
            offset = atomicAdd(&oddBlockCount + blockIdx.x, active.size());
        offset += active.shfl(offset, 0);
        dest[offset + active.thread_rank()] = src[myID];
    }
}
```