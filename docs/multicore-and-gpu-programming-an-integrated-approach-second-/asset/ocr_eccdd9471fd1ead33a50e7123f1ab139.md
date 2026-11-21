sort is governed by the recurrence relation

\( C(M) = \begin{cases} M + B \cdot C(\frac{M}{B}) & \text{if } N > 1 \\ 0 & \text{if } N = 1 \end{cases} \) (5.4)

as each bucket is expected to get the same amount of items \(\frac{M}{B}\) and each bucket is to be subsequently recursively sorted. It can be easily shown that \(C(M) = M \cdot log_B(M)\), making the complexity asymptotically approach a linear one as the number of buckets increases.

What makes bucket sort particularly interesting among sorting algorithms is that it can be easily parallelized by applying the geometric data decomposition pattern (see Section 2.3.3). The required steps which amount to assigning one bucket per process are<sup>10</sup>:

+   1. Split the input data into \(N\) groups and distribute (scatter) them to the processes.
+   2. Each process scans and separates the \(\frac{M}{N}\) data into \(N\) buckets.
+   3. Processes exchange the data that are supposed to be handled by other processes (all-to-all scatter).
+   4. Each process sorts its part of the data, using any sorting algorithm.
+   5. Sorted data are collected using a gather operation.

A sample implementation of this algorithm is shown in Listing 5.18.

The inner workings of Listing 5.18 can be more easily comprehended via the simple tracing example shown in Fig. 5.11, where nine integers in the range [1,9] are sorted.

# Listing 5.18: A parallel implementation of bucket sort in MPI, using collective communications. Once the buckets are split, they are sorted using quicksort.

```
```cpp
// File : bucketsort.cpp
...
int rank, N;
MPI_Comm_rank( MPI_COMM_WORLD, &rank);
MPI_Comm_size( MPI_COMM_WORLD, &N);
MPI_Status status;
...
if (argc == 1)
{
    if (rank == 0)
    cerr << "Usage: " << argv[0] << " number_of_items\n";
}
```
```