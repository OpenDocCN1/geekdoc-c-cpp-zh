

```cpp
// printout/verification step
if (rank == 0)
{
    for (int i = 0; i < K * N; i++)
    {
        cout << allParts[i] << " ";
        cout << endl;
    }
}
```

在本章中，我们首次在上面的清单中使用了特定于 C++11 的源代码，并使用了智能指针。编译上述程序唯一需要做的更改是启用编译器的 C++11 扩展。对于 GCC，这意味着类似于以下命令：

```
$ mpic++ -std=c++17 allgather.cpp -o allgather
```

清单 5.16 中的关键变量如下：

- localPart: 所有进程在聚集操作中贡献的数组。每个 localPart 包含 K 个元素，总共需要聚集 K · N 个项目。localPart 初始化为进程的排名，以便在第 35–37 行产生易于验证正确性的输出。
- allParts: 聚集数据的占位符。最初，每个进程将其自身数据部分（原本在数组 localPart 中）放置在 allParts 的相应偏移位置（第 16 行）。在程序结束时，所有进程都将持有 allParts 的一份完整副本。
- acquiredCount: 计算进程中已驻留的所需数据数量。初始化为 K。
- acquiredStart: allParts 数组中进程驻留数据的索引。
- bitMask: 用作循环控制变量，以及用于根据自身排名确定每个通信步骤中应配对的进程排名的位掩码（第 19 行）。

allParts 数组的填充方式如图 5.9 中的方框所示（内存地址从右向左增长）。在第 17–31 行循环的每次迭代中，进程确定应与之交换数据的另一进程的排名（第 19 行），执行交换（第 22–23 行和第 28–29 行），更新驻留数据的偏移量（如有需要，第 30 行），并增加当前驻留的项目数量（第 24 行和第 31 行）。

清单 5.16 的一个值得注意的特点是，交换消息的两方遵循不同的发送/接收顺序：一方先发送后接收，而另一方则采用相反的顺序。这种安排可以保证我们的进程不会遇到死锁，即使发送调用会阻塞。当然，如第 5.7 节所述，MPI_Send 是本地阻塞的，但即使我们使用 MPI_Ssend，程序也能正常工作。

清单 5.16 中程序的示例运行如下所示：

```
$ mpirun -np 8 ./allgather
0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 3 3 3 3 ->
3 3 3 3 3 3 4 4 4 4 4 4 4 4 5 5 5 5 5 5 5 5 6 6 6 6 6 6 ->
6 6 6 6 7 7 7 7 7 7 7 7
```

MPI 提供了两个用于均匀数据收集的全对全聚集函数，分别是 MPI_Allgather 和 MPI_Allgatherv。它们的语法如下：

```
int MPI_Allgather(void *sendbuf, // Address of the buffer to
                  int sendcount, // Number of elements to
                  // sent per process. Should
                  // be identical in all (IN)
                  MPI_Datatype sendtype, // MPI type of sendbuf
                  // elements. (IN)
                  void *recvbuf, // Address of receiving
                  // buffer (OUT)
                  int recvcount, // Space available in
                  // recvbuf per process. (IN)
                  MPI_Datatype recvtype, // MPI type of recvbuf. (IN)
                  MPI_Comm comm) // Communicator (IN)
```

和

```
int MPI_Allgatherv(void *sendbuf, // Address of the buffer
                   int sendcount, // to be sent. (IN)
                   // Count of items to
                   MPI_Datatype sendtype, // MPI type of sendbuf
                   // elements. (IN)
                   void *recvbuf, // Address of receiving
                   // buffer (OUT)
                   int *recvcnts, // Array of counters that
                   // indicate the available
                   // space in recvbuf. per
                   // process. Array
                   // as big as communicator
                   // size. (IN)
                   int *displs, // Array of indices that
                   // mark the beginning in
                   // recvbuf of the dest.
                   // blocks. (IN)
                   MPI_Datatype recvtype, // MPI type of recvbuf
                   // elements. (IN)
                   MPI_Comm comm) // Communicator (IN)
```

自然地，在两个函数中，recvcount（或数组 recvcnts 的内容）应至少等于 sendcount（sendcnts）。MPI_Allgather 函数将把清单 5.16 中的大部分代码减少到一行，同时也缓解了对进程数量的限制，如清单 5.17 所示。

### 清单 5.17：使用 MPI_Allgather 函数的清单 5.16 示例的替代实现。

```
// File : allgatherMPI1.cpp
const int k = 10;
// unique_ptr<double[]> localPart = make_unique<double[]>(k);
// unique_ptr<double[]> allParts = make_unique<double[]>(K * k * N);
// test data init.
for (int i = 0; i < K; i++)
    localPart[i] = rank;
MPI_Allgather(localPart.get(), k, MPI_DOUBLE, allParts.get(), k,
              MPI_DOUBLE, MPI_COMM_WORLD);
// printout/verification step
if (rank == 0)
{
    for (int i = 0; i < k * N; i++)
        cout << allParts[i] << " ";
    cout << endl;
}
...
```

## 5.11.5 全对全分散

偶尔，需要向所有进程收集和分发数据。这相当于使用 N 个不同的 MPI_Scatter 操作，每个进程一个。图 5.10 显示了当涉及四个进程时全对全分散的结果。

MPI 提供了两个函数，分别用于均匀块分布和可变块分布：

```
int MPI_Alltoall(void        *sendbuf,    // Address of the buffer to
                 int          sendcount,  // Number of elements to send
                                          // per process Should be
                                          // identical in all (IN)
                 MPI_Datatype sendtype,   // MPI type of sendbuf
                                          // elements (IN)
                 void        *recvbuf,    // Address of receiving
                                          // buffer (OUT)
                 int          recvcount,  // Available elements in
                                          // recvbuf per process (IN)
                 MPI_Datatype recvtype,   // MPI type of recvbuf (IN)
                 MPI_Comm     comm)       // Communicator (IN)
```

和

```
int MPI_Alltoallv(void *sendbuf, // Address of the buffer to be sent (IN)
int *sendcnts, // Array holding the number of items to send to each process (IN)
int *sdispls, // Array of indices, marking the beginning in sendbuf, of the data blocks (IN)
MPI_Datatype sendtype, // MPI type of sendbuf elements (IN)
void *recvbuf, // Address of receiving buffer (OUT)
int *recvcnts, // Array of counters. Indicates the available space in recvbuf, per receiving process (IN)
int *rdispls, // Array of indices, marking the beginning in recvbuf, of the data blocks (IN)
MPI_Datatype recvtype, // MPI type of recvbuf elements (IN)
MPI_Comm comm) // Communicator (IN)
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_298_0.png)

图 5.10 涉及四个进程的全对全分散操作的结果（右侧）。数据块按编号表示其在源数组中的顺序，并按颜色表示其来源。

作为 MPI_Alltoallv 使用的示例，我们将考虑并行化桶排序算法。桶排序通过扫描输入数据，并根据项目所落入的范围将待排序项目放入单独的桶/容器中来工作。使用固定数量的桶，这意味着数据输入范围必须事先已知。如果桶的内容低于预定阈值，每个单独的桶随后可以通过递归调用桶排序或另一个非递归算法来排序。

如果假设有 M 个项目需要排序，使用 B 个桶，并且项目在其输入范围上均匀分布，那么桶排序的时间复杂度为

