```
particles.emplace_back(4.0, 5.0, 6.0, 0.4, 0.5, 0.6);

// Particle objects will automatically be destroyed when the program
exits

return 0;
}
```

Here in the above program,

The PoolAllocator class manages a memory pool, which pre-allocates a large block of memory for future use. Instead of allocating memory from the system each time a new object is created, the allocator hands out pointers to blocks of pre-allocated memory from the pool. This greatly reduces the overhead of frequent allocations.

The allocate() function retrieves a pointer from the free list, which stores memory blocks that are not currently in use. If the free list is empty, a new memory block is allocated, and the free list is repopulated with new memory chunks. And, the deallocate() function adds memory blocks back to the free list, ensuring that the memory can be reused for future allocations.

The construct() and destroy() methods handle the construction and destruction of objects in the allocated memory. This allows us to safely create and destroy objects without worrying about memory leaks or uninitialized memory.