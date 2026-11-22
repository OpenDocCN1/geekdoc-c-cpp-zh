![](bbox=[0.13, 0.1, 0.86, 0.39])

this approach, the replacement strategy is free to choose any cache line to hold the copy from main memory. Even though the hit rate might be improved further, the costs associated with implementing a fully associative cache are often prohibitive. Therefore, n-way associative cache designs with n = 2, 4, or 8 are usually preferred in practice.

# OPTIMIZING CACHE ACCESSES

We have just learned about how a cache works in principle. We will now apply our knowledge to improve the performance of a given (sequential) program using matrix multiplication as a case study.

```
#include <iostream>
#include <cstdint>
#include <vector>
#include "../../include/hpc_helpers.hpp"

int main() {
    // matrix shapes
    const uint64_t m = 1 << 13;
    const uint64_t n = 1 << 13;
    const uint64_t l = 1 << 13;

    TIMERSTART(init)
    // sum_k A_ik * B_kj = C_ij
    std::vector<float> A (m * l, 0); // m x l
    std::vector<float> B (l * n, 0); // l x n
    std::vector<float> C (m * n, 0); // m x n
    TIMSTOP(init)
```