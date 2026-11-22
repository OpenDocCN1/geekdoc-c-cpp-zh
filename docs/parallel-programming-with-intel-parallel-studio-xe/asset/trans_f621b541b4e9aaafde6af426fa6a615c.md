

- 2. 每个共享变量要么被设为 `private`，要么在无法做到这一点时，对其访问进行同步。

- 3. 显示结果。通过向 `for` 循环添加 `lastprivate` 子句，将线程部分中局部变量的值传播回程序的主体部分。

![](img/95510668a15e5b51abb9eb70491c7c24_506_0.png)

FIGURE 16-5: 使用 OpenMP 进行并行化的步骤

The following code snippet shows the OpenMP constructs used to parallelize the loop. Each variable marked as `lastprivate` has its final value copied back to the original shared variables.

```c
#pragma omp parallel for lastprivate(Int_1_Loc,Int_2_Loc,Int_3_Loc, \
Enum_Loc, Str_1_Loc, Str_2_Loc) private(Ch_Index,tmp_glob)
for (Run_Index = 1; Run_Index <= Number_Of_Runs; ++Run_Index)
{
    .
    .
    .
}
```

无法设为私有的共享变量的任何访问都被声明为临界区。这样任何时候只允许一个线程对变量进行操作：

```c
#pragma omp critical
Int_Glob = Run_Index;
```

添加这些临界区既困难又有时很乏味。在某个阶段，由于基准测试中的函数嵌套，意外引入了死锁。幸运的是，Inspector XE 检测到了这一点。

## 结果

新的并行程序运行非常缓慢，每个 Dhrystone 完成需要超过 300 微秒：

微秒（每次 Dhrystone 运行）：300.0
每秒 Dhrystone 数：3333.3

Amplifier XE 数据收集器生成的数据量太大，以至于发出以下警告：

> 警告：结果包含大量原始数据。最终处理可能需要很长时间才能完成。

将循环次数从 1,000,000 改为 1,000，可将生成的数据量减少到可管理的大小。

图 16-6 显示了不同线程数下达到的每秒 Dhrystone 数。线程数通过 OMP_NUM_THREADS 环境变量更改。

请注意，一旦使用多个线程，每秒 Dhrystone 数就会骤降至 10,000 以下。

![](img/95510668a15e5b51abb9eb70491c7c24_507_0.png)

FIGURE 16-6: OpenMP 版本的性能

锁和等待分析的摘要页面显示了问题所在。（首次进行分析时会打开摘要页面；也可以单击“摘要”按钮进入。）如图 16-7 所示，自旋时间过长。查看顶级等待对象列表，可以看到 OMP Critical 同步对象是导致性能不佳的原因。

![](img/95510668a15e5b51abb9eb70491c7c24_507_1.png)

FIGURE 16-7: 自旋时间是最大问题

时间轴的扩展视图显示，一次只有一个线程在运行，且它花费的等待时间多于运行时间（参见图 16-8）。水平条上的深色区域表示线程正在运行；浅色区域表示线程正在等待。

尽管有 24 个线程可用，但这部分代码一次只在一个线程上运行，所有其他线程都处于等待状态。

![](img/95510668a15e5b51abb9eb70491c7c24_508_0.png)

FIGURE 16-8: 扩展的时间轴视图

## 是否成功？

简而言之，不是！同步众多共享变量似乎不是一个好的解决方案。代码最终运行速度比串行版本慢得多。

从编辑角度来看，基准测试的几乎每个函数都必须修改。在更大的项目上复制这项工作将是一项痛苦的任务。

这种方法似乎帮助不大。下一次并行化尝试试图通过复制共享变量来消除同步的需求。

## 活动 16-2：使用带同步的 OpenMP

在此活动中，你将执行系统范围的分析，以查看程序在你的机器上运行得如何。你可以在 Linux 或 Windows 上运行此活动。

- 1. 导航到 16-2-OMP-C 文件夹：
      cd 16-2-OMP-C

- 2. 重复活动 16-1 的步骤 2 到 6。

## 尝试二：复制全局变量

第一次尝试并行化代码未成功，并行程序运行速度远慢于非线程版本。第二次尝试复制所有全局变量，因此无需使用临界区来保护对它们的访问。步骤如下（参见图 16-9）：

- 1. 主 for 循环使用 `#pragma omp for` 构造进行并行化。与之前的尝试一样，局部变量被声明为 `private` 或 `lastprivate`。
- 2. 全局变量在结构体数组中被复制。
- 3. 对全局变量的每个引用都被编辑。
- 4. 结果仅从一个线程显示。

![](img/95510668a15e5b51abb9eb70491c7c24_509_0.png)

FIGURE 16-9: 复制共享变量

The following code shows how the global variables are changed into a structure and placed in `dhry.h`. The highlighted part is an identical copy of the original global variables, copied from `dhry_1.c`.

```c
// Structure to duplicate globals (declared in dhry.h)
typedef struct _globals
{
    Rec_Pointer     Ptr_Glob, Next_Ptr_Glob;
    int             Int_Glob;
    Boolean         Bool_Glob;
    char            Ch_1_Glob, Ch_2_Glob;
    int             Arr_1_Glob [50];
    int             Arr_2_Glob [50] [50];
} GLOB_STRUCT;
```

新指针 `Ptr_Glob_Arr` 用于指向 `struct _globals` 的数组。使用 OpenMP API 调用 `omp_get_max_threads()` 和 `omp_set_num_threads()` 动态分配内存，以确保分配适当的空间：

```c
// Allocating enough space for each thread
num_threads = omp_get_max_threads();
omp_set_num_threads(num_threads);
Ptr_Glob_Arr = malloc(sizeof(GLOB_STRUCT) * num_threads);
```

## 初始化和访问全局变量

每个 OpenMP 线程中都必须初始化全局变量的每个副本（参见以下高亮代码）。在源代码中引用全局变量的每个位置，都会添加一个新的间接层级，以便每个线程可以访问其自身的变量副本。使用 `omp_get_thread_num()` 函数获取当前线程的索引。

```c
#pragma omp parallel (id)
{
    // set pointer to current globals
    id = omp_get_thread_num();

    Ptr_Glob_Arr[id].Next_Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));
    Ptr_Glob_Arr[id].Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));

#pragma omp barrier

#pragma omp for private(Run_Index) firstprivate(Str_1_Loc,Number_Of_Runs)
    lastprivate(Int_1_Loc,Int_2_Loc,Int_3_Loc,Ch_Index,Enum_Loc,Str_1_Loc,Str_2_Loc)
    for (Run_Index = 1; Run_Index <= Number_Of_Runs; ++Run_Index)
    {
        // other code here
    }

    .  
    .  
    .  
} // end parallel region
```

## 结果

新构建的应用程序运行效果远好于第一次尝试的应用程序，并且具有良好的可扩展性。这种方法的最大缺点是修改文件所需的时间。图 16-10 显示了在支持 24 个核心的工作站上运行测试的结果。

![](img/95510668a15e5b51abb9eb70491c7c24_510_0.png)

FIGURE 16-10: 复制变量版本的性能

图 16-11 显示了 Amplifier XE 的摘要页面。同时运行的线程数量是理想的，大部分时间有 20 到 24 个线程同时运行，平均并发量略低于 18。

![](img/95510668a15e5b51abb9eb70491c7c24_511_0.png)

FIGURE 16-11: 复制变量版本的并发性

## 是否成功？

有点成功，也有点不成功！复制共享变量效果很好，与尝试 1 相比有巨大改进。然而，从编辑角度来看，不仅基准测试的几乎每个函数都必须修改，几乎每一行也都必须修改。（略有夸张，但感觉就是这样。）编辑任务感觉比尝试 1 要繁重得多。

这种方法似乎比第一次尝试更有帮助，但编辑工作量相当大。在下一次并行化尝试中，基准测试将转换为 C++，然后封装为 C++ 类。

## 活动 16-3：使用复制变量的 OpenMP

在此活动中，你将执行系统范围的分析，以查看程序在你的机器上运行得如何。你可以在 Linux 或 Windows 上运行此活动。

- 1. 导航到 16-3-OMP-DUP 文件夹：cd 16-3-OMP-DUP

- 2. 重复活动 16-1 的步骤 2 到 6。

## 并行化 C++ 版本

原始基准测试使用 C 文件编写；将文件重命名为带有 C++ 扩展名将使尝试其他线程模型更加容易，并能利用一些 C++ 特定功能，例如类和自动变量。

修改旧代码时，如果只需将文件扩展名更改为 .cpp 就好了。对于一些旧代码，这是可能的；不幸的是，Dhrystone 基准测试并非如此简单。该基准测试使用旧式 K&R 编程，带有其过时的调用约定，

