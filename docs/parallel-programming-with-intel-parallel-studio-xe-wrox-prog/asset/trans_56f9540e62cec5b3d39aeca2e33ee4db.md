
本章所示结果来自三台不同的机器：

- Core 2 笔记本电脑 — Lenovo T66, Intel Core 2 Duo CPU, T7300 @ 2.00 GHz, 2GB RAM。
- Sandy Bridge 笔记本电脑 — Lenovo W520, Intel Core i7-2820QM @ 2.30 GHz, 8GB RAM。此机器用于提供两组结果，一组启用 Intel Turbo Boost Technology 2.0，另一组未启用。
- Xeon 工作站 — OEM, Intel Xeon CPU, X5680 @ 3.33 GHz（2 个处理器，12GB RAM）。

> "Intel Turbo Boost Technology 2.0 自动允许处理器核心在低于功耗、电流和温度规范限制时，以高于基础工作频率的速度运行。"
> — www.intel.com/content/www/us/en/architecture-and-technology/turbo-boost/turbo-boost-technology.html

## 七步优化代码

图 4-2 显示了本章遵循的步骤，这些步骤基于优化快速参考指南（可在 http://software.intel.com/sites/products/ collateral/hpc/compilers/compiler_grg12.pdf 找到）。

| 步骤 | 操作 | Windows | Linux |
| :--- | :--- | :--- | :--- |
| 步骤 1 | 禁用优化进行构建 | /Od | -O0 |
| 步骤 2 | 使用常规优化 | /O1,/O2,/O3 | -O1, -O2, -O3 |
| 步骤 3 | 使用处理器特定选项 | /QxSSE4.2, /QxHOST | -xsse4.2, -xhost |
| 步骤 4 | 添加过程间优化 | /Qipo | -ipo |
| 步骤 5 | 使用反馈引导优化 | /Qprof-gen /Qprof-use | -prof-gen, -prof-use |
| 步骤 6 | 调整自动向量化 | /Qguide | -guide |
| 步骤 7 | 实现并行或使用自动并行 | 使用 Intel 并行模型系列 /Qparallel | -parallel |

图 4-2：七个优化步骤

在第一步中，您不进行任何优化就构建应用程序。这样做是为了确保您的程序按预期工作。有时优化步骤可能会导致应用程序出错，因此从未优化的应用程序开始是明智的。一旦您确信程序中不存在错误，就可以进入下一步。

图 4-2 显示了本章中使用的选项的 Windows 和 Linux 版本。在本章的其余大部分内容中，使用选项的 Windows 版本，但可以用 Linux 选项替代。

> 本章不涵盖步骤 7（实现并行）；该内容由第 6–9 章介绍。

## 使用编译器的报告功能

对于每个优化步骤，Intel 编译器都可以生成一份报告，这有助于了解编译器执行了哪些优化：

- 优化报告 — 使用 /Qopt-report 选项，如“步骤 2：使用常规优化”部分中所述。
- 自动向量化报告 — 使用 /Qvec-report 选项，如“步骤 3：使用处理器特定优化”部分中所述。
- 自动并行化报告 — 使用 /Qpar-report 选项，如第 6 章“在哪里进行并行化”中所述。
- 引导式自动并行化报告 — 使用 /Qguide 选项，如“步骤 6：调整自动向量化”部分中所述。

## 步骤 1：禁用优化进行构建

在进行任何优化之前，您应确保代码的未优化版本能正常工作。在极少数情况下，优化可能会更改应用程序的预期行为，因此最好始终从已知能正确构建和运行的程序开始。

/Od (-O0) 选项会主动阻止任何优化发生。它通常在应用程序开发和错误检查期间使用。使用调试器单步调试代码时，使用 /Od 构建的程序要容易得多。即使您最终需要查看编译器生成的汇编代码，理解 /Od 的输出也比理解其他选项的输出要容易得多。

表 4-2 显示了使用 /Od 选项以及默认构建（/O2）禁用优化构建应用程序的结果。该程序有一个循环执行六次，打印每次迭代所用的时间。表格记录了最低值。

## 表 4-2：运行 /Od 和 /O2 构建的结果

| 构建机器 | /Od | /O2 |
|---|---|---|
| Core 2 笔记本电脑 | 3.041 | 0.474 |
| Sandy Bridge | 2.164 | 0.293 |
| Sandy Bridge（启用 Turbo Boost） | 1.588 | 0.211 |
| Xeon 工作站 | 1.325 | 0.238 |

如果您在支持 Turbo Boost Technology 的机器上进行基准测试，最好在继续之前在计算机 BIOS 中禁用它。当 Turbo Boost Technology 开启时，CPU 的时钟速度会根据 CPU 的繁忙程度动态变化，这可能会扭曲结果。当然，您应该在结束时重新开启它。

另一种可能导致基准测试结果不一致的技术是 Intel Hyper-Threading Technology。启用超线程后，处理器看起来好像拥有比实际多两倍的核心。这是通过共享执行单元并使用额外电子元件来保存各种 CPU 寄存器状态来实现的。使用超线程的一个副作用是，由于不同的超线程争夺执行单元的资源，您的基准测试结果可能会被扭曲。

许多优化实践者选择同时关闭 Turbo Boost Technology 和 Hyper-Threading Technology，以便在调试的不同阶段获得更一致的结果。您应该能够在 PC 的 BIOS 中禁用这两种技术。有关说明，请参阅 PC 的手册。

Intel 编译器假设您正在为支持 SSE2 指令的计算机构建代码。如果您正在为非常旧的 PC（例如 Pentium 3）构建，则需要添加选项 /arch:IA32（Windows）或 -mia32（Linux），以便代码成功运行。架构特定选项将在“步骤 3：使用处理器特定优化”部分中更详细地讨论。

您可以在活动 4-1 中亲自尝试此第一步。

## 活动 4-1：构建示例应用程序的未优化版本

在此活动中，您将构建示例应用程序的未优化版本。

### 设置构建环境

1. 将清单 4-5 的内容复制到单独的源文件中。
2. 从清单 4-6 复制 makefile。如果您使用 Linux，则需要注释掉 makefile 开头的 Windows 特定变量，并取消注释 Linux 变量。

3. 打开命令提示符或 shell：
> 在 Windows 上，打开 Intel 编译器命令提示符。命令提示符的路径将类似于以下内容。（确切的名称和菜单项会因您安装的 Parallel Studio 和 Visual Studio 版本而异。）
开始 → 所有程序 → Intel Parallel Studio XE 2011 → 命令提示符 → Intel64 Visual Studio 模式
> 在 Linux 上，确保编译器变量已加载：
$ source /opt/intel/bin/compilervars.sh intel64
如果您运行的是 32 位操作系统，传递给 compilervars.sh 文件的参数应为 ia32。

### 构建和运行程序

4. 使用 Intel 编译器构建应用程序 intel.noopt.exe：
> Linux
make clean
make TARGET=intel.noopt CFLAGS= -O0（注意：这是大写字母 'O' 后跟零）
> Windows
nmake clean
nmake TARGET=intel.noopt CFLAGS=/Od

5. 运行程序 intel.noopt.exe 并记录结果。使用最短时间作为基准值。
请注意，如果您的 CPU 支持 Turbo Boost Technology 模式，您可能希望在 BIOS 中禁用它。有关说明，请参阅 PC 的手册。

## 步骤 2：使用常规优化

表 4-3 描述了四个粗粒度优化开关：/O1、/O2、/O3 和 /Ox。这些开关是优化代码的良好起点。每个选项应用的优化程度逐步更加激进。选项 /O1 生成的代码比其他选项更小。当您不带任何开关调用编译器时，编译器默认使用 /O2。

> 值得尝试所有常规选项。有时 /O2 生成的代码比 /O3 更快，偶尔甚至 /O1 生成的代码最快。
