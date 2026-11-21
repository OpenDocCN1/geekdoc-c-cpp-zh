```
// Returns the value of "var" held by the source lane. Source lane ->
ID is calculated as (srcLane % width) in case srcLane is outside
the valid range [0,width-1]
__shfl_sync
unsigned mask,	// "mask" for participating threads (IN)
T var.		// Value contributed by each lane (IN)
int srcLane	// Lane to broadcast "var" (IN)
int width = warpSize)	// If width is less than warpSize, warp
		// is split into sections.
		// with each section having lane IDs
		// starting from 0 (IN)
```

Shuffling up would allow the coding of scan/prefix-sum operations if it wasn't for the issue of no-source lanes that leads to data corruption in our shuffle down example (an example of prefix-sum is shown in Fig. 7.10).

An easy fix would be a kernel logic similar to the following:

# Listing 6.34: A kernel for calculating a summation scan, using warp primitives.

```
// File : warpScan.cu
__global__ void scan ( int *d, int n, int *res)
{
 extern __shared__ int shm[];
 _aligned __int __toadd;	// what to add to each warp partial ->
 results
 toadd = shm + blockDim.x;	// find beginning of toadd array
 int myID = threadIdx.x;
 int warpId = myID / 32;
 if (myID % 32 == 0)
 toadd[warpId] = 0;
 shm[myID] = 0;
 if (myID < n)
 shm[myID] = d[myID];
 __syncthreads ();
 //
 // Scan phase 1: partial warp results
 unsigned mask = 0xffffffff;
 int val = shm[myID];
 for (int offset = 1; offset < 32; offset == 2)
 {
 int tmp = __shfl_up_sync (mask, val, offset);
 if (myID % 32 >= offset >= 0) // source exists?
 val += tmp;
 }
 shm[myID] = val;
 __syncthreads ();
 //
```