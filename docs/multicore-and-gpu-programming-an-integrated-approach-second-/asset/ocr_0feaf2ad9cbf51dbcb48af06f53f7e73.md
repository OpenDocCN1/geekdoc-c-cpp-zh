![](bbox=[0.16, 0.12, 0.78, 0.28])

**FIGURE 5.15** Illustration of a 2D partitioning of the result matrix C, in a matrix A by matrix B multiplication. The highlighted cells indicate dependencies that must be resolved by communicating the corresponding rows of A and columns of B to the process calculating that part of C. Process ranks are shown next to C's blocks, in the order they are assigned in the program of Listing 5.20.

C as shown in Fig. 5.15, which necessitates that a subset of A's rows and a subset of B's rows are communicated to the available processes.

The communication of A's rows is a simple matter, given the row-major memory allocation used for 2D arrays by C/C++. However, B's columns reside in non-contiguous memory locations. This can be dealt with either by transposing matrix B so that columns become rows or by creating a derived datatype that can extract the columns from their existing memory location. The latter is the preferable approach, especially if very large matrices are involved.

The code shown in Listing 5.20 uses the exact same method as Listing 5.12 for propagating the rows of matrix A to the available processes. The only difference in the communication of A is that the move from 1D to 2D partitioning of the data necessitates the use of a nested loop for calculating the displacements and send counts (lines 37–46). Careful manipulation of these arrays allows us to send the same rows of A multiple times, as required. Each set of rowsPerProcess rows of A is sent procX times.

**Listing 5.20:** Part of an MPI program for multiplying a K x M matrix A with an M x L matrix B. The program uses derived data types to simplify the communication of blocks of data between the processes. The K and L matrix dimensions must be multiples of procX and procY, respectively.

```
// File : matrixMult.cpp
...
MPI_Datatype columnGroup; // Datatype for communicating B's ->
columns
MPI_Datatype matrBlock; // Datatype for communicating C's ->
blocks
int procX, procY;
```