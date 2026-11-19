```
code >>= 1; // shift right by 1 means divided by 2
}
if (sum == kval)
{
printf("equal: sum = %d, code = %X\n", sum, origcode);
return 1;
}
return 0;
}
```

# ## 22.3.2 Multiple-Threads Solution

To parallelize the sequential program, we need to determine how to distribute the work evenly across several threads. Each thread can be responsible for checking the sums of some of the subsets. Suppose a set has n elements and t threads are used to solve the subset sum problem (excluding the main thread). The first thread checks the subsets between 1 and ⌊2n/t⌋. Here, ⌊x⌋ is the floor function. It is the largest integer equals to x (when x is an integer) or smaller than x (when x is not an integer). For example, ⌊9⌋ = 9 and ⌊4.7⌋ = 4. The second thread checks the subsets between ⌊2n/t⌋ + 1 and 2 × ⌊2n/t⌋. It is important to handle the last thread with caution. If t is not a factor of 2n, then the program must ensure that the thread includes the last set (value is 2n − 1).

+   1. Create an object as the argument to each thread. Each object specifies (a) the range of the subsets to be examined, (b) the set, (c) the set’s size, (d) the value of k, and (e) the number of subsets whose sums are equal to k. It is necessary to give each thread all relevant information because sharing variables will be incorrect, as explained later in Section 22.24.

+   2. Create the threads. Each thread checks some subsets and computes the number of subsets whose sums equal to k.

+   3. The main thread waits for every thread to complete and then adds the number reported by each thread.

The checkRange function is used by each thread, and is an argument of pthread_create. Different threads check different ranges. This is a SIMD program because the same function is used in every thread.

This header file defines the structure needed for each thread.

```
// CH22:threaddata.h
#ifndef THREADDATA_H
#define THREADDATA_H
typedef struct
{
    unsigned int minval; // min and max specify the range to check
    unsigned int maxval;
}
```