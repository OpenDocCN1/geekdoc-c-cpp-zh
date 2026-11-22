
there are three constructors for a more terse programming style in this example. The traverse function in Lines 25–35 takes a function reference which is subsequently called with the value of each node. Also, the function again accepts an optional Boolean argument to toggle OpenMP parallelization at runtime while keeping the code example small. In the basic sequential example, we simply perform a so-called “inorder” tree traversal, which means that the operation on the node itself is executed after traversing the left child and before traversing the right child. During parallel execution this order cannot be guaranteed (of course, we could do it by using a barrier which defeats the purpose of parallelization).

The initialization in Lines 57–67 creates an array representation of the tree starting at the back (the lowest level of the tree). This simplifies the treatment of leaf nodes (no children) and further ensures that for the nodes in the upper levels, children are already defined and can be referenced using the simple index calculations mentioned above. The main calculation function consists of a compute-heavy loop of power operations in Lines 85–89. This is not a very useful calculation per se, but it is intensive enough to hide task maintenance overhead behind computation. Finally, we determine the speedup between sequential (Line 92) and parallel (Lines 96–103) version:

```
./tree
# elapsed time (alloc): 3.6e-08s
# elapsed time (init): 0.000370741s
536827161 7e-5.36822e+08
# elapsed time (sum): 0.00177787s
# elapsed time (sequential): 2.2161s
# elapsed time (parallel): 1.1723s
# elapsed time (overall): 3.39083s
```

## GENERATING TASKS IN A LOOP

If many tasks need to be created in a loop, the taskloop directive might come in handy with some special features. It is written directly before a (possibly nested) for-loop and creates a task for each loop execution. Its grainsize and num_tasks clauses can be used to control the number of iterations per task (comparable to chunk size) or the total number of tasks to create. Since we still have the array representation of the tree, we can employ a task-loop on it:

```
TIMERSTART(taskloop)
#pragma omp parallel
{
#pragma omp single
{
#pragma omp taskloop
for (uint64_t i = 0; i < n; ++i) {
function(nodes[i].value);
}
} // Implicit barrier here
TIMERSTOP(taskloop)
```

Listing 6.18: OpenMP Taskloop Tree Traversal.

But while this makes the computation a little bit faster than the sequential version, it is not quite as fast as plain tasking:

```
./tree
# elapsed time (alloc): 3.5e-08s
# elapsed time (init): 0.000356017s
536821761 7e-5.36822e+08
# elapsed time (sum): 0.0027262s
# elapsed time (sequential): 2.22064s
# elapsed time (parallel): 1.08154s
# elapsed time (taskloop): 1.96788s
# elapsed time (overall): 5.27283s
```

## 6.7 SIMD VECTORIZATION (VECTOR ADDITION)

As previously explained in Section 3.2, modern microprocessors and accelerators support, besides parallelization using multiple independent computational units (MIMD – Multiple Instruction Multiple Data), feature-specific processor instructions that perform a (basic) operation on vector registers instead of on just a single scalar value (SIMD – Single Instruction Multiple Data). This enables the processor to inherently exploit the locality of the data. More information on vectorization primitives can be found in Section 3.2, which includes several programming examples demonstrating the explicit usage of intrinsics (e.g. Listing 3.2).

The traditional approach to SIMD vectorization is the augmentation of the code with assembly-style code fragments. This could be completely avoided if the compiler was able to determine with absolute certainty that it could auto-vectorize parts of the code without the occurrence of side effects. Unfortunately, fully unsupervised auto-vectorization tends to produce suboptimal code (although different compilers continuously improve support) and thus is infrequently used nowadays. Implementation with manually handcrafted (hard-wired) vectorization usually performs significantly better. The main reason for this discrepancy is that hard-wired implementations exploit additional mathematical properties such as associativity and commutativity of operations that cannot be derived directly from plain sequential code. As an example, you know how to exploit associativity to implement parallel or SIMD-aware reduction: the compiler however only sees a linear chain consisting of dependent operations.

Fortunately, OpenMP version 4.0 provides support for dedicated directives that help the compiler to spot vectorization patterns [5]. Basically, we tell the compiler that additional mathematical constraints are fulfilled in order to allow for effective vectorization. Let us reuse the example from Listing 6.3 and add vectorization (see Line 37):

```
1 #include <iostream>
2 #include <cstdint>
3 #include <vector>
4
5 // hpc_helpers contains the TIMERSTART and TIMERSTOP macros
6 // and the no_init template that disables implicit type
7 // initialization
8 #include "../Include/hpc_helpers.hpp"

int main() {
    // memory allocation for the three vectors x, y, and z
    // with the no_init template as a wrapper for the actual type
    TIMERSTART(alloc)
    const uint64_t num_entries = 1ULL << 30;
    std::vector<no_init<T>> x(num_entries);
    std::vector<no_init<T>> y(num_entries);
    std::vector<no_init<T>> z(num_entries);
    TIMERSTOP(alloc)

    // manually initialize the input vectors x and y
    TIMERSTART(init)
    #pragma omp parallel for
    for (uint64_t i = 0; i < num_entries; i++) {
        x[i] = i;
        y[i] = num_entries - i;
    }
    TIMERSTOP(init)

    // compute x + y + z sequentially
    TIMERSTART(add_seq)
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add_seq)

    // compute x + y + z vectorized
    TIMERSTART(add_vec)
    #pragma omp simd
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add_vec)

    // compute x + y + z in parallel
    TIMERSTART(add_par)
    #pragma omp parallel for
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add_par)

    // compute x + y + z in parallel and vectorized
    TIMERSTART(add)
    #pragma omp parallel for simd
    for (uint64_t i = 0; i < num_entries; i++) {
        z[i] = x[i] + y[i];
    }
    TIMERSTOP(add)

    // check if summation is correct
    TIMERSTART(check)
    #pragma omp parallel for
    for (uint64_t i = 0; i < num_entries; i++) {
        if (z[i] != num_entries)
61      std::cout << "error at position "
62          << i << std::endl;
63      TIMERSTOP(check)
64  }
```

Listing 6.19: OpenMP Vector Addition with SIMD instructions.

We observe that the vectorized loop execution already gets us some speedup:

```
./vector_add
# elapsed time (alloc):  2.0813e-05s
# elapsed time (init):  0.683577s
# elapsed time (add_seq):  4.18215s
# elapsed time (add_vec):  2.85035s
# elapsed time (add_par):  0.474374s
# elapsed time (add):  0.460693s
# elapsed time (check):  0.166859s
```

In Line 51, we combine parallel and vectorized execution, which is also possible.

## DATA DEPENDENCIES

One particular precondition where vectorization can be used very effectively while other speedup techniques come short is when there are data dependencies. This is not without caveats though: for this to work, the distance between dependent fields of the array in question has to be bigger than the chunk size of the vector operation. As an example, a loop like the following

```
for (i = 10; i < N; ++i)
    a[i] = a[i-10] + b;
```

has a dependency span of 10 and can be effectively vectorized for vector instructions of sizes 2, 4, or 8 but not for vector operations of size 12 or bigger. The safe width can be explicitly specified using the safelen clause:

```
#pragma omp simd safelen(10)
for (i = 10; i < N; ++i)
    a[i] = a[i-10] + b;
```

## VECTORIZATION-AWARE FUNCTIONS

OpenMP can also vectorize complete functions [10]. This is realized by creating different versions of the specified functions for different vector instruction sizes. As an example, assume a function definition as follows:

```
#pragma omp declare simd
int do(int a, int b) {
    return a + b;
}
```

then can be called from within a SIMD loop and will benefit from the same vector instructions as if it would have been inlined:
