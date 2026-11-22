known as the _heap_. To make sure that threaded calls to `malloc` do not corrupt the heap pointers, `malloc` uses a lock. This lock has the effect of serializing any parallel use of `malloc`, making the parallel program run slow.

Scalable and lockless allocation functions are available to overcome this problem — for example, `scalable_malloc` provided with TBB.

Some memory allocation problems can be detected by static analysis of the code, whereas others can be detected only at run time.

# False Sharing

False sharing is quite a low-level concept, but it is worth being aware of because it can seriously impact a running program.

Reading and writing from memory is slow, so CPUs have local on-chip memory called _caches_ that are used to store copies of code and data from external memory. Each cache is organized into cache lines of contiguous memory.

Most CPUs have two or three cache levels. For example, my laptop (Intel Mobile Core 2 Duo) has an L1 and an L2 cache, with the L2 cache being shared between the CPU cores. The L2 cache is nearest the external memory; the L1 cache is nearest the CPU. The cache nearest external memory is referred to as the _last level cache_. Sharing the last level cache can introduce false sharing.

Figure 1-6 shows an example of false sharing. Variables `Var A` and `Var B` have already been loaded from external memory into the L2 cache line; in turn, each core also holds its own copy in its L1 cache.

![](bbox=[0.48, 0.49, 0.9, 0.76])

The variables are not shared between the two cores; the variable `Var A` is only ever accessed by Core 1, and `Var B` by Core 2. Because of the close proximity in memory of the two variables, they end up sitting in the same cache line.

When Core 2 changes the value of `Var B`, the processor will see that Core 1 also has a copy of the cache line and mark Core 1's cache line as invalid.

When Core 1 then modifies the value of `Var A`, the CPU will first flush its invalid L1 cache line and then reload the cache line from L2. If Core 1 alters `Var A` and then Core 2 alters `Var B` in a repeated sequence, this will result in the cache lines being continually flushed and updated. The flushing and updating of the cache line adds extra cycles to the time it takes to read the variables.

Although the variables are not logically shared between the two cores, because the two variables sit on the same cache line, they are effectively being shared by the mechanism the CPU employs to keep the cache line values correct.