

## 在哪里进行并行化

### 本章内容

- 使用 Intel 编译器进行热点分析
- 使用自动并行化器进行热点分析
- 使用 Amplifier XE 进行热点分析

并行化的目的是提高应用程序的性能。性能可以通过程序运行所需时间或程序每秒能完成的工作量来衡量。在程序中，应该并行化的是繁忙部分，即 _热点_。热点对程序总运行时间的贡献越大，通过并行化它们获得的性能改进就越好。

热点分析是并行化过程中的重要第一步。本章展示了使用 Parallel Studio XE 在代码中识别热点的三种不同方法。如果不进行热点分析，存在这样一种危险：你最终可能对程序性能几乎没有或完全没有改进。章节“使用自动并行化器进行热点分析”包含一些关于如何帮助自动并行化器更好地完成工作的提示。

### 给 Linux 用户的注意事项

本章大部分内容使用的是编译器选项的 Windows 版本。可以使用选项映射工具查找等效的 Linux 选项。以下示例查找 /Oy- 的 Linux 等效选项：

```
map_opts -tl -lc -opts /Oy-
Intel(R) Compiler parallel mapping tool

mapping Windows options to Linux for C++

'-Oy-' Windows option maps to
continued
--> '-fomit-frame-pointer' option on Linux
--> '-fno-omit-frame-pointer' option on Linux
--> '-fp' option on Linux
```

-t 选项设置目标操作系统，可以是 1（或 linux）或 w（或 windows）。
-l 选项设置语言，可以是 c 或 f（或 fortran）。-opts 选项后的所有文本都被视为应转换的选项。选项映射工具不编译任何代码；它只打印映射后的选项。
要使用选项映射工具，请确保 Intel 编译器在您的路径中。

### 不同的分析方式

您已经熟悉并行化的四个步骤（在第 3 章“面向不耐烦用户的 Parallel Studio XE”中描述）：分析、实现、调试和调优。现在是执行第一个步骤的时候了，即分析代码中的热点。

本书描述了四种进行热点分析的方法，其中前三种在本章中介绍：

- 使用 Intel 编译器的循环分析器及其相关的分析查看器
- 让 Intel 编译器的自动并行化器帮助您找到热点
- 使用 Amplifier XE
- 使用 Advisor 进行调查（在第 10 章“基于 Advisor 的并行设计”中介绍）

每种方法都有其优点，您可能会逐渐喜欢上某一种。您不应该做的是猜测热点在哪里！如果这样做，您可能会浪费精力将代码并行化，而投入的时间几乎或完全没有回报。

### 循环并非并行化的唯一位置

本章中的所有热点示例都使用循环并行性。大多数时候，您会发现将在循环级别实现并行化工作。但是，其他编程结构也适合并行化，例如顺序代码段、递归代码、链表和流水线。这类示例在第 7 章“实现并行性”中进行了探讨。

本章重点介绍循环并行性，但热点分析技术也可用于其他编程模式。

### 示例应用程序

本章末尾清单 6-1 中的代码生成一幅 Mandelbrot 分形的黑白图片。图片存储为 PPM 文件，可以使用任何 PPM 查看器查看。如果没有查看器，可以尝试 IrfanView (www.irfanview.com)。

清单 6-1 分为以下文件：

- main.cpp — 程序的入口点
- mandelbrot.cpp — 计算分形
- mandelbrot.h — 包含若干定义和原型
- ppm.cpp — 将分形打印到 PPM 文件
- wtime.c — 用于测量应用程序运行时间的实用程序

运行示例应用程序时，屏幕上会显示以下简单文本：

```
calculating...
printing.
Time to calc ... 3.707
Time to print ... 7.548
Time (Total) ... 11.25
```

图 6-1 显示了运行应用程序生成并使用 IrfanView 查看的默认 .ppm 文件。

![](img/6cf231bd95f5ddb5207149d4a602ff55_190_0.png)

图 6-1：Mandelbrot 应用程序的输出

表 6-1 显示了使用 Intel 编译器并选用 /O2（优化速度）和 /Qipo（启用过程间优化）选项构建的程序的运行结果。结果是五次运行中的最佳结果，运行在配备 Intel Xeon CPU X5680 @ 3.33 GHz（两个处理器，总共支持 24 个硬件线程）的 Intel Xeon 工作站上。

表 6-1：运行示例应用程序所需时间

| 函数 | 时间 |
|---|---|
| 计算 | 3.433 |
| 打印 | 2.206 |
| 总计 | 5.638 |

### 活动 6-1：构建示例应用程序

在本活动中，您将构建并运行 Mandelbrot 程序。

- 1. 复制清单 6-1 中的源代码，并将每个脚本放在单独的文件中。
- 2. 打开 Intel Parallel Studio XE 命令提示符。
- 3. 使用以下命令构建程序：
  icl /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-1.exe
- 4. 运行刚刚创建的程序并记录所需时间。
  6-1.exe
- 5. 使用 PPM 查看器检查生成的 default.ppm 文件。

### 给 Linux 用户的说明

本章的所有活动都可以在 Linux 平台上进行，但需要使用 Linux 编译器 icc 而不是 icl。还需要按照“给 Linux 用户的注意事项”部分中的说明查找等效的 Linux 编译器选项。

### 加载编译器和 Amplifier XE

要使 Parallel Studio XE 工具在 shell 中可用，请加载以下脚本（或将命令添加到 .bash_profile 中）：

```
source /opt/intel/composerxe/bin/compilervars.sh intel64
source /opt/intel/vtune_amplifier_xe/amplxe-vars.sh
source /opt/intel/inspector_xe/inspxe-vars.sh
```

这假设您已将 Parallel Studio XE 安装在默认位置。

### 查看 PPM 文件

您的 Linux 系统应已安装默认 PPM 查看器，例如 gthumb、eog 或 gwenview。

### 使用 Intel 编译器进行热点分析

一个鲜为人知的秘密是，Intel 编译器拥有自己的分析器和查看器。这些与 Amplifier XE 是不同的产品，依赖于编译器对代码进行插桩。

使用分析器和查看器，您可以：

- 分析函数
- 分析循环
- 在独立查看器中查看输出
- 从文本文件读取结果

### 分析步骤

图 6-2 显示了分析应用程序的步骤：

- 1. 使用 `/Qprofile-functions` 和 `/Qprofile-loops` 选项编译源代码。编译器会为每个循环和每个函数添加额外代码进行插桩，以跟踪它们每次被使用时的情况。
- 2. 运行程序。这会为每个分析生成一个文本文件（扩展名为 `.dmp`）和一个 XML 文件。
- 3. 使用命令 `loopprofileviewer` 查看结果，并将其传递给刚刚生成的 XML 文件名。

![](img/6cf231bd95f5ddb5207149d4a602ff55_192_0.png)

图 6-2：使用 Intel 编译器查找热点

如果不想使用分析查看器或 XML，可以从 .dump 文件读取结果。可以通过将 `INTEL_LOOP_PROF_XML_DUMP` 环境变量设置为零来禁用 XML 文件的生成。表 6-2 列出了控制分析的选项。

### 表 6-2：分析选项及其参数

| 选项 | 参数 |
|---|---|
| /Qprofile-functions | 无 |
| /Qprofile-loops:<arg> | 内层、外层、全部 |
| /Qprofile-loops-report:<arg> | 1 或 2（时间，或时间和计数） |

### 内联：我的符号在哪里？

在启用过程间优化 (IPO) 或内联进行热点分析时，有些函数会被内联，在热点分析中不可见。以下是可用于获得更好可见性的三种不同策略：

- 不要使用 IPO。可以使用编译器选项 /Qipo- 禁用它。
- 使用 /Ob0 或 /Ob1 选项禁用内联。
- 使用 /Qopt-report-phase ipso_inl 选项获取内联函数列表，以便手动重建调用树。

请注意，前两个选项可以提高可见性，但可能会对性能产生不利影响。

### 示例会话

以您现在应该已经熟悉的 Mandelbrot 程序为例，以下是分析步骤和生成的输出说明。您可以在活动 6-2 中亲自尝试。

- 1. 程序使用优化级别 /O2 编译：

```
icl /Qi /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o m1.exe \
/Qprofile-functions /Qprofile-loops:all /Qprofile-loops-report:2
```

/Qprofile-functions 选项告诉编译器分析函数。/Qprofile-loops:all 选项告诉编译器分析内层和外层循环。/Qprofile-loops-report 选项选择报告应包含的详细级别；指定 2 告诉编译器报告循环时间和迭代次数。

- 2. 运行程序会给出通常的输出：

```
C:\>m1.exe
calculating...
printing...
Time to calc ... 3.707
Time to print ... 7.548
Time (Total) ... 11.25
```

程序运行结束后，目录中将包含以下文件：

```
C:\Dir\CH6>dir /b
default.ppm
```

