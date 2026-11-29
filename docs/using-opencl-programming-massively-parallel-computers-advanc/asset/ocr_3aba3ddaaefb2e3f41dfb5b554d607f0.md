```
1 #include <stdio.h>
2 #include <stdlib.h>
3 
4 void saxpy(float *a, float *x, float *y, int n) {
5     int i;
6     for (i = 0; i < n; i++)
7         y[i] = a * x[i] + y[i];
8 }
9 
10 void initializeData(float *a, float *x, float *y, int n) {
11     // some initialization code goes here
12 }
13 
14 // printResults(float *x, int n) {
15 //     output results
16 // }
17 
18 int main() {
19     float *x, *y;     // vectors
20     float a;          // scalar
21     int n;
22     n = 512;
23     x = (float*)malloc(sizeof(float) * n);
24     y = (float*)malloc(sizeof(float) * n);
25     z = (float*)malloc(sizeof(float) * n);
26     initializeData(a, x, y, n);
27 
28     saxpy(z, a, x, y, n);
29     printResults(z, n);
30     return EXIT_SUCCESS;
31 }
```

Listing 2.109: Simple sequential SAXPY program.

# ## 2.15.1. Sequential Version

The sequential version of a SAXPY example can be seen in listing 2.109. This example initializes three vectors of size 512 and a scalar. It uses some data initialization function, which is not essential for purposes of the example (it can, for example, load data from file). All of the computation is done in the function saxpy.

There is a loop which iterates the same number of times as the size of the vectors. Every iteration is independent of the previous ones; this gives a great opportunity to parallelize this fragment of code. The appropriate kernel function must be created, plus all of the initialization code.

# ## 2.15.2. OpenCL Initialization

First of all, the header files for OpenCL have to be included. This part of the host code can be seen in listing 2.110.

The variable types should also be changed to OpenCL types. This should be done because on some systems, the format of data stored in the host memory can be different than the format used in OpenCL. On x86 machines, the OpenCL types