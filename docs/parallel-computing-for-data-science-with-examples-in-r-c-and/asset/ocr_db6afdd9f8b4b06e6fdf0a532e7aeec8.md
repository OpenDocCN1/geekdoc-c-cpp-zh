There is a lot of opportunity here to overlap computation and communication, which is the best way to solve the communication problem. (Recall the concept of *latency hiding*, Section 2.5.)

Obviously this algorithm is best suited to settings in which we have PEs (Section 2.5.1.2) in a *mesh* topology, meaning that each PE is connected to its “north,” “south,” “east” and “west” neighbors, or something similar, even a torus. MPI broadcast operations, used with its advanced communicator capability, can really take advantage of this, for instance.

# 12.3.2 Multiplication on Multicore Machines

Since a matrix multiplication in serial form consists of nested loops, a natural way to parallelize the operation in OpenMP is through the **for** pragma, e.g.

```
// nrowsa is the number of rows of A etc .
#pragma omp parallel for
for (i = 0; i < nrowsa; i++)
  for (j = 0; j < ncolsb; j++) {
    sum = 0;
    for (k = 0; k < ncolsa; k++)
      sum += a[i][k] * b[k][j];
    c[i][j] = sum;
  }
}
```

This parallelizes the outer loop. Let _p_ denote the number of threads. Since each value of i in that loop handles one row of _A_, what we are doing here is breaking the matrix into _p_ sets of rows of _A_. A thread computes the product of a row of _A_ and all of _B_, which becomes the corresponding row of _C_.

Note, though, that from the discussion on page 122 we know the sets of rows are not necessarily “chunks;” the rows of _A_ processed by a given thread may not be contiguous. We will return to this point shortly.

# 12.3.2.1 Overhead Issues

First and foremost, cache effects must be considered. (The reader may wish to review Sections 2.3.1 and 5.8 before continuing.) Suppose for the moment that we are working purely in C/C++, which uses row-major storage.