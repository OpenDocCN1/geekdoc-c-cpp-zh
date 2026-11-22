```
```c
{ int chunksize = n / nth;
myrange[0] = me * chunksize;
if (me < nth-1)
myrange[1] = (me+1) * chunksize - 1;
else myrange[1] = n - 1;
}
```
```

```
```c
int *transgraph(int *adjm, int n, int *nout)
{
int *outm, // to become the output matrix
*numls, // i-th element will be number of 1s
// in row i of adjm
*cumulls; // cumulative sums in numls
#pragma omp parallel
{
int i, j, m;
int me = omp_get_thread_num(),
nth = omp_get_num_threads();
int myrows[2];
int totls;
int outrow, num1si;
#pragma omp single
{
numls = malloc(n*sizeof(int));
cumulls = malloc((n+1)*sizeof(int));
}
// determine the rows in adjm to be handled
// by this thread
findmyrange(n,nth,me,myrows);
// now go through each row of adjm assigned
// to this thread, recording the locations
// (column numbers) of the 1s; to save on
// malloc() ops, reuse adjm, writing locations
// found in row i back into that row
for (i = myrows[0]; i <= myrows[1]; i++) {
// number of 1s found in this row
totls = 0;
for (j = 0; j < n; j++) {
if (adjm[n*i+j] == 1) {
adjm[n*i+(totls++)] = j;
}
}
numls[i] = totls;
}
// one thread will use numls, set by all
```
```