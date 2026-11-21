```
```cpp
grid_group grd = this_grid ();

int myID = grd.thread_rank ();

int localID = blk.thread_rank ();

int totalThr = grid.size ();

int localIdx = blockIdx.x * blockDim.x; // starting point for data->
copy

// initiate the first transfer
transferred[whichBank] = memcpy_async (blk, &(cache[whichBank][0]),->
BLKSIZE; src + localIdx, N - localIdx, p);

p.commit (); // start the operation
localIdx += totalThr;

whichBank ^= 1;

while (localIdx < N) {

// initiate the next transfer
transferred[whichBank] = memcpy_async (blk, &(cache[whichBank]->
[0]), [0]), BLKSIZE, src + localIdx, N - localIdx, p);

p.commit (); // start the operation
localIdx += totalThr;

whichBank ^= 1;

// wait on the previous transfer to end
wait (blk, p, 1);

if (localID < transferred[whichBank]) // check if there are ->
actual data to process
oddCount += (cache[whichBank][localID] % 2);

}

// process the last batch of data
whichBank ^= 1;

wait (blk, p, 1);

if (localID < transferred[whichBank])
oddCount += (cache[whichBank][localID] % 2);

// reduction on a per-warp basis (tile is 32 threads)
thread_block_tile< 32 > tile = tiled_partition < 32 > (blk);

oddCount = reduce (tile, oddCount, cooperative_groups::plus < int ->
>());

// first thread in the tile group adds to global counter
if (tile.thread_rank () == 0)
atomicAdd (odd, oddCount);

} . .
```
```

Lines 2-5 contain all the include directives required to access the desired functionality (and the reduce function template). All the included functions belong to the cooperative_groups namespace, apart from the pipeline object, which is part of nvcuda::experimental.