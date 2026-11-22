Similarly, the **single** pragma computes **cumuls**, which is used by all threads after the pragma. Thus a barrier is needed right after the pragma, but OpenMP inserts an implicit barrier there for us, so we don't have an explicit one.

Note the OpenMP construct used in the program in Section 5.2.1 that is now missing in our current example—the **omp for** pragma. Here we specifically assign certain threads to certain (contiguous) rows of our adjacency matrix, something the **omp for** pragma would not give us.

# ## 5.5 Example: Adjacency Matrix, R-Callable Code

A typical application might involve an analyst writing most of his code in R, for convenience, but write the parallel part of the code in C/C++, to maximize speed. The most common interfaces for this are the R functions `.C()`, `.Call()` and `Rcpp`. We'll illustrate that notation here, modifying our earlier code for transforming an adjacency matrix, in Section 5.4.1.

# ### 5.5.1 The Code, for .C()

Code suitable for the `.C()` interface follows below.

```
// AdjMatXformForR.c

#include <R.h>
#include <omp.h>
#include <stdlib.h>

// transgraph() does this work
// arguments:
// adjm: the adjacency matrix (NOT assumed
// symmetric), 1 for edge, 0 otherwise;
// note: matrix is overwritten
// np: pointer to number of rows and
// columns of adjm
// nout: output, number of rows in
// returned matrix
// outm: the converted matrix
```