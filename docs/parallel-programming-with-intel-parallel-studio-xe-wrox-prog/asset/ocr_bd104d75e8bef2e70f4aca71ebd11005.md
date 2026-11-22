# LISTING 7-6: Cilk Plus functional parallelism version (c)

```
#include <cilk/cilk.h>
.
.
int main()
{
 cilk_spawn [(
 Work1();
 Work2();
 )
 Work3();
 cilk_sync; / not really needed, because there is an implicit sync here
}
code snippet Chapter7/7-6.cpp
```

# OpenMP

In OpenMP, you can use the sections construct to divide and execute blocks of code, as shown in Listings 7-7 and 7-8. The sections construct has to reside in a parallel region. In the following examples, the parallel and section constructs are concatenated together into a single statement.

In the first example, Work1(), Work2(), and Work3() execute in parallel. In the second example, the first block of code containing Work1() and Work2() runs in parallel with Work3().

# LISTING 7-7: OpenMP functional parallelism version (b)

```
int main()
{
 #pragma omp parallel sections
 {
 #pragma omp section
 Work1();
 #pragma omp section
 Work2();
 #pragma omp section
 Work3();
 }
}
code snippet Chapter7/7-7.cpp
```

# LISTING 7-8: OpenMP functional parallelism version (c)

```
int main()
{
 #pragma omp parallel sections
 #pragma omp section
```