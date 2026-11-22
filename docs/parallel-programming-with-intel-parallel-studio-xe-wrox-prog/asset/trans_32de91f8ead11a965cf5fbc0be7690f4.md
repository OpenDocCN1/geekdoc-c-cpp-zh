

| 目标 | 说明 |
| :--- | :--- |
| <no target> | 构建可执行文件 main.exe。<br>要更改名称，请使用 `TARGET` 标志（例如，`make TARGET=test` 生成文件 `test.exe`）。 |
| benchmark | 调用基准测试。 |
| hotspot | 调用 Amplifier XE 的命令行版本以执行热点分析。 |
| concurrency | 调用 Amplifier XE 的命令行版本以执行并发分析。 |
| datarace | 调用 Inspector XE 的命令行版本以查找数据竞争和死锁。 |
| clean | 删除对象文件和 .exe。 |

## 示例构建

在进行任何构建之前，请务必先调用 `make clean`（对于 Windows，请使用 `nmake clean`）。以下是在 Windows 平台上创建并运行基准测试的示例：

```
>cd 16-1-ORGFILES
>nmake clean
>make benchmark
<... output from compiler here ... (deleted for brevity)>
    main.exe 10000000

Dhrystone Benchmark, Version 2.1 (Language: C)

Program compiled without 'register' attribute

Execution starts, 10000000 runs through Dhrystone
Execution ends

Final values of the variables used in the benchmark:

Int_Glob:                5
  should be:            5
Bool_Glob:              1
  should be:            1
Ch_1_Glob:              A
  should be:            A
Ch_2_Glob:              B
  should be:            B
Arr_1_Glob[8]:          7
  should be:            7
Arr_2_Glob[8][7]:       10000010
should be: Number_Of_Runs + 10
Ptr_Glob->
Ptr_Comp: 5991072
should be: (implementation-dependent)
Discr: 0
should be: 0
Enum_Comp: 2
should be: 2
Int_Comp: 17
should be: 17
Str_Comp: DHRYSTONE PROGRAM, SOME STRING
should be: DHRYSTONE PROGRAM, SOME STRING
Next_Ptr_Glob->
Ptr_Comp: 5991072
should be: (implementation-dependent), same as above
Discr: 0
should be: 0
Enum_Comp: 1
should be: 1
Int_Comp: 18
should be: 18
Str_Comp: DHRYSTONE PROGRAM, SOME STRING
should be: DHRYSTONE PROGRAM, SOME STRING
Int_1_Loc: 5
should be: 5
Int_2_Loc: 13
should be: 13
Int_3_Loc: 7
should be: 7
Enum_Loc: 1
should be: 1
Str_1_Loc: DHRYSTONE PROGRAM, 1'ST STRING
should be: DHRYSTONE PROGRAM, 1'ST STRING
Str_2_Loc: DHRYSTONE PROGRAM, 2'ND STRING
should be: DHRYSTONE PROGRAM, 2'ND STRING
Microseconds for one run through Dhrystone: 0.040
Dhrystones per Second: 25000000.0
```

调用 `nmake benchmark` 完成了两件事：它构建了基准测试，然后运行了基准测试，传入值 100000000，该值用于控制基准测试运行的迭代次数。

基准测试运行后，它会检查各个变量中保存的值是否正确，并打印消息确认其值。显示的最后一条信息是每秒达到了多少个 Dhrystone。

## 向 Dhrystone 循环添加 Amplifier XE API 以添加时间戳

为了更准确地测量基准测试的持续时间，已在活动 16-2 到 16-6 的 `for` 循环中添加了 Amplifier XE API 调用。这使得 Amplifier XE 的数据收集器可以记录两点之间的时间。

```
main()
{
// initialize Amplifier XE frame domain
__itt_domain* pd = __itt_domain_create( " My Domain " );
    pd->flags = 1; // enable domain
    .
    .
    .
    __itt_frame_begin_v3( pd, NULL); // record start
    for( ... )
    { // body of loop
    }
    __itt_frame_end_v3( pd, NULL); // record end
}
```

如果您使用 Windows，以管理员模式运行应用程序可从 Amplifier XE 的收集器获得更准确的计时结果。为此，请以管理员模式打开编译器命令提示符（通过 开始 ▶ 所有程序 ▶ Intel Parallel Studio XE ▶ 命令提示符），如图 16-2 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_502_0.png)

图 16-2: 在 Windows 中以管理员身份打开命令提示符

## 查看结果

要查看热点或并发目标的结果，请使用 Amplifier XE 的 GUI 版本打开结果文件。要查看 datarace 目标的结果，请使用 Inspector XE。您也可以使用命令行版本生成报告。例如，要构建 WRAPEVERYTHING 项目并运行并发分析：

```
>cd 16-5-WRAPEVERYTHING
>nmake concurrency
<... output from compiler here ... (deleted for brevity)>
<
Microsoft (R) Program Maintenance Utility Version 9.00.30729.01
Copyright (C) Microsoft Corporation. All rights reserved.

amplxe-cl -collect concurrency -knob collect-signals=true -follow-child
-mrtc-mode=auto -target-duration-type=short -no-allow-multiple-runs -no-analyze
-system -data-limit=100 -slow-frames-threshold=40 -fast-frames-threshold=100 --
./main.exe 100000000 SILENT
0.9300 Elapsed Secs
Using result path 'C:\dv\CH16\16-5-WRAPEVERYTHING\r000cc'
Executing actions 75 % Generating a report
---
```

| 指标 | 值 |
|---|---|
| 平均并发度 | 12.710 |
| 已用时间 | 1.308 |
| CPU 时间 | 15.551 |
| 等待时间 | 6.228 |
| 正在执行操作 | 100% 已完成 |

请注意，命令行收集器会报告结果存储在哪个目录中：

```
Using result path 'C:\dv\CH16\16-5-WRAPEVERYTHING\r000cc'
```

您可以通过从命令行调用 Amplifier XE 的 GUI 版本来查看结果：

```
amplxe-gui ./r000cc
```

在结果的自底向上视图中，如果按帧域、帧类型、函数或调用堆栈（可从“分组”下拉菜单中选择）对结果进行分组，则可以读取帧时间，如图 16-3 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_503_0.png)

图 16-3: 通过查看帧时间来查看基准测试的时间戳

## 活动 16-1：构建串行版本

在此活动中，您将执行系统范围的分析，以查看程序在您的机器上运行得如何。您可以在 Linux 或 Windows 上运行此活动。

### 构建项目

- 1. 如果您尚未这样做，请下载一份项目文件并导航到 `16-1\ORGFILES` 文件夹：
  
  cd 16-1\ORGFILES

- 2. 编辑 Makefile 以使用正确的包含文件。

### Windows

```
include ..\CONFIG\windows.inc
```

### Linux

```
include ../CONFIG/linux.inc
```

- 3. 构建串行项目：

### Windows

通过选择 开始 ▶ 所有程序 ▶ Intel Parallel Studio XE 2011 ▶ 命令提示符 ▶ Parallel Studio XE ▶ 命令提示符 ▶ <命令提示符> 打开 Parallel Studio XE 命令提示符。确切位置可能会有所不同，具体取决于您安装的 Parallel Studio XE 版本。

```
nmake clean
nmake
```

### Linux

```
make clean
make
```

如果出现构建错误，请编辑步骤 2 中提到的 *.inc 文件，使变量 VTUNEDIR 正确指向您的 Amplifier XE 安装目录。

### 测量性能

- 4. 运行程序并记录达到了多少个 Dhrystone：

### Windows

```
nmake benchmark
```

### Linux

```
make benchmark
```

如果您看到消息“Measured time too small to obtain meaningful results Please increase number of runs”，请编辑 Makefile 并增加分配给变量 LOOPCOUNT 的值。

## 并行化 C 版本

在本节中，基准测试的原始 C 代码使用 OpenMP 进行并行化。您可以在活动 16-2 和 16-3 中构建完成的版本。进行了两次并行化尝试：

- 第一次尝试着重于同步对共享变量的所有访问。
- 第二次尝试复制全局变量，以便每个运行线程都有自己的线程特定副本。

在深入研究每次尝试之前，最好先找出需要修复多少个数据竞争。您可以通过使用 `#pragma omp parallel for` 构造将基准测试的 `for` 循环并行化，然后运行 Inspector XE 来找出存在多少个数据竞争。

图 16-4 显示了使用这种简单的并行化步骤生成的数据竞争列表。该程序有 18 个数据竞争，还有一个未处理的异常。对于如此小的程序来说，似乎有相当多的工作要做！

![](img/6cf231bd95f5ddb5207149d4a602ff55_505_0.png)

图 16-4: Inspector XE 显示要修复的数据竞争

### 尝试一：同步共享变量访问

在第一次尝试中，基准测试分三步变为并行，如图 16-5 所示。您可以在活动 16-1 中查看这些代码更改的结果。

- 1. 通过添加 `#pragma omp parallel for` 循环使主循环并行化。

