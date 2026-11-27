allocate() always throws bad_alloc and for which deallocate() has no effect. The same value is returned every time this function is called. For a return value p and a memory resource r, p->is_equal(r) returns r == p.

+   3 The default memory resource pointer is a pointer to a memory resource that is used by certain facilities when an explicit memory resource is not supplied through the interface. Its initial value is the return value of new_delete_resource().

```
memory_resource* set_default_resource(memory_resource* r) noexcept;
```

+   4 Effects: If r is non-null, sets the value of the default memory resource pointer to r, otherwise sets the default memory resource pointer to new_delete_resource().

+   5 Postconditions: get_default_resource() == r.

+   6 Returns: The previous value of the default memory resource pointer.

+   7 Remarks: Calling the set_default_resource and get_default_resource functions shall not incur a data race. A call to the set_default_resource function shall synchronize with subsequent calls to the set_default_resource and get_default_resource functions.

```
memory_resource* get_default_resource() noexcept;
```

+   8 Returns: The current value of the default memory resource pointer.

# 20.12.5 Pool resource classes [mem.res.pool]

# 20.12.5.1 Classes synchronized_pool_resource and unsynchronized_pool_resource [mem.res.pool.overview]

+   1 The synchronized_pool_resource and unsynchronized_pool_resource classes (collectively called pool resource classes) are general-purpose memory resources having the following qualities:

+   (1.1) — Each resource frees its allocated memory on destruction, even if deallocate has not been called for some of the allocated blocks.

+   (1.2) — A pool resource consists of a collection of pools, serving requests for different block sizes. Each individual pool manages a collection of chunks that are in turn divided into blocks of uniform size, returned via calls to do_allocate(size, alignment) is dispatched to the pool serving the smallest blocks accommodating at least size bytes.

+   (1.3) — When a particular pool is exhausted, allocating a block from that pool results in the allocation of an additional chunk of memory from the upstream allocator (supplied at construction), thus replenishing the pool. With each successive replenishment, the chunk size obtained increases geometrically. [Note: By allocating memory in chunks, the pooling strategy increases the chance that consecutive allocations will be close together in memory. — end note]

+   (1.4) — Allocation requests that exceed the largest block size of any pool are fulfilled directly from the upstream allocator.

+   (1.5) — A pool_options struct may be passed to the pool resource constructors to tune the largest block size and the maximum chunk size.

+   2 A synchronized_pool_resource may be accessed from multiple threads without external synchronization and may have thread-specific pools to reduce synchronization costs. An unsynchronized_pool_resource class may not be accessed from multiple threads simultaneously and thus avoids the cost of synchronization entirely in single-threaded applications.

```
struct pool_options {
size_t max_blocks_per_chunk = 0;
size_t largest_required_pool_block = 0;
};
```