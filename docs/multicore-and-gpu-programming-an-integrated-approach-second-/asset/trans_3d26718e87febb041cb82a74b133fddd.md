

![](img/3bb2d26f75394d1c5a3c31f11b290faf_554_0.png)

### FIGURE 6.31: Nvidia Visual Profiler 运行时的示例截图。

```
$ nsys profile -c cudaProfilerApi -o log ./fooProg sample.pgm
# Or for full program profiling
$ nsys profile -o log ./fooProg sample.pgm
```

结果是一个 .log.qdrep 文件，可按图 6.33 所示进行检查。使用 GUI 前端的好处是，它可以自动多次运行应用程序并收集统计信息。

## 6.14 CUDA 和 MPI

GPU 是加速计算的强大工具。因此，理所当然地，我们可以指望通过使用多个 GPU 来做更多、走得更远。Nvidia 的 NVLink 和 NVSwitch 技术允许最多 16 个 GPU 在完全连接的拓扑中互连。CUDA 允许直接在 NVLink 连接的 GPU 之间传输数据（参见关于统一内存的第 6.7.4.2 节），而协作组允许跨多个设备启动内核。

另一方面，如果有人希望在多 GPU 系统中单独使用 GPU，可以使用 cudaSetDevice() 函数来指定目标设备：

![](img/3bb2d26f75394d1c5a3c31f11b290faf_555_0.png)

### FIGURE 6.32: Nvidia Compute 截图：(1) 初始对话框。选择“快速启动”允许用户在 (2) 中输入要分析的应用程序信息。(2) 中的“命令行”文本框包含按下“启动”后将执行的命令。(3) 分析结果和分析。

```
cudaError_t cudaSetDevice (int device); // device is a number between 0 and the number_of_GPUs - 1
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_556_0.png)

### FIGURE 6.33: Nsight Systems 的示例截图，正在检查分析会话的输出。

在大多数应用中，一台 16-GPU 的强大机器可能足以满足最苛刻的应用。然而，这样的机器需要大量投资。大多数机构依赖于配备 GPU 的机器内网或云端配置的 GPU 集群。

掌握这些系统的能力需要使用 MPI（参见第 5 章）进行通信。MPI 的设计初衷本质上是在主机缓冲区之间传输数据，这使得位于 GPU 内存空间的数据传输成为一个问题。根据 MPI 是否 CUDA 感知，有两种可能的解决方案：

- (i) **MPI 不是 CUDA 感知的**：在进行所需的 MPI 调用之前，数据会显式地从设备传输到主机。在接收端，这些操作需要逆序重复。
- (ii) **MPI 是 CUDA 感知的**：MPI 可以直接访问设备缓冲区，因此可以在 MPI 调用中使用指向设备内存的指针。CUDA 感知的 MPI 实现示例是 OpenMPI。

为了说明两种方法之间的差异，清单 6.43 显示了一个 ping-pong 程序的修改版本，该程序通常用于评估 MPI 安装中的通信特性。

### 清单 6.43: MPI 乒乓程序的一个变体，其中源缓冲区和目标缓冲区位于 GPU 内存中，而 MPI 对此不知情。

```
// File : ping_pong.cu
...
char *d_data; // allocate host and device memory
unique_ptr<char[]> h_data;
cudaMalloc ((void **)&d_data, MAX_MESG);
h_data = make_unique<char[]>(MAX_MESG);

if (rank == 0)
{
    for (int mesg_size = 0; mesg_size <= MAX_MESG; mesg_size += 1000)
    {
        start_time = MPI_Wtime ();
        for (int i = 0; i < REP; i++)
        {
            // get data from device
            cudaMemcpy (h_data.get(), d_data, mesg_size, cudaMemcpyDeviceToHost);
            // send it to other host
            MPI_Send (h_data.get(), mesg_size, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
            // wait to collect response
            MPI_Recv (h_data.get(), MAX_MESG, MPI_CHAR, 1, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
            // filter-out end tag
            cudaMemcpy (d_data, h_data.get(), mesg_size, cudaMemcpyHostToDevice);
        }

        end_time = MPI_Wtime ();
        printf ("%i %f\n", mesg_size, (end_time - start_time) / 2 / REP); // REP
    }

    tag = END_TAG;
    MPI_Send (h_data.get(), 0, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
}
else
{
    while (1)
    {
        // get message
        MPI_Recv (h_data.get(), MAX_MESG, MPI_CHAR, 0, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
        // filter-out end tag
        if (status.MPI_TAG == END_TAG)
            break;

        // get size of message and sent it to the device
        MPI_Get_count (&status, MPI_CHAR, &mesg_size);
        cudaMemcpy (d_data, h_data.get(), mesg_size, cudaMemcpyHostToDevice);
        // get response from the device
        cudaMemcpy (h_data.get(), d_data, mesg_size, cudaMemcpyDeviceToHost);
        // and send it back
        MPI_Send (h_data.get(), mesg_size, MPI_CHAR, 0, tag, MPI_COMM_WORLD);
    }
}
```

上述程序可以使用 nvcc 编译器驱动程序通过单个命令编译，只需包含 MPI 动态库（-lmpi）并指定相应头文件的位置（例如，-I/usr/include/mpi）：

```
$ nvcc ping_pong.cu -lmpi -I/usr/include/mpi -o ping_pong
```

主机和设备缓冲区之间的显式移动在第 16、22、44 和 47 行很明显。该程序并没有做任何特别有用的事情，因为它仅用于报告交换所需的时间。

第二种解决方案要求主机使用 64 位操作系统，设备使用 64 位编译模式（影响内存指针），以便启用 UVA。UVA 使用 64 位寻址（实际上在 AMD64 架构上使用 49 位）来统一主机的地址空间与系统中任何 CUDA 设备的地址空间。然后可以使用内存指针的值来推断相应数据的确切位置（主机或设备以及在哪个设备上）。CUDA 感知的 MPI 实现随后可以执行从设备到 MPI 缓冲区的传输，在发送端和接收端各节省至少一次内存复制。

CUDA 感知的 MPI 的 ping-pong 实现如清单 6.44 所示（它可以通过与清单 6.43 中程序相同的 nvcc 命令行编译）。

### 清单 6.44: 针对设备数据的 MPI 乒乓程序变体，其中 MPI 是 CUDA 感知的且已启用 UVA。

```
// File : ping_pong_CUDAaware.cu
 ...
 char *d_data;
 cudaMalloc ((void **) &d_data, MAX_MESG);
 if (rank == 0)
 {
 for (int mesg_size = 0; mesg_size <= MAX_MESG; mesg_size += 1000)
 {
 start_time = MPI_Wtime ();
 for (int i = 0; i < REP; i++)
 {
 // send data to other host
 MPI_Send (d_data, mesg_size, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
 // wait to collect response
 MPI_Recv (d_data, MAX_MESG, MPI_CHAR, 1, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
 }
 end_time = MPI_Wtime ();
 printf ("%i %f\n", mesg_size, (end_time - start_time) / 2 / REP);
 }
 tag = END_TAG;
 MPI_Send (d_data, 0, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
 }
 else
 {
     while (1)
     {
     // get message
     MPI_Recv (d_data, MAX_MESG, MPI_CHAR, 0, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
     // filter-out end tag
     if (status.MPI_TAG == END_TAG)
     break;
     // get size of message and sent it to the device
     MPI_Get_count (&status, MPI_CHAR, &mesg_size);
     // send response back
     MPI_Send (d_data, mesg_size, MPI_CHAR, 0, tag, MPI_COMM_WORLD);
     }
 }
```

显然，鉴于更简单的程序逻辑和简化所需内存复制的好处，第二种是首选方法。清单 6.44 和 6.43 之间显著的区别在于没有主机缓冲区，并且将设备指针直接传递给 MPI_Send 和 MPI_Recv 函数（第 66、68、83 和 92 行）。

CUDA 感知的 MPI 实现在被请求操作数据缓冲区时的行为细节，在很大程度上取决于设备的计算能力。自 2010 年以来，Nvidia 推出了一组技术，统称为 GPUDirect，它们提供以下功能：

- 与网络和存储设备的更快通信：通过使用固定内存，CUDA 驱动程序和第三方设备驱动程序可以共享一个缓冲区，消除了制作数据额外副本的需要。

