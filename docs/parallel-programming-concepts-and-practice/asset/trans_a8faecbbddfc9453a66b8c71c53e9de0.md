

![](img/060e94bd0995d0022741c9074160fafb_346_0.png)

图 9.13
用于设计列块数据类型的 Create_vector() 参数表示。在此示例中，每个块包含四列。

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

清单 9.18: 进程间 B 矩阵列的分布。

一旦所有进程都接收到所需的 A 矩阵行和 B 矩阵列，它们就会计算存储在数组 myC 中的部分矩阵乘积。清单 9.19 显示了程序的相应部分：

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

清单 9.19: 每个进程上的部分乘法。

![](img/060e94bd0995d0022741c9074160fafb_347_0.png)

图 9.14
用于设计二维块数据类型的 Create_vector() 参数表示。在此示例中，每个块包含三行四列。

在每个节点上完成矩阵乘积的部分计算后，必须将存储在进程 0 中的矩阵 C 的最终结果收集起来。然而，我们遇到了一个问题：辅助矩阵 myC 的连续行并未存储在 C 的连续位置中。回到图 9.12 的示例，在底部矩阵中可以看到，进程 0 中 C 的二维块的第一行和第二行在 C 中必须相隔八个元素（进程 1 和 2 中块的第一行）。在清单 9.20 中，部分结果使用预定义类型 MPI::FLOAT 发送到进程 0，因为 myC 中的值是连续存储的。然而，使用 Create_vector() 设计了一种新的数据类型 block2DType，以便仅通过一次 Recv() 调用存储二维块的值。使用 colsType 时的唯一区别是 count 的正确选择（使用 nRows 而非 k）。图 9.14 说明了向量类型参数的含义。程序通过释放数组和数据类型（使用 Free() 例程）结束。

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

清单 9.20: 进程间 B 矩阵列的分布。

## 9.8 复杂通信子（使用 SUMMA 的矩阵乘法）

前一节所介绍算法的一个缺点在于，A 和 B 的某些数据被冗余存储。例如，第一行块被复制到进程 0、1 和 2 中（参见图 9.12）。集群中的内存并非无限。因此，在乘以大规模矩阵时，我们必须减少内存开销。此外，如果复制数据，初始数据分布的代价会更高。在本节中，我们将使用可扩展通用矩阵乘法算法（SUMMA）[9] 作为示例，这是一种并行算法，其中三个矩阵在进程间分布且没有冗余。

图 9.15 显示了三个矩阵如何分区以及每个块关联的进程。与前一节相比，这种分布的优势在于，任何矩阵的单个元素都不会在多个进程中复制。然而，计算部分乘积所需的并非所有数据都存储在进程的本地内存中。例如，进程 0 计算 C00 块。因此，它需要使用存储在其本地

![](img/060e94bd0995d0022741c9074160fafb_349_0.png)

图 9.15 SUMMA 算法中涉及的三个矩阵分布示例：A（左）· B（底）= C（右）。我们使用九个进程，维度为：m = 9，k = 6，n = 12。

内存中的因子，但还需要执行 A01 · B10 和 A02 · B20。然而，子矩阵 A01、A02、B10 和 B20 不存储在进程 0 的本地内存中。同样，进程 1 计算贡献 C01 = A00 · B01 + A01 · B11 + A02 · B21，但涉及的四个块（A00、A02、B11 和 B21）存储在其他进程中。

SUMMA 通过沿进程二维网格的行和列进行广播调用来实现通信，以分发块。计算在 √numP 次迭代的循环中执行。在每次迭代中，每行中的一个进程将其块 Aij 广播到同一行的其他进程。同样，块 Bij 沿网格的列进行广播。图 9.16、9.17 和 9.18 使用九个进程在 3 x 3 网格上说明了此过程。在每次迭代步骤中，相关进程乘以接收到的 A 和 B 块，随后将贡献累积到其对应的 C 块中。例如，进程 0 在连续迭代中乘以块对 (A00, B00)、(A01, B10) 和 (A02, B20)。循环结束时，预期结果 A00 · B00 + A01 · B02 + A02 · B20 存储在块 C00 中。

清单 9.21 显示了我们 MPI SUMMA 实现的第一部分。所有概念在前面的章节中已解释。MPI 初始化后，所有进程都从程序的命令行参数中获取矩阵维度（第 28–30 行）。代码继续进行参数检查：进程可以结构化为平方二维网格（第 34–41 行），矩阵维度是网格维度的倍数（第 43–51 行），且矩阵维度非零（第 53–60 行）。如果所有参数满足所述约束，进程 0 从

![](img/060e94bd0995d0022741c9074160fafb_350_0.png)

图 9.16 SUMMA 在 3 x 3 网格上第一次迭代的广播方案。

![](img/060e94bd0995d0022741c9074160fafb_350_1.png)

图 9.17 SUMMA 在 3 x 3 网格上第二次迭代的广播方案。

文件中读取输入矩阵（第 65–71 行），并使用新数据类型分发二维块，如前一节所述（第 73–112 行）。

```cpp
#include <stdlib.h>
#include <stdio.h>
#include <iostream>
#include <string.h>
#include <math.h>
```

![](img/060e94bd0995d0022741c9074160fafb_351_0.png)

图 9.18 SUMMA 在 3 x 3 网格上第三次迭代的广播方案。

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

