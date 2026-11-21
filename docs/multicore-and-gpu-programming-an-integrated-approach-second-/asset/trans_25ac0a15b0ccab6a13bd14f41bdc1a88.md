

```cpp
u32 rk[RKLENGTH];
rijndaelSetupEncrypt (rk, key, keybytes);

if (rank == 0)
{
    if ((f = fopen (argv[1], "r")) == NULL)
    {
        fprintf (stderr, "Can't open %s\n", argv[1]);
        exit (EXIT_FAILURE);
    }
}

int workItemSize = atoi (argv[3]);

fseek (f, 0, SEEK_END);
lSize = ftell (f);
rewind (f);

iobuf = new unsigned char[lSize];
assert (iobuf != NULL);
fread (iobuf, 1, lSize, f);
fclose (f);

// master main loop
int pos = 0;
while (pos < lSize)
{
    int retPos;
    MPI_Recv (&retPos, 1, MPI_INT, MPI_ANY_SOURCE, TAG_RES, MPI_COMM_WORLD, &stat);
    if (retPos > 0) // if not the first dummy worker
        MPI_Recv (iobuf + retPos, workItemSize, &MPI_UNSIGNED_CHAR, stat.MPI_SOURCE, TAG_DATA, MPI_COMM_WORLD, &stat);

    // assign next work item
    int actualSize = (workItemSize < lSize - pos) ? workItemSize : (lSize - pos);
    MPI_Send (&pos, 1, MPI_INT, stat.MPI_SOURCE, TAG_WORK, MPI_COMM_WORLD);
    MPI_Send (iobuf + pos, actualSize, MPI_UNSIGNED_CHAR, stat.MPI_SOURCE, TAG_DATA, MPI_COMM_WORLD);
    pos += actualSize;
}

// wait for last results
pos = -1;
for (int i = 1; i < comm_size; i++)
{
    int retPos;
    MPI_Recv (&retPos, 1, MPI_INT, MPI_ANY_SOURCE, TAG_RES, MPI_COMM_WORLD, &stat);
    if (retPos >= 0) // if not the first dummy worker
        MPI_Recv (iobuf + retPos, workItemSize, MPI_UNSIGNED_CHAR, stat.MPI_SOURCE, TAG_DATA, MPI_COMM_WORLD, &stat);
    // indicate end of operations
    MPI_Send (&pos, 1, MPI_INT, stat.MPI_SOURCE, TAG_WORK, MPI_COMM_WORLD);
}
FILE *fout;
if ((fout = fopen (argv[2], "w")) == NULL)
{
    fprintf (stderr, "Can't open %s\n", argv[2]);
    exit (EXIT_FAILURE);
}
fwrite (iobuf, 1, lSize, fout);
fclose (fout);
} else // GPU worker
{
    int workItemSize = atoi (argv[3]);
    int thrPerBlock = atoi (argv[4]);
    int pos = -1;
    iobuf = new unsigned char[workItemSize];
    MPI_Send (&pos, 1, MPI_INT, 0, TAG_RES, MPI_COMM_WORLD);
    MPI_Recv (&pos, 1, MPI_INT, 0, TAG_WORK, MPI_COMM_WORLD, &stat);
    while (pos >= 0)
    {
        MPI_Recv (iobuf, workItemSize, MPI_UNSIGNED_CHAR, 0, TAG_DATA, MPI_COMM_WORLD, &stat);
        int actualSize;
        MPI_Get_count(&stat, MPI_UNSIGNED_CHAR, &actualSize);
        rijndaelEncryptFF (rk, keybits, iobuf, iobuf, actualSize, thrPerBlock);
        MPI_Send (&pos, 1, MPI_INT, 0, TAG_RES, MPI_COMM_WORLD);
        MPI_Send (iobuf, actualSize, MPI_UNSIGNED_CHAR, 0, TAG_DATA, MPI_COMM_WORLD);
        // get next work item start
        MPI_Recv (&pos, 1, MPI_INT, 0, TAG_WORK, MPI_COMM_WORLD, &stat);
    }
    rijndaelShutdown ();
}
MPI_Finalize ();
delete [] iobuf;
return 0;
}
```

该程序接收作为命令行参数的输入和输出数据文件名、工作项大小（即传送给工作节点的部分的大小），以及内核执行配置中要使用的每块线程数。使用三个 GPU 工作节点的示例运行如下：

```
$ mpirun -np 4 ./aesMPI in_data out_data 1000000 256
```

同样，目标是轻松尝试替代配置，而无需重新编译代码。

为了同时适配 GPU 和 CPU 工作节点，且无需复杂的初始化过程和大规模代码修改，我们采取的办法是创建清单 6.57 中仅面向 CPU 工作节点的程序版本，并使用 MPMD 启动配置。唯一需要进行的修改位于第 97–119 行的 else 块中。生成的代码如清单 6.58 所示，其构造旨在使用 AES 参考实现函数 `rijndael-Encrypt()`（已重命名为 `rijndaelCPUEncrypt()`）。

清单 6.58：main() 函数中面向 CPU 工作节点的 AES 加密部分。其余代码与清单 6.57 中所示的相同。

```cpp
// File : AES_MPI/mainCPUWorker.cpp
.
.
else // CPU worker
{
    int workItemSize = atoi (argv[3]);
    int thrPerBlock = atoi (argv[4]);
    int pos = 0;
    workItemSize = (workItemSize / 16 + 1) * 16; // making sure enough space for zero-padding is available
    iobuf = new unsigned char[workItemSize];
    int rounds = MROUNDS (keybits);
    // report for duty!
    MPI_Send (&pos, 1, MPI_INT, 0, TAG_RES, MPI_COMM_WORLD);
    // get 1st assigned block location
    MPI_Recv (&pos, 1, MPI_INT, 0, TAG_WORK, MPI_COMM_WORLD, &stat);
    while (pos >= 0)
    {
        MPI_Recv (iobuf, workItemSize, MPI_UNSIGNED_CHAR, 0, TAG_DATA, MPI_COMM_WORLD, &stat);
        int actualSize;
        MPI_Get_count (&stat, MPI_UNSIGNED_CHAR, &actualSize);

// Padding is added at the end of the array, to produce an integer
// number of 16-byte blocks
int paddedSize = ceil (actualSize / 16.0) * 16;
for (int k = actualSize; k < paddedSize; k++)
  iobuf[k] = ' ';
// Assigned data block is processed in 16-byte blocks at a time
int dataPos;
for (dataPos = 0; dataPos < actualSize; dataPos += 16)
{
  // encrypt 16-byte block
  rijndaelEncrypt (rk, nrounds, iobuf + dataPos, iobuf + dataPos);
}
// Return results, and their location in the overall ciphertext
MPI_Send (&pos, 1, MPI_INT, 0, TAG_RES, MPI_COMM_WORLD);
MPI_Send (iobuf, actualSize, MPI_UNSIGNED_CHAR, 0, TAG_DATA, MPI_COMM_WORLD);
// Get next work item start
MPI_Recv (&pos, 1, MPI_INT, 0, TAG_WORK, MPI_COMM_WORLD, &stat);
}
}
MPI_Finalize ();
delete [] iobuf;
return 0;
}
```

总结，我们三种 AES 加密实现所使用的文件及其依赖关系如图 6.38 所示。

如上所述，清单 6.57 和 6.58 用于生成两个可执行文件，分别面向 GPU 工作节点和 CPU 工作节点。两者共同使用，以便能够在混合能力节点网络上部署该程序。图 6.41 显示了一个混合机器集群示例，我们将用其来说明如何进行 MPMD 程序部署。只需一个应用程序文件（applfile），详细说明每个可执行文件的目标以及每台机器上生成的进程数量，如下所示：

清单 6.59：用于在图 6.41 的内网两台台式机上生成 13 个 MPI 进程（即 1 个主节点、2 个 GPU 工作节点和 10 个 CPU 工作节点）的应用程序文件。

```
--host achilles --np 2 aesMPI ins12.dat ciphertext.dat 16777216 512
--oversubscribe --host achilles --np 3 aesMPICPUWorker ins12.dat ciphertext.dat 16777216 512
--host perseas -np 1 aesMPI in512.dat ciphertext.dat 16777216 512
--oversubscribe --host perseas -np 7 aesMPICPUWorker in512.dat ciphertext.dat 16777216 512
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_595_0.png)

## 图 6.41 用于说明利用配备 GPU 的多核节点的 MPI 程序的 MPMD 部署的内网示例。

“oversubscribe”开关可防止 MPI 运行时对尝试使用已被占用的节点发出警告。上述行需要存储在应用程序文件（例如“encryptionMPMD.conf”）中，并按以下方式使用：26

```
$ mpirun --app encryptionMPMD.conf
```

MPI 按应用程序文件中列出的顺序对生成的进程进行编号。因此，清单 6.59 中的应用程序文件处理表 6.9 所示的进程。四核 achilles 机器被安排运行五个 MPI 进程，因为主进程在 CPU 时间方面大部分处于空闲状态，专用于与工作节点交换消息。

## 6.15.2.4 性能比较

与之前的案例研究相比，AES 加密的额外特征是非常强调 I/O。在本节中，我们不仅探讨 GPU 代码优化的问题，还探讨整体效率问题，尤其是与 CPU 实现相比。为了对此问题给出定量答案，前几节中介绍的代码结构使得文件 I/O 与加密过程完全解耦。测量 CPU 执行时间也采用相同的方法。

测试平台使用的是 AMD Ryzen 3900X 处理器，配备 32 GiB DDR4 内存和一块带有 8 GiB DDR6 内存的 RTX 2060 Super GPU 卡。PCIe 3.0 接口提供了 GPU 与其主机之间的互连。如图 6.39 所示，`rijndaelGPUEncrypt()` 和 `rijndaelGPUDecrypt()` 内核分别使用 27 个和 26 个寄存器。计算能力为 7.5 的设备的 CUDA 占用率计算器揭示了每块线程数的最佳设置（见图 6.42）为 64、128、256、512 或 1024，因此我们的测试涵盖了所有这些选项。

每个网格处理的数据块大小设置为 1 MiB、16 MiB 或 32 MiB，以支持流式处理。使用两个随机生成的数据文件来计时执行，一个是 128 MiB，另一个是 512 MiB。这些文件是通过利用 `dev/urandom` Linux 设备的 `dd` 命令生成的：

```
$ dd if=/dev/urandom of=n128.dat bs=1M count=128
```

通过解密数据并将其与原始输入进行核对，测试了 GPU 代码的正确性。

## 表 6.9 响应清单 6.59 中应用程序文件生成的 MPI 进程。

| 应用程序文件行 | 生成的 MPI 进程 |
| :--- | :--- |
| --host achilles -np 2 aesMPI ... | 0 : 主节点<br>1 : GPU 工作节点 |
| --host achilles -np 3 aesMPICPUWorker ... | 2-4 : CPU 工作节点 |
| --host perseas -np 1 aesMPI ... | 5 : GPU 工作节点 |
| --host perseas -np 7 aesMPICPUWorker ... | 6-11 : CPU 工作节点 |

![](img/3bb2d26f75394d1c5a3c31f11b290faf_596_0.png)

## 图 6.42 `rijndaelGPUEncrypt()` 内核的占用率计算。

