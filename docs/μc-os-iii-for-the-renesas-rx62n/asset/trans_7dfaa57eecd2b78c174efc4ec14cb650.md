

## B-5-2 BSP.C 中的 µC/CPU 函数，CPU_TS_TmrRd()

用于时间戳的 RX62N 定时器的当前值通过调用 CPU_TS_TmrRd() 读取。CMT1 是一个“递增计数器”，这是 CPU_TS_TmrRd() 的要求。该函数通过使用 CMT1 按清单 B-3 所示实现。

```
#if (CPU_CFG_TS_TMR_EN == DEF_ENABLED)
CPU_TS_TMR  CPU_TS_TmrRd (void)
{
    CPU_TS_TMR    ta_tmr_cnts;


    ta_tmr_cnts = (CPU_TS_TMR)CMT1.CMCNT;
    return (ta_tmr_cnts);
}
#endif
```

## B-6 CPU.H

CPU.H 包含处理器和实现特定的 #define 常量、宏和 typedef。

### B-6-1 CPU.H – #DEFINES

CPU.H 声明了许多处理器特定的 #define 常量和宏。与 µC/OS-III 最相关的内容按清单 B-4 所示。

```
#define  CPU_CFG_STK_GROWTH       CPU_STK_GROWTH_HI_TO_LO       (1)
#define  CPU_SR_ALLOC()           CPU_SR   cpu_sr = (CPU_SR)0   (2)
#define  CPU_CRITICAL_ENTER()     do { cpu_sr = get_irq(); \
                                         set_irq(12);             } while (0)   (3)
#define  CPU_CRITICAL_EXIT()      do { set_irq(cpu_sr);         } while (0)   (4)
```

- LB-4(1) 此 #define 指定 RX62N 堆栈从高内存地址向低内存地址增长。

- LB-4(2) 该宏用于在需要通过禁用中断来保护临界区的函数中分配局部变量。µC/OS-III 使用 `CPU_SR_ALLOC()`，如下所示：

```
void SomeFunction (void)
{
    CPU_SR_ALLOC();

    :
    CPU_CRITICAL_ENTER();
    /* Code protected by critical section */
    CPU_CRITICAL_EXIT();
    :
}
```

如果只声明一个变量，该宏可能看起来不是必需的，但 CPU.H 中的实际代码实际上稍微复杂一些，因此该宏向用户隐藏了这种复杂性。

- LB-4(3) µC/OS-III 调用 `CPU_CRITICAL_ENTER()` 以禁用中断。该宏调用 `get_irq()` 从 RX62N 的处理器状态字 (PSW) 中获取当前中断优先级值，然后通过调用 `set_irq(12)` 禁用所有中断。`get_irq()` 和 `set_irq()` 是由 Renesas 提供的函数，以避免使用汇编语言实现这些功能。CPU.H 中的实际代码比这里显示的稍微复杂一些，但这展示了正在发生的事情的整体逻辑。

- LB-4(4) `CPU_CRITICAL_EXIT()` 调用函数 `set_irq()` 以恢复先前保存的中断优先级。最初保存中断优先级的原因是，在调用 `CPU_CRITICAL_ENTER()` 之前中断可能已经被禁用，因此可防止在退出临界区时意外启用中断。如果在调用 `CPU_CRITICAL_ENTER()` 之前中断已启用，则 `CPU_CRITICAL_EXIT()` 将重新启用它们。

### B-6-2 CPU.H – 数据类型

Micrium 不使用标准 C 数据类型。相反，声明的数据类型既高度可移植又直观。此外，所有数据类型始终以大写声明，这符合 Micrium 的编码标准。

清单 B-5 显示了 Micrium 使用的特定于 RX62N 的数据类型。

```
typedef void CPU_VOID;
typedef char CPU_CHAR; /* 8-bit character */ (1)
typedef unsigned char CPU_BOOLEAN; /* 8-bit boolean or logical */ (2)
typedef unsigned char CPU_INT08U; /* 8-bit unsigned integer */ (3)
typedef signed char CPU_INT08S; /* 8-bit signed integer */
typedef unsigned short CPU_INT16U; /* 16-bit unsigned integer */
typedef signed short CPU_INT16S; /* 16-bit signed integer */
typedef unsigned long CPU_INT32U; /* 32-bit unsigned integer */
typedef signed long CPU_INT32S; /* 32-bit signed integer */
typedef unsigned long long CPU_INT64U; /* 64-bit unsigned integer */ (4)
typedef signed long long CPU_INT64S; /* 64-bit signed integer */
typedef float CPU_FP32; /* 32-bit floating point */ (5)
typedef double CPU_FP64; /* 64-bit floating point */
typedef volatile CPU_INT08U CPU_REG08; /* 8-bit register */
typedef volatile CPU_INT16U CPU_REG16; /* 16-bit register */
typedef volatile CPU_INT32U CPU_REG32; /* 32-bit register */
typedef volatile CPU_INT64U CPU_REG64; /* 64-bit register */
typedef void (*CPU_FNCT_VOID)(void);
typedef void (*CPU_FNCT_PTR)(void *p_obj);
```

- LB-5(1) 假设 RX62N 上的字符为 8 位量。

- LB-5(2) 声明布尔变量通常很方便。但是，尽管布尔值表示 1 或 0，但仍使用整个字节。这样做是因为 ANSI C 不定义单个位变量。

- LB-5(3) 有符号和无符号整数数据类型为 8、16 和 32 位量声明。

- LB-5(4) µC/OS-III 要求编译器定义 64 位数据类型。这些类型在按任务计算 CPU 使用率时使用。在 OS_TYPE.H 中声明 OS_CYCLES 时使用 64 位数据类型。

- LB-5(5) Micrium 的大多数软件组件不使用浮点值。但是，应用程序员很可能会使用浮点功能。

```
#define CPU_CFG_ADDR_SIZE CPU_WORD_SIZE_32 (6)
#define CPU_CFG_DATA_SIZE CPU_WORD_SIZE_32
#if (CPU_CFG_ADDR_SIZE == CPU_WORD_SIZE_32)
typedef CPU_INT32U CPU_ADDR;
#elif (CPU_CFG_ADDR_SIZE == CPU_WORD_SIZE_16)
typedef CPU_INT16U CPU_ADDR;
#else
#error CPU_INT32U CPU_ADDR;
#endif
typedef CPU_INT08U CPU_DATA;
#if (CPU_CFG_DATA_SIZE == CPU_WORD_SIZE_32)
typedef CPU_INT32U CPU_DATA;
#elif (CPU_CFG_DATA_SIZE == CPU_WORD_SIZE_16)
typedef CPU_INT16U CPU_DATA;
#else
#error CPU_INT32U CPU_DATA;
#endif
typedef CPU_DATA CPU_ALIGN;
typedef CPU_ADDR CPU_STK_SIZE_T; (7)
typedef CPU_INT32U CPU_STK;
typedef CPU_ADDR CPU_STK_SIZE;
typedef CPU_INT08U CPU_SR; (8)
```

清单 B-6 CPU.H，数据类型（续）

- LB-6(6) 声明了杂项类型。

- LB-6(7) CPU_STK 声明 CPU 堆栈项的宽度，在 RX62N 上这些项为 32 位宽。µC/OS-III 堆栈必须使用 CPU_STK 声明。CPU_STK_SIZE 是一种用于表示堆栈大小（以 CPU_STK 元素为单位）的数据类型。

- LB-6(8) µC/CPU 提供通过禁用中断来保护临界区的代码。这由 CPU_CRITICAL_ENTER() 和 CPU_CRITICAL_EXIT() 实现，如前所示。当调用 CPU_CRITICAL_ENTER() 时，当前中断优先级保存在局部变量中，以便在调用 CPU_CRITICAL_EXIT() 时可以恢复。保存的中断优先级的局部变量声明为 CPU_SR。

µC/Probe 是一款获奖的基于 Microsoft Windows™ 的应用程序，允许用户在运行时显示或更改连接嵌入式目标上几乎任何变量或内存位置的值。用户只需将 µC/Probe 的图形环境填充为仪表、数字指示器、表格、图表、虚拟 LED、条形图、滑块、开关、推按钮和其他组件，并将每个组件关联到变量或内存位置。

使用 µC/Probe，无需对目标代码进行插装即可在运行时显示或更改值。事实上，无需添加 printf() 语句、诸如发光二极管 (LED)、液晶显示器 (LCD) 之类的硬件，或使用任何其他手段来在运行时获取对嵌入式目标内部的可见性。

Micrium 提供两个版本的 µC/Probe（参见第 704 页的第 3-3 节“下载 µC/Probe”）。

µC/OS-III 许可证持有者可获得一份 µC/Probe 完整版的免费许可证。此完整版支持 RS-232C、TCP/IP、USB、J-Link 和其他接口，并允许显示或更改无限数量的变量。试用版仅允许显示或更改最多八个应用程序变量。但是，它允许监控任何 µC/OS-III 变量，因为 µC/Probe 了解 µC/OS-III。

本书提供的示例假设已下载并安装了这两个版本中的一个 µC/Probe 到 PC 上。

本附录简要介绍了 µC/Probe。

图 C-1 显示了一个典型开发环境的框图，其中添加了与本书提供的 RX62N 配合使用的 µC/Probe。

