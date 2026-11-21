

![](img/3bb2d26f75394d1c5a3c31f11b290faf_314_0.png)

**图 5.15** 矩阵 A 与矩阵 B 相乘时，结果矩阵 C 的二维分区示意图。高亮单元格表示必须通过将 A 的对应行和 B 的对应列传递给计算 C 该部分的进程来解决的依赖关系。进程排名显示在 C 的块旁边，顺序与清单 5.20 程序中分配的顺序一致。

如图 5.15 所示的 C，这需要将 A 的部分行和 B 的部分行传递给可用进程。

传递 A 的行很简单，因为 C/C++ 用于二维数组的行主序内存分配。然而，B 的列位于非连续内存位置。这可以通过转置矩阵 B 使列变为行，或者通过创建可从现有内存位置提取列的派生数据类型来解决。后者是更可取的方法，尤其是涉及非常大的矩阵时。

清单 5.20 所示代码使用与清单 5.12 完全相同的方法将矩阵 A 的行传播到可用进程。A 的通信中唯一的区别是，从一维到二维数据分区的转换需要使用嵌套循环来计算位移和发送计数（第 37–46 行）。仔细操作这些数组可以让我们根据需要多次发送相同的 A 行。每组 rowsPerProcess 行的 A 会发送 procX 次。

**清单 5.20:** 用于将 K×M 矩阵 A 与 M×L 矩阵 B 相乘的 MPI 程序部分。该程序使用派生数据类型来简化进程间数据块的通信。K 和 L 矩阵维度必须分别是 procX 和 procY 的倍数。

```
// File : matrixMult.cpp
...
MPI_Datatype columnGroup; // Datatype for communicating B's columns
MPI_Datatype matrBlock; // Datatype for communicating C's blocks
int procX, procY;

procX = atoi (argv[1]); // expects an XxY grid of processes
procY = atoi (argv[2]); // for calculating the product
if (procX * procY != 1) // It will abort if there are not enough processes to form the grid
MPI_Abort (MPI_COMM_WORLD, 0);

int rowsPerProcess; // size of block related to A
int columnsPerProcess; // size of block related to B
rowsPerProcess = K / procY; // each process will calculate
columnsPerProcess = L / procX; // rowsPerProcess x columnsPerProcess elements of C

// K and L must be multiples of procY and procX, respectively
assert ((rowsPerProcess * procY == K && columnsPerProcess * procX == L && K == proc * procY));

if (rank == 0) {
MPI_Type_vector (M, columnsPerProcess, L, MPI_DOUBLE, &columnGroup);
MPI_Type_create_resized (columnGroup, MPI_DOUBLE, &matrBlock);
MPI_Type_commit (&matrBlock);
unique_ptr<double[]> A = make_unique<double[]>(K * M);
unique_ptr<double[]> B = make_unique<double[]>(M * L);
unique_ptr<double[]> C = make_unique<double[]>(K * L);

// A and B are initialized to values that can be used to check
// the correctness of the result.
for (int i = 0; i < K * M; ++i) A[i] = i;
for (int i = 0; i < M * L; ++i) B[i] = 0;
for (int i = 0; i < K * L; ++i) B[i * L + i] = 1; // B is the identity matrix

// distribute A first
int displs[N];
int sendcnts[N];
int cntr = 0;
for (int i = 0; i < procY; ++i)
for (int j = 0; j < procX; j++)
{
sendcnts[cntr] = rowsPerProcess * N;
displs[cntr] = i * rowsPerProcess * M;
cntr++;
}

MPI_Scatterv (A.get(), sendcnts, displs, MPI_DOUBLE, MPI_IN_PLACE, 0, MPI_DOUBLE, 0, MPI_COMM_WORLD);

// now distribute B
cntr = 1;
for (int i = 0; i < procY; i++)
for (int j = 0; j < procX; j++)
if ((i + j) == 0)
{
MPI_Send (B.get() + j * columnsPerProcess, 1, columnGroup, cntr, 0, MPI_COMM_WORLD);
cntr++;
}
// partial result calculation
MMpartial (A, B, C, rowsPerProcess, M, columnsPerProcess, L);

// now collect all the subblocks of C
cntr = 1;
for (int i = 0; i < procY; i++)
for (int j = 0; j < procX; j++)
if ((i + j) != 0)
{
MPI_Recv (C.get() + i * L * rowsPerProcess + j * columnsPerProcess, 1, matrBlock, cntr, 0, MPI_COMM_WORLD, &status);
cntr++;
}

printMatrix (C, K, L);
}
else
{
MPI_Type_vector (M, columnsPerProcess, columnsPerProcess, MPI_DOUBLE, &columnGroup);
MPI_Type_commit (&columnGroup);
MPI_Type_vector (rowsPerProcess, columnsPerProcess, columnsPerProcess, MPI_DOUBLE, &matrBlock);
MPI_Type_commit (&matrBlock);

unique_ptr<double[]> locA = make_unique<double[]>(rowsPerProcess * M);
unique_ptr<double[]> locB = make_unique<double[]>(M * columnsPerProcess); // partial result matrix
MPI_Scatter (NULL, NULL, NULL, MPI_DOUBLE, locA.get(), rowsPerProcess * M, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Recv (locB.get(), 1, columnGroup, 0, 0, MPI_COMM_WORLD, &status);
MMpartial (locA, locB, partC, rowsPerProcess, M, columnsPerProcess, columnsPerProcess);

MPI_Send (partC.get(), 1, matrBlock, 0, 0, MPI_COMM_WORLD);
}
}
```

清单 5.20 的关键点如下：

- 该程序要求 procX * procY 个进程可用于分配工作负载。参数 procX 和 procY 由用户在命令行中提供。
- 每个进程接收矩阵 A 的 rowsPerProcess 行和矩阵 B 的 columnsPerProcess 列，以便计算结果矩阵 C 的 rowsPerProcess × columnsPerProcess 块。
- 两个派生数据类型在第 22–25 行和第 77–80 行定义。这些必须在所有使用它们的进程中声明。虽然每个都必须考虑相同数量的数据，但每个进程中派生数据类型的实际布局可能不同。在根进程中，布局必须考虑 B 和 C 中存在的额外行和列（第 22–25 行），而在工作进程中没有此类额外项（第 77–80 行）。因此，在根进程中，columnGroup 派生数据类型的“步幅”参数为 L，而在工作进程中它等于 columnsPerProcess。如果将第 26–28 行建立的数组内存布局与第 82–84 行建立的本地布局进行比较，这一差异也很明显。
- columnGroup 派生数据类型用于从矩阵 B 中提取列数据。派生“向量”由 M 个单独块组成（与 B 的行数一样多），每个块由类型为 MPI_DOUBLE 的 columnsPerProcess 个项目组成。在进程 0 中，块之间的距离为 L，即列的总数。在其他进程中，此距离正好是 columnsPerProcess。图 5.16 说明了这一差异。定义 columnGroup 后，根进程可以通过操作 B 矩阵中的起始偏移量（第 56 行）将列块发送到其他进程。接收数据的进程正在等待一个类型为 columnGroup 的元素（第 88 行）。
- matrBlock 派生数据类型用于收集计算的部分结果。派生“向量”由 rowsPerProcess 个块组成，每个块宽度为类型为 MPI_DOUBLE 的 columnsPerProcess 个项目。根进程中块之间的距离为 L，即 C 的行长度。

作为 MPI_Type_create_struct 函数的使用示例，我们将考虑通信以下数据结构的问题：

```
struct Pixel {
int x;
int y;
unsigned char RGB[3];
};
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_318_0.png)

**图 5.16** 说明了清单 5.20 程序中 0 级进程和所有其他进程的派生数据类型 columnGroup 是如何基于矩阵 t（左）和 ucs（右）的内存布局定义的。

MPI_Type_create_struct 相比 MPI_Type_vector 创建派生数据类型需要更显式的设置。结构体的每个数据成员都必须被记录：必须声明它们各自的数据类型、大小以及相对于结构体开头的偏移量。相关代码的长度意味着将详细信息封装在单独的函数中是个好主意，如下所示：

## 清单 5.21: 用于定义 Pixel 结构体通信派生数据类型的函数。

```
// File : derivedExample.cpp
void derive_datatype (MPI_Datatype * t)
{
    struct Pixel sample;

    int blklen[3];
    MPI_Aint disp[3], off, base;
    MPI_Datatype types[3];

    blklen[0] = 1;
    blklen[1] = 1;
    blklen[2] = 3;

    types[0] = MPI_INT;
    types[1] = MPI_INT;
    types[2] = MPI_UNSIGNED_CHAR;

    disp[0] = 0;
    MPI_Get_address (&(sample.x), &base);
    MPI_Get_address (&(sample.y), &off);
    disp[1] = off - base;
    MPI_Get_address (&(sample.RGB[0]), &off);
```

