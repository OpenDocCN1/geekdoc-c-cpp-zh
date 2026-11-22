

## 示例应用程序

第6章末尾的清单6-1中的代码会生成一张Mandelbrot分形的黑白图片。该图片以PPM文件形式存储，可以使用任何PPM查看器查看。如果你没有查看器，可以尝试IrfanView（www.irfanview.com）。

清单6-1分为以下文件：

- main.cpp — 程序的入口点
- mandelbrot.cpp — 计算分形
- mandelbrot.h — 包含多个定义和原型
- ppm.cpp — 将分形打印到PPM文件
- wtime.c — 用于测量应用程序运行时间的实用程序

运行示例应用程序时，屏幕上会显示以下简单文本：

```
calculating...
printing...
Time to calc ... 3.707
Time to print ... 7.548
Time (Total) ... 11.25
```

图6-1显示了运行应用程序生成并使用IrfanView查看的default.ppm文件。

表6-1显示了使用Intel编译器构建的程序的运行结果，使用的选项为/O2（针对速度优化）和/Qipo（启用过程间优化）。结果是在Intel Xeon工作站上运行五次的最佳结果，该工作站配备Intel Xeon CPU X5680 @ 3.33 GHz（两个处理器，总共支持24个硬件线程）。

![](img/95510668a15e5b51abb9eb70491c7c24_190_0.png)

### 图6-1：Mandelbrot应用程序的输出

### 表6-1：运行示例应用程序所需时间

| 函数 | 时间 |
|---|---|
| 计算 | 3.433 |
| 打印 | 2.206 |
| 总计 | 5.638 |

## 活动6-1：构建示例应用程序

在本活动中，你将构建并运行Mandelbrot程序。

- 1. 复制清单6-1中的源代码，并将每个脚本放在单独的文件中。
- 2. 打开Intel Parallel Studio XE命令提示符。
- 3. 使用以下命令构建程序：

```
icl /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-1.exe
```

- 4. 运行你刚刚创建的程序并记录所用时间。

```
6-1.exe
```

- 5. 使用PPM查看器检查生成的default.ppm文件。

## Linux用户说明

本章的所有活动都可以在Linux平台上进行，但你需要使用Linux编译器icc代替icl。你还需要按照“Linux用户说明”部分中的说明查找等效的Linux编译器选项。

## 加载编译器和Amplifier XE

要使Parallel Studio XE工具在shell中可用，请加载以下脚本（或将命令添加到你的.bash_profile中）：

```
source /opt/intel/composerxe/bin/compilervars.sh intel64
source /opt/intel/vtune_amplifier_xe/amplxe-vars.sh
source /opt/intel/inspector_xe/inspxe-vars.sh
```

这假设你已将Parallel Studio XE安装在默认位置。

## 查看PPM文件

你的Linux系统应该已安装默认的PPM查看器，例如gthumb、eog或gwenview。

## 使用Intel编译器进行热点分析

一个鲜为人知的秘密是，Intel编译器拥有自己的性能分析器和查看器。这些是与Amplifier XE不同的产品，依赖于编译器对你的代码进行插桩。

使用性能分析器和查看器，你可以：

- 分析函数
- 分析循环
- 在独立查看器中查看输出
- 从文本文件读取结果

## 性能分析步骤

图6-2显示了对应用程序进行性能分析的步骤：

- 1. 使用/Qprofile-functions和/Qprofile-loops选项编译源代码。编译器会为每个循环和每个函数添加额外代码进行插桩，以跟踪它们每次被使用的情况。
- 2. 运行程序。这会为每个性能分析生成一个文本文件（带有.dump扩展名）和一个XML文件。
- 3. 使用命令loopprofileviewer查看结果，并传入刚刚生成的XML文件名。

![](img/95510668a15e5b51abb9eb70491c7c24_192_0.png)

### 图6-2：使用Intel编译器查找热点

如果你不想使用性能分析查看器或XML，可以从.dump文件中读取结果。你可以通过将INTEL_LOOP_PROF_XML_DUMP环境变量设置为零来禁用XML文件的生成。表6-2列出了控制性能分析的选项。

### 表6-2：控制性能分析的选项

| 选项 | 参数 |
| :--- | :--- |
| /Qprofile-functions | 无 |
| /Qprofile-loops:<arg> | 内层、外层、全部 |
| /Qprofile-loops-report:<arg> | 1或2（次数，或次数和计数） |

## 内联：我的符号在哪里？

在启用过程间优化（IPO）或内联进行热点分析时，某些函数会被内联，在热点分析中不可见。以下是三种可用于获得更好可见性的不同策略：

- > 不要使用IPO。你可以使用编译器选项/Qipo-将其禁用。
- > 使用/Ob0或/Ob1选项禁用内联。
- > 使用/Qopt-report-phase ipo_inl选项获取内联函数列表，以便你可以手动重建调用树。

请注意，前两个选项可以提高可见性，但可能会对性能产生不利影响。

## 示例会话

以你现在应该已经熟悉的Mandelbrot程序为例，以下是性能分析步骤和生成的输出说明。你可以在活动6-2中亲自尝试。

- 1. 程序使用优化级别/O2进行编译：

```
icl /Qi /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o m1.exe \
/Qprofile-functions /Qprofile-loops:all /Qprofile-loops-report:2
```

/Qprofile-functions选项告诉编译器对函数进行性能分析。/Qprofile-loops选项告诉编译器对内层循环和外层循环都进行性能分析。/Qprofile-loops-report选项选择报告应包含的详细级别；指定2告诉编译器报告循环时间和迭代次数。

- 2. 运行程序会给出通常的输出：

```
C:\>m1.exe
calculating...
printing...
Time to print ... 3.707
Time to print ... 7.7548
Time (Total) ... 11.25
```

程序运行结束后，目录中将包含以下文件：

```
C:\>dir /b
default.ppm
loop_prof_1317923290.xml
loop_prof_funces_1317923290.dump
loop_prof_loops_1317923290.dump
m1.exe
m1.ilk
m1.pdb
main.cpp
main.obj
mandelbrot.cpp
mandelbrot.h
mandelbrot.obj
mandelbrot.obj
ppm.cpp
ppm.obj
vc90.pdb
```

XML和dump文件的名称会附加时间戳。

- 3. 调用查看器时，传入XML文件名：

```
loopprofileviewer loop_prof_1317923290.xml
```

（Linux用户：loopprofileviewer.sh或loopprofileviewer.csh）

图6-3显示了查看器中显示的结果。顶部结果集是函数性能分析，底部结果集是循环性能分析。你可以通过单击列顶部对结果进行排序。还有一个按阈值过滤显示内容的功能。例如，你可以选择仅显示前10%的热点。

![](img/95510668a15e5b51abb9eb70491c7c24_194_0.png)

### 图6-3：独立循环性能分析查看器

### 表6-3：启用内联的循环性能分析结果

| 函数 | 循环 | 时间百分比 | 自身时间百分比 | 循环条目数 | 最小迭代次数 | 平均迭代次数 | 最大迭代次数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| main | mandelbrot.cpp:19 | 54.80 | 54.80 | 16,777,216 | 3 | 53 | 501 |
| WriteMandelbrot | ppm.cpp:12 | 43.80 | 2.60 | 4,096 | 4,096 | 4,096 | 4,096 |
| std::operator<< | ostream:810 | 53.30 | 1.40 | 50,331,648 | 1 | 1 | 1 |
| main | mandelbrot.cpp:32 | 1.10 | 1.00 | 4,096 | 4,096 | 4,096 | 4,096 |

### 表6-4：禁用内联的循环性能分析结果

| 函数 | 循环 | 时间百分比 | 自身时间百分比 | 循环条目数 | 最小迭代次数 | 平均迭代次数 | 最大迭代次数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CalcMandelbrot | mandelbrot.cpp:19 | 28.30 | 28.80 | 16,777,216 | 3 | 53 | 501 |
| WriteMandelbrot | ppm.cpp:12 | 69.10 | 1.20 | 4,096 | 4,096 | 4,096 | 4,096 |
| Mandelbrot | mandelbrot.cpp:32 | 30.70 | 0.90 | 4,096 | 4,096 | 4,096 | 4,096 |
| std::operator<< | ostream:810 | 0.60 | 0.70 | 50,331,648 | 1 | 1 | 1 |

