
MPI 错误默认是致命的。只有在将默认行为更改为 MPI_ERRORS_RETURN（如第 5.10 节所述）时，MEC 宏才有用。

高性能计算（HPC，也涵盖 MPI）中有许多可用的性能分析和跟踪工具。性能分析是指获取程序不同部分消耗的时间，而跟踪是指获取执行期间事件发生的时间。性能分析可以帮助我们确定大部分时间花在哪里，而跟踪则允许我们精确定位负载不平衡或通信延迟发生的位置。

性能分析和跟踪为软件系统的性能提供了互补的视角，尽管执行它们使用的技术非常相似，但它们的要求却截然不同。一般来说，跟踪在时间和系统资源消耗方面是一种昂贵得多的技术。

以下是当今一些最著名的开源性能分析和跟踪工具列表：

- Scalasca 是几家德国学术机构的联合项目，由达姆施塔特工业大学托管（https://www.scalasca.org/）。Scalasca 使用 Score-P 系统对代码进行插桩。Score-P 还允许手动代码插桩，即程序员可以标记感兴趣的区域，使分析报告更直观。Scalasca 提供了一个 GUI 前端来查看分析报告。Scalasca 的主要特点是它能自动检测通信模式中的低效问题。Scalasca 通过 Score-P 还提供对 MPI、CUDA、OpenMP、OpenCL 和 OpenACC 程序的分析。

- 调优与分析实用工具（TAU），由俄勒冈大学开发（http://tau.uoregon.edu/），是一种高度可移植的性能分析和跟踪工具包，可在大多数 HPC 平台上运行。它是一套成熟的工具（开发始于 1997 年），可以分析 C/C++、Fortran、Python 和 Java 编写的程序。TAU 使用程序数据库工具包（PDT）对使用 MPI、CUDA、OpenMP 和 OpenCL 的程序进行插桩（即用计时代码进行标注），为代码分析提供全面的解决方案。TAU 还可以通过库预加载在不重新编译代码的情况下进行插桩。但这样只能跟踪对所选库的调用。

TAU 和 Scalasca 均在 BSD 风格许可证下提供。在以下各节中，我们将对这两个工具包进行简要介绍，因为它们互相补充得很好。TAU 一方面可以提供详细的执行跟踪，而 Scalasca 则专注于通信模式分析，部分自动化问题区域的检测。两者都是非常复杂的工具，可以自定义/配置以以不同方式运行。

### 5.2.1.1 Scalasca 简要介绍

Scalasca 的安装过程冗长但直接，因为该软件由几个模块组成，需要按顺序分别安装。本节不考虑安装细节。

Scalasca 分三个阶段运行：

- 1. “Skin”阶段：为测量准备代码。这是通过使用 scorep 命令或 scalasca -instrument 完成的。
- 2. “Scan”阶段：在 Scalasca 控制下运行应用程序并收集测量数据，使用 scan 或 scalasca -analyze 命令。
- 3. “Square”阶段：交互式探索测量分析报告，使用 square 或 scalasca -examine 命令。

在“skin”阶段，代码在 Score-P 的控制下编译，以便在感兴趣的位置（例如，围绕 MPI 调用）插入测量代码。这意味着像这样的编译命令：

```
$ mpic++ -O2 foo.cpp -o foo
```

需要更改为以下任意一项：

```
$ scalasca -instrument mpic++ -O2 foo.cpp -o foo
# OR
$ scorep mpic++ -O2 foo.cpp -o foo
# OR
$ scorep-mpicxx -O2 foo.cpp -o foo
```

可执行文件大小的变化反映了添加的插桩代码。

如果使用 QMake 项目构建程序，所需的唯一更改是标识编译器和链接器的符号名称：

```
QMAKE_CXX = scorep mpic++
QMAKE_CC = scorep mpicc
QMAKE_LINK = scorep mpic++
```

在第 2 阶段，执行也需要在 Scalasca 的控制下进行。对于顺序或 OpenMP 程序，这意味着：

```
$ scalasca -analyze ./foo foo_parms
# OR
$ scan ./foo foo_parms
```

对于 MPI 程序，还需要涉及 mpirun 启动器：

```
$ scan mpirun -np 4 ./foo foo_parms
```

执行会创建一个所谓的实验存档文件夹（在工作目录内）用于保存测量文件。文件夹名称在一定程度上反映实验设置（例如，包括可执行文件的名称和 MPI 节点的数量），并且不能被另一个实验覆盖。将实验结果保存在单独的存储库中允许对运行进行比较。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_353_0.png)

图 5.23
CubeGUI 结果浏览器的截图。显示的跟踪对应于第 5.25.1 节中解释的 Mandelbrot 分形生成程序的一次运行。

默认情况下，Scalasca 仅执行性能分析。如果需要跟踪，程序启动时必须使用 `-t` 开关，例如：

```
$ scan -t mpirun -np 4 ./foo_foo_params
```

最后，可以通过调用来分析和检查收集到的结果：

```
$ scalasca -examine scorep_foo_4xp_trace
# OR
$ square scorep_foo_4xp_trace
```

所需的唯一参数是实验存档文件夹的名称。这将启动一个与图 5.23 中所示类似的 GUI。

结果在三个耦合/连接的窗格中显示。每个窗格显示结果的树形视图（内部树节点显示其内容的总体/累积值，例如执行时间，叶节点显示其独占值。左窗格显示性能指标列表，按严重程度进行颜色编码。这些包括执行时间、MPI 调用、关键路径分析等。一旦选择其中一个指标，中间窗格将显示调用树，每个调用再次按其对相应指标的贡献进行颜色编码。选择其中一个调用后，程序在右窗格中显示该调用在运行中使用的每个进程上的表现。右窗格可以显示数据的替代视图，例如统计图。

Score-P 还为程序员提供了使用以下预处理器宏对来定义需要插桩的代码区域的方法：

- SCOREP_USER_FUNC_BEGIN() 和 SCOREP_USER_FUNC_END() 用于函数。
- SCOREP_USER_REGION_BEGIN() 和 SCOREP_USER_REGION_END() 用于任意代码块。

这些必须成对提供，但也可以嵌套。在第一种情况下，测量与函数名相关联。在第二种情况下，必须在区域开始之前定义一个标识符，以便可以使用 SCOREP_USER_REGION_DEFINE() 宏将其与相应的测量关联。此标识符成为区域的“句柄”。

SCOREP_USER_REGION_BEGIN() 宏采用三个参数：

```
SCOREP_USER_REGION_BEGIN(handle, // as defined by
// SCOREP_USER_REGION_DEFINE
name, // a unique string naming the region
type) // symbolic constant declaring the
// region’s type, or a bitwise OR
// combination of them. Options:
// SCOREP_USER_REGION_TYPE_COMMON,
// SCOREP_USER_REGION_TYPE_FUNCTION,
// SCOREP_USER_REGION_TYPE_LOOP,
// SCOREP_USER_REGION_TYPE_DYNAMIC,
// SCOREP_USER_REGION_TYPE_PHASE
```

SCOREP_USER_REGION_END() 只需将区域句柄作为参数传递，即可正确匹配打开的宏。

例如，要检查清单 5.20 中的矩阵乘法性能，我们需要进行以下修改：

清单 5.30：对清单 5.20 中的矩阵乘法示例进行修改，以便 Scalasca 可以插桩 MPartial 函数的循环。

```
1 // File : matrix-Multiscalasca-cpp
2
3 #include <SCOREP_User.h>
4
5 void MPartial (unique_ptr<double[]> & a, unique_ptr<double[]> & b,
6 unique_ptr<double[]> & c, int rowsA, int colsA, int colsB, int
7 trueBools)
8 {
9 SCOREP_USER_REGION_DEFINE(test_r); // test_r does not need to be
10 defined
11
12 SCOREP_USER_REGION_BEGIN(test_r, "mm", SCOREP_USER_REGION_TYPE_LOOP); // labeled with "mm"
13 for (int i = 0; i < rowsA; i++)
14 for (int j = 0; j < colsB; j++)
15 {
16 double temp = 0;
17 for (int n = 0; n < colsA; n++)
18 temp += A[i * colsA + n] * B[n * trueBools + j];
19
20 C[i * trueBools + j] = temp;
```
