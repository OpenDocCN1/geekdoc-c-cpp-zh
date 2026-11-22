

应用程序。之所以如此，原因显而易见，因为高级语言易于学习和理解，最重要的是，程序员不需要对其开发系统中使用的硬件和组件有非常详细的了解。当然，如果开发人员能对所使用的硬件组件有一些扎实而深入的理解和知识，那将会好得多，这样他们就可以开发和构建更专业、高效的应用程序，以便在现实世界中实施。

使用高级语言（如 C 或 C++）来构建和开发用户应用程序时，可能存在的一个障碍或问题是：

- 1. 如何使用 C 或 C++ 代码直接访问硬件组件，例如 Cortex-M4 内核寄存器组中的通用寄存器和特殊寄存器。
- 2. 如何使用高级语言访问所有特殊寄存器。
- 3. 如何使用 C++ 代码替换和模拟汇编指令以执行相同的功能。

这些问题的答案是：

- 1. 使用与特定于供应商的 IDE 相关的 C/C++ 编译器提供的内置函数，例如 Keil® ARM® C/C++ 编译器特定的内置函数。
- 2. 使用特殊软件包，例如 Keil® CMSIS Core 特定的内置函数。
- 3. 使用内联汇编器，例如 Keil® ARM® 工具链中的嵌入式汇编器，将所需的汇编指令插入 C/C++ 代码中。
- 4. 使用编译器特定的功能，例如关键字或惯用法识别。

对于大多数应用程序，最广泛采用的前两个答案是：Keil® ARM® C/C++ 编译器特定的内置函数和 Keil® CMSIS Core 内置函数。

在深入探讨这两个来源之前，首先让我们清楚了解这两个源系统中使用的数据项的标准数据类型定义。

## 4.5.1 内置函数中使用的标准数据类型

为要用于这些内置函数的数据项定义了不同的标准数据类型。表 4.18 显示了 Keil® ARM® C/C++ 编译器（stdint.h）提供的内置函数的一些标准数据类型定义示例，表 4.19 显示了 CMSIS Core（stdint.h）提供的内置函数的另一组标准数据类型定义示例。

| 数据类型 | 描述 |
|---|---|
| int8_t | 有符号字符（8 位） |
| int16_t | 有符号短整数（16 位） |
| int32_t | 有符号整数（32 位） |
| uint8_t | 无符号字符（8 位） |
| uint16_t | 无符号短整数（16 位） |
| uint32_t | 无符号整数（32 位） |
| INT8_MIN | -128 |
| INT8_MAX | 127 |

表 4.19. Keil® CMSIS Core 中使用的标准数据类型。

| 数据类型 | 描述 |
| :--- | :--- |
| int8_t | 有符号 8 位整数 |
| int16_t | 有符号 16 位整数 |
| int32_t | 有符号 32 位整数 |
| uint8_t | 无符号 8 位整数 |
| uint16_t | 无符号 16 位整数 |
| uint32_t | 无符号 32 位整数 |

从这两个表可以看出，这两种标准数据类型定义之间存在微小差异。但是，在某些应用程序中，有符号字符和有符号整数之间没有区别。

像面向对象编程（OOP）风格一样，为了更好地组织数据类型并使其成为集成格式或集合格式，大多数内置函数中都使用了一些数据结构。数据结构（或结构体）正是一种数据集合，其中不同的数据项和相关数据类型集成到该集合中，以使数据组织良好。

例如，要使用联合类型 APSR_TYPE 来访问应用程序状态寄存器（APSR），将使用图 4.18 所示的数据结构。

要使用此 APSR_TYPE 结构来访问该结构中定义的每个项目，需要基于此结构创建一个名为 apsr 的变量，例如

```c
struct APSR_TYPE apsr;
apsr.Q = 0;
apsr.Z = 0;
apsr.C = 1;
```

另一个示例是图 4.19 所示的 CONTROL_TYPE 数据结构。

```c
typedef union
{
    struct
    {
        uint32_t _reserved0:26;   /* bit: 0-26 Reserved */
        uint32_t Q:1;             /* bit: 27 Saturation condition flag */
        uint32_t V:1;             /* bit: 28 Overflow condition code flag */
        uint32_t C:1;             /* bit: 29 Carry condition code flag */
        uint32_t Z:1;             /* bit: 30 Zero condition code flag */
        uint32_t N:1;             /* bit: 31 Negative condition code flag */
    } b;
    uint32_t w;                   /* Type used for word access. */
} APSR_TYPE;
```

图 4.18. APSR_TYPE 数据结构。

```c
typedef union
{
  struct
  {
    uint32_t nPRIV:1;          /* bit 0 Execution privilege in Thread mode */
    uint32_t SPSEL:1;          /* bit 1 Stack to be used */
    uint32_t FPCA:1;           /* bit 2 FP extension active flag */
    uint32_t :29;     /* bit 3:31 Reserved */
  } b;                         /* Structure used for bit access. */
  uint32_t w;                  /* Type used for word access. */
} CONTROL_Type;
```

图 4.19. CONTROL_TYPE 数据结构。

## 4.5.2 CMSIS-Core 特定的内置函数

如第 3 章中所讨论的，CMSIS-Core 为 Cortex-M4 器件提供了基本运行时系统，并使用户能够访问 Cortex-M4 处理器及相关器件外设。该系统包括：

- 1. 用于 Cortex-M4 处理器寄存器的硬件抽象层 (HAL)，为 SysTick、NVIC、系统控制块寄存器、MPU 寄存器、FPU 寄存器和处理器访问函数提供标准化定义。
- 2. 系统异常名称，用于与系统异常接口而无需兼容性问题。
- 3. 组织头文件的方法。这些方法使学习新的 Cortex-M 微控制器产品变得容易，并提高软件可移植性。这包括特定于器件的中断的命名约定。
- 4. 供每个 MCU 厂商使用的系统初始化方法。例如，标准化的 SystemInit() 函数对于配置器件的时钟系统至关重要。
- 5. 用于生成某些标准 C 函数不支持的 CPU 和内存访问指令的内置函数。这些内置函数还包含一组核心外设访问函数。
- 6. 使用一个变量来确定系统时钟频率，从而简化 SysTick 定时器的设置。

所有这些功能都包含在相关内置函数中，这些内置函数和核心外设访问函数定义在以下 C/C++ 头文件中：

- core_cm4.h - CMSIS Cortex-M4 核心外设访问层头文件。
- core_cmInstr.h - CMSIS Cortex-M 核心指令访问头文件。
- core_cmFunc.h - CMSIS Cortex-M 核心函数访问头文件。
- core_cm4_simd.h - CMSIS Cortex-M4 单指令多数据 (SIMD) 头文件。

表 4.20. 头文件及相关内置函数。

| 头文件 | 描述 |
| :--- | :--- |
| core_cm4.h | 这是 Cortex-M4 处理器寄存器的 HAL 定义文件，为 SysTick、NVIC、系统控制块寄存器、MPU 寄存器、FPU 寄存器和处理器访问函数提供标准化定义 |
| core_cmInstr.h | 这是用于模拟大多数 ARM 汇编指令的所有内置函数的定义文件，包括数据移动、内存访问、算术逻辑、移位和旋转、异常相关及杂项指令 |
| core_cmFunc.h | 这是用于访问 Cortex-M4 内核中所有特殊寄存器的所有内置函数的定义文件，例如 CONTROL、APSR、IPSR、PSP、MSP、PRIMASK、FAULTMASK。这些内置函数允许用户获取和设置相关寄存器，启用和禁用中断 |
| core_cm4_simd.h | 这是用于模拟大多数 ARM 汇编算术指令的内置函数的定义文件，包括 SADD8、SADD16、SSUB8、USUB8、SSAX 和 SEL。这些内置函数允许用户执行与这些汇编指令类似的算术操作 |

表 4.20 显示了这些头文件及其中涉及的相关内置函数。这些内置函数可根据其功能进一步划分为以下八组：

- 1. 外设访问：定义访问外设的所有 I/O 命名约定、要求和可选功能。这些定义包括 I/O 数据类型、外设器件名称、常量或参数。
- 2. 系统和时钟配置：此组包含两个内置函数和一个变量。SystemInit()、SystemCoreClockUpdate() 和 SystemCoreClock。两个函数用于初始化微控制器系统并更新特定于器件的系统时钟。SystemCoreClock 是用于存储系统时钟频率的全局变量。
- 3. 中断和异常：定义 MCU 系统中使用的所有中断和异常的约定和特性。这些包括中断号、优先级和 IRQ 类型。这些内置函数允许用户访问相关中断寄存器以启用或禁用任何中断、设置或清除所选中断源的挂起，甚至通过 NVIC 机制执行系统复位功能。
- 4. 核心寄存器访问：提供所有内置函数以模拟相关汇编指令，访问 Cortex-M4 处理器中使用的特殊寄存器。最常用的寄存器包括 CONTROL、PRIMASK、APSR、IPSR、PSP、MSP、BASEPRI 和 FAULTMASK。四个函数可用于启用或禁用一般 IRQ 和 FAULT_IRQ 中断。
- 5. CPU 指令的内置函数：这些内置函数生成特定的 Cortex-M4 指令，无法直接使用 ARM™ C/C++ 编译器访问。相关函数可用于执行与汇编指令相同的功能，例如 NOP、WFI、WFE、SEV、BKPT、ISB、DSB、REV 和 CLZ。
- 6. SIMD 指令的内置函数：这是用于模拟大多数 ARM® 汇编算术指令的内置函数的定义文件，包括

