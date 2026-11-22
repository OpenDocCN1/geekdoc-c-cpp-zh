```
```cpp
Work1();
Work2();
#pragma omp section
Work3();
}
```
```

# TBB

Listings 7-9 and 7-10 show how to use the TBB parallel_invoke template to run the three functions in parallel. At the time of writing, the maximum number of parameters you can pass to parallel_invoke is ten.

# LISTING 7-9: TBB functional parallelism version (b)

```
```cpp
#include <tbb/tbb.h>
.
.
.
int main()
{
    tbb::parallel_invoke(
        [](Work1();),
        [](Work2();),
        [](Work3();)
    );
}
```
```

# LISTING 7-10: TBB functional parallelism version (c)

```
```cpp
#include <tbb/tbb.h>
.
.
.
int main()
{
    tbb::parallel_invoke(
        []
        {
            Work1();
            Work2();
        },
        [](Work3();)
    );
}
```
```

Again, you can see how useful the lambda functions are in simplifying the calls to parallel_invoke.