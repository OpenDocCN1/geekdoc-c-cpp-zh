```
#include <cooperative_groups.h>
using namespace cooperative_groups;
```

The hierarchy of classes that are used to manage groups of threads has the class thread_group at its base. The thread_group class defines the following methods, which are inherited by all the subclasses:

```
// Returns the size of the group
unsigned int size();
// Returns an intragroup ID for the calling thread, in the range [0, ->
size() - 1]
unsigned int thread_rank();
// Barrier function
void sync();
```

An intrablock group that is comprised of all the threads in a block can easily be constructed by calling:

```
thread_block b = this_thread_block();
```

If one then calls:

```
b.sync();
```

it would be equivalent to __syncthreads();
And if one calls:

```
int myLocalID = b.thread_rank();
```

it would be equivalent to calculating a scalar intrablock identifier for the thread, instead of handling the components of threadIdx.

The thread_block class adds a few more methods to what is inherited from thread_group:

```
// Returns the position of the block in the grid. Equivalent to ->
blockIdx
static dim3 group_index();
// Returns the position of the thread in the block. Equivalent to ->
threadIdx
static dim3 thread_index();
// Returns the size of the block. Equivalent to blockDim
static dim3 group_dim();
```

Obviously using a group that contains all the threads in a block does not offer anything new. But once we have a group, it can then be partitioned in subgroups.