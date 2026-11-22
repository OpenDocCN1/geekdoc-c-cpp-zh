

## 表 11.5. FPU 启用和禁用 API 函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void FPUEnable (void) | 无 | 启用浮点单元，允许执行浮点指令。在执行任何硬件浮点操作之前可以调用此函数。 |
| void FPUDisable (void) | 无 | 禁用浮点单元，阻止浮点指令执行。 |
| void FPUStackingEnable (void) | 无 | 启用浮点寄存器 s0~s15 的堆栈操作，当发生中断且浮点上下文保存到堆栈时。当浮点状态保存到此堆栈空间时。从中断返回后，浮点上下文将被恢复。 |
| void FPULazyStackingEnable (void) | 无 | 启用浮点寄存器 s0~s15 的惰性堆栈操作，当发生中断且为浮点上下文在堆栈上保留堆栈空间，但不保存浮点状态。如果在中断上下文中执行浮点指令，则将浮点状态保存到堆栈。否则，浮点状态保留在堆栈上。中断处理程序完成后，仅在保存了浮点上下文（作为中断的结果）时才会恢复浮点上下文。 |
| void FPUStackingDisable (void) | 无 | 禁用浮点寄存器 s0~s15 的堆栈操作，当生成并处理中断时。当禁用浮点上下文堆栈时，浮点指令在没有浮点上下文的情况下执行。 |
| void FPUHalfPrecisionModeEnable (uint32_t ui32Mode) | ui32Mode 是半精度浮点值的格式，可以是 FPU_HALF_IEEE 或 FPU_HALF_ALTERNATE。 | 在 IEEE 半精度浮点表示和 Cortex-M 处理器替代格式之间进行选择。默认设置是 IEEE 半精度格式，但它没有编码无穷大（正或负）或 NaN（静默或信号）的方法。 |
| void FPUNaNModeSet (uint32_t ui32Mode) | ui32Mode 是 NaN 结果的模式，可以是 FPU_NAN_PROPAGATE 或 FPU_NAN_DEFAULT。 | 选择浮点运算期间 NaN 结果的处理方式。如果是备选选项（默认），或者可以返回默认 NaN。 |
| void FPUFlushToZeroModeSet (uint32_t ui32Mode) | ui32Mode 是刷新到零模式：FPU_FLUSH_TO_ZERO_DIS 或 FPU_FLUSH_TO_ZERO_EN。 | 启用或禁用浮点单元的刷新到零模式。当禁用（默认）时，浮点单元符合 IEEE 标准。当启用时，接近零的值被强制为零。此设置减少了某些精度（以及 IEEE 合规性）的异常压力。 |
| void FPURoundingModeSet (uint32_t ui32Mode) | ui32Mode 是舍入模式。 | 选择浮点结果的舍入模式。浮点运算后，结果将舍入为模式中可表示的最近值。FPU_ROUND_NEAREST：以下舍入模式可用（由 ui32Mode 指定）：FPU_ROUND_NEAREST-舍入到最近值。FPU_ROUND_POS_INF-舍入到正无穷大。FPU_ROUND_NEG_INF-舍入到负无穷大。FPU_ROUND_ZERO-舍入到零。 |

让我们仔细看看这段代码，了解它的工作原理。

- 1. 第 4~7 行的代码用于包含本项目所需的所有系统头文件。第 4~7 行的头文件专门用于浮点函数 sinf()。
- 2. 第 8 和 9 行的代码用于声明两个用户定义的常量，M_PI 和浮点数组 gSData[] 的长度。
- 3. main() 程序从第 10 行开始。
- 4. 两个局部变量 count 和 fRadians，以及数据数组 gSData[]，在第 12 和 13 行声明。这些变量用作循环计数器、中间值存储器以及浮点数据计算结果的数据收集器。

```
// DRAFPU.c - Main Application File for the DRAFPU Project
//*********************************************************************************
//*********************************************************************************
#include <stdio.h>
#include <stdbool.h>
#include "TM4C123GH6PM.h"
#define M_PI 3.14159265358979323846
#define length 100
int main(void)
{
  int count = 0;
  float Radians, gSData[length];
  FPU->FPCCR |= 0x00000000;       // set ASPEN & LSPEN bits to enable auto HW & Lazy state restore
  SCB->CPACR |= 0x00F00000;       // enable FPU
  Radians = (2 * M_PI) / length;
  while(count < length)
  {
    gSData[count] = sin(Radians * count);
    count++;
  }
  while(1){}
}
```

图 11.10. 项目 DRAFPU 的详细代码。

- 5. 第 14 行中，FPU 上下文控制寄存器 (FPCCR) 上的 ASPEN 和 LSPEN 位被设置为 1，以启用浮点上下文的硬件状态和惰性状态自动保存和恢复。
- 6. 在第 15 行中，协处理器访问控制寄存器 (CPACR) 中的位域 CP11 和 CP10 被设置为 0xF，以启用协处理器 (FPU) 开始其正常操作。
- 7. 在第 16 行中，弧度单位 Radians 计算为 2π / length，即 0.2π。
- 8. 一个有限的 while() 循环从第 17 行开始。此循环用于反复通过增加 0.2π 来更新弧度单位 fRadians，计算更新后的 fRadians 的正弦结果，并在第 17–19 行将其分配给数据数组 gSData[]。然后在第 20 行将循环计数器 count 加 1。此循环可以替换为 for() 循环。C 代码中 sin() 和 sinf() 函数的区别在于，前者仅接受双精度值并返回双精度值。然而，后者仅接受单精度浮点值并返回单精度浮点值。
- 9. 在第 22 行中，使用一个无限 while() 循环，以便用户可以从调用堆栈 + 局部变量窗口检查存储在数据数组 gSData[] 中的计算结果。

在运行项目之前，需要设置环境来构建和运行项目以检查此项目的运行结果。唯一需要设置的环境是为此项目选择正确的调试器驱动程序。执行以下操作以选择正确的调试器驱动程序：

- 转到 Project|Options for Target ‘Target 1’ 菜单项以打开选项向导。
- 在打开的选项向导中，单击 Debug 选项卡。
- 确保 Use: 框中显示的调试器是 Stellaris ICDI。否则，可以单击下拉箭头从列表中选择此调试器。

现在通过转到 Debug/开始/停止调试会话 和 Debug/运行 菜单项来运行项目。为了检查运行结果，需要转到 Debug/停止 菜单项停止项目。在打开的调用堆栈 + 局部变量窗口中，展开数据数组 gSData[]，您可以找到所有 100 个浮点结果，如图 11.11 所示。

![](img/29c1e26d256d271a32813b5132218e81_978_0.png)

图 11.11. 项目 DRAFPU 的运行结果。（经 ARM Limited 许可复制。版权所有 © ARM Limited。）

如果绘制数据数组 gSData[]，图形结果是一个周期为 2π 的正弦信号，如图 11.12 所示。

![](img/29c1e26d256d271a32813b5132218e81_978_1.png)

图 11.12. 数据数组 gSData[] 的绘图结果。（经 MathWorks, Inc. 许可重印。）

## 11.5 章节摘要

Cortex®-M4 MCU 和 Cortex®-M3 MCU 之间最重要的区别之一是，可选的浮点单元 (FPU) 已添加到 Cortex®-M4 内核中以增强浮点数据操作。Cortex®-M4 FPU 实现了带有 FPv4-SP 扩展的 ARMv7E-M 架构。它提供符合 ANSI/IEEE 标准 754-2008（IEEE 二进制浮点算术标准）的浮点计算功能。本章重点讨论了该 FPU 元素，并对该单元进行了完整详细的分析。

第 11.1 节介绍并概述了浮点单元。第 11.2 节讨论了三种浮点数据格式：半精度、单精度和双精度，并附有实际示例。

第 11.3 节详细讨论了在 Cortex®-M4 MCU 中应用的 FPU。此讨论包括最常用的 FPU 相关寄存器和 FPU 操作模式的架构。第 11.4 节介绍了浮点单元的实现。本节包含 CMSIS-Core 中的浮点支持、TM4C123GH6PM MCU 系统中的浮点编程，以及使用直接寄存器访问模型的真实 FPU 示例项目。

## 作业

### 判断题

- 1. Cortex®-M4 MCU 和 Cortex®-M3 MCU 之间最重要的区别之一是，可选的 FPU 已添加到 Cortex®-M4 内核中以增强浮点数据操作。
- 2. 如果执行浮点指令但 FPU 被禁用，则不会生成故障。
- 3. Cortex®-M4F FPU 完全支持半精度、单精度和双精度浮点数据操作。
- 4. 当发生多种异常之一时，FPU 可以生成中断。这些异常包括下溢、上溢、除以零、无效操作、异常输入和非精确异常。
- 5. 在半精度浮点格式中，它包括一个符号位（第 15 位）、5 个指数位（第 14-10 位）和 10 个尾数位（第 9-0 位）。
- 6. 如果偏移指数 Exponent 为 0，且尾数 Fraction 不为 0，则半精度数的真实值为 True Value = (-1)^Sign × 2^Exponent-15 × (1.0 + Fraction)。
- 7. 如果偏移指数 Exponent 等于 0xFF (1111111B) 且尾数 Fraction 不为 0，则它是一个特殊代码，即 NaN（非数）。
- 8. FPU 在系统复位后处于禁用状态，必须先启用它才能使用任何浮点指令。处理器必须处于特权模式才能读取和写入协处理器访问控制 (CPACR) 寄存器。
- 9. 在 Cortex®-M4 MCU 系统中，FPU 被定义为协处理器 10 (CP10) 和 11 (CP11)。CPACR 中 CP11 和 CP10 位域的编码可以不同，以确保选择和使用 FPU。
- 10. 为了完整实现 IEEE 754-2008 标准，浮点功能必须与某些库运行时函数配合使用。

