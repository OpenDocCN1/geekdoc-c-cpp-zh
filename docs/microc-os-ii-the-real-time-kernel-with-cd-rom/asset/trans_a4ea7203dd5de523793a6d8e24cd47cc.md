

## 表 15.1 用于编译端口和示例的编译器选项。

| 选项（即，设置） | 描述 |
|---|---|
| -l | 生成 80186 代码 |
| -B | 编译并调用汇编器 |
| -c | 编译为 .OBJ |
| -d | 合并重复字符串 |
| -f287 | 使用 FPU 硬件指令 |
| -G | 选择针对速度的代码 |
| -I | 编译器包含文件路径为 C:\BC45\INCLUDE |
| -k- | 标准堆栈帧 |
| -L | 编译器库路径为 C:\BC45\LIB |
| -ml | 大内存模型 |
| -N- | 不检查堆栈溢出 |
| -n..\obj | 放置目标文件的路径为 ..\OBJ |
| -O | 优化跳转 |
| -Ob | 死代码消除 |
| -Oe | 全局寄存器分配 |
| -Og | 全局优化 |
| -Oi | 内联展开常见内置函数 |
| -Ol | 循环优化 |
| -Om | 不变式代码外提 |
| -Op | 副本传播 |
| -Ov | 归纳变量 |
| -v | 启用源代码调试 |
| -vi | 启用内联展开 |
| -wpro | 错误报告：调用没有原型的函数 |
| -Z | 禁止冗余加载 |

表 15.2 显示了命令行上提供的 Borland Turbo Assembler v4.0 选项（即，标志）。这些设置用于汇编 OS_CPU_A.ASM。

### 表 15.2 用于汇编 .ASM 文件的汇编器选项。

| 选项（即，设置） | 描述 |
|---|---|
| /MX | 全局符号区分大小写 |
| /ZI | 完整调试信息 |
| /O | 生成覆盖代码 |

## 15.01 目录和文件

随附光盘中提供的安装程序会在硬盘上安装适用于 Intel 80x86（实模式，带 FPU 支持的大模型）的端口。端口位于
\SOFTWARE\uCOS-II\Ix86L-FP\BC45
目录下。目录名称代表 Intel 80x86 实模式、带硬件浮点指令的大模型，并位于 Borland C++ v4.5x 目录中。该端口的源代码位于以下文件中：OS_CPU.H、OS_CPU_C.C 和 OS_CPU_A.ASM。

## 15.02 INCLUDES.H

清单 15.1 显示了此 80x86 端口的 INCLUDES.H 内容。它与第 14 章中使用的相同。INCLUDES.H 并不真正属于端口的一部分，但在此处描述是因为编译端口文件需要它。

### 清单 15.1 INCLUDES.H

```
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>
#include <conio.h>
#include <dos.h>
#include <math.h>
#include <setjmp.h>

#include "os_cpu.h"
#include "os_cfg.h"
#include "ucos_ii.h"
#include "pc.h"
```

## 15.03 OS_CPU.H

OS_CPU.H 包含特定于处理器和实现的 #define 常量、宏和 typedef。80x86 端口的 OS_CPU.H 如清单 15.2 所示。OS_CPU.H 的大部分内容与第 14 章的 OS_CPU.H 相同。

### 清单 15.2 OS_CPU.H

```
#ifdef OS_CPU_GLOBALS
#define OS_CPU_EXT
#else
#define OS_CPU_EXT extern
#endif

typedef unsigned char BOOLEAN;
typedef unsigned char INT8U;
typedef signed char INT8S;
typedef unsigned int INT16U;
typedef signed int INT16S;
typedef unsigned long INT32U;
typedef signed long INT32S;
typedef float FP32;
typedef double FP64;

typedef unsigned int OS_STK;
typedef unsigned short OS_CPU_SR;
```

### 15.03.01 OS_CPU.H，数据类型

- L15.2(1) 如果查阅 Borland 编译器文档，您会发现 int 和 short 为 16 位，而 long 为 32 位。

- L15.2(2) 包含浮点数据类型是因为假设您在任务中执行浮点运算。但是，µC/OS-II 本身不使用浮点数。

- L15.2(3) 在实模式下运行的 80x86 处理器的堆栈项宽度为 16 位；因此，OS_STK 相应地声明。由于此端口，堆栈宽度不会更改。所有任务堆栈都必须使用 OS_STK 作为数据类型来声明。

- L15.2(4) 在实模式下运行的 80x86 处理器上的状态寄存器（也称为处理器标志）宽度为 16 位。仅当 OS_CRITICAL_METHOD 设置为 3 时才使用 OS_CPU_SR 数据类型，而此端口并未设置为 3。我仍然包含了 OS_CPU_SR 数据类型，以防您使用不同的编译器并需要使用 OS_CRITICAL_METHOD #3。

### 15.03.02 OS_CPU.H，OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()

### 清单 15.2 OS_CPU.H。（续）

```
#define OS_CRITICAL_METHOD 2
#define OS_ENTER_CRITICAL() asm {PUSHF; CLI}
#define OS_EXIT_CRITICAL() asm POPF
```

L15.2(5) 对于此端口，首选的临界方法是第二种，因为它直接由编译器支持。

L15.2(6) OS_ENTER_CRITICAL() 通过将中断禁用状态保存到堆栈中，然后禁用中断来实现。在 80x86 上，通过执行 PUSHF 指令，然后执行 CLI 指令来完成此操作。OS_EXIT_CRITICAL() 只需执行 POPF 指令即可恢复处理器 SW 寄存器的原始内容。

### 15.03.03 OS_CPU.H，堆栈增长

### 清单 15.2 OS_CPU.H。（续）

```
#define OS_STK_GROWTH 1
```

L15.2(7) 80x86 处理器上的堆栈从高内存向低内存增长，这意味着 OS_STK_GROWTH 必须设置为 1。

### 15.03.04 OS_CPU.H，OS_TASK_SW()

### 清单 15.2 OS_CPU.H。（续）

```
#define uCOS 0x80
#define OS_TASK_SW() asm INT uCOS
```

L15.2(9) 要切换上下文，OS_TASK_SW() 需要模拟一个中断。80x86 提供 256 个软件中断来完成此模拟。ISR（也称为异常处理程序）必须向汇编语言函数 OSCtxSw()（参见 OS_CPU_A.ASM）传递控制。因此，我们需要确保向量 0x80 处的指针指向 OSCtxSw()。

L15.2(8) 我在 PC 上测试了代码，并决定使用中断号 128（0x80）。

### 15.03.05 OS_CPU.H，时钟频率

我还决定（有关更多详细信息，请参见第 14 章）将 PC 的时钟频率从标准的 18.20648Hz 更改为 200Hz（即，每次时钟中断间隔 5ms）。

### 清单 15.2 OS_CPU.H（续）

```
OS_CPU_EXT INT8U OSTickDOSCtr; (10)
```

L15.2(10) 此语句声明一个 8 位变量（OSTickDOSCtr），用于跟踪时钟被调用的次数。每第 11 次时，会调用 DOS 时钟处理程序。OSTickDOSCtr 在 OS_CPU_A.ASM 中使用，且仅适用于 PC 环境。

### 15.03.06 OS_CPU.H，浮点函数

此端口定义了三个特定于 80x86 浮点功能的特殊函数。换句话说，我必须向端口添加三个新函数来处理浮点硬件。

### 清单 15.2 OS_CPU.H（续）

```
void OSFPInit(void); (11)
void OSFPRestore(void *pblk); (12)
void OSFPSave(void *pblk); (13)
```

L15.2(11) 已添加一个函数来初始化此端口中描述的浮点处理机制。

L15.2(12) 当任务被切换入时，调用 OSFPRestore() 以检索浮点寄存器的值。OSFPRestore() 实际上是用汇编语言编写的，因此位于 OS_CPU_A.ASM 中。

L15.2(13) 当任务被挂起时，调用 OSFPSave() 以保存浮点寄存器的当前值。OSFPSave() 也用汇编语言编写，并位于 OS_CPU_A.ASM 中。

## 15.04 OS_CPU_C.C

如第 13 章和第 14 章所述，µC/OS-II 端口要求您编写十个相当简单的 C 函数：

- OSTaskStkInit()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskSwHook()
- OSTaskIdleHook()
- OSTaskStatHook()
- OSTimeTickHook()
- OSInitHookBegin()
- OSInitHookEnd()
- OSTCBInitHook()

µC/OS-II 本身只需要 OSTaskStkInit()。其他九个函数必须声明，但不需要包含任何代码。但是，此端口使用 OSTaskCreateHook()、OSTaskDelHook()、OSTaskSwHook() 和 OSInitHookEnd()。
应将 #define 常量 OS_CPU_HOOKS_EN（参见 OS_CFG.H）设置为 1。

### 15.04.01 OSTaskStkInit()

此函数由 OSTaskCreate() 和 OSTaskCreateExt() 调用，与第 14.04.01 节中介绍的 OSTaskStkInit() 相同。您可能记得，OSTaskStkInit() 被调用以初始化任务的堆栈帧，使其看起来就像刚刚发生了中断，并且所有处理器整数寄存器都已压入其中。图 15.2（与图 14.3 相同）显示了 OSTaskStkInit() 放置在正在创建的任务堆栈上的内容。请注意，该图显示的不是调用 OSTaskStkInit() 的代码的堆栈帧，而是正在创建的任务的堆栈帧。此外，堆栈帧仅包含整数寄存器的内容，不包含任何关于浮点寄存器的信息。我将稍后讨论我们如何处理 FPU 寄存器。

### 图 15.2 通过堆栈传递 pdata 进行堆栈帧初始化。

![](img/48effe1f78ef38c2e815fdb3029fd137_413_0.png)

