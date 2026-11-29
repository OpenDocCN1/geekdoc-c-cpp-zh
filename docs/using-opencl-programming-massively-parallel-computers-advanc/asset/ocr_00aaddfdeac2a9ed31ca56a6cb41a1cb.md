```
#pragma omp parallel
{
#pragma omp sections
{
#pragma omp section
/* some program segment computation */
#pragma omp section
/* another program segment computation */
}
/* end of sections block */
/* end of parallel region */
```

OpenMP has tools that can be used by programmers for improving performance. One of them is the clause nowait. Consider the program fragment:

```
#pragma omp parallel shared(a,b,c,d,e,f) private(i,j)
{
#pragma omp parallel for nowait
for(int i=0; i<n; i++)
c[i] = a[i]+b[i];
#pragma omp for
for(int j=0; j<m; j++)
d[j] = e[j]*f[j];
#pragma omp barrier
#pragma omp single
g = func(d);
/* end of the parallel region; implied barrier */
```

In the first parallelized loop, there is the clause nowait. Since the second loop variables do not depend on the results of the first loop, it is possible to use the clause nowait – telling the compiler that as soon as any first loop thread finishes its work, it can start doing the second loop work without waiting for other threads. This speeds up computation by reducing the potential waiting time for the threads that finish work at different times.

On the other hand, the construct #pragma omp barrier is inserted after the second loop to make sure that the second loop is fully completed before the calculation of g being a function of d is performed after the second loop. At the barrier, all threads computing the second loop must wait for the last thread to finish before they proceed. In addition to the explicit barrier construct #pragma omp barrier used by the programmer, there are also implicit barriers used by OpenMP automatically at the end of every parallel region for the purpose of thread synchronization. To sum up, barriers should be used sparingly and only if necessary. nowait clauses should be used as frequently as possible, provided that their use is safe.

Finally, we have to point out that the major performance issue in numerical computation is the use of cache memories. For example, in computing the matrix/vector product c = Ab, two mathematically equivalent methods could be used. In the first method, elements of the vector c are computed by multiplying each row of A by the vector b, i.e., computing dot products. An inferior performance will be obtained if c is computed as the sum of the columns of A multiplied by the elements of b. In this