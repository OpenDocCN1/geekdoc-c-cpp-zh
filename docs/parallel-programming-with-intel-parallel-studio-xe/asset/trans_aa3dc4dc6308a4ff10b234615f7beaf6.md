

![](img/95510668a15e5b51abb9eb70491c7c24_338_0.png)

图 10-13：NQueens 的摘要报告

摘要报告提供了对程序中站点、适用性和正确性进度的高级概览。它显示程序中每个注释的类型和位置。对于每个站点，报告显示该站点和整个程序的预计加速比（如果已运行适用性分析）以及正确性问题的数量（如果已运行正确性分析）。图 10-13 显示了在修复数据共享问题之前 NQueens 的摘要报告（仍有两个错误）。报告底部显示所使用的建模假设（例如，八个 CPU），您可以将其与加速比进行比较。

可以从摘要报告进行 ROI 比较。对于包含众多并行站点的程序，您可以使用摘要报告来平衡加速量与修复站点正确性问题所需的开发工作量，然后相互比较站点，以确定预期 ROI 最佳的站点。

当您转向并行构造时，摘要报告也是自然的起点，因为程序中的所有注释都列在此处。导航到每个注释，以便将其替换为并行构造；在摘要报告中双击注释的一行，将进入 Visual Studio 编辑器中包含该注释的文件的相应行，然后插入相应的并行构造。

## 常见映射

本节展示了表示循环并行性和任务并行性的注释到 Intel Threading Building Blocks（Intel TBB）和 Intel Cilk Plus 的简单映射。它还演示了如何使用 Intel TBB spin_mutex 替换循环注释，以同时适用于 Intel TBB 和 Intel Cilk Plus。

- 循环并行性

```
ANNOTATE_SITE_BEGIN(big_loop);
for (i = 0; i < n; ++i) {
    ANNOTATE_TASK_BEGIN(loop);
    Statement;
    ANNOTATE_TASK_END(loop);
}
ANNOTATE_SITE_END(big_loop);
```

- Intel TBB（使用 Lambda 表达式）

```
#include <tbb/tbb.h>
tbb::parallel_for(0, n,
 [&](int i) {statement;});
```

- Intel Cilk Plus

```
#include <cilk/cilk.h>
...
cilk_for (i = 0; i < n; i++) {
 Statement;
}
```

- 任务并行性

```
ANNOTATE_SITE_BEGIN(qsort);
 ANNOTATE_TASK_BEGIN(qsort_low);
 Qsort(less_eq_array);
 ANNOTATE_TASK_END(qsort_low);
 ANNOTATE_TASK_BEGIN(qsort_high);
 Qsort(greater_array);
 ANNOTATE_TASK_END(qsort_high);
 ANNOTATE_SITE_END(qsort);
```

- Intel TBB（使用 Lambda 表达式）

```
#include <tbb/tbb.h>
...
tbb::parallel_invoke(
 [&] { Qsort(less_eq_array);},
 [&] { Qsort(greater_array);}
);
```

- Intel Cilk Plus

```
#include <cilk/cilk.h>
...
// version 1 for function calls
cilk_spawn Qsort(less_eq_array);
Qsort(greater_array);
cilk_sync;
// version 2 for general statements wrapped in lambda expressions
cilk_spawn [&] {statement-1;}();
statement-2
cilk_sync;
```

第一个版本很简单，因为这两条语句都是函数调用。请注意，在 cilk_sync 之前的最后一个任务上不需要 cilk_spawn。第二个版本假设为任意语句，因此使用 Lambda 表达式为除最后一条语句外的所有语句创建函数。

- Intel TBB 和 Intel Cilk Plus 的锁

```
static int my_lock;
...
ANNOTATE_LOCK_ACQUIRE(&my_lock);
shared_variable ++;
ANNOTATE_LOCK_RELEASE(&my_lock);
```

以下 Intel TBB spin_mutex 对低竞争锁的开销很低，可同时用于 Intel TBB 和 Intel Cilk Plus。Intel TBB 的其他互斥量类型的使用方式相同。

```
#include "tbb/spin_mutex.h"

static tbb::spin_mutex my_mutex;
...
{ // Declare my_lock in its own scope; on scope exit
  // the destructor will unlock it.
  tbb::spin_mutex::scoped_lock my_lock(my_mutex);

shared_variable ++;
}
```

您可以通过将 shared_variable 声明为 Cilk Plus 归约器来完全避免使用锁。如果您查看 3_nqueens_cilk 项目，将了解如何执行此操作。

## 活动 10-5：在 NQueens 中实现并行性

在此活动中，您将带注释的 NQueens 应用程序转换为并行程序，先使用 TBB，然后使用 Cilk Plus。

- 1. 探索 2_nqueens_annotated 项目的摘要报告。导航到每个注释的编辑器。

- 2. 将 nqueens_annotated.cpp 中的注释转换为 Intel TBB。将当前项目设置为 3_nqueens_tbb 并检查 nqueens_tbb.cpp 文件，将其与您在 nqueens_annotated.cpp 中所做的更改进行比较。将配置更改为 Release_TBB，其中包含头文件、库文件和共享库文件的目录路径。在多核机器上构建并运行 Intel TBB 版本。它比原始串行版本快吗？

- 3. 将 nqueens_annotated.cpp 中的注释转换为 Intel Cilk Plus。将当前项目设置为 3_nqueens_cilk 并检查 nqueens_cilk.cpp 文件，将其与您在 nqueens_annotated.cpp 中所做的更改进行比较。（注意，此项目使用支持 Intel Cilk Plus 扩展的 Intel Parallel Composer 编译器。您也可以使用同样支持 Intel Cilk Plus 的 Intel Composer XE。）将配置更改为 Release_Cilk，其中包含头文件、库文件和共享库文件的目录路径。在多核机器上构建并运行此版本。它比原始串行版本快吗？

## 摘要

Intel Parallel Advisor 是一款独特的工具，可帮助您向程序添加并行性。本章已演示如何有效地使用 Advisor：

- 建模提供有关您并行实验的信息。
- Advisor 的方法会引导您完成必要的步骤，但您始终掌控局面；Advisor 不会自动更改您的程序。
- 您会逐步将串行程序重构为并行解决方案。

您现在应该了解并行建模的价值：

- 建模保持原始应用程序的语义和行为。
- 您可以快速在不同区域尝试并行性，并将预测最有前景的区域转换为并行就绪状态。

## 调试并行应用程序

### 本章内容

- 介绍 Intel Debugger 及其工作流
- 检测数据竞争
- 观察多线程程序的运行时行为

本章展示了如何在并行或多线程应用程序上使用 Intel Debugger 的并行调试功能。并行编程中最大的挑战之一是追踪数据竞争。在本章中，您将在调试时使用调试器检测数据竞争。

与其他章节中介绍的查错技术不同，使用调试器可以单步进入代码并检查并行应用程序，以确认程序按预期运行。您可以仿佛“坐”在程序内部，观察周围发生的情况。

### Intel Debugger 简介

您可能正在阅读本章，因为您正在开发或调试并行程序。与纯串行软件相比，并行程序会引入额外的问题，这些问题可能产生难以追踪和调试的故障。最常见的错误是数据竞争，即一个线程尝试读取另一个线程正在写入的数据。程序员通过在代码中插入同步原语来解决数据竞争，以便同一时间只有一个线程可以访问共享数据。添加这些原语可能会解决数据竞争问题，但可能会无意中引入死锁，即两个线程相互等待对方释放共享资源。

除了引入数据竞争和死锁的风险外，使程序并行化可能会破坏其完整性，导致程序不再按预期工作。新并行化的程序需要正确，不含编程和算法错误。

