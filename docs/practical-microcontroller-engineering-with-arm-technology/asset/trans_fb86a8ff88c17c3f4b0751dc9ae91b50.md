

- 37. 将全局标志 intFlag 重置为 false，以释放主程序中的 while() 循环，从而停止项目。

## 9.2.5 搭建构建和运行项目的环境

请确保您使用的调试器是 Stellaris ICDI。

## 9.2.6 构建并演示您的程序

构建并运行项目。项目运行期间，在 4 秒内按下 SW1 两次。第一次按下时蓝色 LED 应亮起，第二次按下时绿色 LED 应亮起。

要检查检测到的周期值，应在主程序的无限 while () 循环中设置一个断点。绿色 LED 亮起后，打开 Call Stack + Locals 窗口，展开 Period[] 数组，即可找到以十六进制格式显示的周期值。如果要获取实际周期，请将其转换为十进制值。

基于这些结果，尝试回答以下问题：

- 由于计数器位数限制，对于 24 位计数器，最大计数时间周期为 4 秒，这使得该项目不太方便。
- 您可以修改此项目以延长计数时间吗？一种可能的选择是使用 32/64 位宽定时器将其变为 32 位计数器，以改善这种情况。

## 9.3 Lab9_3

### 9.3.1 目标

程序 Lab9_3 与 Lab9_2 类似，但它使用宽 32 位定时器，使学生能够测量更长的周期（16MHz 时钟下最长可达 268 秒）。

建议使用 Wide Timer3A 或 WTimer3A。这样，计数时间可扩展到：

- 16MHz 时钟源下为 268 秒
- 8MHz 时钟源下为 536 秒
- 4MHz 时钟源下为 1073 秒。

您可以使用 16MHz 时钟源，因为 268 秒对本项目来说已经足够。

### 9.3.2 数据分配和硬件配置

请注意，WT3CCP0 引脚用于通过 PD2 引脚接收和检测输入边沿。您需要使用跳线将 PD2 与 PF4 引脚连接在一起，以便在项目运行时按下 SW1 时产生下降沿。此连接可以通过在 EduBASE ARM® Trainer 的 J10 连接器中找到 PD0 引脚以及在 J8 连接器中找到 PF4 引脚来轻松完成。

### 9.3.3 项目开发

通过将 24 位 Timer3A 替换为 32/64 位 Wide Timer3A 来修改项目 Lab9_2，以将其变为 Lab9_3。需要进行以下修改：

### 9.3.4 C 源文件的开发和修改

- 1. 使用 SYSCTL_RCC_XTAL_16MHz 选择 16MHz 时钟源。
- 2. 使用 SYSCTL->RCGCWTIMER |= 0x08; 启用并时钟 Wide timer3A。
- 3. 启用并时钟 GPIO D 和 F。
- 4. 将 PD2 设置为数字功能引脚。
- 5. 使用 GPIO->AFSEL 寄存器将 PD2 引脚启用为备用功能引脚。
- 6. 使用 GPIO->PCTL 寄存器将 PD2 配置为 WT3CCP0 引脚。
- 7. 对于所有 WTIMER3A 配置，只需在 TIMER3A 前加上 W 前缀，使其适用于 Wide Timer3A 模块。
- 8. 使用 NVIC->IP[100] 将 WTIMER3A 的优先级设置为 3 (011)，因为 WTIMER3A 的 IRQ 编号为 100，且优先位应位于 bits 7:5。
- 9. 使用 NVIC->ISER[3] 启用 WTIMER3A 中断。由于 WTIMER3A 的 IRQ 编号为 100，且每个 ISER[] 包含 32 位中断源，因此 ISER[] 的索引应为 3。您需要确定应分配给 ISER[3] 的值。
- 10. 对于 WTIMER3A 中断处理程序，只需在原始处理程序前加上 W 前缀。
- 11. 在中断处理程序内，在每个 TIMER3A 模块前加上 W 前缀，将其变为 32 位宽 Timer3A 模块。

### 9.3.5 搭建构建和运行项目的环境

请确保您使用的调试器是 Stellaris ICDI。

### 9.3.6 演示您的程序

如果一切正常，请构建并运行项目。项目运行期间，在 268 秒内按下 SW1 两次。第一次按下时蓝色 LED 应亮起，第二次按下时绿色 LED 应亮起。

要检查检测到的周期值，应在主程序的无限 while() 循环中设置一个断点。绿色 LED 亮起后，打开 Call Stack + Locals 窗口，展开 Period[] 数组，即可找到以十六进制格式显示的周期值。如果要获取实际周期，请将其转换为十进制值。

基于这些结果，尝试回答以下问题：

- 两次按下 SW1 之间的周期是否比项目 Lab9_2 中的更长？
- 您从这个项目中学到了什么？

## 9.4 Lab9_4

### 9.4.1 目标

程序 Lab9_4 使学生能够使用看门狗相关 API 函数构建一个看门狗定时器项目，使用 WDT1 模块在两次标准超时中断后生成复位动作。

### 9.4.2 数据分配和硬件配置

以 16 MHz PIOSC 作为 WDT1 模块的时钟源，如果希望每 1 秒生成一次标准中断，则应加载到 WDTLOAD 寄存器的起始值应为 1000ms/62.5ns = 160000000。

每次发生 WDT1 标准超时中断并由 WDT1 中断处理程序处理时，首先应清除中断。然后，第一次发生中断时蓝色 LED 应亮起，第二次发生中断时绿色 LED 应亮起。

### 9.4.3 项目和头文件的开发

在文件夹 C:\ARM Lab Projects\Chapter 9\Lab9_4 中创建一个名为 Lab9_4 的新项目和一个新的 C 源文件 Lab9_4.c。

执行以下操作以使用 API 函数完成此项目。

### 9.4.4 C 源文件的开发

1. 声明以下头文件、中断处理程序以及一些全局变量。

```
#include <stdint.h>
#include <stdbool.h>
#include "inc/hw_memmap.h"
#include "inc/hw_types.h"
#include "driverlib/interrupt.h"
#include "driverlib/sysctl.h"
#include "driverlib/watchdog.h"
#include "driverlib/gpio.h"

#define SYSCTL_RCC_XTAL_16MHZ 0x00000540 //16 MHz
#define SYSCTL_RCC_PWRDN 0x00002000 //PLL Power Down
#define SYSCTL_RCC_BYPASS 0x00000800 //PLL Bypass
#define SYSCTL_SYSDIV_1 0x07800000 //Processor clock is osc/pll/1

void WDT1_Handler(void); //WDT1 interrupt handler
uint32_t count = 0;
```

2. 创建一个局部 uint32_t 变量 RCC，并用一系列宏为其赋值以使用 16 MHz PIOSC 时钟源，如：

```
RCC = (SYSCTL_RCC_XTAL_16MHZ|SYSCTL_RCC_PWRDN|SYSCTL_RCC_BYPASS|SYSCTL_SYSDIV_1);
```

- 3. 使用 SysCtlClockSet() 函数并以此 RCC 作为参数来配置此 WDT1 模块使用的时钟源。
- 4. 使用 SysCtlPeripheralEnable() 函数启用 UART1、WDT1 和 GPIO 端口 F。
- 5. 使用 GPIOPinTypeGPIOOutput() 将 PF2 和 PF3 配置为输出引脚。
- 6. 注册看门狗模块的中断处理程序 WDT1_Handler()。
- 7. 使用 WatchdogLockState() 检查 WDT1 相关寄存器是否被锁定。
- 8. 如果被锁定，则解锁它们。
- 9. 使用 WatchdogReloadSet() 将起始值 16000000 加载到 WDT1 计数器。
- 10. 使用 WatchdogResetEnable() 为 WDT1 模块启用复位功能，以允许在两次 WDT1 超时中断发生后发生复位动作。
- 11. 使用 WatchdogIntEnable() 启用 WDT1 中断源。
- 12. 使用 WatchdogEnable() 启用 WDT1 定时器以开始其计数功能。
- 13. 等待中断发生。

开发 WDT1 中断处理程序的代码。

- 14. 使用 WatchdogIntClear() API 函数清除标准中断。
- 15. 将全局变量 count 加 1。
- 16. 检查 count 的值是否为 1，如果等于 1，则表示这是第一次发生中断。如果是，则打开蓝色 LED。
- 17. 否则，表示这是第二次发生中断，打开绿色 LED。

## 9.4.5 搭建构建和运行项目的环境

此设置包含以下三个操作：

- 1. 通过添加包含路径来包含系统头文件。
- 2. 检查并配置项目中使用的正确调试器驱动程序。
- 3. 将 TivaWare™ 外设驱动程序库添加到项目中，因为我们需要使用该库提供的一些 API 函数。

执行以下操作以将此头文件路径包含在您的项目中：

- 转到 Project|Options for Target 'Target 1' 菜单项。然后单击 C/C++ 选项卡。
- 转到 Include Paths 框，浏览到我们头文件所在的文件夹，即：C:\ti\TivaWare_C_Series-2.0.1.11577。选择该文件夹并单击 OK 按钮。

请确保您使用的调试器驱动程序是 Stellaris ICDI。执行以下操作将 TivaWare™ 外设驱动程序库添加到项目中：

- 转到 Project 窗格，右键单击 Source Group 1 项，并选择 Add Existing Files to Group 'Source Group 1' 菜单项。
- 浏览到库文件所在的文件夹，即：C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk。然后选择库文件 driverlib.lib 并单击 Add 按钮。单击 Close 按钮完成此步骤。

## 9.4.6 演示您的程序

如果一切正常，请构建并运行项目。基于这些结果，尝试回答以下问题：

- 第一次发生中断时，蓝色 LED 亮起，但第二次发生中断时，LED 颜色不是绿色，为什么？
- 您可以修改项目，使第二次发生中断时绿色 LED 亮起吗？
- 在本项目中，您从未使用过 UART1 外设。为什么在本项目中需要先启用此外设？如果不启用此外设会发生什么？为什么？

## 9.5 Lab9_5

### 9.5.1 目标

本项目使学生能够使用带有两个端点的 USB API 函数构建一个项目，以执行主机与设备端点之间的数据包传输功能。本项目中使用了两个端点，即主机端点 2 和设备端点 1，两个端点均以 IN 模式工作。一个 64 字节的数据包从设备 IN 端点 1 发送到主机 IN 端点 2。

### 9.5.2 数据分配和硬件配置

本项目中使用了两个端点，即主机端点 2 和设备端点 1，两个端点均以 IN 模式工作。一个 64 字节的数据包从设备 IN 端点 1 发送到主机 IN 端点 2。

### 9.5.3 项目开发

在文件夹 C:\ARM Lab Projects\Chapter 9\Lab9_5 中创建一个名为 Lab9_5 的新项目和一个新的 C 源文件 Lab9_5.c。按照以下步骤完成本项目的编码过程。

