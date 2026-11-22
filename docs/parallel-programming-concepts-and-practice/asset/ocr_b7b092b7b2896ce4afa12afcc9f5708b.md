we loop over the entries of the array data with a stride of 8, again using the operation from the struct (see Lines 65–67). The final result is the horizontal maximum over the eight entries of the AVX register result.

# OPENMP REDUCTIONS UNDER THE HOOD

After having revisited parallel reductions in detail you might still have some open questions about how OpenMP actually transforms your sequential code into parallel code. In particular, you might wonder how OpenMP detects the portion in the body of the loop that performs the reduction. As an example, this or a similar code fragment can often be found in code samples:

```
#pragma omp parallel for reduction(+:x)
for (int i = 0; i < n; ++i)
    x -= some_value;
```

You could also use - as reduction operator (which is actually redundant to +). But how does OpenMP isolate the update step x -= some_value? The disconcerting answer is that OpenMP does not detect the update at all! The compiler treats the body of the for-loop like this:

```
#pragma omp parallel for reduction(+:x)
for (int i = 0; i < n; ++i)
    x = some_expression_involving_x_or_not(x);
```

As a result, the modification of x could also be hidden behind an opaque function call. This is a comprehensible decision from the point of view of a compiler developer. Unfortunately, this means that you have to ensure that all updates of x are compatible with the operation defined in the reduction clause. The overall execution flow of a reduction can be summarized as follows:

+   1. Spawn a team of threads and determine the set of iterations that each thread _j_ has to perform.
+   2. Each thread declares a privatized variant _x<sub>j</sub>_ of the reduction variable _x_ initialized with the neutral element _e_ of the corresponding monoid.
+   3. All threads perform their iterations no matter whether or how they involve an update of the privatized variable _x<sub>j</sub>_.
+   4. The result is computed as sequential reduction over the (local) partial results _x<sub>j</sub>_ and the global variable _x_. Finally, the result is written back to _x_.

Let us check that behavior with an admittedly useless but valid OpenMP fragment:

```
uint64_t x = 5;
#pragma omp parallel for reduction(min:x) num_threads(2)
for (uint64_t i = 0; i < 10; ++i)
    x += 1;
std::cout << x << std::endl;
```

What do you think is the final value of x? Let us evaluate the aforementioned phases step by step. The initial value of x is irrelevant for the time being since it is modified exclusively in Phase 4. The OpenMP directive does not state an explicit schedule and thus we can assume that it is schedule(static). Hence, a team of two threads will be processing 10/2 = 5 iterations each. Subsequently, each thread