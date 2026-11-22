# 5.2 WORK-SHARING THREAD POOL (TREE TRAVERSAL)

This section discusses a work-sharing approach among threads. Assume we have a thread pool with a fixed capacity of c > 1 idling threads as discussed in Section 4.6. Subsequently, we submit a single task being executed by one thread. Hence, the utilization rate of our pool remains low at 1/c unless someone submits a new job. In order to improve the utilization rate of resources one could pursue the following scheduling strategy: each thread executing a task (initially one) shares parts of its work load with other idling threads as long as the number of active threads is smaller than the capacity c. In the following we extend our custom thread pool implementation from Section 4.6 to support the dynamic redistribution of work among threads.

# USE CASE FOR A WORK-SHARING THREAD POOL

Before we start coding, let us have a look at a typical use case. Assume we want to traverse a binary tree with a recursive scheme as shown in Listing 5.6. At each node we perform some compute-intensive operation.

```
#include <lostream>
#include <cstdint>
#include "../include/hpc_helpers.hpp"
void waste_cycles(uint64_t num_cycles) {
    volatile uint64_t counter = 0;
    for (uint64_t i = 0; i < num_cycles; i++)
        counter++;
}
void traverse(uint64_t node, uint64_t num_nodes) {
    if (node < num_nodes) {
        // do some work
        waste_cycles(1e15);
        // visit your children more often!
        traverse(2*node+1, num_nodes);
        traverse(2*node+2, num_nodes);
    }
}
int main() {
    TIMERSTART(traverse)
    traverse(0, 1<<20);
    TIMERSTOP(traverse)
}
```

Listing 5.6: Sequential tree traversal using recursion.