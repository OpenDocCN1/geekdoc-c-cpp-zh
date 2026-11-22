Consequently, you should refer to #pragma omp for as #pragma omp split_for in your mind’s eye. This has important implications on the syntax of the for-loop: the compiler has to determine the total amount of iterations as closed mathematical expression at compile time. As a result, we are not allowed to manipulate the iterator index or its bounds in the body of the for-loop. Further restrictions follow directly from this:

+   1. The loop iteration variable must be an integer up to OpenMP version 2.0. Unsigned integers are supported beginning from version 3.0.
+   2. The loop control parameters must be the same for all threads.
+   3. It is not allowed to branch (goto) out of a loop. This includes early-exits using break.

The good news is that the compiler will tell you if your for-loop violates one of the aforementioned constraints. However, algorithms that heavily rely on early-exits within for-loops have to be completely rewritten to be compliant with concurrent computation. Another construct for work sharing that is not bound by these restrictions is presented in Section 6.6.

Finally, we want to make an important remark: OpenMP does not magically transform your sequential for-loop into correct parallel code. You have to ensure by means of theoretical considerations that the computed result does not depend on the execution order of the loop iterations. This is trivially the case if there are no data dependencies among threads. Concluding, #pragma omp parallel for performs two steps: (i) splitting the for-loop indices evenly into chunks, and (ii) subsequently processing each chunk independently, no matter if the result is correct from a sequential point of view. Note that each thread can access any variable or array declared outside of the parallel scope since OpenMP is a framework operating on shared memory architectures. Hence, you have to guarantee that your code is free of race conditions.

# VECTOR ADDITION

Let us illustrate the theoretical considerations from the previous subsection with an example of vector addition. We compute the sum of two integer-valued vectors z = x + y where x, y, z ∈ N₀ⁿ in coordinate representation:

z[i] = x[i] + y[i] for all i ∈ {0, ..., n - 1} . (6.1)

The vectors x and y are initialized with arbitrary values. Here we chose x[i] = i and y[i] = n - i such that z[i] = n for all i ∈ {0, ..., n - 1}. Furthermore, we store each of the three vectors in a std::vector<uint64_t> container. The corresponding source code is shown in Listing 6.3.

```
#include <iostream>
#include <cstdint>
#include <vector>
//
// hpc_helpers contains the TIMERSTART and TIMERSTOP macros
// and the no_init template that disables implicit type
// initialization
//
#include "../include/hpc_helpers.hpp"
```