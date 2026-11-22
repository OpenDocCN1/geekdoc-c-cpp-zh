
and execute it on the command line

```
./hello_world
Hello world from thread 1 of 4
Hello world from thread 0 of 4
Hello world from thread 2 of 4
Hello world from thread 3 of 4
```

As expected, the threads are executed in arbitrary order. Thus, you will most likely observe shuffled or cluttered output. Note that the code in this example cannot be trivially compiled without OpenMP support since it explicitly requires OpenMP library functions defined in the omp.h header file. However, you can always mask portions of your code that explicitly depend on OpenMP using preprocessor macros

```
#if defined(_OPENMP)
#include <omp.h>
#endif

#if defined(_OPENMP)
// code explicitly depending on omp.h
//else
// refactored code not depending on omp.h
#endif
```

since the macro _OPENMP is automatically defined when activating the -fopenmp compiler flag.

## 6.2 THE parallel for DIRECTIVE (BASIC LINEAR ALGEBRA)

One of the most common concurrent approaches for work sharing is loop parallelization. Using OpenMP, it is trivial to execute a for-loop without data dependencies in parallel. In most cases, a composite statement of the parallel for directives is used:

```
#pragma omp parallel for
for (...) {
    ...
}
```

But keep in mind that this is just a shortcut notation for the more explicit form:

```
#pragma omp parallel
{
    #pragma omp for
    for (...) {
        ...
    }
}
```

Let us discuss the aforementioned code fragment in more detail. The compiler directive #pragma omp for in front of the for-loop is crucial: each executed thread would process the whole for-loop independently if we omit it. Hence, computation would be redundant resulting in no runtime improvement or even performance degradation. The directive #pragma omp for acts as splitting runtime that partitions the set of n indices into chunks of approximate size n/p where p is the number of utilized threads.

Consequently, you should refer to #pragma omp for as #pragma omp split_for in your mind’s eye. This has important implications on the syntax of the for-loop: the compiler has to determine the total amount of iterations as closed mathematical expression at compile time. As a result, we are not allowed to manipulate the iterator index or its bounds in the body of the for-loop. Further restrictions follow directly from this:

- 1. The loop iteration variable must be an integer up to OpenMP version 2.0. Unsigned integers are supported beginning from version 3.0.
- 2. The loop control parameters must be the same for all threads.
- 3. It is not allowed to branch (goto) out of a loop. This includes early-exits using break.

The good news is that the compiler will tell you if your for-loop violates one of the aforementioned constraints. However, algorithms that heavily rely on early-exits within for-loops have to be completely rewritten to be compliant with concurrent computation. Another construct for work sharing that is not bound by these restrictions is presented in Section 6.6.

Finally, we want to make an important remark: OpenMP does not magically transform your sequential for-loop into correct parallel code. You have to ensure by means of theoretical considerations that the computed result does not depend on the execution order of the loop iterations. This is trivially the case if there are no data dependencies among threads. Concluding, #pragma omp parallel for performs two steps: (i) splitting the for-loop indices evenly into chunks, and (ii) subsequently processing each chunk independently, no matter if the result is correct from a sequential point of view. Note that each thread can access any variable or array declared outside of the parallel scope since OpenMP is a framework operating on shared memory architectures. Hence, you have to guarantee that your code is free of race conditions.

### VECTOR ADDITION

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

int main() {
// memory allocation for the three vectors x, y, and z using
// the no_init template as a wrapper for the actual type
TIMERSTART(alloc)
const uint64_t num_entries = 1UL << 30;
std::vector<no_init<uint64_t>> x(num_entries);
std::vector<no_init<uint64_t>> y(num_entries);
std::vector<no_init<uint64_t>> z(num_entries);
TIMERSTOP(alloc)

// manually initialize the input vectors x and y
TIMERSTART(init)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++) {
x[i] = i;
y[i] = num_entries - i;
}
TIMERSTOP(init)

// compute x + y = z sequentially
TIMERSTART(add_seq)
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
TIMERSTOP(add_seq)

// compute x + y = z in parallel
TIMERSTART(add)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
TIMERSTOP(add)

// check if summation is correct
TIMERSTART(check)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++)
if (z[i] != i)
std::cout << "error at position "
<< i << " error " << std::endl;
TIMERSTOP(check)
}
```

Listing 6.3: OpenMP Vector Addition.

In Line 8, we include the hpc_helpers.hpp header file which is distributed with this book. It contains the no_init wrapper type that disables std::vector's implicit variable initialization of plain old data types, as shown in Listing 4.9 in the previous chapter. This avoids redundant initialization of the vectors during their declaration and a second time during our handcrafted initialization step in Lines 23–26 which are now performed in parallel. The macros TIMERSTART and TIMERSTOP are also defined in the header file allowing for convenient time measurement.

All three phases, the initialization (Lines 23–26), the actual computation of the addition (Lines 38–39), and the final check (Lines 45–48) are embarrassingly parallel since there are no data dependencies between the slots of the vector. We have included an additional sequential computation of the vector sum in Lines 31–32. When we execute the program on a dual socket 32-core Intel Xeon CPU E5-2683 v4 @ 2.10GHz machine using eight threads, we obtain the following runtimes:

```
OMP_NUM_THREADS=8 /vector_add
# elapsed time (alloc): 2.4933e-05s
# elapsed time (init): 0.882366s
# elapsed time (add): 0.417046s
# elapsed time (add): 0.681605s
# elapsed time (check): 0.256372s
```

We observe a speedup of roughly 5 using eight threads. Unfortunately, the program is memory bound since we perform almost no computation besides a single addition. Consequently, we cannot expect significantly higher speedups when using more cores. The parallel runtime for 64 threads accounts for approximately 0.45 seconds which corresponds to a disastrous parallelization efficiency of roughly 15%. In general, it is not advisable to parallelize linear time algorithms with lightweight computation over a huge number of cores. However, we also discuss examples with a better compute-to-memory-access ratio in this chapter.

### Implicit Synchronization

The aforementioned code has a slight disadvantage: we spawn the threads at the beginning of each #pragma omp parallel for directive and join them afterwards. It would be sufficient to spawn them once and synchronize the threads between the individual phases. Many OpenMP directives such as #pragma omp for support implicit synchronization, i.e. idling threads block the execution at the end of the loop body until completion.

```
#pragma omp parallel
{ /* <-- spawning of threads
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++) {
x[i] = i;
y[i] = num_entries - i;
}
} /* <-- implicit barrier
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
} /* <-- another implicit barrier
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++)
if (z[i] != num_entries)
std::cout << "error at position "
<< i << std::endl;
```
