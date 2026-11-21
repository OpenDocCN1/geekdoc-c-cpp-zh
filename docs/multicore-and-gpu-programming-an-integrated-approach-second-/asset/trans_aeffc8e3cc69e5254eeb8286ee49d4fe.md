

![](img/3bb2d26f75394d1c5a3c31f11b290faf_849_0.png)

图 9.6 多线程图像匹配程序（清单 9.14）在互信息计算中实现的加速比。显示的数据点是 100 次运行的平均值。展示了总体执行加速比和仅计算加速比。

清单 9.15：如何将非静态方法与 QtConcurrent 命名空间函数一起使用的示例。仅显示与清单 9.14 的差异。

```
// File: image_matching/main_wrapper.cpp

class Image
{
...
public:
void calcProb();
...
};

/*********************************************************************
struct Wrapper
{
void operator()(Image *x)
{
x->calcProb();
}
};

/*********************************************************************
int main (int argc, char *argv[])
{
...
// pixel value probabilities calculation
target.calcProb();

Wrapper w;
```

```
QtConcurrent::blockingMap(pool, w);
...
```

可以观察到，只需创建一个“包装器”类或结构体的实例，该类或结构体重载圆括号运算符（第 16–19 行），并将其作为参数传递给正在使用的 `QtConcurrent` 函数（第 28 行）。包装器的 `operator()` 方法应有一个类型为 `T` 的参数，其中 `T` 是映射/归约/过滤操作中使用的容器所持有的项目类型。当需要使用与规定签名不同的方法时，也可以使用此技巧来替代 `bind` 函数。

## 练习

- 1. 使用 `QtConcurrent` 功能实现一个质数检查器。在速度、效率和编程工作量方面，将其与上一练习中基于 `QThread` 的尝试进行比较。
- 2. 创建一个由随机生成的 2D 坐标 (x, y) 组成的大数组。每个坐标应为范围 [-1000, 1000] 内的一个数字。使用适当的 `QtConcurrent` 函数查找距离原点在 100 到 200 之间的环形区域内的点。将你的解决方案的性能与顺序实现进行比较。
- 3. 使用 `QtConcurrent` 功能实现并行桶排序。桶的数量在你的实现性能中起重要作用吗？
- 4. 创建一个利用 `QtConcurrent` 功能计算用户提供范围内函数定积分的程序。

## Thrust 模板库

### 本章你将学习：

- 学习如何通过使用 Thrust 库加速 GPU/多核程序的开发并简化维护。
- 学习 Thrust 中使用的数据类型以及如何使用它们来表示你的问题数据。
- 学习 Thrust 中实现的算法以及如何将它们作为构建块用于你自己的程序。
- 将 Thrust 与 CUDA 内核结合使用以简化 CUDA 开发。

### 10.1 简介

Thrust 是一个 C++ 模板库，既实现又便于实现并行算法。Thrust 的语法类似于标准模板库（STL），使经验丰富的 C++ 程序员能够轻松过渡到并行编程，而无需掌握 CUDA 等复杂工具。本章假设读者至少具备一些 STL 类模板的基本知识。

最初，Thrust 作为 CUDA 前端引入，是一个简化 GPU 编程的库。然而，自版本 1.6 起，Thrust 包括对 CUDA、OpenMP、Intel 线程构建块（TBB）和标准 C++ 作为“设备后端”的支持。这意味着一个简单的开关（编程方式或编译器命令行）可以使相同的基于 Thrust 的源代码使用列出的任何后端运行，在此过程中利用 NVIDIA GPU 或多核 CPU。因此，尽管我们将在 GPU 和 CUDA 的上下文中频繁提及 Thrust，但毫无疑问，Thrust 也可以用于发挥多核 CPU 的性能。

Thrust 为开发者提供了一种手段，以非常高层次的形式描述需要进行的计算，即应用于数据集合的操作。Thrust 负责处理数据分区、部署、生成执行计算的进程/内核以及收集结果等“丑陋”的细节。Thrust 会尝试以近乎最优的方式完成所有这些任务，但鉴于这些任务的复杂性，可以轻易推断出它以易用性换取性能。例如，在使用 CUDA 后端时，Thrust 会尝试最大化占用率，尽管文献中多次报告更高的占用率可能导致性能更低 [60]。这种权衡的确切程度取决于正在开发的应用程序。幸运的是，Thrust 与其使用的后端保持完全互操作性，允许程序员随意在 Thrust 与 CUDA、Thrust 与 OpenMP 等之间切换。甚至可以在同一个程序中在后端之间切换。此外，自 Thrust 1.8 起，CUDA 与 Thrust 之间存在完全互操作性，即 Thrust 算法可以从 CUDA 内核内部调用。此外，Thrust 算法可以被指示在执行期间在特定 CUDA 流上启动其所需的任何内核。

这种灵活性使 Thrust 成为并行开发的主要工具之一。特别是排序和归约操作的高效实现等，对 CUDA 开发者来说是天赐之物。一个可能的开发计划可能包括：

- 1. 使用 Thrust 快速原型化应用程序，而不考虑开发平台的计算能力。
- 2. 对应用程序进行性能分析并识别主导执行时间的“热点”。
- 3. 使用 CUDA 或其他允许平台感知转化为更高效执行的技术（例如，显式使用共享内存等）来优化运行效率低下的代码。

Thrust 使用模板意味着（a）提供的算法是通用的，适用于任何用户定义的数据类型，（b）不需要安装二进制组件即可使库正常工作。只需将 Thrust 文件包含在项目中并将编译器指向适当的包含目录，即可开始使用 Thrust。

Thrust 是一个在 Apache License v2.0 下发布的开源软件（OSS）项目。尽管它与 NVIDIA 没有隶属关系，但其受欢迎程度实际上已将其“推入” NVIDIA 的工具包。下载最新 CUDA SDK 的程序员也会获得 Thrust 库的一个版本——可能不是最新版本。任何有兴趣获得最新版本的人都可以从 https://github.com/thrust/thrust 单独下载和安装 Thrust。在撰写本文时，CUDA SDK 11.5.1 包含 Thrust 1.13.1 版本。

作为一项开源软件项目，Thrust 缺乏适当的文档。幸运的是，https://github.com/thrust/thrust/tree/main/examples 上维护着大量示例。此外，Thrust 的头文件通常以注释形式包含一组健全的示例，可作为某人熟悉 Thrust 类模板的起点。

### 10.2 Thrust 初步

以下是一个简单的 Thrust 程序，它只允许你检查可用的版本：

```
// File : hello.cu
#include <iostream>
#include <thrust/version.h>

using namespace std;

int main()
{
   cout << "Hello World from Thrust v " << THRUST_MAJOR_VERSION << "."
        << " : " << THRUST_MINOR_VERSION << endl;

   return 0;
}
```

程序使用以下命令编译和运行：

```
$ nvcc hello.cu -o hello
$ ./hello
```

该程序显示 CUDA SDK 默认可访问的 Thrust 库的主版本号和次版本号。1

1 你可以通过将 nvcc 编译器驱动程序指向适当的目录来访问更近期或不同版本的 Thrust，例如（假设 Thrust 安装在你的主目录中）：

```
$ nvcc hello.cu -o hello -I ~/thrust
```

或通过用所需的库替换 SDK 的 include/thrust 目录的内容。

### 清单 10.1：计算随机整数数组平均值的 Thrust 程序。数组大小作为命令行参数传递。

```
// File : sum.cu
#include <stdlib.h>
#include <time.h>
#include <iostream>
#include <thrust/device_vector.h>
#include <thrust/host_vector.h>
#include <thrust/reduce.h>

using namespace std;

int main ( int argc, char **argv)
{
   srand (time (NULL));

   int N = atoi (argv[1]);
   thrust::host_vector < int >h_d (N);
   for (int i = 0 ; i < N; i++)
      h_d[i] = rand () % 10000; // limit the range to [0, 9999]

   thrust::device_vector < int >d_d (N);
```

