# 9.2 Parallel Design Patterns Overview

The design patterns tailored for parallel computing are instrumental in structuring and optimizing concurrent algorithms to fully harness modern multi-core and distributed architectures. This section extensively examines the canonical patterns employed in parallel execution, their underlying principles, and their practical considerations. Advanced programmers must grasp the interplay between concurrency control, task scheduling, data encapsulation, and communication overhead to choose the appropriate pattern for the problem domain.

At the core of parallel design patterns lies the imperative to decompose computational tasks into discrete units with well-defined interfaces, thereby allowing for concurrent execution. One of the foremost patterns is Task Parallelism, where independent tasks are executed concurrently across available processing units. In this context, the decomposition granularity is a critical factor: overly fine-grained tasks introduce synchronization overhead, while excessively coarse-grained tasks may not fully exploit parallelism. A refined solution typically involves dynamic task scheduling and work-stealing algorithms, which balance the load among threads. The following example demonstrates a rudimentary task parallelism setup utilizing C++ std::async for launching tasks in a concurrent manner:

```
```cpp
#include <future>
#include <vector>
#include <numeric>
#include <iostream>

int compute_chunk(int start, int end) {
    int sum = 0;
    for (int i = start; i < end; ++i)
        sum += i; // Replace with complex computation
    return sum;
}

int main() {
    const int total = 1000000;
    const int num_tasks = std::thread::hardware_concurrency();
    std::vector<std::future<int>> futures;
    int chunk_size = total / num_tasks;

    for (int i = 0; i < num_tasks; ++i) {
        int begin = i * chunk_size;
        int end = (i == num_tasks - 1) ? total : begin + chunk_size;
        futures.push_back(std::async(std::launch::async, compute_chunk, begin,
```
```