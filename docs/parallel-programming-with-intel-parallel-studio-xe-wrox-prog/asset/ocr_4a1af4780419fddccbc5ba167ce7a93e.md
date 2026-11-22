![](bbox=[0.09, 0.11, 0.47, 0.31])

FIGURE 12-19: The results using the Intel compiler

Amplifier XE has identified that there is still more optimization work that could be explored. Because this chapter is mainly about using Amplifier XE, the optimization effort will not be pursued anymore here. If you want to consider some more optimization techniques, refer to Chapter 4, “Producing Optimized Code.”

# ACTIVITY 12-4: OPTIMIZING THE APPLICATION

In this activity you fix the hardware issue identified in Activity 12-3. In the first two parts, optimization is achieved by modifying the code. In the last part, the optimizations are achieved automatically by using the Intel compiler. You can run this activity on Linux or Windows.

# Implementing Loop Swapping

+   1. Copy the contents of Listing 12-3 into a file named swapped.cpp.

+   2. Swap the three nested loops so that the sequence is as follows:

```
// do the matrix calculation c = a * b
for (i = 0; i < N; i++) {
    for (k=0; k<N; k++) {
        for (j=0; j<N; j++) {
            c[N*i+j] += a[N*i+k] * b[N*k+j];
        }
    }
}
```

+   3. Build swapped.cpp:

# LINUX

```
g++ swapped.cpp -g -O2 -o swapped.exe
```