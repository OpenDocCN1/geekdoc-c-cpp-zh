```
for (j = 0; j < n; j++) printf("%d ",m[n*i+j]);
printf("\n");
}
}
double starttime,endtime;
starttime = omp_get_wtime();
transp(m,n);
endtime = omp_get_wtime();
printf("% elapsed time: %f\n",endtime-starttime);
if (n <= 10) {
for (i = 0; i < n; ++) {
for (j = 0; j < n; j++) {
printf("%d ",m[n*i+j]);
printf("\n");
}
}
}
}
```

The code is fairly straightforward. It goes through the matrix row-by-row, exchanging the above-diagonal elements of each row with their corresponding below-diagonal elements.

Recall once again that C stores matrices in row-major order. So, as the above code traverses the matrix, it is staying in the same cache block for a sustained amount of time, i.e., the cache performance is fairly good. We say only "fairly" here, as the below-diagonal elements are being traversed column-by-column, thus not auguring well for cache performance. Nevertheless, it would seem that this code will do better than the second version:

```
// CacheWave.c
#include <omp.h>
#include <stdlib.h>
#include <stdio.h>
// translate from 2-D to 1-D indices
int onedim(int n,int i,int j) { return n * i + j; }
void trade(int *m,int n,int i,int j) {
int tmp;
tmp = m[onedim(n,i,j)];
m[onedim(n,i,j)] = m[onedim(n,j,i)];
m[onedim(n,j,i)] = tmp;
}
```