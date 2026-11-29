![](bbox=[0.2, 0.05, 0.8, 0.24])

Figure 994.3: Two possible element layouts of an 8 x 8 array. Blocked row-major layout (left) and Morton element layout (right). Factors such as efficiency of array index calculation, whether array size can be made a power of two, or array shape (e.g., non-square) drive layout selection.[1378]

```
/*
 * for (int i = 0; i < INNER; i++)
 *     for (int j = 0; j < OUTER; j++)
 *         b[i * j] += c[i][j];
 *
 * is transformed to the following:
 *
 * for (int j = 0; j < OUTER; j+=STRIP_WIDTH)
 *     for (int i = 0; i < INNER; i++)
 *         for (int k = ; k < MIN(OUTER, j+STRIP_WIDTH-1); k++)
 *             b[k] += c[i][k];
 }
```

An extensive discussion of the issues involved in taking account of the cache, when ordering array accesses within loops is given in Chapter 9 of Allen and Kennedy.[199]

Provided a multi-dimensional array is accessed through indexing (i.e., not via a pointer whose value has been explicitly calculated) an implementation can use any algorithm that chooses layout elements in storage. One such algorithm is Morton layout,[1508] which has the advantage that element access performance is independent of whether the elements are accessed in row-major or column-major order, see Table 994.1.

Table 994.1: Cache hit-rate for sequentially accessing, in row-major order, a two-dimensional array stored using various layout methods. If the same array is accessed in column-major order the figures given in the Row-major and Column-major columns are swapped and the Morton layout figure remains unchanged. These figures ignore the impact that accessing other objects might have on cache behavior, and so denote the best hit-rate that can be achieved. Based on Thiyagalingam et al.[1339]

| Cache size | Row-major | Morton | Column-major |
| :--- | :--- | :--- | :--- |
| 32 byte cache line | 75% | 50% | 0% |
| 128 cache byte | 93.75% | 75% | 0% |
| 8K byte cache page | 99.9% | 96.875% | 0% |

# Coding Guidelines

As the preceding discussion in Common implementations showed, the optimal nesting of loops is not always obvious. If all of the elements of a multidimensional array are to be accessed, some choice has to be made about the order in which the associated loops are nested. There is no evidence to suggest that always using the same ordering, rather than say varying the ordering, can lead to a worthwhile reduction in the cost of comprehending source. The use of multidimensional arrays is rarely seen outside of applications that perform some kind of numerical analysis, where developers are often willing to invest effort in tuning performance (and these coding guidelines are not intended to provide efficiency recommendations).