![](bbox=[0.17, 0.13, 0.76, 0.32])

FIGURE 5.6 An illustration of how a matrix-vector multiplication is performed.

for the last process. In that case, we can still use MPI_Scatter to perform the data distribution if we make sure that the input buffer holding A is padded with enough extra rows to avoid this error. MPI_Bcast can be used for sending vector B, as shown in Listing 5.11.

# Listing 5.11: Matrix-vector multiplication that uses MPI_Scatter and MPI_Bcast for data distribution :

```
// File : matrix_vector.cpp
. . .
const int M = 100;
. . .
//********************************************************************
// Performs C=A*B with A a matrix "rows X columns", and B a vector <- with "columns" elements
void matrix_W (double *A, double *B, double *C, int columns, int rows)
{
for (int i = 0; i < rows; i++)
{
double temp = 0;
for (int j = 0; j < columns; j++)
temp += A[i * columns + j] * B[j];
C[i] = temp;
}
}
//********************************************************************
int main (int argc, char **argv)
{
MPI_Init (&argc, &argv);
. . .
int rank, N;
```