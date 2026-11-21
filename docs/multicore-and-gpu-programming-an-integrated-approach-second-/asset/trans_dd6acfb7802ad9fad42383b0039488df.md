

```cpp
int thrPerBlock = atoi (argv[3]);
rijndaelEncryptFE (rk, keybits, iobuf, iobuf, assignment[0], thrPerBlock);

rijndaelShutdown();

FILE *fout;
if ((fout = fopen (argv[2], "w")) == NULL)
{
fprintf (stderr, "Can't open %s\n", argv[2]);
exit (EXIT_FAILURE);
}

fwrite (iobuf, 1, assignment[0], fout);
fclose (fout);

MPI_Barrier(MPI_COMM_WORLD);

delete[] p;
delete[] c;
delete[] part;
delete[] assignment;
delete[] offset;
delete[] rq;
delete[] indLenPairs;
} else // GPU worker
{
long indLenPairs[2];

// send model parameters
MPI_Send ((void*)modelParams, 2, MPI_DOUBLE, 0, TAG_MODEL, MPI_COMM_WORLD);

// get size of assignment and allocate appropriate buffer
MPI_Recv (indLenPairs, 2, MPI_LONG, 0, TAG_WORK, MPI_COMM_WORLD, &stat);

long jobSize = indLenPairs[1];
iobuf = new unsigned char[jobSize];
FILE *f;
if ((f = fopen (argv[1], "r")) == NULL)
{
fprintf (stderr, "Can't open %s\n", argv[1]);
exit (EXIT_FAILURE);
}

fseek(f, indLenPairs[0], SEEK_SET);
fread(iobuf, 1, indLenPairs[1], f);
fclose (f);

int thrPerBlock = atoi (argv[3]);
rijndaelEncryptFE (rk, keybits, iobuf, iobuf, jobSize, thrPerBlock);
rijndaelShutdown();
}
FILE *fout;
if ((fout = fopen (argv[2], "w")) == NULL)
{
fprintf (stderr, "Can't open %s\n", argv[2]);
exit (EXIT_FAILURE);
}
fseek(f, indLenPairs[0], SEEK_SET);
fwrite(iobuf, 1, jobSize, fout);
fclose (fout);
MPI_Barrier(MPI_COMM_WORLD);
}
...
```

我们已经概述了执行此程序所涉及的步骤。以下列表更详细地包含了清单 11.11 的主要要点：

- Node 0 正在使用第 133–139 行的循环来收集所有节点的 p 和 e 参数，并填充在第 121 和 122 行定义的 p[] 和 e[] 数组。
- 每个节点的 p 和 e 参数存储在第 70 行定义的 modelParams 数组中。该数组便于在第 193 行（发送方）和第 135 行（接收方）轻松通信所述参数。
- Node 0 计算应发送到每个节点的部分（第 141–143 行），然后将这些数字转换为 (start-index, length) 整数对，以标识每个节点将处理的输入数据部分（第 146–152 行）。
- (start-index, length) 对存储在同一数组（indLenPairs）的连续位置中（第 149 和 150 行），以便轻松传输到工作节点（第 155 和 156 行）。
- (start-index, length) 对的通信也可以通过 MPI_Scatter 调用完成。第 156 行的 MPI_Isend 调用允许 Node 0 更早地进行实际输入处理。
- 输入处理通过调用前端函数 rijndaelEncryptFE() 在 GPU 上进行。
- 一旦节点拥有其分配的详细信息（对于非 0 节点，在第 196 行之后），它将分配必要的内存（第 158 和 199 行）并读取输入数据（第 160 和 207 行）。
- 输入数据缓冲区还用于保存密文结果，该结果存储在输出文件的适当位置（Node 0 为第 175 行，其他所有节点为第 221 和 222 行）。

项目目录中还提供了一个类似于清单 11.11 所示、面向 CPU 执行的文件（AES_MPI_nodatacopy/mainCPUWorker.cpp）。其唯一区别是第 70 行定义的 p 和 e 常量的值，以及使用普通 for 循环以 16 字节块遍历分配的输入部分。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_953_0.png)

图 11.18 动态和静态负载均衡下加密 512 MiB 数据的平均总执行时间及相应标准差。

实际代码（部分显示于清单 11.11）包含用于测量执行时间的语句。为简洁起见，未显示这些行。

程序可以通过使用应用程序文件来执行，以便 GPU 可由单个进程保留，避免不必要的资源争用。例如，如果我们要在主机上运行四个进程，其中一个使用 GPU，则应创建类似的应用程序文件：

```
# GPU node 0
--oversubscribe --host 127.0.0.1 --np 1 aesMPI In512 cipher 512

# 3 more CPU nodes
--oversubscribe --host 127.0.0.1 --np 3 aesMPICPUWorker In512 cipher 512
```

预期的命令行参数为输入文件名、输出文件名和每块线程数，后者仅对 GPU 节点至关重要。

然后可以通过调用来执行：

```
$ mpirun --app appfile
```

图 11.18 比较了本节概述的基于 DLT 的分区的并行 I/O 设计与第 6.15.2 节的动态负载均衡设计在相同硬件（即 AMD Ryzen 9 3900X CPU 和 RTX 2060 Super GPU）上运行的 100 次运行平均性能结果。报告的时间是总执行时间（包括 I/O），而不仅仅是编码时间。

图 11.18 显示的结果清楚地表明，动态负载均衡所命令的主控-工作节点协商过程导致了性能下降。涉及的节点越多，这种负载处理过程的负面影响就越明显，这从静态和动态设计之间日益扩大的差距中可见一斑。后者在执行时间上也表现出更高的变异性，这并非理想情况。

导致性能差异的另一个因素是静态分区所实现的并行 I/O，它允许节点更快地开始并持续处理其分配的负载。

理想情况下，软件工程师应评估执行平台的情况（例如，多用户环境中的机器负载和资源可用性（如内存）变化、网络流量等）以及应用程序要求，以制定最小化执行时间的最佳策略。

## 练习

- 1. 为静态负载均衡情况下确定 N 个节点/处理器的最优子集设计一个暴力/穷举算法。你的算法复杂度是多少？
- 2. 为静态负载均衡情况下确定 N 个节点/处理器的最优子集设计一个贪心算法。你是否总能得到与穷举算法提供的相同解？
- 3. 第 11.3.3.1 节中针对 N 端口通信设置的闭式解基于主控节点参与负载处理的假设。如果主控节点不参与此任务而仅便于 I/O 功能，推导将控制该解的方程。
- 4. 编写一个程序，按线性步数计算来自方程 (11.11) 和 (11.39) 的 part0。
- 5. 通过反转节点的计算能力来求解第 11.3.3.2 节末尾的示例：p0 = 4 · 6.6 · 10^-8，p1 = 3 · (6.6 · 10^-8)，p2 = 2 · (6.6 · 10^-8)，p3 = (6.6 · 10^-8)。
- 6. 与由主控节点分发负载相比，另一种方案是让所有节点访问网络文件系统并从中检索数据。这种安排对应于哪种通信配置？计算在这种情况下将产生的分区，使用与前一个问题相同的问题设置。
- 7. 在内核卷积示例中使用 DLT 进行的分区返回了应分配给每个节点的输入字节百分比。我们如何将此数字转换为像素？有人可能会认为我们应该改用图像行。我们如何将分析结果转换为行？
- 8. 使用可在 `http://sourceforge.net/projects/toibench/` 上获得的 `toibench` 实用程序来测量通过并发访问网络文件系统（例如 NFS 卷）所能获得的性能。计算服务器相对于所用线程数的总吞吐量。
- 9. 改善输入数据分发成本的一种方法是对其进行压缩。在这种情况下可以使用哪种压缩算法？我们如何调整成本模型以反映这一变化？
- 10. 使用 DLTlib 库计算“查询处理”应用程序的最优分区，其中通信成本与工作负载无关，分发期间包含查询，收集期间包含结果。你可以假设 b = d = 1，工作负载包含 L = 10^6 个项目，并行平台由 10 个计算节点组成，连接成单级树，p_i = (i + 1) · 0.01 sec/item ∀i ∈ [0, 9] 且 l = 0.001 sec/item。如果通信慢 10 倍会发生什么？
- 11. 为任意 a 和 c 推导方程 (11.47) 和 (11.48) 的等价形式，并将其实现为分区函数的一部分。
- 12. 第 11.3.3.1 节和第 11.3.3.2 节中展示的 DLT 示例未解决问题的一个重要方面：处理负载应使用哪个最优节点子集？实现你在练习 2 中提出的启发式算法来推导这样的集合。提示：不应属于此集合的节点会得到负载分配部分 part_i 为负值。

