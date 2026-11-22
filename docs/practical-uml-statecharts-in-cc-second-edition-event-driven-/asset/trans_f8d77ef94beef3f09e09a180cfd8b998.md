

- (5) 在每个操作系统目录下，下一层嵌套是所使用编译器的目录。例如，DOS 移植可以使用 Turbo C++ 1.01 或 Visual C++ 1.52 进行编译。同样，带有 QK 内核的 Cortex-M3 移植可以使用 IAR、RealView 或 GNU 编译器进行编译。

- (6) 在某些移植中，编译器可以为 CPU 的各种模式生成代码。例如，DOS 下的 80x86 编译器可以生成小型、紧凑型、大型或超大型内存模型。这些不同的模式会导致不兼容的目标代码，因此每个模式都需要一个单独的分支。请注意，编译器选项层级是可选的。例如，Cortex-M3 CPU 分支不需要编译器选项层级。

- (7) 最后，QP 库可以使用不同的编译时开关和优化选项进行编译。例如，`dbg` 目录保存 Debug 配置，其中包含符号调试信息。

- (8) 每个特定的构建目录包含 QP 库文件。实际库名称应符合特定平台使用的命名约定。例如，在 Linux 上，库通常命名为 `lib????.a`（例如，`libqep.a`、`libqf.a` 等）。

- (9) `rel` 目录保存 Release 配置，该配置通常不包含调试信息，但可能会使用激进的优化以获得最佳性能。

- (10) `spy` 目录保存 Spy 配置，该配置使用 QS 软件跟踪插桩（参见第 11 章）。

- (11) 标准 QP 移植通常包含一个简单的 `make.bat` 脚本或 `Makefile`，用于构建移植的所有 QP 库。您通常可以通过向 `make.bat` 脚本或 `Makefile` 提供目标来选择构建配置。默认目标是 "dbg"。其他可能的目标是 "rel" 和 "spy"。表 8.1 总结了 `make.bat` 脚本或 `Makefile` 接受的目标。

## 表 8.1: make.bat 脚本或 Make 接受的构建目标

| 构建配置 | 构建命令 |
|---|---|
| Debug | make |
| Release | make rel |
| Spy | make spy |

- (12) `qf_port.h` 头文件是移植中最重要的部分。该头文件包含 PAL 宏和 `typedef` 的定义以及其他元素。我将在 8.1.5 节中详细讨论 `qf_port.h` 头文件。

- (13) 子目录 ucos2.86\ 包含 µC/OS-II v2.86 的头文件和目标文件，这些文件使用 Turbo C++ 1.01 编译器针对 80x86 进行了编译。仅提供此目录以允许您重新构建基于 QF 移植到 µC/OS-II 的示例应用程序。但是，通常您需要获取 µC/OS-II 源代码，以便为您正在使用的实际处理器重新构建它。有关 µC/OS-II 移植的更多详细信息，请参阅 8.3 节。

- (14,15) 将 QF 移植到 µC/OS-II 或 Linux 等外部 RTOS 或 OS 需要一些“胶水代码”来将 QF 框架与外部 RTOS/OS 连接起来。此源代码放置在子目录 src\ 中的文件 qf_port.c 中。

- (16) examples\ 目录包含随移植提供的应用程序示例。examples\ 分支的结构与 ports\ 目录的结构非常相似，只是为各种示例应用程序增加了一级。

- (17) 例如，dpp\ 目录包含针对特定移植的“哲学家就餐问题”应用程序示例。我将在第 9 章中描述 DPP 测试应用程序。

- (18) dpp\dbg\ 目录包含 DPP 应用程序构建的 Debug 配置的目标文件和可执行文件。

- (19) include\ 目录包含与平台无关的头文件。构建应用程序时，您始终需要将此目录包含在编译器的搜索路径中。

- (20-23) 每个 QP 组件的与平台无关的源代码位于单独的目录中。仅在重新构建 QP 库时才需要这些源文件，但构建应用程序时不需要将这些目录包含在编译器的搜索路径中。

## 8.1.4 qep_port.h 头文件

头文件 qep_port.h 对 QP 的 QEP 事件处理器组件进行适配和配置。我已在第 4 章的 4.8 节中讨论过此头文件。但是，qep_port.h 还提供影响所有其他 QP 组件的宏和 typedef。因此，为了 PAL 描述的完整性，我决定在此处再次包含对这个重要头文件的说明。

```
Listing 8.2 The qep_port.h header file

#ifndef qep_port_h
#define qep_port_h

(1) #define Q_ROM ???? /* special keyword used for ROM objects */
    /* special pointer variant for accessing const objects in ROM */
(2) #define Q_ROM_VAR ????
    /* platform-specific access to constant data bytes in ROM */
(3) #define Q_ROM_BYTE(rom_var_) ?????

(4) #define Q_SIGNAL_SIZE ? /* size of the QSignal data type */

(5) #include <stdint.h> /* WG14/N843 C99 Standard, Section 7.18.1.1 */
    /* exact-width integer types */
(6) typedef signed char int8_t; /* signed 8-bit integer */
(7) typedef signed int16_t; /* signed 16-bit integer */
(8) typedef signed long int32_t; /* signed 32-bit integer */
(9) typedef unsigned char uint8_t; /* unsigned 8-bit integer */
(10) typedef unsigned short uint16_t; /* unsigned 16-bit integer */
(11) typedef unsigned long uint32_t; /* unsigned 32-bit integer */

(12) #include "qep.h" /* QEP platform-independent public interface */
#endif /* qep_port_h */
```

- (1) Q_ROM 宏允许强制将常量对象（如查找表、常量字符串等）放置在 ROM 而非宝贵的 RAM 中。在具有哈佛架构的 CPU 上（例如 8051 或 Atmel AVR），代码空间和数据空间是分开的，并通过不同的 CPU 指令访问。各种编译器通常提供特定的扩展关键字来指定代码或数据空间，例如 IAR 8051 编译器中的 "__code" 扩展关键字。您不需要提供此宏，在这种情况下，它将在 `qep.h` 与平台无关的头文件中定义为空。

- (2) 宏 Q_ROM_VAR 指定用于访问 ROM 对象的指针类型，因为许多编译器为访问各种内存中的对象提供不同大小的指针。分配在 ROM 中的常量对象通常要求使用特定大小的指针（例如 `far` 指针）来访问 ROM 对象。有效的 Q_ROM_VAR 宏定义示例是 `__far`（Freescale HC(S)08 编译器）。您不需要提供此宏，在这种情况下，它将在 `qep.h` 与平台无关的头文件中定义为空。

**NOTE**

请注意，宏 Q_ROM 和 Q_ROM_VAR 指的是对象声明的不同部分。宏 Q_ROM 指定用于分配对象的 ROM 内存类型。这允许编译器为具有哈佛架构的 CPU 生成访问此类 ROM 对象的不同指令。另一方面，宏 Q_ROM_VAR 指定用于访问 ROM 数据的指针大小（例如 "far" 指针），因此它仅指对象地址的大小，而不是对象本身。Q_ROM_VAR 宏对于冯·诺依曼机很有用。

如果您未定义宏 Q_ROM 或 Q_ROM_VAR，qep.h 头文件将提供默认的空定义，这意味着不需要特殊的扩展关键字即可正确分配和访问常量对象。

- (3) 宏 Q_ROM_BYTE() 封装了一种从给定 ROM 地址检索数据字节的自定义机制，这对于某些针对哈佛架构 CPU 的编译器（例如面向 AVR 的 GCC）很有用。当数据空间和程序空间需要不同的机器指令时，某些编译器无法生成访问分配在程序空间（ROM）中的数据的代码，即使编译器可以将常量分配在 ROM 中。对于此类编译器，解决方法是显式添加自定义汇编代码以访问分配在程序空间中的数据。Q_ROM_BYTE() 宏确实仅用于特殊情况，您通常不需要定义它。QF 提供的默认值假设编译器能够正确访问 ROM 中的数据对象。

- (4) 宏 Q_SIGNAL_SIZE 配置事件信号（QSignal 数据类型）的大小。如果未定义该宏，qep.h 中将选择默认的 1 字节。有效的 Q_SIGNAL_SIZE 值 1、2 或 4 分别对应

