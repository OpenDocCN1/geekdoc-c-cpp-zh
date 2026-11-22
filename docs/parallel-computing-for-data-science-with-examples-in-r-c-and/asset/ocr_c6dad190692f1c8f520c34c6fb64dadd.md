```
```cpp
int totls;
int outrow,numlsi;
#pragma omp single
{
numls = (int *) malloc(n*sizeof(int));
cumulls = (int *) malloc((n+1)*sizeof(int));
}
findmyrange(n,nth,me,myrows);
for (i = myrows[0]; i <= myrows[1]; i++) {
// number of 1s found in this row
totls = 0;
for (j = 0; j < n; j++) {
if (xadjm(i,j) == 1) {
xadjmi(i,(totls++)) = j;
}
}
numls[i] = totls;
}
#pragma omp barrier
```
```

```
```cpp
#pragma omp single
{
// cumulls[i] will be tot 1s before row
// i of xadjm
cumulls[0] = 0;
// now calculate where the output of each
// row in adjm should start in outm
for (m = 1; m <= n; m++) {
cumulls[m] = cumulls[m-1] + numls[m-1];
}
}
```
```

```
```cpp
for (i = myrows[0]; i <= myrows[1]; i++) {
// current row within outm
outrow = cumulls[i];
numlsi = numls[i];
for (j = 0; j < numlsi; j++) {
outm(outrow+j,0) = i + 1;
outm(outrow+j,1) = xadjm(i,j) + 1;
}
}
}
```
```

```
```cpp
Repp :: NumericMatrix outmshort =
outm(Repp :: Range(0,cumulls[n]-1),
Repp :: Range(0,1));
```
```