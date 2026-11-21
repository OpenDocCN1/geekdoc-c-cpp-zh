

## 14.02 INCLUDES.H

INCLUDES.H 是一个主包含文件，位于所有 .c 文件的开头。INCLUDES.H 允许你的项目中的每个 .c 文件在编写时无需关心实际需要哪个头文件。使用主包含文件的唯一缺点是，INCLUDES.H 可能包含与正在编译的实际 .c 文件无关的头文件，并且编译过程可能需要更长时间。这些不便之处通过代码可移植性得以弥补。你可以编辑 INCLUDES.H 以添加自己的头文件，但你的头文件应添加到列表末尾。清单 14.1 显示了 80x86 移植版的 INCLUDES.H 内容。

INCLUDES.H 实际上并不是移植版的一部分，但在此处描述是因为编译移植版文件需要它。

### 清单 14.1 INCLUDES.H.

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

## 14.03 OS_CPU.H

OS_CPU.H 包含与处理器和实现相关的 #define 常量、宏和 typedef。80x86 移植版的 OS_CPU.H 如清单 14.2 所示。

OS_CPU_GLOBALS 和 OS_CPU_EXT 允许你声明特定于此移植版的全局变量（稍后描述）。

### 清单 14.2 OS_CPU.H.

```
#ifdef OS_CPU_GLOBALS
#define OS_CPU_EXT
#else
#define OS_CPU_EXT extern
#endif

typedef unsigned char   BOOLEAN;                               (1)
typedef unsigned char   INT8U;
typedef signed   char   INT8S;
typedef unsigned int    INT16U;
typedef signed   int    INT16S;
typedef unsigned long   INT32U;
typedef signed   long   INT32S;
typedef float           FP32;                                   (2)
typedef double          FP64;

typedef unsigned int    OS_STK;                                 (3)
typedef unsigned short  OS_CPU_SR;                              (4)

#define BYTE            INT8S                                   (5)
#define UBYTE           INT8U
#define WORD            INT16S
#define UWORD           INT16U
#define LONG            INT32S
#define ULONG           INT32U
```

### 14.03.01 OS_CPU.H, 数据类型

L14.2(1) 如果你查阅 Borland 编译器文档，会发现 int 是 16 位，long 是 32 位。

L14.2(2) 即使 µC/OS-II 不使用浮点数，仍然包含了浮点数据类型。

L14.2(3) 对于以实模式运行的 80x86 处理器，栈项宽度为 16 位；因此，OS_STK 按此声明。所有任务栈都必须使用 OS_STK 作为数据类型来声明。

L14.2(4) 对于以实模式运行的 80x86 处理器，状态寄存器（也称为处理器标志）宽度为 16 位。OS_CPU_SR 数据类型仅在 OS_CRITICAL_METHOD 设置为 3 时使用，而此移植版并未设置为 3。我仍然包含了 OS_CPU_SR 数据类型，以防你使用不同的编译器并需要使用 OS_CRITICAL_METHOD #3。

L14.2(5) 我还包含了数据类型，以便与旧版 µC/OS v1.xx 应用程序保持向后兼容。如果你没有使用 µC/OS v1.xx 编写的任何应用程序，则不需要这些类型（你可以简单地删除这些行）。

### 14.03.02 OS_CPU.H, OS_ENTER_CRITICAL(), 和 OS_EXIT_CRITICAL()

### 清单 14.2 OS_CPU.H (Continued)

```
#define OS_CRITICAL_METHOD 2 (6)

#if OS_CRITICAL_METHOD == 1
#define OS_ENTER_CRITICAL() asm CLI (7)
#define OS_EXIT_CRITICAL() asm STI
#endif

#if OS_CRITICAL_METHOD == 2
#define OS_ENTER_CRITICAL() asm {PUSHF; CLI} (8)
#define OS_EXIT_CRITICAL() asm POPF
#endif

#if OS_CRITICAL_METHOD == 3
#define OS_ENTER_CRITICAL() (cpu_sr = OSCPUSaveSR()) (9)
#define OS_EXIT_CRITICAL() (OSCPURestoreSR(cpu_sr))
#endif

#if OS_CRITICAL_METHOD == 3 (10)
OS_CPU_SR OSCPUSaveSR(void);
void OSCPURestoreSR(OS_CPU_SR cpu_sr);
#endif
```

L14.2(6) 与所有实时内核一样，µC/OS-II 需要禁用中断以访问代码的关键部分，并在完成后重新启用中断。由于 Borland 编译器支持内联汇编语言，因此指定禁用和启用中断的指令非常简单。µC/OS-II 定义了两个宏来禁用和启用中断，分别是 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()。我实际上允许你使用三种方法之一来禁用和启用中断。对于此移植版，首选的是第二种方法，因为它直接由编译器支持。

### OS_CRITICAL_METHOD == 1

L14.2(7) 实现这两个宏的第一种也是最简单的方法是，为 OS_ENTER_CRITICAL() 调用处理器禁用中断指令（CLI），为 OS_EXIT_CRITICAL() 调用启用中断指令（STI）。

### OS_CRITICAL_METHOD == 2

L14.2(8) 实现 OS_ENTER_CRITICAL() 的第二种方法是将中断禁用状态保存到栈中，然后禁用中断。在 80x86 上，通过执行 PUSHF 指令，随后执行 CLI 指令来完成此操作。OS_EXIT_CRITICAL() 只需执行 POPF 指令即可恢复处理器 SW 寄存器的原始内容。

### OS_CRITICAL_METHOD == 3

L14.2(9) 实现 OS_ENTER_CRITICAL() 的第三种方法是编写一个函数，将 CPU 的状态寄存器保存在一个变量中。OS_EXIT_CRITICAL() 调用另一个函数，从变量中恢复状态寄存器。我没有在移植版中包含此代码，但如果你熟悉汇编语言，应该能够轻松编写此代码。

L14.2(10) 我建议你调用 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 中预期的函数，分别是 OSCPUSaveSR() 和 OSCPURestoreSR()。你将在 OS_CPU_A.ASM 中声明这两个函数的代码。

### 14.03.03 OS_CPU.H, 栈增长

L14.2(11) 80x86 处理器上的栈从高内存向低内存增长，这意味着 OS_STK_GROWTH 必须设置为 1。

### 清单 14.2 OS_CPU.H (Continued)

```
#define OS_STK_GROWTH 1
```

### 14.03.04 OS_CPU.H, OS_TASK_SW()

### 清单 14.2 OS_CPU.H (Continued)

```
#define uCOS 0x80

#define OS_TASK_SW() asm INT uCOS
```

L14.2(12) 我在 PC 上测试了代码，并决定使用中断号 128（0x80），因为我发现它是可用的。实际上，原始 PC 使用中断 0x80 到 0xF0 供 BASIC 解释器使用。如今，几乎没有 PC 自带 BASIC 解释器，因此使用这些向量应该是安全的。可选地，你也可以使用向量 0x4B 到 0x5B、0x5D 到 0x66 或 0x68 到 0x6F。如果你在嵌入式处理器（例如 80186）上使用此移植版，你在选择向量时可能不受如此限制。

L14.2(13) 要切换上下文，OS_TASK_SW() 需要模拟一个中断。80x86 提供 256 个软件中断来完成此操作。中断服务例程（ISR）（也称为异常处理程序）必须向汇编语言函数 OSCtxSw()（参见 OS_CPU_A.ASM）传递控制。因此，我们需要确保向量 0x80 处的指针指向 OSCtxSw()。

### 14.03.05 OS_CPU.H, 时钟频率

RTOS 的时钟频率通常应设置在 10 到 100Hz 之间。将时钟频率设置为整数始终是可取的（但不是必须的）。不幸的是，在 PC 上，默认时钟频率为 18.20648Hz，这不算是一个整齐的数字。对于此移植版，我决定将 PC 的时钟频率从标准的 18.20648Hz 更改为 200Hz（即，每次时钟中断间隔 5ms）。这样做有三个原因：

- 1. 200Hz 正好几乎是 18.20648Hz 的 11 倍。该移植版需要每 11 个时钟中断一次链接到 DOS。在 DOS 中，时钟处理程序负责一些预计每 54.93ms 发生一次的系统维护。

- 2. 对于时间延迟和超时，具有 5.00ms 的时间分辨率很有用。如果你在 80386 PC 上运行示例代码，可能会发现 200Hz 时钟频率的开销不可接受。然而，在当今快速的奔腾级处理器上，200Hz 时钟频率不太可能成为问题。

- 3. 即使可以将 PC 上的时钟频率更改为正好 20Hz 甚至 100Hz，也很难在正好 18.20648Hz 时链接到 DOS 时钟处理程序。这就是为什么我选择了一个精确的倍数，因此不得不选择 200Hz。当然，我也可以使用 22 作为倍数，从而得到 400Hz（2.5ms）。在快速 PC 上，你应该可以毫无问题地以此时钟频率或更快的速度运行。

### 清单 14.2 OS_CPU.H (Continued)

```
OS_CPU_EXT INT8U OSTickDOSCtr;
```

L14.2(14) 此语句声明一个 8 位变量（OSTickDOSCtr），用于跟踪时钟中断被调用的次数。每第 11 次时，会调用 DOS 时钟处理程序。OSTickDOSCtr 在 OS_CPU_A.ASM 中使用，且仅适用于 PC 环境。如果你围绕非 PC 架构设计嵌入式系统，你很可能不会使用此方案，因为你会在一开始就将时钟频率设置为适当的值。

### 14.03.06 OS_CPU.H, 浮点仿真

如前所述，Borland 编译器提供浮点仿真库。但是，此库是不可重入的。

### 清单 14.2 OS_CPU.H (Continued)

```
void OSTaskStkInit_FPE_x86(OS_STK **pptos, OS_STK **ppbos, INT32U *psize);
```

L14.2(15) 添加了一个函数，允许你预先对任务的栈进行条件设置，以使 Borland 库认为它只有一个任务，从而使库可重入。此函数将在第 14.04.02 节“OSTaskStkInit_FPE_x86()”中讨论。

## 14.04 OS_CPU_C.C

µC/OS-II 移植版要求你编写十个相当简单的 C 函数：

```
OSTaskStkInit() OSTaskStatHook()
OSTaskCreateHook() OSTimeTickHook()
OSTaskDelHook() OSInitHookBegin()
OSTaskSwHook() OSInitHookEnd()
OSTaskIdleHook() OSTCBInitHook()
```

µC/OS-II 只要求 OSTaskStkInit()。其他九个函数必须声明，但不需要包含任何代码。对于此移植版，我确实就是这样做了。#define 常量 OS_CPU_HOOKS_EN（参见 OS_CFG.H）应设置为 1。

