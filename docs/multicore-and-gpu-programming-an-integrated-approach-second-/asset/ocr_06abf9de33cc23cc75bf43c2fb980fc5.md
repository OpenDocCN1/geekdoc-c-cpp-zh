or, in the jargon of the cooperative groups library, tiles, using the following function template:

```
template <unsigned int tileSize, typename ParentT>
thread_block_tile<tileSize> tiled_partition(const ParentT& g);
```

The partitioning can be done in tiles with a size which is a power of 2, and up to 32 threads. The threads of the original/parent group are split into tiles according to the outcome of the [formula] expression to form a total of [formula] tiles. Each thread acquires a new rank within the tile it is assigned to, given by g.thread_rank() % tileSize.

Working with tiles can be simplified with a number of methods that allow the programmer to retrieve information about the total number of tiles and the position of a tile within a group of tiles:

```
// thread_block_tile <> methods:
// Returns the number of tiles created by the tiled_partition call
unsigned long meta_group_size() const;
// Returns the position of a tile within a group produced by -> partitioning
unsigned long meta_group_rank() const;
```

A call to tiled_partition is a collective operation, so it will block until all the threads in the parent group make it. The thread_block_tile<> instances offer methods similar to warp primitives such as:

```
// List of methods provided by the thread_block_tile class template.
// T can be any primitive 32- or 64-bit data type
// The match_* methods require compute capability 7.x and above
// Returns the var from the thread with rank src_rank
T shfl(T var, unsigned int src_rank)
// Returns var from the thread ranked +delta
T shfl_down(T var, int delta)
// Returns var from the thread ranked -delta
T shfl_up(T var, int delta)
// Returns var from the thread ranked (thread_rank() ^ mask)
T shfl_xor(T var, int mask)
```