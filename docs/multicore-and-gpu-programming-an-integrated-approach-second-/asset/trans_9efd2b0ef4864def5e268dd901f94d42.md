

defined (line 34) and used in the reduction instead of the regular tile created previously.

- **步骤 3：** 第一个块读取 `perBlock` 数据并生成平铺范围的结果（第 49-51 行）。平铺范围的归约结果在第 51 行生成，并由平铺领导者保存在 `cache` 数组中。

- **步骤 4：** 与步骤 3 是步骤 1 的镜像类似，本步骤是步骤 2 的镜像。第一个块中的第一个平铺读取 `cache` 数组数据并归约最终的网格范围结果。同样，第 61 行 if 条件的第二部分存在是为了确保线程读取和处理实际数据。只有当块拥有 1024 个线程时，在第 65 行使用 `tile` 组而不是 `activeWarps` 合并组才合理。

在不同步骤之间，块行（第 28、52 和 57 行）和网格同步（第 42 行）确保操作按正确顺序完成，然后下一操作才能开始。

步骤 2 之后保存中间块结果的共享内存数组必须由主机显式分配（第 92 行）并作为内核参数传递（第 94 行）。

由于使用了网格同步，内核启动必须使用第 95 行的 `cudaLaunchCooperativeKernel` 函数执行。

执行配置计算未在清单 6.41 中显示。然而，重要的是，必须计算/设置网格大小，使得所有块可以同时驻留。否则，不可能存在网格级屏障，内核将无法完成其执行。

## 6.11 动态并行性

动态并行性是一种与计算能力 3.5 设备一起引入的机制，它使从设备启动内核成为可能。这意味着在第 2.3.2 节中讨论的分治分解模式可以方便地在 CUDA 中以最小努力实现。内核可以使用与主机相同的语法，即三角括号 <<< >>>，异步启动其他内核。

由 CUDA 线程启动的网格被视为 _子网格_。启动器的网格称为 _父网格_。子网格异步执行，仿佛是由主机启动的。然而，典型的嵌套规则适用，即，父网格在其线程启动的所有子网格也完成之前不被视为完成（即使其线程已退出内核）。

设备启动的内核只能从与启动器线程属于同一块的线程中监控。正是这个特定的块在子网格完成之前不被视为完成。即使没有显式使用 `cudaDeviceSynchronize` 调用，同步也会在父块结束时自动调用。从线程调用 cudaDeviceSynchronize 函数会导致线程阻塞，直到同一块提交的所有先前子网格完成。

流和事件可以通过主机可用的 API 子集（例如，不支持事件计时）用于同步和控制不同启动之间的依赖关系。然而，启动不能针对多 GPU 系统中的另一个 GPU 设备。这仍然是主机专属领域。

就内存管理而言，子网格启动可以传递全局数据的引用，但不能传递共享内存，因为共享内存是特定 SM 私有的。局部内存也是如此，因为它是线程私有的。

作为动态并行性的示例，清单 6.42 包含快速排序算法的 CUDA 实现。

### 清单 6.42：利用动态并行性的快速排序 CUDA 实现。

```cpp
// File : quicksort_dynamic.cu
. . .
const int MAXRECURSIONDEPTH=16;
. . .
//************** void numberGen (int N, int max, int *store) ************
void numberGen (int N, int max, int *store)
{
int i ;
srand (time (0));
for (i = 0; i < N; i++)
store[i] = rand () % max;
}
. . .
//************** __device__ void swap (int *data , int x, int y) ********
__device__ void swap (int *data , int x, int y)
{
int temp = data[x];
data[x] = data[y];
data[y] = temp;
}
. . .
//************************************************************
__device__ int partition (int *data, int N)
{
int i = 0, j = N;
int pivot = data[0];
. . .
do
{
do
{
i++;
}
while (pivot > data[i] && i < N);
. . .
do
{
j--;

while (pivot < data[j] && j > 0)
    swap (data, i, j);

while (i < j)
    // undo last swap
    swap (data, i, j);

// fix the pivot element position
swap (data, 0, j);

return j;
}
/**************************************************************
__device__ void insertionSort (int *data, int N)
{
    int loc=1;

    while(loc < N)
    {
        int temp = data[loc];
        int i=loc-1;
        while(i>=0 && data[i] > temp)
        {
            data[i+1]=data[i];
            i--;
        }
        data[i+1] = temp;
        loc++;
    }
}
/**************************************************************
__global__ void QSort (int *data, int N, int depth)
{
    if (depth >= MAXRECURSIONDEPTH)
    {
        insertionSort(data, N);
        return ;
    }

    if (N <= 1)
    return;

    // break the data into a left and right part
    int pivotPos = partition (data, N);

    cudaStream_t s0, s1;
    // sort the left part if it exists
    if (pivotPos > 0)
    {
        cudaStreamCreateWithFlags (&s0, cudaStreamNonBlocking);
        QSort <<< 1, 1, 0, s0 >>> (data, pivotPos, depth+1);
        cudaStreamDestroy (s0);
    }
    // sort the right part if it exists
    if (pivotPos < N - 1)
    {
        cudaStreamCreateWithFlags (&s1, cudaStreamNonBlocking);
        QSort <<< 1, 1, 0, s1 >>> (&data[pivotPos + 1], N - pivotPos - 1, depth+1);
        cudaStreamDestroy (s1);
    }
}
// main (int argc, char *argv[])
{
    if (argc == 1)
    {
        fprintf (stderr, "%s N\n", argv[0]);
        exit (0);
    }
    int N = atoi (argv[1]);
    int *data;
    cudaMallocManaged ((void **)&data, N * sizeof (int));
    numberGen (N, 1000, data);
    QSort <<< 1, 1 >>> (data, N, 0);
    cudaDeviceSynchronize ();
    // clean up allocated memory
    cudaFree (data);
    return 0;
}
```

清单 6.42 中的大部分代码是众所周知的顺序快速排序和插入排序算法的直接实现。出于此原因，我们不会对 partition 和 insertionSort 函数的内部工作进行评论。关键点如下：

- main 函数从标准输入读取要排序的整数数据数组的大小 N。它继续为此任务分配一块统一内存（第 113 行）并将数据初始化为随机值（第 115 行）。
- 主机使用一个块的网格启动 QSort 内核，该块由一个线程组成。并发性是在使用 partition_device 函数对数据进行分区后，在第 90 和 98 行异步启动两个这样的网格的结果。partition 函数（第 23–50 行）返回用于将数据分为两部分的元素（枢轴元素）在排序数组中的位置，使 QSort 能够决定各部分是否包含任何数据（第 87 和 95 行的条件检查）。
- 子网格使用两个独立的流启动。将它们启动到默认流中将强制它们顺序执行。
- 第 91 和 99 行的 cudaStreamDestroy 调用是非阻塞的。相关流将在其中存放的工作项完成后销毁。尽管如此，父网格在子网格完成之前不能终止。
- 通过监控生成的子网格的深度（第 73 行）来限制递归。每当启动子网格时，深度参数就会递增。如果它与 MAXRECURSIONDEPTH 常量指定的阈值匹配，我们将切换到插入排序算法（第 53–68 行）。

应当指出，清单 6.42 只是动态并行性的演示，并非旨在作为快速排序实现。毕竟，快速排序的设计本质上不适合 GPU 执行。即使我们不启动由一个线程组成的一块网格，不可避免的线程分歧也会阻碍任何性能提升。

最后，为了编译清单 6.42 的程序，需要以下命令，因为代码必须是可重定位的：

```
$ nvcc quicksort_dynamic.cu -rdc=true -o quicksort_dynamic
```

## 6.12 调试 CUDA 程序

CUDA 应用程序可以使用以下工具进行调试：

- 用于 Linux 下 GUI 操作的 Eclipse 集成调试器。在 Windows 下，Visual Studio 提供类似功能。
- CUDA-GDB (cuda-gdb) 是基于 GNU 调试器 (gdb) 的命令行调试器，适用于 Linux 平台。放下笨拙的界面不谈，CUDA-GDB 提供了现代调试器的所有便利，例如单步执行、内核代码中的断点、单个线程检查等。此外，由于它与 GNU 调试器共享相同的命令，它可以与 DDD 等前端一起使用，无需有人记忆其命令。例如，以下命令指示 DDD 使用 cuda-gdb 进行调试会话：

```
$ ddd --debugger cuda-gdb myCudaProgram
```

实际上，在 Linux 下 Eclipse 只是 CUDA-GDB 的前端。

最初，调试 CUDA 程序存在一个主要缺点，源于使用显示设备进行计算的特殊性：需要两个 GPU，一个用于运行正在开发的应用程序，另一个用于常规显示。前者 GPU 可以托管在同一台机器或远程机器上。

