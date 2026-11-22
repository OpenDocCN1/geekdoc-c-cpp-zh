| parallel_do | Processes work items in parallel |
| parallel_for_each | Provides parallel variant of std::for_each |
| parallel_pipeline | Performs pipelined execution |
| parallel_sort | Sorts a sequence |
| parallel_invoke | Evaluates several functions in parallel |
| CONTAINERS | |
| concurrent_hash_map | Provides associative container with concurrent access |
| concurrent_queue | Provides queue with concurrent operations |
| concurrent_bounded_queue | Provides bounded dual queue with concurrent operations |
| concurrent_vector | Provides class for vectors that can be concurrently grown and accessed |
| concurrent_unordered_map | Provides container that supports concurrent insertion and traversal |
| PRIMITIVES | |
| mutex | Provides mutual exclusion of threads from sections of code |
| atomic | Used for atomic operations |
| ALLOCATORS | |
| tbb_allocator | Allocates memory (may not be scalable) |
| scalable_allocator | Provides scalable memory allocation |
| zero_allocator | Allocates zeroed memory space |
| aligned_space | Allocates uninitialized memory space |

Listing 2-5 shows an example of using the parallel_for algorithm to print the value of a loop variable.

```
LISTING 2-5: A simple example of the TBB parallel_for algorithm

Available for download on Wrox.com

1: #include "tbb/tbb.h"
2: #include <stdio.h>
3: using namespace tbb;
4:
5: int main()
6: {
7:     parallel_for( size_t(0), size_t(20), size_t(1),
```