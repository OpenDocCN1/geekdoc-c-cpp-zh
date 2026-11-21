```
for (int i = 0; i < procY; i++)
for (int j = 0; j < procX; j++)
if ((i + j) == 0)
{
MPI_Send (B.get() + j * columnsPerProcess, 1, <-
columnGroup, ctr, 0, MPI_COMM_WORLD);
ctr++;
}
// partial result calculation
MMpartial (A, B, C, rowsPerProcess, M, columnsPerProcess, L);

// now collect all the subblocks of C
ctr = 1;
for (int i = 0; i < procY; i++)
for (int j = 0; j < procX; j++)
if ((i + j) != 0)
{
MPI_Recv (C.get() + i * L * rowsPerProcess + j * <-
columnsPerProcess, 1, matBlock, ctr, 0, <-
MPI_COMM_WORLD, &status);
ctr++;
}

printMatrix (C, k, L);
}
else
{
MPI_Type_vector (M, columnsPerProcess, columnsPerProcess, <-
MPI_DOUBLE, &columnGroup);
MPI_Type_commit (&columnGroup);
MPI_Type_vector (rowsPerProcess, columnsPerProcess, <-
columnsPerProcess, MPI_DOUBLE, &matBlock);
MPI_Type_commit (&matBlock);

unique_ptr<double[]> locA = make_unique<double[]>(<-
rowsPerProcess * M);
unique_ptr<double[]> locB = make_unique<double[]>(M * <-
columnsPerProcess); // partial result <-
matrix
MPI_Scatter (NULL, NULL, NULL, MPI_DOUBLE, locA.get(), <-
rowsPerProcess * M, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Recv (locB.get(), 1, columnGroup, 0, 0, MPI_COMM_WORLD, &<-
status);
MMpartial (locA, locB, partC, rowsPerProcess, M, <-
columnsPerProcess, columnsPerProcess);
```