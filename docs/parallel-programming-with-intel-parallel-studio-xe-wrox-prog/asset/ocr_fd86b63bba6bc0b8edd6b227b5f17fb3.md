```
omp_set_num_threads(5)
#pragma omp parallel for
for (int j=0; j < 100;j++)
{
work(j);
}
} // end of parallel region
```

# Loop Control Variable

The loop control variable can be a signed/unsigned integer, a C++ iterator, or a pointer type. For example, the following code uses a pointer as the control variable:

```
#include <stdio.h>
int main()
{
char mem[10] = { 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j'};
#pragma omp parallel for
for (char * p = &mem[0]; p < &mem[10]; p++)
{
printf("%x%p:%c\\n",p,*p);
}
return 0;
}
```

# The TBB for Loop

The following example uses a compact version of the `parallel_for` construct that can iterate over a range of integers. The code being executed is wrapped in a lambda function.

```
#include <tbb.h>
.
.
parallel_for( size_t(0), 100, [=](size_t i) {
work(i);
} // end of lambda code
); // end of parallel_for
```

# Nested for Loops

When you parallelize a nested loop, it is usually to parallelize just the outer loop. However, on some occasions you should consider parallelizing the inner loop as well as, or instead of, the outer loop.

Consider, for example, the following code:

```
for(int i = 0; i<s;++i)
for (int j = 0; j < 100; j++)
{
Work(i*100 + j);
}
```

You can see that

+   - The outer loop has a low trip count, much lower than the inner loop.
+   - The outer loop trip count could well be less than the number of hardware threads that can be supported.