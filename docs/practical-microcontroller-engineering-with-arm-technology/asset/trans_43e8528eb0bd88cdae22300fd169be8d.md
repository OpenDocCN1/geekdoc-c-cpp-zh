

LaunchPad。这四个文件中的每一个都是一个单一软件包，包含使用相应工具链对 Tiva™ C Series LaunchPad 进行编程和调试所需的一切内容。如果您需要在主机计算机上安装不同的 IDE，请使用其中一个软件包：

- EK-TM4C123GXL-CCS：适用于 Tiva™ C Series TM4C123G LaunchPad™ 的 TivaWare™ for C Series 和 Code Composer Studio™ (CCS)。
- EK-TM4C123GXL-IAR：适用于 Tiva C Series TM4C123G LaunchPad 的 TivaWare for C Series 和 IAR Embedded Workbench。
- EK-TM4C123GXL-KEIL：适用于 Tiva C Series TM4C123G LaunchPad™ 的 TivaWare™ for C Series 和 Keil® ARM®.MDK。
- EK-TM4C123GXL-CB：适用于 Tiva C Series TM4C123G LaunchPad™ 的 TivaWare™ for C Series 和 Mentor Sourcery CodeBench。
- SW-EK-TM4C123GXL：适用于 Tiva™ C Series TM4C123G LaunchPad 评估板的 TivaWare™ 软件。

需要注意的是，无论您在主机计算机上选择并安装了哪个 IDE，如果使用了 Tiva™ C Series TM4C123G LaunchPad 评估板，都必须下载并安装软件包 SW-EK-TM4C123GXL，因为您需要此软件包提供所有所需的支持代码函数和对象库，以帮助您在所选 IDE 中开发所需的项目。如前所述，该软件包包含四个不同版本的软件 SW-EK-TM4C123GXL，每个版本对应一个相关的 IDE。

在本书的讨论和实现中，我们使用 Keil® ARM®.MDK 作为 IDE（Keil® µVersion5 IDE）和 Tiva™ for C Series TM4C123G 评估板，因此需要在主机计算机上下载并安装 EK-TM4C123GXL-KEIL 和 SW-EK-TM4C123GXL 软件包。实际上，软件包 EK-TM4C123GXL-KEIL 仅包含支持 Keil® ARM-MDK IDE 的所有库和函数。与安装该软件包不同，我们可以下载并安装 Keil® ARM-MDK µVersion5 IDE、MDK.510.exe 以及 TivaWare™ 通用软件包 SW-TM4C-2.0.1.11557.exe，后者包含支持所有四个 IDE 的库和函数。如果尚未执行此操作，请参阅附录 A 和 附录 B 以下载并安装这些软件。

实际上，Tiva™ C Series TM4C123G LaunchPad 评估套件由以下组件组成：

- Tiva™ C Series TM4C123G LaunchPad 评估板 (TM4C123GXL)
- 板载片内调试接口 (ICDI)
- USB Micro-B 插头至 USB-A 插头电缆
- README First 文档
- 免费的 SW-EK-TM4C123GXL TivaWare™ for C Series 软件包

随 SW-EK-TM4C123GXL 提供的软件包可访问设计中提供的所有外围设备。TivaWare™ for C Series 外围设备驱动程序库用于操作片上外围设备。

该软件包包含一组使用 TivaWare™ 外围设备驱动程序库的示例应用程序。这些应用程序展示了 TM4C123GH6PM 微控制器的功能，并为在 TM4C123GXL 开发板上开发应用程序提供了起点。

在主机计算机上安装 TivaWare™ C Series LaunchPad 评估软件包 SW-EK-TM4C123GXL 后，所有相关代码函数和对象库文件默认位于以下文件夹中：

- 硬件/设备相关的指定头文件：C:/ti/TivaWare_C_Series-<version>/inc
- 外围设备驱动程序库文件：C:/ti/TivaWare_C_Series-<version>/driverlib/rwmdk
- 图形库文件：C:/ti/TivaWare_C_Series-<version>/grlib/rwmdk
- 传感器集线器库文件：C:/ti/TivaWare_C_Series-<version>/sensorlib/rwmdk
- USB 库文件：C:/ti/TivaWare_C_Series-<version>/usblib/rwmdk
- 所有实用程序函数文件：C:/ti/TivaWare_C_Series-<version>/utils
- 编译器特定的输出目录：C:/ti/TivaWare_C_Series-<version>/driverlib/rwmdk
- 加载器相关代码（包括源代码和头文件）：C:/ti/TivaWare_C_Series-<version>/boot_loader
- 所有示例程序文件：C:/ti/TivaWare_C_Series-<version>/examples/boards/ek-tm4c123gxl
- 所有相关文档或用户指南文件：C:/ti/TivaWare_C_Series-<version>/docs
- 所有相关工具文件：C:/ti/TivaWare_C_Series-<version>/tools

这些文件夹中使用的 <version> 标签是主机计算机上安装的软件包的实际版本。在我们的情况中，它是 2.0.1.11577，这意味着 <version> 应替换为 2.0.1.11577。

文档和用户指南文件夹 docs 的示例见图 3.54。

包含完整组件（包括硬件和软件）的项目开发系统示意框图见图 3.55。

接下来，让我们讨论应用于 TivaWare™ for C Series LaunchPad™ 系统的最重要属性之一，即 TivaWare™ for C Series CMSIS 支持。

## 3.8 TIVAWARE™ FOR C SERIES 实用程序和其他支持

德州仪器（Texas Instruments）凭借 ARM® Cortex®-M 微控制器（MCU）的 C 系列，为大多数不同的嵌入式设备开发提供各种支持。这些支持中的大多数要么包含在 TivaWare™ for C Series 实用程序中，要么包含在不同的工具中。TivaWare™ for C Series 中包含的主要实用程序如下：

- PinMux 实用程序
- LMFlash 编程器
- UniFlash
- ICDI 驱动程序
- FTDI 驱动程序
- IQMath 库

![](img/29c1e26d256d271a32813b5132218e81_184_0.png)

图 3.554. 文件夹 docs 示例。

与 TivaWare™ for C Series 相关的最流行支持工具如下：

- TivaWare™ for C Series CMSIS 支持

在前面的章节中，我们已讨论过相关实用程序，例如 PinMux 和 ICDI 驱动程序。在本节中，我们将重点介绍一些其他实用程序。

### 3.8.1 TivaWare™ for C Series 提供的其他实用程序

在本节中，我们将简要介绍 TivaWare™ for C Series 软件提供的其他实用程序，包括：LMFlash 编程器、UniFlash、FTDI 驱动程序和 IQMath 库。

### 3.8.1.1 LMFlash 编程器

LM Flash Programmer 是一款免费的闪存编程实用程序，旨在用于德州仪器 Tiva™ C Series 和 Stellaris® 微控制器、开发板或评估板。

![](img/29c1e26d256d271a32813b5132218e81_184_1.png)

图 3.555. 我们项目的完整开发系统。

LM Flash Programmer 也与 Stellaris® 微控制器自定义板兼容，前提是该板具有串行（UART）接口、以太网接口、USB 接口或标准 JTAG 连接器。对于 JTAG 连接器，Stellaris® 评估板可用作片内调试接口。

### 3.8.1.2 UniFlash

UniFlash 为用户提供图形界面，用于编程其 Flash 目标并执行 Flash 操作。GUI 不仅提供一种与 UniFlash 应用程序交互的图形方式，还提供额外功能，例如自动会话保存、提供最近使用列表、查看每个组件的已安装版本的功能，以及未来使用提供的对话框更新应用程序的功能。

从下载站点下载 UniFlash 安装程序后，可以使用提供的可执行文件安装 UniFlash 应用程序。在安装过程中，除了选择应用程序的安装位置外，您还可以选择安装完整功能集，或选择特定的设备产品系列和通信接口支持以满足您的需求。最终磁盘使用量由您选择的设备和通信接口支持的数量决定。

成功安装后，有三种主要方式与应用程序交互：

- 1. 图形用户界面 (GUI)——为用户提供图形界面，用于编程其 Flash 目标并执行 Flash 操作。
- 2. 脚本——为 Flash 编程或操作提供基于 JavaScript 的脚本支持。
- 3. 命令行——单行界面，用于快速访问 Flash 编程/操作。

### 3.8.1.3 FTDI 驱动程序

FTDI 提供专用集成电路 (ASIC) 设计服务。他们还为产品设计提供咨询服务，特别是在电子设备领域。与 FTDI 相关的硬件是 FTDI 芯片，这是一种集成电路，是使用微控制器的电子设备（例如 Arduino 物理计算平台，直至 Arduino Uno 之前）上的常见组件。

例如 DK-LM3S9D96 之类的 Stellaris® 评估套件配备了集成的 Stellaris® 片内调试接口 (ICDI)，可使用 LM Flash Programmer 和/或任何受支持的工具链（例如 TI 的 Code Composer Studio™）对板载（目标）LM3S 微控制器进行编程和调试。支持 JTAG 和 串行线调试 (SWD)。要使用板载基于 FTDI 的 ICDI 接口，必须先在主机计算机上安装 Stellaris® FTDI 驱动程序。

### 3.8.1.4 IQMath 库

德州仪器™ Stellaris® IQmath 库是一组高度优化且高精度的数学函数集合，供 C/C++ 程序员将浮点算法无缝移植到 Stellaris® 设备上的定点代码。这些例程通常用于计算密集型实时应用程序，其中最佳执行速度和高

