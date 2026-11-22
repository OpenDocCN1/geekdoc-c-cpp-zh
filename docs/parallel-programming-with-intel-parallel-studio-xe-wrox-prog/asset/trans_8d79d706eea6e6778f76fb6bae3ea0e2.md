

程序员和开发者喜欢遵循自己的工作方式。并非所有人都遵循相同的方法论——有些人喜欢自顶向下，其他人喜欢自底向上，还有些人混合使用各种方法论。有些开发者更喜欢使用带有图形用户界面的工具，而另一些人则发现使用命令行要高效得多。有些经验丰富的程序员会直接在代码中添加并行性，且只需最少的指导，而另一些人则希望获得尽可能多的帮助。Parallel Studio XE旨在帮助开发者向现有代码添加并行性，并开发全新代码，无论其方法和经验如何。

## 并行工作室 XE 中包含什么？

Parallel Studio 是两个版本：

- Intel Parallel Studio XE — 适用于 Windows 和 Linux
- Intel Parallel Studio — 仅适用于 Windows 的产品

本书基于 Parallel Studio XE 编写，但您也可以在非 XE 版本中使用大部分概念。

## 英特尔并行工作室 XE

Parallel Studio XE 是一套软件工具，包含以下内容：

- Intel Parallel Advisor — 并行顾问会就如何向程序添加并行性提供建议。顾问可让您在确定最终实现之前模拟并行性的效果。
- Intel Parallel Composer XE — Composer XE 包含用于创建优化和并行代码的编译器和库。在 Composer 中还包含并行调试器扩展 (PDE)，用于调试多线程代码。独立调试器 — 英特尔调试器 (IDB) — 可随工具的 Linux 版本提供。
- Intel Parallel Inspector XE — Inspector XE 用于检查运行中的程序是否存在常见的并行类型错误，例如死锁和数据竞争，以及内存错误，例如并行和串行程序中的内存和资源泄漏。
- Intel VTune Amplifier XE — Amplifier XE 用于对应用程序进行性能分析，以识别程序热点和瓶颈。它还分析并行程序，以显示其并行程度和效率。您还可以使用 Amplifier XE 显示应用程序中 CPU 的使用情况，帮助您识别任何潜在问题。

在 Windows 上，Parallel Studio XE 与 Microsoft Visual Studio 一起安装，并与 Microsoft 工具兼容。Composer XE 中的 C/C++ 编译器是 Microsoft 编译器的即插即用替代品。

在 Linux 上，Parallel Studio XE 与 GNU 软件开发工具一起安装，并与 GCC 兼容。Composer XE 中的 C/C++ 编译器是 Linux 上 GCC 的即插即用替代品。

Parallel Studio XE 支持 C/C++ 和 Fortran 程序开发。表 2-1 列出了 Parallel Studio XE 及非 XE 版本中包含的功能。

## 表 2-1：Parallel Studio XE 的主要功能

| COMPOSER | NON-XE | XE |
| :--- | :--- | :--- |
| C/C++ 编译器 | X | X |
| Fortran 编译器 | | X |
| 基于配置文件的优化 | | X |
| 并行调试器扩展 | X | X |
| 英特尔调试器 (仅限 Linux) | | X |
| 多线程性能库 | X | X |
| 多线程数学库 | | X |
| 检查器 | | |
| 内存和线程分析 | X | X |
| 高级内存和线程分析 | X | X |
| 静态安全分析 | | X |
| 放大器 | | |
| 热点、并发性和锁与等待分析 | X | X |
| 时间线 | | X |
| 帧分析 | | X |
| 基于事件的采样 | | X |
| 源代码视图 | X | X |
| 汇编视图 | | X |
| 顾问 | | |
| 串行应用程序的线程化建议 | X | X |
| 用户界面 | | |
| Visual Studio 集成 | X | X |
| 独立图形界面 | | X |
| 命令行 | 基础 | 高级 |
| 操作系统 | | |
| Windows | X | X |
| Linux | | X |

## 英特尔并行顾问

英特尔并行顾问为代码中的并行性建模提供了一种方法论。五步模型为正在开发的应用程序中建模并行性提供了一种与实现无关的手段。顾问引导程序员完成模型的每个步骤，无需在建模的最后一步之前承诺特定的并行程序实现。

### 顾问工作流

英特尔并行顾问会引导您完成一系列步骤，以帮助您尝试向代码添加并行性（参见图 2-1）。在实践中，程序员通常会在某些步骤之间来回切换，直到取得良好结果。您可以从顾问工作流选项卡（在解决方案资源管理器中）或从顾问工具栏/菜单启动每个步骤。

![](img/6cf231bd95f5ddb5207149d4a602ff55_61_0.png)

图 2-1：五步顾问工作流

### 勘察现场

顾问工作流的第一步是勘察现场，以查找任何热点——即应用程序中 CPU 活动显著的代码。运行调查后，顾问会在屏幕上报告执行程序各部分所花费的时间。每个函数调用和循环的耗时会在调查报告中显示。setQueen 的耗时被识别为主要热点。

![](img/6cf231bd95f5ddb5207149d4a602ff55_61_1.png)

图 2-2：顾问中的调查报告

### 标注代码

在识别代码中的热点后，下一步是添加 *标注* 以标记并行区域。您可以手动将标注插入代码，也可以通过上下文相关菜单插入它们。顾问建模引擎使用这些标记来预测添加并行性的效果。以下是代码标注示例：

```
#include "advisor-annotate.h"
void solve()
{
    int * queens = new int[size];
    ANNOTATE_SITE_BEGIN(solve)
    for(int i=0; i < size; i++) {
    // try all positions in first row
    ANNOTATE_TASK_BEGIN(setQueen)
    setQueen(queens, 0, 1);
    ANNOTATE_TASK_END(setQueen)
    }
    ANNOTATE_SITE_END(solve)
}
```

在使用标注宏之前，需要包含头文件 advisor-annotate.h。

宏 ANNOTATE_SITE_BEGIN 和 ANNOTATE_SITE_END 标记将包含一个或多个任务的代码区域。任务本身——即将并行运行的代码块——由宏 ANNOTATE_TASK_BEGIN 和 ANNOTATE_TASK_END 标记。

请注意，代码中故意包含了一个错误。每个任务都访问动态分配的数组 queens。这将导致数据竞争，但当顾问执行正确性建模时会检测到它。

标注并不实际实现并行性；相反，它们帮助您回答“如果我在此处插入并行性会发生什么？”的问题。当顾问运行代码时，代码仍以串行方式运行，顾问使用标注来预测并行行为将如何。

标注 ANNOTATE_LOCK_ACQUIRE 和 ANNOTATE_LOCK_RELEASE 用于保护共享变量。对共享变量的操作在这两个标注内执行：

```
ANNOTATE_LOCK_ACQUIRE(0);
shared_variable++;
ANNOTATE_LOCK_RELEASE(0);
```

通常，您应该仅在运行正确性工具并发现未受保护的数据共享情况后才添加锁标注。

### 检查适用性

在向代码添加标注后，您可以使用顾问生成 *适用性报告*。适用性报告显示并行性的效果以及可能实现的扩展性。

适用性报告的“所有站点”窗格以表格形式显示每个站点的加速比（参见图 2-3）。您可以建模 CPU 数量，以查看每个站点对不同 CPU 数量的响应。

![](img/6cf231bd95f5ddb5207149d4a602ff55_63_0.png)

图 2-3：在适用性报告中建模加速比

“选定站点”窗格显示加速比的图形摘要。顾问知道并行性开销对运行程序的影响。您可以使用此窗格来推测降低开销的好处。

### 检查正确性

在创建适用性报告后，您可以使用顾问检查任何潜在的数据共享问题。您可以通过选择顾问工具栏上的“正确性分析”按钮来启动正确性检查。顾问会在正确性报告中列出所有检测到的错误（参见图 2-4）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_63_1.png)

图 2-4：顾问中的正确性报告

