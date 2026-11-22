![](bbox=[0.35, 0.12, 0.65, 0.3])

FIGURE 9.14
Representation of the arguments of Create_vector() to design a datatype for 2-dimensional blocks. In this example there are three rows and four columns per block.

After the partial computation of the matrix product in each node, we must gather the final result in matrix C stored in Process 0. However, we encounter a problem: consecutive rows of the auxiliary matrix myC are not stored in consecutive positions in C. Going back to the example of Fig. 9.12, in the bottom matrix we can see that the first and the second row of the 2D block of C in Process 0 must be separated in C by eight elements (the first row of the blocks in Process 1 and 2). In Listing 9.20 the partial results are sent to Process 0 using the predefined type MPI::FLOAT and since values are stored consecutively in myC. However, a new datatype block2DType is designed using Create_vector() in order to store the values of the 2D blocks with only one call to Recv(). The only difference when using colsType is the proper choice of count (nRows instead of k). Fig. 9.14 illustrates the meaning of the vector type arguments. The program finishes with the deallocation of arrays and datatypes (using the Free() routine).

```
// Only Process 0 writes
// Gather the final matrix to the memory of Process 0
// Create the datatype for a block of columns
MPI::Datatype block2DType =
MPI::FLOAT.Create_vector(blockRows,
blockCols, p, n);
block2DType.Commit();

if (myId) {
C = new float[p.m.p.n];
}

for(int i=0; i<blockRows; i++)
memcpy(&C[i.p.n], &myC[i+blockCols],
blockCols*sizeof(float));

for(int i=0; i<gridDim.i; i++)
for(int j=0; j<gridDim.j; j++)
if(i | j)
MPI::COMM_WORLD.Recv(&C[i+blockRows*p.n+j+blockCols],
1, block2DType, i.gridDim.j, 0);
```