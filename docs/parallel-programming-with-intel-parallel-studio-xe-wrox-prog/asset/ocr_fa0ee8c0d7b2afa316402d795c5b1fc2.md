# Organizing Data to Aid Auto-Vectorization

Sometimes auto-vectorization will fail because access to data is not performed consecutively within the vectorizable loop.

You can load four consecutive 32-bit data items directly from memory in a single 128-bit SSE instruction. If access is not consecutive, you need to reorder the code to achieve auto-vectorization.

When working on legacy code that has a lot of nonsensical data items, some programmers write wrapper functions and use intermediate data structures to make auto-vectorization possible.

# Non-Unit Strides

Consider the following matrix multiplication example. The nested loop results in access to array c being nonconsecutive (that is, a non-unit stride):

```
```cpp
double a[4][4], b[4][4], c[4][4];
for (int j = 0; j < 4; j++)
    for (int i = 0; i < 4; i++)
        c[i][j] = a[i][j]+b[i][j];
```
```

The example loops through the rows, which means that the data items in a vector instruction will not be adjacent. The compiler reports the following:

```
```
elem2.cpp(15) : (col. 3) remark: loop was not vectorized: not inner loop.
elem2.cpp(16) : (col. 4) remark: loop was not vectorized: vectorization possible but seems inefficient.
```
```

However, the code can be made to be vectorizable by changing the order in which the data is stored and, therefore, changing the order of the loop:

```
```cpp
double a[4][4], b[4][4], c[4][4];
for (int j = 0; j < 4; j++)
    for (int i = 0; i < 4; i++)
        c[j][i] = a[j][i]+b[j][i];
```
```

The compiler will now report success:

```
```
elem2.cpp(15) : (col. 1) remark: loop was not vectorized: not inner loop.
elem2.cpp(16) : (col. 2) remark: LOOP WAS VECTORIZED.
```
```

Notice that arrays a and b are still accessed by row, and hence non-unit strides.

Figure 4-7 shows how a two-dimensional array has its columns stored consecutively in memory, but its row elements are stored in memory with a gap (or stride) between each. By iterating through such an array by columns, rather than by rows, vectorization becomes possible.

# Structure of Arrays vs. Arrays of Structures

The simplest data structure in use is the array, which contains a contiguous collection of data items that can be accessed by an ordinal index, making it ideal for vectorizing. Data organized as a structure of arrays (SOA) are also ideal candidates for vectorizing because it is still being done at the array level. However, data organized as an array of structures (AOS), although an excellent format for encapsulating data, is a poor candidate for vector programming.