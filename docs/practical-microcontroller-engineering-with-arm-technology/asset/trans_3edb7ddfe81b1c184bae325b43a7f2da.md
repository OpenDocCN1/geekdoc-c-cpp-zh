

- 在打开的 Options 向导中，单击 Debug 选项卡。
- 确保 Use: 框中显示的调试器是 Stellaris ICDI。否则，可以单击下拉箭头从列表中选择此调试器。

转到 Project\Build Target 菜单项，使用系统文件编译和链接此示例项目，以生成项目映像或可执行文件。如果此示例项目没有问题，底部的 BuildOutput 窗口中应显示一条显示 0 Error(s) 且 0 Warning(s) 的消息。

## 4.5.7.3.3.8 将映像文件下载到闪存并运行项目

使用 FlashDownload 菜单项，可以将项目映像文件下载到闪存中。现在可以通过转到 Debug\Start/Stop Debug Session 开始调试此项目。单击评估版内存限制消息中的 OK 按钮，并通过转到 Debug\Run 菜单项运行此程序。程序运行时，您会发现绿色 LED 将永远闪烁。转到 Debug\Stop 菜单项以停止项目运行。

## 4.5.7.4 两种编程模型的比较

通过比较使用两种编程模型的这些示例项目，我们可以得出以下结论：

- 1. 使用直接寄存器访问（DRA）模型开发的示例项目体积小且程序代码行数少。但是，构建此模型下的项目需要具备扎实的微控制器硬件知识和理解。
- 2. 使用软件驱动程序（SD）模型开发的示例项目体积相对较大且程序代码行数更多。构建此类项目需要更多的系统头文件和一个静态链接库。但是，开发人员不需要深入详细了解微控制器硬件即可构建此类项目。

一个有趣的问题是：如何将这两种编程模型结合起来开发项目？下一节将对此问题作出解答。

## 4.5.7.5 组合编程模型示例

在本节中，我们尝试使用 Wayne EduBASE 训练器和组合编程模型构建具有以下功能的项目：

- 使用 GPIO 端口 D 位 3 (PD3) 作为输入引脚，以接收安装在 EduBASE 训练器上的位置开关 SW2 的状态，因为引脚 PD3~PD0 连接到 EduBASE 训练器中的 SW2~SW5 位置开关（参见第 2 章中的图 2.22）。
- 使用 GPIO 端口 F 位 2 (PF2) 作为输出引脚，以打开或关闭蓝色 LED。
- 当位置开关 SW2 被按下时，蓝色 LED 亮起。
- 当位置开关 SW2 被释放时，蓝色 LED 熄灭。

首先，让我们仔细看看 EduBASE 训练器上的硬件配置以及 EduBASE 训练器与 TM4C123GXL 评估板之间的接口连接。图 4.39 显示了此配置和连接。

![](img/29c1e26d256d271a32813b5132218e81_275_0.png)

TM4C123GXL 评估板上的接口插孔 J3 连接到 EduBASE 训练器上的接口插孔 J14。端口 D 中的四个位或引脚 PD0~PD3 分别连接到 EduBASE 训练器中的四个位置开关 SW5~SW2。这四个引脚还连接到 DIP 开关 SW1 以及 4 x 4 键盘中的四行 ROW0~ROW3。如果没有相关位置开关被按下，端口 D 上的引脚会施加逻辑低电平，因为连接到地的 4.7K 电阻连接到这些引脚。如果相关位置开关被按下，引脚上会出现逻辑高电平，因为应用于电阻 R3 和 RN10 的分压器会产生高电平（Vin = 4.7/(4.7 + 1) × 5 V = 4.1 V）。需要注意的是，在使用这些位置开关 SW2~SW5 与端口 D 进行接口以执行相关程序控制时，DIP 开关 SW1 上的所有开关都应处于 OFF 位置。

TM4C123GXL 评估板上 GPIO 端口 B 的四个引脚 PB0~PB3 通过 TM4C123GXL 评估板上的 J1 引脚 3 和 4、J2 引脚 2 以及 J4 引脚 3 连接到 EduBASE 训练器中的 4 个 LED (PB0~PB3)。此外，PC4 通过 J4 引脚 4 连接到扬声器。基于此硬件配置，现在让我们构建我们的组合模型项目 CPModel1。

## 4.5.7.5.1 创建头文件

请参阅第 4.5.6.3.3 �，在 Windows 资源管理器的 C:\ARM Class Projects\Chapter 4 文件夹下创建一个名为 CPModel1 的新文件夹。然后在 Keil® ARM®.MDK µVision5 IDE 中创建一个名为 CPModel1 的新 µVision5 项目，并将其添加到文件夹 CPModel1 中。创建一个名为 CPModel1.h 的新头文件，并将其添加到项目 CPModel1 中。将图 4.40 所示的代码输入到此头文件中。

```
// CPModel.h - Header file for the sample project CPModel.c
//-----------------------------------------------------------------------------

#include <stdint.h>    // for uint32, uint16, ...
#include <stdbool.h>   // for bool
#define SYSCTL_RCGC2_R     (*((volatile uint32_t *)0x400FE108))
#define GPIO_PORTD_DATA_R  (*((volatile uint32_t *)0x400073FC))
#define SYSCTL_RCGC2_GPIOF 0x00000020    // Port F Clock Gating Control
#define SYSCTL_RCGC2_GPIOD 0x00000008    // Port D Clock Gating Control
```

图 4.40. 头文件 CPModel.h

包含了两个系统头文件 <stdint.h> 和 <stdbool.h>，因为这些文件包含 ARM® C/C++ 编译器系统中所有整数数据类型和布尔数据类型的定义。系统时钟门控控制寄存器 RCGC2 在第 6 行定义，GPIO PORTD 数据寄存器在第 7 行定义。第 8 行和第 9 行定义的两个常数用于在 RCGC2 中设置位 5 (PORTF) 和位 3 (PORTD) 以启用这两个寄存器。通过转到 File|Save 菜单项保存此头文件。

## 4.5.7.5.2 创建 C 源文件

现在创建一个新的 C 代码文件 CPModel.c 并将其添加到项目中。将图 4.41 所示的代码输入到此源文件中。让我们仔细看看这段代码，了解其工作原理。

- 第 4-8 行代码包含本项目将使用的所有系统头文件。出于可移植性考虑，我们将在下一节将所有这些头文件添加到项目中。因此，在任何这些头文件之前都不需要使用任何路径。
- 程序从第 9 行的 main() 入口点开始。
- 此处声明了两个局部变量 res 和 ui32Input，因为我们需要使用它们来接收和保存通过调用 API 函数 SysCtlPeripheralReady() 返回的值，以及稍后从端口 D 引脚 3 (PD3) 获取的输入数据。
- 第 13 行调用系统控制 API 函数 SysCtlClockSet() 来设置系统时钟及其运行频率。使用了带有 16-MHz 频率的主振荡器晶体和 PLL，并采用软件分频系数（除以 10）使系统时钟频率变为 (400 MHz/2/10 = 40 MHz/20) 20 MHz。
- 第 14 行使用直接寄存器访问模型指令在 RCGC2 寄存器中设置位 3 和位 5 以启用 GPIO PORTD 和 PORTF。使用 OR 逻辑运算符将这两个符号定义或宏组合在一起以节省空间。
- 第 15 行和第 16 行分别调用两个 GPIO API 函数 GPIOPinTypeGPIOOutput() 和 GPIOPinTypeGPIOInput()，将 PF2 设置为输出引脚，将 PD3 设置为输入引脚。
- 第 17 行两次调用系统控制 API 函数 SysCtlPeripheralReady() 以检查端口 F 和端口 D 是否准备好被访问。这两个函数调用一起使用 OR 运算以节省编码空间。该函数返回一个布尔值，指示启用的端口是否准备就绪。True 表示端口已准备就绪。
- 如果返回值为 True，将执行一个无限 while() 循环，以持续检查输入引脚 PD3，并向引脚 PF2 发送 HIGH 或 LOW 以打开或关闭 TM4C123GXL 评估板上的蓝色 LED 来测试我们的项目。
- 第 22 行使用直接寄存器访问模型指令从 PD3 获取输入以检查位置开关 SW2 的状态。

