

![](img/3a2b81c338fc85031426a5c50f88eb20_143_0.png)

图 6.4 用于消息传递程序的集体操作。

```c
int my_rank, num_ranks;
long n;
long i;
double *data;
long global_sum = 0, my_sum = 0;
long *local_sums;
comm my_communicator;

init(&my_rank, &num_ranks, my_communicator);

get_data_from_file(data, n, my_rank);

for (i = 0; i < n; ++i)
    my_sum += data[i];

if (my_rank == 0)
    local_sums = (long *) malloc(sizeof(int)*num_ranks);

Gather(&my_sum, local_sums, 0, my_communicator);

if (my_rank == 0)
{
    for (i = 0; i < num_ranks; i++)
        global_sum += local_sums[i];

    printf("The sum of the numbers is %d.\n", global_sum);

    free(local_sums);
}

finalize();
```

该示例假设函数 get_data_from_file 为数据分配空间，并用从与其等级对应的文件（例如 data7.txt）中读取的值填充数据。Gather 集体操作将所有局部和放入进程 0 上分配的空间中，然后合并局部和。Reduce 集体操作可以消除最后一步的需要，如下面的代码所示：

```c
int my_rank, num_ranks;
long n;
long i;
double *data;
long global_sum = 0, my_sum = 0;
comm my_communicator;

init(&my_rank, &num_ranks, my_communicator);

get_data_from_file(data, n, my_rank);

for (i = 0; i < n; i++)
    my_sum += data[i];

Reduce(&my_sum, &global_sum, SUM, 0, my_communicator);

if (my_rank == 0)
    printf("The sum of the numbers is %d\n", global_sum);

finalize();
```

Reduce 集体操作完成后，全局和位于进程 0 的 global_sum 变量中。

请注意，某些集体操作由更简单的集体操作组成。例如，All-Gather 从所有进程获取数据（类似于 Gather 操作），然后将收集的数据发送到所有处理器（类似于 Broadcast）。学生可以考虑如何使用集体操作来解决排序或从一组值创建直方图等问题。

### 建议的课堂活动

通过让学生充当进程代理的课堂练习，可以更容易理解集体操作。例如，讲师可以在便利贴上写数字并分发给讲座厅前排的学生。这演示了 Broadcast。然后，学生可以通过让一名学生从其他学生那里收集值（并可能求和）来轻松演示 all-gather 或 all-reduce 操作。

在讨论 Broadcast/multicast 和 Scatter/Gather 时，可以在 DS/A 中讨论集体通信。

## 6.2.3 用简单示例说明 BSP 模型

### 词汇表：

批量同步处理 (BSP)——一种并行计算模型，在每个步骤中，所有进程独立计算，然后通信，然后同步。

许多并行应用遵循 BSP 模型：它们在“超步”期间计算和交换数据，然后通过屏障同步。图 6.5 说明了 BSP 超步。可以通过以下示例向学生说明同步的必要性。想象模拟许多分子的相互作用，这种模拟以时间步进行。在每个时间步结束时，每个分子上的力决定其方向和速度。每个分子的方向和速度会影响作用在所有其他分子上的力。为了在模拟中进入下一个时间步，所有关于每个分子速度和方向的数据需要在进程之间交换，只有之后它们才拥有进行下一个时间步力计算所需的数据。

![](img/3a2b81c338fc85031426a5c50f88eb20_146_0.png)

图 6.5
一个 BSP 超步。

下面的示例代码表示一个极度简化的 BSP 程序。它根据相邻温度计算网格中给定点的温度。网格点在进程之间划分，如图 6.6 所示。代码计算进程分配的数组部分中所有点的值，然后与其他进程交换其数组边界处的温度信息。在每次迭代结束时，进程通过屏障调用同步，以确保所有进程都已成功交换边界温度数据，然后再进入下一步。值得注意的是，此示例极度简化，不应忽略 *compute_temp()* 和 *exchange_boundary_temps()* 函数中的复杂性。

![](img/3a2b81c338fc85031426a5c50f88eb20_146_1.png)

图 6.6
BSP 温度程序中网格点在进程间的示例划分。

```c
int my_rank;
int num_ranks;
comm my_communicator;
int temperature[][];
int num_temps_x, num_temps_y;
int time_steps;
int requested_time_steps;

init(&my_rank, &num_ranks, my_communicator);
int temps_per_rank = num_temps_x / num_ranks;
for (time_steps = 0; time_steps < requested_time_steps;
     time_steps++) {
/* compute temperatures
   points */
    for (x = temps_per_rank * my_rank; x < temps_per_rank * my_rank + temps_per_rank; x++) {
        for (y = 0; y < num_temps_y; y++) {
            compute_temp(temperature[x, y]);
        }
    }
    /* exchange the results that might be needed by other
       processes */
    exchange_boundary_temps(&temperature, my_communicator);
    /* synchronize all of the processes before continuing to the
       next iteration */
    barrier(&my_rank, my_communicator);
}

printf("done temperature simulation");
finalize();
```

根据课程，本主题应在 DS/A 中讲解。

## 6.2.4 非阻塞通信

本节迄今仅介绍了阻塞/同步通信。阻塞意味着当发出接收调用时，API 不会在请求完成前返回。因此，当消息传递库将结果返回给应用程序时，目标已接收消息或消息已到达，具体取决于调用是发送还是接收调用。另一种通信类型使用非阻塞或异步通信。此类调用通常在 MPI 中表示为 Isend 和 Irecv，而不是通常的 send 和 recv 调用。异步通信要求存在实现独立网络进度的某种方法。

独立通信进度可以以多种方式实现。首先，通信可以完全卸载到硬件。在这种情况下，程序可以通过 API 调用启动通信，这些调用会立即返回。然后，程序可以使用其他进度检查 API 调用询问未完成通信操作的完成情况。这一基本概念也可用于通信进度的软件解决方案。在软件情况下，进度由单独的执行线程处理。每个主进程可以有一个进度线程，或者进度线程可以由多个主进程共享。

异步通信对性能很重要，因为可以避免进程在等待通信完成时空闲，在等待期间不做任何有用工作。通过在实际通信完成前立即从通信调用返回，CPU 可以在通信进行期间继续做有用工作。在编程可以使用非阻塞通信的应用程序时，这需要额外小心。应用程序在某个时刻需要检查未完成的通信操作是否已完成，如果操作未完成，它可能仍需等待通信完成后才能继续。例如，考虑下面代码中所示的情况。在此代码中，目标是计算数组中所有元素的和，然后向另一个局部数组添加随机噪声。为了并行化此操作，多个不同的进程在数组的各自部分上工作。求和完成后，结果被发送到根（等级 0）进程进行最终求和。在此最终求和期间，其他非根节点在通信期间会空闲。但是，使用异步通信，它们可以在另一个数组上做有用工作。在第二个数组的工作完成后，进程需要使用第一个数组求和的结果。因此，它们需要等待异步接收结果完成。如果计算超过了通信完成所需的时间，等待函数将立即返回。还可以使用测试函数，它们类似于等待，但会立即返回。这可以用于仅在通信未完成时进行计算。

```c
int my_rank, num_ranks;
comm my_communicator;
long n;
long i;
double *data;
double *data2;
long global_sum = 0, local_sum = 0;

init(&my_rank, &num_ranks, my_communicator);

get_data_from_file(data, n, my_rank);

for (i = 0; i < n; i++)
    local_sum += data[i];
```

