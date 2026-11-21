# Sample Program: A Simple Custom Allocator

We will start by building a simple custom allocator that allocates memory in large chunks (or "pools") to reduce the overhead of frequent memory allocations. This allocator will be particularly useful for applications that frequently allocate and deallocate objects of the same size, such as particle systems in our ongoing program.

We will build a basic memory pool allocator, which pre-allocates a large chunk of memory and then hands out smaller portions as needed. When all the allocated memory is used, the allocator will request another chunk of memory.

```
#include

#include

#include

// A simple custom allocator using memory pooling

template T>

class PoolAllocator {
```