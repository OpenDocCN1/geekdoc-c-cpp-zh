

```c
if ((d[myID] % 2))
{
    unsigned mask = __activemask();
    int tmp = __popc(mask); // count the bits
    int lsb = __ffs(mask); // find the first lane to be in
    // this code block
    if ((localID % 32 == lsb - 1)) {
        count[warpID] = tmp;
    }
}
__syncthreads();

// Phase 2: partial results consolidation
if (warpID == 0)
{
    unsigned mask = 0xffffffff;
    int val = count[localID];
    for (int offset = 16; offset > 0; offset /= 2)
        val += __shfl_down_sync(mask, val, offset);
    if (localID == 0) // lane 0 in all warps
        atomicAdd(adds, val);
}
```

The key points of the above kernel are:

- The threads that are assigned odd numbers diverge into the body of the if statement on line 106. The active lanes in that block are discovered on line 108 and counted on line 109 using the __popc primitive. __popc counts the set bits in its argument.[21]
- The partial result is stored in the count array at a location indexed by the warp ID (line 112). The lane responsible for this action is selected by getting the first active lane on line 110. The __ffs primitive returns the position of the first non-zero bit in an integer, with positions starting from 1 (hence the subtraction of 1 on line 111).
- Once the first phase is complete, there are <= 32 partial results stored in the beginning of the count shared memory array. This implies that only one warp needs to perform the second consolidation phase.

Lines 104-115 can be replaced with the following to the same effect:

```c
int predicate = 0;
if (myID < N)
    predicate = d[myID] % 2;

unsigned mask = 0xffffffff;
unsigned active = __ballot_sync(mask, predicate);
int tmp = __popc(active);
int lsb = __ffs(mask);
if ((localID % 32 == lsb - 1))
    count[warpID] = tmp;
__syncthreads();
...
```

## 6.10 Cooperative groups

Cooperative groups is an extension to CUDA initially introduced in v9.0, that allows the user to selectively group threads at all possible levels of granularity, starting from the warp all the way up to *multiple devices*! This is an extremely powerful extension to CUDA, given that up to the introduction of this technology, the only coordination possible was between the threads of a single block.

Cooperative groups provide for this purpose the following facilities:

- A set of data types for representing groups of threads and associated operations for inspecting and managing them (e.g., getting the rank of a thread within a group or splitting a group into more groups).
- Collective functions that operate on the members of a group, such as barriers, shuffle operations and vote operations. The availability of these depends on the granularity of the group. For example, only a barrier operation is available at all levels.

The CUDA 11 SDK documentation identifies two types of groups: **implicit**, which are created by default when a kernel is launched, and **explicit**, which are created by programmer action during kernel execution. In the following sections we follow a different classification, based on the scope of the group actions.

Apart from the unique capabilities that cooperative groups add to the CUDA toolkit, they also promote a shift in CUDA development, as the objects used to represent the groups of threads can be passed as parameters to other device functions. This means that we can elegantly control thread workflow by organizing them in groups instead of checking their placement in the block/grid via the intrinsic variables such as `threadIdx` and `blockIdx`.

### 6.10.1 Intrablock cooperative groups

Intrablock cooperative groups are an evolution of the warp functions described in Section 6.9, in that they allow similar functionality to be implemented but with less programmer effort.

In order to create an intrablock cooperative group of threads, one has to start by including the following lines in the source program:

```c
#include <cooperative_groups.h>
using namespace cooperative_groups;
```

The hierarchy of classes that are used to manage groups of threads has the class thread_group at its base. The thread_group class defines the following methods, which are inherited by all the subclasses:

```
// Returns the size of the group
unsigned int size();
// Returns an intragroup ID for the calling thread, in the range [0, size() - 1]
unsigned int thread_rank();
// Barrier function
void sync();
```

An intrablock group that is comprised of all the threads in a block can easily be constructed by calling:

```c
thread_block b = this_thread_block();
```

If one then calls:

```c
b.sync();
```

it would be equivalent to __syncthreads();
And if one calls:

```c
int myLocalID = b.thread_rank();
```

it would be equivalent to calculating a scalar intrablock identifier for the thread, instead of handling the components of threadIdx.

The thread_block class adds a few more methods to what is inherited from thread_group:

```
// Returns the position of the block in the grid. Equivalent to blockIdx
static dim3 group_index();
// Returns the position of the thread in the block. Equivalent to threadIdx
static dim3 thread_index();
// Returns the size of the block. Equivalent to blockDim
static dim3 group_dim();
```

Obviously using a group that contains all the threads in a block does not offer anything new. But once we have a group, it can then be partitioned in subgroups.

or, in the jargon of the cooperative groups library, tiles, using the following function template:

```c
template <unsigned int tileSize, typename ParentT>
thread_block_tile<tileSize> tiled_partition(const ParentT& g);
```

The partitioning can be done in tiles with a size which is a power of 2, and up to 32 threads. The threads of the original/parent group are split into tiles according to the outcome of the [formula] expression to form a total of [formula] tiles. Each thread acquires a new rank within the tile it is assigned to, given by g.thread_rank() % tileSize.

Working with tiles can be simplified with a number of methods that allow the programmer to retrieve information about the total number of tiles and the position of a tile within a group of tiles:

```
// thread_block_tile <> methods:
// Returns the number of tiles created by the tiled_partition call
unsigned long meta_group_size() const;
// Returns the position of a tile within a group produced by partitioning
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

```
// Returns a non-zero value if any of the threads in the tile
// provide a non-zero predicate
int any(int predicate)

// Returns a non-zero value if all the threads in the tile provide a
// non-zero predicate
int all(int predicate)

// Returns an integer whose Nth bit is set if the Nth thread in the
// tile provides a non-zero predicate
unsigned int ballot(int predicate)

// Returns a mask identifying the set of threads that have the same
// val. If no other thread has a matching val, only the
// thread_rank()-th bit will be set
unsigned int match_any(T val)

// Returns (1<<size() - 1) (a mask with all bits set), if all the
// threads provide the same val pred is set to true if this
// condition holds
unsigned int match_all(T val, int &pred)
```

These are identical in functionality to their warp counterparts. In fact they do use the warp primitives internally. The only differences are that (a) the mask is implicit (the tile itself) and (b) they are adjusted for the — possibly — smaller size of the group of threads. For example, while `__ballot_sync` returns a 32-bit unsigned integer which has the ith bit set one if the ith lane provides a non-zero predicate, the `ballot()` method returns the same type of data, but the ith bit is set to one if the ith ranked thread provides a non-zero predicate.

For example, the following kernel code:

```c
thread_block b = this_thread_block();
thread_block_tile<4> t = tiled_partition<4>(b);
int res = t.match_any(t.thread_rank() % 2);
printf("%d Tile ID %i Result: %i\n", myID, t.thread_rank(), res);
```

compiled with:

```c
$ nvcc -arch=compute_70 example.cu
```

would produce

| ID | TileID | Result | Note |
|---|---|---|---|
| 0 | 0 | 5 | <= Matching with thread 2 |
| 1 | 2 | 10 | |
| 2 | 2 | 10 | <= Matching with thread 0 |
| 3 | 3 | 5 | |
| 4 | 0 | 10 | |
| 5 | 1 | 10 | |

