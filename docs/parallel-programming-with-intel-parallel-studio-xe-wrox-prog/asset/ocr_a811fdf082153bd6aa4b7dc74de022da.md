# TBB Reduction

TBB provides the parallel_reduce template to support reduction. Listing 7-2 shows how to use it with lambda functions. You must provide two lambda functions: one for the code you want to execute in the loop, and a second one that provides the reduction operator.

# LISTING 7-2: Parallel reduction using TBB

```
#include "tbb/parallel_reduce.h"
#include "tbb/blocked_range.h"
using namespace tbb;
float ParallelSum( float array[], size_t n )
{
    return parallel_reduce(
        // range
        blocked_range<float*>( array, array+n ),
        // identity
        0.f,
        // lambda function
        []( const blocked_range<float*>& r, float init )->float
        {
            const float* a=r.begin(); float x=init;
            for( int i=0; i!=r.size(); ++i )
                init += a[i];
            return init;
        },
        // lambda function providing the reduction operator
        []( float x, float y )->float
        {
            return x+y;
        }
    );
}
```

code snippet Chapter7\2.cpp

# The while Loop

You can use the Cilk Plus cilk_spawn, the OpenMP #pragma omp task, and the TBB parallel_do to parallelize a C/C++ while loop.

# Cilk Plus

The simplest way to make a while loop parallel is to use the cilk_spawn keyword in each iteration. However, if the amount of work done in a loop is low, you may find that the program runs slower than the original serial version. In the following code, the Prime function is cilk_spawned 100 times:

```
int j = 0;
while ( j < 100 )
{
    cilk_spawn Prime( Pri );
    j++;
}
```