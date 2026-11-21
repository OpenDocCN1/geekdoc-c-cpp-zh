```
oddCount = cache[localID];
oddCount = reduce (activeWarps, oddCount, ->
cooperative_groups::plus < int >());
*odd = oddCount;
}
}
}
// -----------------------------------------------------------
// main (int argc, char **argv)
{
int N = atoi (argv[1]); // size of array to process
unique_ptr < int [] > h_a; // host (h) and
int *d_a; // device (d*) pointers
int *h_odd;
int *d_odd;
int *d_perBlock;
// allocate and initialize host data
h_a = make_unique < int [] > (N);
CUDA_CHECK_RETURN (cudaMalloc ((void **)&d_a, sizeof (int) * N));
CUDA_CHECK_RETURN (cudaMempcy (d_a, h_a.get (), sizeof (int) * N, ->
cudaMemcpyHostToDevice));
int blockSize = BLKSIZE, gridSize;
CUDA_CHECK_RETURN (cudaMalloc ((void **)&d_odd, sizeof (int)));
CUDA_CHECK_RETURN (cudaMempet ((void **)&d_odd, 0, sizeof (int)));
CUDA_CHECK_RETURN (cudaMalloc ((void **)&d_perBlock, sizeof (int) ->
* gridSize));
void *args[] = { &d_a, &N, &d_odd, &d_perBlock };
cudaLaunchCooperativeKernel ((void *) countOdds, gridSize, ->
blockSize, args, 0);
CUDA_CHECK_RETURN (cudaMempcy (&h_odd, d_odd, sizeof (int), ->
cudaMemcpyDeviceToHost));
...
```

The kernel in Listing 6.41 works in four steps. The last two are mirroring the first two. In detail:

+   **Step 1:** The thread-local results are accumulated by splitting the block into tiles of 32 threads each (line 22) and calling the reduce collective function. The block is represented by the blk variable (defined on line 9). The partial results are stored in the cache shared-memory array defined on line 7 by the “leader”, i.e., the thread ranked 0, of each tile (lines 27–28). As the maximum block size is 1024 threads, there can be no more than 32 32-thread tiles, hence the hardcoded size of the cache array.