

alltoOtherGroup MPI_Group 变量用于控制在曝光时期中哪些进程被授予访问权限，或在访问时期中将被访问的进程。这些时期在行 77-79 的循环检索所有计数器后结束（访问时期为行 80，曝光时期为行 81）。

随后，行 83-85 的循环用于计算每个待检索桶应存储在本地内存中的位置。

```
// step 3
// start by gathering the counts of data the other processes will receive
MPI_Alltoall (inBucket, 1, MPI_INT, toRecv, 1, ...
MPI_INT, MPI_COMM_WORLD);
toRecv[rank] = inBucket[rank];
MPI_Win_post (alltoOtherGroup, 0, cntWin);
MPI_Win_start (alltoOtherGroup, 0, cntWin);
for (int i = 0; i < N; i++)
    if (i != rank)
        MPI_Get (&toRecv[i] + 1, 1, MPI_INT, i, rank, 1, MPI_INT, ...
                cntWin);
MPI_Win_complete (cntWin);
MPI_Win_wait (cntWin);
recvOff[0] = 0;
for (int i = 1; i < N; i++)
    recvOff[i] = recvOff[i - 1] + toRecv[i - 1];
```

随后，通过为所有进程启动一个新的曝光时期（行 87）来检索远程桶。使用 all MPI_Group 使得行 89-90 的循环代码更简单，因为不需要特殊代码来区分本地和远程桶数组。MPI_Get 甚至可以用于将本地桶复制到数据数组的相应偏移量。

在各自进程中对各个桶进行排序之前的最后一步是锁定 dataWin 窗口（行 94），以便根进程在开始将桶复制到其内存之前必须等待排序完成。

```
// replacing MPI_Alltoallv (buckets, inBucket, bucketOffset, ...
MPI_INT, data, toRecv, recvOff, MPI_INT, MPI_COMM_WORLD);
MPI_Win_post (all, 0, bucketWin);
MPI_Win_start (all, 0, bucketWin);
for (int i = 0; i < N; i++)
    MPI_Get (&(data[recvOff[i]]), toRecv[i], MPI_INT, i, ...
            bucketOffset[rank], toRecv[i], MPI_INT, bucketWin);
MPI_Win_complete (bucketWin);
MPI_Win_wait (bucketWin);
MPI_Win_lock (MPI_LOCK_EXCLUSIVE, rank, 0, dataWin); // limit ...
                                                    access to data array until it is sorted
```

排序可以使用 STL 的 sort 算法（行 98）在解锁 dataWin 窗口（行 100）之前完成。

```cpp
// step 4
// apply quicksort to the local bucket
int localBucketSize = recvOff[N - 1] + toRecv[N - 1];
sort(data.get(), data.get() + localBucketSize);
MPI_Win_unlock(rank, dataWin);    // data array is available again
```

最后，根进程收集各个桶的大小（行 102），并计算每个桶将被复制到的偏移量（行 103-108）。行 102 保留了原始清单 5.18 中唯一的集体函数残余。原因仅仅是简单性。用 RMA 操作替换集体通信函数往往会增大代码量，与清单 5.18 的直接比较可以揭示这一点。

一旦根进程知道桶的大小，它可以开始锁定每个单独的桶（行 115），然后将远程已排序的子数组复制到其本地内存中的适当位置（行 116）。被动目标 RMA 由行 117 终止。

```cpp
// step 5
MPI_Gather (&localBucketSize, 1, MPI_INT, toRecv.get(), 1, MPI_INT, 0, MPI_COMM_WORLD);
if (rank == 0)
{
    recvOff[0] = 0;
    for (int i = 1; i < N; i++)
        recvOff[i] = recvOff[i - 1] + toRecv[i - 1];
}
// replacing MPI_Gather (data, localBucketSize, MPI_INT, data, toRecv, recvOff, MPI_INT, 0, MPI_COMM_WORLD);
if (rank == 0)
{
    for (int i = 1; i < N; i++)
    {
        MPI_Win_lock (MPI_LOCK_EXCLUSIVE, i, 0, dataWin);    // gain access to remote data array
        MPI_Get (&(data[recvOff[i]]), toRecv[i], MPI_INT, i, 0, toRecv[i], MPI_INT, dataWin);
        MPI_Win_unlock (i, dataWin);    // release lock to remote data array
    }
}
// print results
if (rank == 0)
{
    for (int i = 0; i < N; i++)
        cout << data[i] << " ";
    cout << endl;
}
```

窗口和组内存清理（行 128-132）是在 MPI_Finalize 之前的最后操作。如果忽略此操作，MPI 可能会生成运行时错误来告知此事实。

```
128 MPI_Group_free (&all);
129 MPI_Group_free (&allOtherGroup);
130 MPI_Win_free (&cntWin);
131 MPI_Win_free (&bucketWin);
132 MPI_Win_free (&dataWin);
133 MPI_Finalize ();
134 return 0;
```

就代码的复杂性和长度而言，基于 RMA 的桶排序实现与清单 5.18 的比较并不令人称赞。这是用单个内存访问替换集体操作的自然结果。在这方面，基于 RMA 的实现与基于点对点通信的实现并无太大区别，即它们缺乏表达性。工具的选择最终是程序员的特权，前提是考虑性能和其他特定于应用程序的限制。

## 5.18 I/O 注意事项

在 MPI 中，根进程拥有独占使用标准输入的特权，即它是唯一可以从键盘读取用户输入的进程。然而，所有进程都可以访问标准输出和用于启动应用程序的命令行参数。因此，如果命令行包含一组对程序执行至关重要的参数，可以直接访问和解析这些参数，而不是让根进程解析并广播它们。

真正的问题在于别处：如何最大限度地提高从二级存储到 MPI 进程的 I/O 速度？保持进程忙碌意味着它们必须能够轻松快速地访问问题的数据。最小公约数是拥有对共享文件系统（例如 NFS 卷）的通用访问。这将保证所有进程都可以访问问题的数据，而无需根进程采取特殊操作，例如读取和分散文件数据。此外，可以使用 IBM 的 Elastic Storage [53]、并行虚拟文件系统（PVFS）[4]、Lustre [2] 或 BeeGFS [1] 等并行文件系统来最大限度地提高可实现的 I/O 数据速率。

并行文件系统可以在系统级别提高 I/O 性能。然而，问题还有一个方面需要解决：应用程序或进程级别的并行数据访问。图 5.20 通过展示三种不同的 I/O 配置来说明当前问题。显然，图 5.20(b) 提供了最大的性能潜力，但也可能需要对程序输出进行后处理（例如，将文件合并为一个）。图 5.20(c) 似乎是最佳折衷方案，尽管需要提供特殊支持以避免进程互相干扰！

![](img/3bb2d26f75394d1c5a3c31f11b290faf_340_0.png)

图 5.20
具有不同 I/O 配置的 MPI 应用程序：(a) 根进程控制对数据文件的访问，(b) 每个进程都可以访问单独的文件，(c) 所有进程可以同时访问同一文件。配置 (b) 和 (c) 属于并行 I/O。

MPI 提供了一组旨在解决此问题的并行 I/O 函数。应使用这些函数，而不是典型的 POSIX 文件库，从多个进程打开、关闭、读取和写入文件。MPI 使用一套特殊的命名法来描述其 I/O 函数：

- **etype**：是基本数据类型，即文件由其组成的基本数据单元。所有 I/O 都以 etype 单元执行。此外，当 MPI 访问文件时，声明的 etype 的大小用于计算偏移量和文件指针。任何原始或派生数据类型都可以用作文件的 etype。
- **filetype**：filetype 是单个类型或以派生数据类型形式的 etype 集合。filetype 形成在进程之间分区文件的基础。
- **view**：view 定义了从进程当前可访问文件的内容。view 基于三个事物定义：(a) 从文件开头的位移或偏移量，(b) 一个 etype，以及 (c) 一个 filetype。由 filetype 定义的模式从声明的偏移量开始重复，以定义 view。图 5.21(a) 显示了 etype、filetype 和 view 之间的关系。

访问文件的一组进程可以具有相同的 etype，但不同的 filetype 和 view，以便每个进程都获得文件的不同部分，如图 5.21(b) 所示。

