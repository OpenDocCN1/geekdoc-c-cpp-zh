```
// Scan phase 2: get lane 0 in each warp to find what to add to
// each warp partial results
if ((nyID % 32 == 0)
{
    for (int i = nyID + 32; i < blockDim.x; i += 32)
        atomicAdd (&toadd [i / 32], sm[myID + 31]); // multiple
    warps may be running
}
__syncthreads ();

// Scan phase 3: complete calculation
if (warpID > 0)
    sm[myID] += toadd[warpID];

// Store in global memory
if (nyID < N)
    res[myID] = sm[nyID];
}
scan <<< gridSize, blockSize, (blockSize + (blockSize/32+1)) *
        sizeof (int) >>> (da, N, dres);
...
```

The scan is performed in three phases:

(1) Intrawarp calculation, where the partial results limited to 32 successive elements are calculated.

(2) The partial results have to be offset by what is coming before them, i.e., the partial sums stored in the elements before lane 0 in each warp. These partial sums are accumulated under the control of lane 0 of the warp that produced them on lines 73–77. As we do not control when or how many warps will run concurrently, the atomic addition of line 76 is mandatory to avoid a data race. The produced offsets are stored in the toadd array, which has as many elements as the number of warps in the block (see execution configuration on line 90).

(3) Finally, the offsets are added to all the results except the ones produced by warp 0 (lines 82 and 83).

The key to making the shuffling up work as intended is the conditional update of a lane's data based on the existence of a source lane (line 65). The only problem with the above kernel is that it works only for a single block, so our input data is limited to 1024 elements (the maximum block size). Fortunately, the size does not have to be a multiple of the warp size, or a power of 2, or any other number. To go beyond one block without having to use multiple kernels, we need interblock coordination, which is examined in Section 6.10.2.

Please note that the following alternative for lines 62–67 is wrong, on account of warp primitives being collective operations. Unless all lanes identified in the mask call them, they block: