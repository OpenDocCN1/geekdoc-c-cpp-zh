

您可以使用以下公式计算加速比。新时间是 6-3.exe 所用的时间，原始时间是 6-1.exe 所用的时间。

```
speedup = new time / original time
```

- 5. 向自动并行器识别的循环中添加 cilk_for 和一个 include：

```
#include <cilk/cilk.h>
.
.
cilk_for (... etc ) {
.
.
}
```

- 6. 使用以下选项重新生成应用程序。请注意，不再启用自动并行性。

```
icl /Zi /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-3b.exe
```

- 7. 运行程序并计算加速比。

## Linux 用户说明

在执行此活动之前，请参阅活动 6-1 中的“Linux 用户说明”部分。

## 使用 Amplifier XE 进行热点分析

Amplifier XE 中使用的热点分析可帮助您识别最耗时的源代码。热点分析还会收集堆栈和调用树信息。该分析可用于启动应用程序/进程或附加到正在运行的程序/进程。

## 执行默认分析

使用 Amplifier XE 进行热点分析的步骤已在第 3 章中描述。

要在 Amplifier XE 中获得应用程序的最佳视图，最好使用 /Ob0 或 /Ob1 编译器选项禁用内联。/Ob0 选项禁用所有内联，而 /Ob1 仅内联标记有关键字 inline、_inline、__forceinline、_inline 或在类声明中定义的成员函数的代码。（有关这些关键字的更多信息，请参阅联机帮助。）图 6-5 显示了两个热点分析会话的摘要页：一个启用了内联 (a)，另一个未启用 (b)。您可以看到，当禁用内联时，不同函数的符号名称将变得可用。

![](img/95510668a15e5b51abb9eb70491c7c24_205_0.png)

图 6-5：启用和禁用内联的分析摘要

## 寻找要并行化的正确循环

编写本文时，Amplifier XE 没有循环分析器，因此您需要手动向上遍历热点的调用堆栈，以找到添加并行性的最佳位置。图 6-6 到 6-9 显示了执行此类遍历的屏幕截图。单击图 6-6 中的热点将显示热点的源代码视图（图 6-7）。

![](img/95510668a15e5b51abb9eb70491c7c24_205_1.png)

图 6-6：热点的自底向上视图

![](img/95510668a15e5b51abb9eb70491c7c24_205_2.png)

图 6-7：热点的源代码视图

通过双击右侧的堆栈窗格（参见图 6-7 和 6-8），可以向上遍历调用堆栈，直到找到添加并行性的适当位置，如图 6-9 所示。

![](img/95510668a15e5b51abb9eb70491c7c24_206_0.png)

图 6-8：源代码视图，向上一个堆栈

![](img/95510668a15e5b51abb9eb70491c7c24_206_1.png)

图 6-9：源代码视图，向上两个堆栈

## 活动 6-4：使用 Amplifier XE 进行热点分析

在此活动中，您将使用 Amplifier XE 对 Mandelbrot 程序进行热点分析。

- 1. 确保您已执行活动 6-1。

- 2. 重新生成应用程序，添加 /Zi 标志以生成调试信息：

```
icl /O2 /Qipo /Zi wtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-4.exe
```

- 3. 从命令行启动 Amplifier XE GUI：

```
amplxe-gui
```

- 4. 创建名为 Chapter 6 的新项目。

  - a. 选择文件 > 新建 > 项目。

  - b. 在“项目属性”对话框中，确保“应用程序”字段指向您的 Mandelbrot 应用程序。

- 5. 通过选择文件 > 新建 > 热点分析执行热点分析。

## 处理符号可见性不足的问题

您在以前的活动中已经看到，由于编译器内联，函数会消失。在生成中添加 /Qbi 选项可改善可见性。

- 6. 重复步骤 2 到 5，使用以下编译器选项。您应该注意所见内容有所改善。

```
icl /O2 /Qipo /Zi /Qbi wtime.c main.cpp mandelbrot.cpp ppm.cpp \
-o 6-4.exe
```

## 向上遍历调用堆栈

- 7. 从自底向上视图中，双击最大的热点。应显示源代码视图。

- 8. 在堆栈窗格中（源代码视图的右侧），手动向上追溯调用堆栈（通过双击调用堆栈条目），直到找到包含循环的代码。

通过执行此手动堆栈遍历，您应该能够找到添加并行性的最佳位置。

## Linux 用户说明

请参阅活动 6-1 中的“Linux 用户说明”部分。

## 大型或长期运行的应用程序

在非常大型或长期运行的项目中，收集的数据量可能会增长到无法管理的程度。对收集的数据进行后处理（最终化）以及打开和查看非常大的数据集可能会变得非常缓慢，几乎无法使用。

## 减少收集的数据大小

减少收集数据量的一些策略包括：

- 调整持续时间估计。Amplifier XE 在非常长的运行中会减少收集的样本量。您还可以将持续时间估计从“1 分钟以下”更改为“3 小时以上”，并包含一些中间值。

- 短时间后自动停止收集（例如，30 秒）。

- 修改数据收集限制。默认值为 100MB。

- 使用 Pause 和 Resume API 限制数据收集的时间。

列表中的前三项可从“项目属性”对话框中配置（参见图 6-10），您可以从 Amplifier XE 菜单“文件 > 属性”访问该对话框。

![](img/95510668a15e5b51abb9eb70491c7c24_208_0.png)

图 6-10：项目属性页面

## 使用 Pause 和 Resume API

您可以在应用程序中插入对 Pause 和 Resume API 的调用，分别用于暂停和恢复数据收集。这样做可以减少收集的数据量。使用这些 API 时需要谨慎，尤其是在分析多线程代码时，因为可能会错过重要事件，导致分析结果无意义。

以下代码片段展示了如何在 Mandelbrot 程序中使用 __itt_pause() 和 __itt_resume() 函数：

```
#include "ittnotify.h"

int main()
{
    .
    .
    std::cout << "calculating..." << std::endl;
    double start = wtime();
    __itt_resume();
    Mandelbrot();
    double mid = wtime();
    std::cout << "printing..." << std::endl;
    WriteMandelbrot();
    __itt_pause();
    double end = wtime();
    .
    .
}
```

插入此代码后，任何热点分析都应通过单击“开始暂停”按钮而不是“开始”按钮来启动。

要使用这些 API，请包含 ittnnotify.h 头文件。如果在链接时出现未解析的符号，您可能需要添加 libittnotify.lib 库，该库位于 Amplifier XE\\lib32 或 Amplifier XE\\lib64 文件夹中。如果您正在构建 64 位应用程序，请使用 lib64 版本；否则，请使用 lib32 版本。

表 6-7 显示了执行常规热点分析与执行带有暂停和等待的热点分析时所收集数据大小的差异。如您所见，收集的数据量有显著节省。

| 方法 | 数据大小 |
| :--- | :--- |
| 无暂停/恢复 | 253.9k |
| 有暂停/恢复 | 172.0k |

## 使用 Amplifier XE 进行性能分析的优缺点

- > 优点
- > 性能分析开销非常小
- > 轻松遍历调用堆栈
- > 无需特殊生成，只需提供调试符号
- > 多种收集和查看选项
- > 结果可比较

- 缺点
  - 无循环分析器
  - 无调用图（但请参见“寻找要并行化的正确循环”部分中关于手动调用堆栈遍历的注释）

## 源代码

清单 6-1 中的源代码包含多个文件，用于动手活动。

## 清单 6-1：main.cpp

```
#include <fstream>
#include <iostream>
#include <complex>
#include "mandelbrot.h"

float zr[maxJ][maxJ], zi[maxJ][maxJ];
float zcolor[maxJ][maxJ];
extern "C" double wtime();

int main()
{
    std::cout << "calculating..." << std::endl;
    double start = wtime();
    Mandelbrot();
    double mid = wtime();

    std::cout << "printing..." << std::endl;
    WriteMandelbrot();
    double end = wtime();

    std::cout << "Time to calc :..." << std::setprecision(4)
    << " mid-start " << std::endl;
    std::cout << "Time to print :..." << end-mid <<std::endl;
    std::cout << "Time (Total) :..." << end-start <<std::endl;
}
```

## mandelbrot.cpp

```
#include "mandelbrot.h"

float CalcMandelbrot(float r, float i)
{
    float zi = 0.0;
    float zr = 0.0;
```

