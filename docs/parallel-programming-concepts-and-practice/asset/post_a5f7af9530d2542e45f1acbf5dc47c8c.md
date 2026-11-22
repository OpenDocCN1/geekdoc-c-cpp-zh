
![](img/060e94bd0995d0022741c9074160fafb_346_0.png)

FIGURE 9.13
Representation of the arguments of Create_vector() to design a datatype for blocks of columns. In this example there are four columns per block.

```cpp
102 MPI::FLOAT.Create_vector(p, blockCols, p, n);
103 colstype.Commit();
104
105 // Send the columns of B that needs each process
106 if(myId)
107 {
108 for(int i=0; i<gridDim; i++)
109 {
110 for(int j=0; j<gridDim; j++)
111 {
112 myB = new float[p*blockCols];
113 MPI::COMM_WORLD.Recv(myB, p*blockCols, MPI::FLOAT, 0, 0);
```

Listing 9.18: Distribution of the columns of B among processes.

Once all processes have received their necessary rows of A and columns of B, they compute their partial matrix product stored in the array myC. Listing 9.19 shows the corresponding portion of the program:

```cpp
114 // Array for the chunk of data to work
115 myC = new float[blockRows*blockCols];
116
117 // The multiplication of the submatrices
118 for(int i=0; i<blockRows; i++)
119 for(int j=0; j<blockCols; j++)
120 {
121 myC[i*blockCols+j] = 0.0;
122 for(int k=0; k<p; k++)
123 myC[i*blockCols+j] += p_alpha*A[i*p+k]*myB[k*blockCols+j];
124 }
```

Listing 9.19: Partial multiplication on each process.

![](img/060e94bd0995d0022741c9074160fafb_347_0.png)

FIGURE 9.14
Representation of the arguments of Create_vector() to design a datatype for 2-dimensional blocks. In this example there are three rows and four columns per block.

After the partial computation of the matrix product in each node, we must gather the final result in matrix C stored in Process 0. However, we encounter a problem: consecutive rows of the auxiliary matrix myC are not stored in consecutive positions in C. Going back to the example of Fig. 9.12, in the bottom matrix we can see that the first and the second row of the 2D block of C in Process 0 must be separated in C by eight elements (the first row of the blocks in Process 1 and 2). In Listing 9.20 the partial results are sent to Process 0 using the predefined type MPI::FLOAT and since values are stored consecutively in myC. However, a new datatype block2DType is designed using Create_vector() in order to store the values of the 2D blocks with only one call to Recv(). The only difference when using colsType is the proper choice of count (nRows instead of k). Fig. 9.14 illustrates the meaning of the vector type arguments. The program finishes with the deallocation of arrays and datatypes (using the Free() routine).

```cpp
// Only Process 0 writes
// Gather the final matrix to the memory of Process 0
// Create the datatype for a block of columns
MPI::Datatype block2DType =
MPI::FLOAT.Create_vector(blockRows,
blockCols, p, n);
block2DType.Commit();

if (myId) {
C = new float[p*m*p*n];
}

for(int i=0; i<blockRows; i++)
memcpy(&C[i*p*n], &myC[i*blockCols],
blockCols*sizeof(float));

for(int i=0; i<gridDim; i++)
for(int j=0; j<gridDim; j++)
if(i | j)
MPI::COMM_WORLD.Recv(&C[i+blockRows*p*n+j+blockCols],
1, block2DType, i * gridDim + j, 0);
145 } else
146 MPI::COMM_WORLD.Send(myC, blockRows*blockCols,
147 MPI::FLOAT, 0, 0);
148
149 // Measure the current time and print by Process 0
150 double end = MPI::Wtime();
151
152 if(!myId){
153 std::cout << "Time with " << numP << " processes: "
154 << "end_start = " << seconds << std::endl;
155 printOutput(p, m, p, n, C);
156 delete [] A;
157 delete [] B;
158 delete [] C;
159
160 }
161 // Delete the types and arrays
162 rowsType.Free();
163 colsType.Free();
164 block2DType.Free();
165 delete [] myType;
166
167 delete [] myA;
168 delete [] myB;
169 delete [] myC;
170
171 // Terminate MPI
172 MPI::Finalize();
173 }
```

Listing 9.20: Distribution of the columns of B among processes.

## 9.8 COMPLEX COMMUNICATORS (MATRIX MULTIPLICATION USING SUMMA)

A drawback of the algorithm presented in the previous section is related to the fact that some data of A and B are stored redundantly. For instance, the first block of rows is replicated in processes 0, 1, and 2 (see Fig. 9.12). Memory is not infinite in our clusters. Thus we have to reduce memory overhead when multiplying large-scale matrices. Moreover, the initial distribution of data is more expensive if we replicate data. In this section we will use the Scalable Universal Matrix Multiplication Algorithm (SUMMA) [9] as an example of a parallel algorithm where the three matrices are distributed among processes without redundancy.

Fig. 9.15 shows how the three matrices are partitioned and which process is associated with each block. The advantage of this distribution compared to the previous section is that no single element of any matrix is replicated in more than one process. However, not all the data necessary to compute the partial products are stored in the local memory of the processes. For instance, Process 0 computes the C00 block. Thus it needs to calculate the product A00 · B00 using the factors stored in its local

![](img/060e94bd0995d0022741c9074160fafb_349_0.png)

FIGURE 9.15 Example of the distribution of the three matrices involved in the SUMMA algorithm: A (left) · B (bottom) = C (right). We use nine processes and the dimensions are: m = 9, k = 6, n = 12.

memory but also has to perform A01 · B10 and A02 · B20. However, the submatrices A01, A02, B10 and B20 are not stored in the local memory of Process 0. Similarly, Process 1 computes the contribution C01 = A00 · B01 + A01 · B11 + A02 · B21, but four of the involved blocks (A00, A02, B11 and B21) are stored in other processes.

SUMMA realizes the communication using calls to broadcast along the rows and columns of a 2D grid of processes in order to distribute the blocks. The computation is performed in a loop of √numP iterations. During each iteration one process in each row broadcasts its block Aij to the other processes in the same row. Similarly, the block Bij is broadcast along the columns of the grid. Figs. 9.16, 9.17, and 9.18 illustrate this procedure using nine processes on a 3 x 3 grid. In each iteration step the involved processes multiply the received blocks of A and B and afterwards accumulate the contributions in their corresponding block of C. As an example, Process 0 multiplies the pairs of blocks (A00, B00), (A01, B10) and (A02, B20) in consecutive iterations. At the end of the loop the expected result A00 · B00 + A01 · B02 + A02 · B20 is stored in block C00.

Listing 9.21 shows the first part of our MPI SUMMA implementation. All concepts have been explained in the previous sections. After the MPI initialization, all processes have the matrix dimensions from the command line arguments of the program (Lines 28–30). The code continues with parameter checking: the processes can be structured in a square 2D grid (Lines 34–41), the matrix dimensions are multiples of the grid dimensions (Lines 43–51), and the matrix dimensions are nonzero (Lines 53–60). If all parameters satisfy the stated constraints, Process 0 reads the input matrices from

![](img/060e94bd0995d0022741c9074160fafb_350_0.png)

FIGURE 9.16
Broadcasting scheme in the first iteration of SUMMA on 3 x 3 grid.

![](img/060e94bd0995d0022741c9074160fafb_350_1.png)

FIGURE 9.17
Broadcasting scheme in the second iteration of SUMMA on 3 x 3 grid.

a file (Lines 65–71) and distributes the 2D blocks with new datatypes, as explained in the previous section (Lines 73–112).

```cpp
#include <stdlib.h>
#include <stdio.h>
#include <iostream>
#include <string.h>
#include <math.h>
```

![](img/060e94bd0995d0022741c9074160fafb_351_0.png)

FIGURE 9.18
Broadcasting scheme in the third iteration of SUMMA on 3 x 3 grid.

```cpp
6 #include "mpi.h"
7
8 int main (int argc, char *argv[]){
9 /* Initialize MPI */
10
11 MPI::Init(argc,argv);
12
13 // Get the number of processes
14 int numP=MPI::COMM_WORLD.Get_size();
15
16 // Get the ID of the process
17 int myId=MPI::COMM_WORLD.Get_rank();
18
19 if(argc < 4) {
20 // Only the first process prints the output message
21 if(!myId){
22 std::cout <<
23 "ERROR: The syntax of the program is ./summa m k n"
24 << std::endl;
25 }
26 MPI::COMM_WORLD.Abort(1);
27 }
28
29 int m = atoi(argv[1]);
30 int k = atoi(argv[2]);
31 int n = atoi(argv[3]);
32
33 int gridDim = sqrt(numP);
34 // Check if a square grid could be created
if(gridDim * gridDim != numP) {
```
