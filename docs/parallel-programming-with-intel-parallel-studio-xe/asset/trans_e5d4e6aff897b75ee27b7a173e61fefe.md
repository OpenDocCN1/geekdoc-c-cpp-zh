

- 检测栈访问上的数据竞争 — 检测栈上变量的数据竞争。
- 删除重复项 — 取消选中时，在时间轴上报告所有检测到的错误实例。开销低。
- 延迟内存检查 — 直到第二个线程访问才为给定块分配影子内存。
- 首次访问时保存栈 — 尽可能报告所有参与数据竞争的线程的信息。开销高。
- 分配时保存栈 — 识别参与数据竞争的动态分配内存对象的分配位置。开销中等。

## 源代码

清单 8-4 包含一个带有线程错误的程序，用于活动 8-1、8-2 和 8-3。清单 8-5 包含一个带有内存错误的程序，用于活动 8-4。

![](img/95510668a15e5b51abb9eb70491c7c24_280_0.png)

```
LISTING 8-4: A program with threading errors
1: #include <stdio.h>
2: #include <omp.h>
3: static long num_steps = 10000 * 4;
4: double step;
5: double gsum1;
6: double gsum2;
7: void SafeAdd(double sum1, double sum2, omp_lock_t &lock1, omp_lock_t &lock2 )
8: {
9: // lock gsum1 and update
10: omp_set_lock( &lock1 );
11: gsum1 += sum1;
12: // lock gsum2 and update
13: omp_set_lock( &lock2 );
14: gsum2 += sum2;
15: omp_unset_lock( &lock2 );
16: omp_unset_lock( &lock1 );
17: }
18:
19: int main()
20: {
21: int i;
22: double x1,x2;
23: omp_lock_t lock1, lock2;
24: gsum1=0.0;
25: gsum2=0.0;
26: omp_init_lock(&lock1);
27: omp_init_lock(&lock2);
28: printf("Calculating PI ...\n");
29: step = 1.0/(double) num_steps;
30: for (i=0;i < num_steps; i+=4)
```

### 清单 8-4（续）

```
33: {
34:     double sum1,sum2;
35:     #pragma omp parallel sections
36:     {
37:         #pragma omp section
38:         {
39:             // calculate first bar
40:             x1 = (i + 0.5)*step;
41:             x1*=x1;
42:             sum1 = 4.0/(1.0+x1);
43:         }
44:         // calculate second bar
45:         x2 = (i + 1.5)*step;
46:         x2*=x2;
47:             sum2 = 4.0/(1.0+x2);
48:         SafeAdd(&sum1,sum2,lock1,lock2);
49:     }
50:     #pragma omp section
51:     {
52:         // calculate third bar
53:         x1 = (i + 2.5)*step;
54:         x1*=x1;
55:         sum1 = 4.0/(1.0+x1);
56:     }
57:     // calculate fourth bar
58:         x2 = (i + 3.5)*step;
59:         x2*=x2;
60:     sum2 = 4.0/(1.0+x2);
61:     SafeAdd(&sum1,sum2,lock2,lock1);
62:     }
63: }
64: }
66:     // calc value of pi
67:     double pi = step * (gsum1+gsum2);
68:     printf("pi = %.21f\n",pi);
69:     omp_destroy_lock( &lock1 );
70:     omp_destroy_lock( &lock2 );
71: }
```

代码片段 Chapter8/pi.cpp

### 清单 8-5：带有内存错误的程序

```
1: #include <stdio.h>
2: #include <stdlib.h>
3: #ifdef __WINDOWS__
4: #include <windows.h>
5: #endif
6: #include <omp.h>
7:
8: #define STORESIZE 1000
9: int main( void )
10: {
11:     int i, j;
12:     int * ptr_begin_space;
13:     int * ptr_another_space;
14:     int * ptr = NULL;
15:     #ifdef __WINDOWS__
16:     HGDIOBJ hDefpen;
17:     #endif
18:
19:     printf( "Detecting Memory Errors\n\n" );
20:     for( i=0; i<1; i++ )
21:     {
22:         #ifdef __WINDOWS__
23:         hDefpen = CreatePen( PS_SOLID, 1, RGB( 255, 255, 255 ) );
24:         #endif
25:
26:         ptr_begin_space = (int *)calloc( STORESIZE, sizeof(int) );
27:         if( ptr_begin_space == NULL )
28:             printf( "Unable to allocate space on iteration %d\n", i );
29:         else
30:         {
31:             for( j=0; j<STORESIZE; j++ )
32:                 *(ptr_begin_space+j) = j;
33:         }
34:
35:         ptr_another_space = (int *)calloc( STORESIZE, sizeof(int) );
36:         if( ptr_another_space == NULL )
37:             printf( "Unable to allocate space on iteration %d\n", i );
38:         else
39:         {
40:             for( j=0; j<STORESIZE+1; j++ )
41:             {
42:                 ptr_another_space[j] = j;
43:             }
44:         }
45:         free( ptr_another_space );
46:         *ptr_another_space = 7;
47:         free( ptr_another_space );
48:         *ptr = 5;
49:     }
50:     return 0;
51: }
```

代码片段 Chapter8/MemoryErrors.cpp

## 摘要

消除程序中的死锁和数据竞争等并行类型错误一直是一个主要问题。随着程序变得越来越复杂，查找和消除此类问题的能力变得更加困难。此外，运行并行并发代码时还可能产生各种额外问题，必须加以克服。解决这些问题的最大障碍是首先找到它们。许多问题在操作上可能非常微妙，仅在理想情况下才会出现。能够查找所有这些类型错误的软件工具变得非常宝贵。

Intel Parallel Inspector XE 是一款复杂且多功能的工具，能够查找并行和串行程序中广泛的潜在问题。其灵活性和结果呈现方式使其成为开发人员的强大工具。本章仅演示了 Inspector XE 的部分功能。第三部分的案例研究将进一步扩展这些功能。

下一章展示如何使用 Amplifier XE 调整程序中的并行性。

![](img/95510668a15e5b51abb9eb70491c7c24_284_0.png)

## 调整并行应用程序

### 本章内容

- 使用 Amplifier XE 对并行程序进行性能分析
- 五个调整步骤
- 使用 Intel Software Autotuning Tool

第 6–8 章介绍了使代码并行化的前三个步骤——分析、实现和调试。本章讨论最终挑战——调整并行应用程序，使其负载均衡并高效运行。

本章首先介绍如何使用 Amplifier XE 检查并行程序的并发性，然后展示如何检测和调整任何同步问题。本章最后介绍实验性的 Intel Software Autotuning Tool (ISAT)。

注意，本章中的所有屏幕截图和说明均基于 Windows® XE；不过，您也可以在 Linux 上进行动手活动。

### 简介

Amplifier XE 提供两种预定义的分析类型，帮助调整并行应用程序：

- 并发分析 — 使用此功能可以找出正在使用哪些逻辑 CPU，发现并行性在何处产生同步开销，并确定可进一步并行化的潜在候选项。
- 锁和等待分析 — 使用此功能可以确定应用程序在何处等待同步对象或 I/O 操作，并发现这些等待如何影响程序性能。

在本章中，您将使用并发分析作为并行调整的主要手段。如果程序有大量同步事件，您可能会发现锁和等待分析很有用。由于这两种分析类型都在用户模式下运行，您可以在 Intel 和非 Intel 处理器上使用它们。

图 9-1 显示了本章中执行的不同调整步骤。在开始调整并行应用程序之前，您应该已经修复了所有数据竞争和死锁（请参阅第 8 章，“检查错误”）。

![](img/95510668a15e5b51abb9eb70491c7c24_285_0.png)

### 定义基准线

进行任何性能调整的第一步是创建一个用于比较的基准线。理想情况下，基准测试每次运行都应给出相同的结果；否则，很难确定性能改进并非仅仅是由于程序或系统的某些随机行为。

#### 确保一致性

如果您测试的程序结果差异很大，请尝试以下操作：

- 在计算机 BIOS 中关闭 Turbo Boost、SpeedStep 和超线程（但不要关闭多核支持）。这些选项可能导致程序每次运行之间出现巨大差异。有关此问题的更多讨论，请参见第 4 章，“生成优化代码”。完成性能调整后，请记住重新打开这些功能。
- 如果可能，禁用任何防病毒软件。如果不可能，则在每次重建后运行程序两次。通常，防病毒软件只会在程序首次运行时启动。
- 多次运行程序，并对任何计时值取平均结果。

