

![](img/3bb2d26f75394d1c5a3c31f11b290faf_289_0.png)

### 图 5.7 使用锦标赛树模式计算求和。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_289_1.png)

### 图 5.8 图示了在图 5.7 的锦标赛树中进行的进程配对。边表示数据通信，框突出显示在归约每个步骤中考虑的位。

### 清单 5.14: 通过执行归约在 MPI 进程中汇总部分结果。

```
// File : manual_reduction.cpp
...
int rank, N;
MPI_Comm_rank (MPI_COMM_WORLD, &rank);
MPI_Comm_size (MPI_COMM_WORLD, &N);
MPI_Status status;

int partialSum = rank; // just a sample value
int bitMask = 1;

bool doneflag = false; // set when a process sends its partial sum
while (bitMask < N && !doneflag) {
    int otherPartyID; // process rank of communication endpoint
    if ((rank & bitMask) == 0) { // destination process
        otherPartyID = rank | bitMask;
        if (otherPartyID >= N) { // invalid otherPartyID indicates
            bitMask <<= 1; // that process is not involved
            continue; // in current step
        }
        int temp;
        MPI_Recv (&temp, 1, MPI_INT, otherPartyID, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
        partialSum += temp;
    } else { // source process
        otherPartyID = rank ^ bitMask;
        doneflag = true;
        MPI_Send (&partialSum, 1, MPI_INT, otherPartyID, 0, MPI_COMM_WORLD);
    }
    bitMask <<= 1;
}
if (rank == 0)
    cout << partialSum << endl;
...
```

MPI 提供一个内置归约函数，允许我们用单条语句完成清单 5.14 中的“魔法”。MPI_Reduce 的语法如下，它将所有提供缓冲区中的值归约为存储在指定根进程中的单个值：

```
int MPI_Reduce(void *sendbuf, // Address of the buffer to be
               // sent. Separate in each
               // source process. (IN)
               void *recvbuf, // Address of receiving
               // buffer (OUT)
               int count, // Significant at the root.
               MPI_Datatype datatype, // Number of elements to send
               // and recvbuf elements (IN)
               MPI_Op op, // Symbolic constant identifying
               // the type of reduction
               // to be performed (IN)
               int root, // Rank of destination (IN)
               MPI_Comm comm) // Communicator (IN)
```

第五个参数指定归约期间应用的操作符。预定义归约操作符列表如表 5.4 所示。

借助 MPI_Reduce，我们可以完成分布式内存函数积分示例，如清单 5.15 所示。

### 表 5.4 MPI 中预定义归约操作符列表。

| 符号名称 | 描述 |
|---|---|
| MPI_SUM | 求和 |
| MPI_MIN | 最小值 |
| MPI_MAX | 最大值 |
| MPI_PROD | 乘积 |
| MPI_LAND | 逻辑 AND |
| MPI_BAND | 按位 AND |
| MPI_LOR | 逻辑 OR |
| MPI_BOR | 按位 OR |
| MPI_LXOR | 逻辑异或 |
| MPI_BXOR | 按位异或 |
| MPI_MAXLOC | 最大值及其位置 |
| MPI_MINLOC | 最小值及其位置 |

### 清单 5.15: 使用 MPI_Reduce 累积 MPI 进程部分结果的函数积分示例。

```
// File : integration_reduction.cpp
// ...
double testf (double x) {
    return x * x + 2 * sin (x);
}
//
// ------------------------------------------
// calculate and return area
// double integrate (double st, double en, int div, double (*f) (double)) {
// }
double localres = 0;
double step = (en - st) / div;
double x;
x = st;
localres = f (st) + f (en);
localres /= 2;
for (int i = 1; i < div; i++) {
    x += step;
    localres += f (x);
}
localres *= step;
return localres;
}
//
// ------------------------------------------
int main (int argc, char *argv[]) {
MPI_Init (&argc, &argv);

int rank, N;
MPI_Comm_rank (MPI_COMM_WORLD, &rank);
MPI_Comm_size (MPI_COMM_WORLD, &N);
MPI_Status status;

if (argc == 1) {
    if (rank == 0)
        cerr << "Usage " << argv[0] << " start end divisions\n";
        exit (1);
}

double start, end;
int divisions;
start = atof (argv[1]);
end = atof (argv[2]);
divisions = atoi (argv[3]);

double locSt, locEnd, rangePerProc;
int locDiv;
locDiv = ceil (1.0 * divisions / N); // range part per process
rangePerProc = (end - start) / N; // local range start
locSt = start + rangePerProc * rank; // local range start
locEnd = (rank == N - 1) ? end : (start + rangePerProc * (rank + 1)); // local range end
double partialResult = integrate (locSt, locEnd, locDiv, testf);
double finalRes;
MPI_Reduce (&partialResult, &finalRes, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);

if (rank == 0)
    cout << finalRes << endl;
```

清单 5.15 的一个特点是，计算可以在所有进程中启动和完成，而无需根进程发送任何初始化消息。由于所有进程都可以访问命令行参数，第 42–44 行可以提取开始计算所需的所有信息。然后进程通过将范围均匀地在它们之间拆分（第 48–52 行）来计算它们将要处理的所需 [start, end] 的子范围。随后，通过调用 integrate 函数（传入进程本地范围和要积分的函数指针）来计算部分积分。第 55 行的 MPI_Reduce 使用 MPI_SUM 归约操作符累积最终结果。分配给根进程的唯一特殊职责是简单的错误处理（第 36–37 行）和最终结果报告（第 57–58 行）。

## 5.11.4 全对全收集

在 5.11.2 节中，我们使用矩阵-向量乘法作为高效收集结果需求的示例。许多应用程序要求将收集操作的结果

![](img/3bb2d26f75394d1c5a3c31f11b290faf_293_0.png)

### 图 5.9 使用“蝴蝶”通信方案实现全对全收集操作。阴影框表示节点中存在的数据部分。

收集操作被传播回 MPI 进程以供后续步骤使用。例如，我们可能正在对向量 \(\vec{x}\) 应用一系列变换：

\(\vec{y} = A_{k-1} \cdot A_{k-2} \dots A_0 \cdot \vec{x} = A_{k-1}(A_{k-2}(\dots(A_0 \cdot \vec{x}))).\) (5.3)

为了计算 \(\vec{y}\)，每次乘法产生的每个新向量都必须提供给所有进程。一个解决方案是先进行一次收集步骤，然后进行一次广播步骤，如下面的代码所示（\(N\) 表示进程数，\(M\) 表示向量大小）：

```
double *y = new double[M];
double *newY = new double[M];
...
MPI_Gather(y, M/N, MPI_DOUBLE, newY, M/N, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Bcast(newY, M, MPI_DOUBLE, 0, MPI_COMM_WORLD);
```

这组语句总共需要 \(2/\lceil \lg N \rceil\) 个步骤，每个步骤涉及若干并发消息交换。只要支持双工通信，即两个进程可以彼此并发发送和接收消息，就可以采用一种替代通信方案，有效地将此成本减半（就步骤数量而言）。由于其外观（见图 5.9），**蝴蝶**通信模式的唯一限制是进程数必须是 2 的幂。

图 5.9 所示模式在 \(\lceil \lg N \rceil\) 个步骤中执行。在第 \(i\) 步中，仅在第 \(i\) 位上排名不同的进程交换它们迄今收集的数据。最终，所有进程都拥有要收集的数据的完整副本。该操作让人联想到清单 5.14 归约实现中构建锦标赛树的方式，不同之处在于，在我们的全对全收集中，每个步骤通信的数据量都会翻倍。

以下代码片段使用点对点通信实现蝴蝶通信模式，以从所有进程收集 K 大小的数组：

### 清单 5.16: 使用点对点通信实现蝴蝶模式的 MPI 实现，以实现全对全收集操作。

```
// File : allgather.cpp
const int K = 10;
const int ALLGATHERTAG = 0;

unique_ptr<double[]> localPart = make_unique<double[]>(K);
unique_ptr<double[]> allParts = make_unique<double[]>(K * N);

// test data init.
for (int i = 0; i < K; ++i)
    localPart[i] = rank;

int acquiredMask = 0;
int acquiredCount = K;
int acquiredStart = rank * K;

// copy local data to array that will hold the complete data
memcpy(&allParts[rank * K], &localPart[0], sizeof(double) * K);
while (bitMask < N)
{
    int otherPartyID = rank ^ bitMask;
    if ((rank & bitMask) == 0)
    {
        MPI_Send (&allParts[acquiredStart], acquiredCount,
                  MPI_DOUBLE, otherPartyID, ALLGATHERTAG, MPI_COMM_WORLD);
        MPI_Recv (&allParts[acquiredStart + acquiredCount],
                  acquiredCount * 2, MPI_DOUBLE, otherPartyID, ALLGATHERTAG,
                  MPI_COMM_WORLD, &status);
    }
    else
    {
        MPI_Recv (&allParts[acquiredStart - acquiredCount],
                  acquiredCount * 2, MPI_DOUBLE, otherPartyID, ALLGATHERTAG,
                  MPI_COMM_WORLD, &status);
        MPI_Send (&allParts[acquiredStart], acquiredCount,
                  MPI_DOUBLE, otherPartyID, ALLGATHERTAG, MPI_COMM_WORLD);
    }
    acquiredStart -= acquiredCount;
    acquiredCount *= 2;
    bitMask <<= 1;
}
```

