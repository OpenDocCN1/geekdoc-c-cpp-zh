

- 将 int main(void) 放置以启动主程序，并在该主函数下方放置一个起始大括号以开始主程序。

- 声明一个 uint32_t 局部变量 ui32Input 和一个 bool 变量 res，以接收并保存稍后调用某些 GPIO API 函数时的返回值。

- 使用系统控制 API 函数 SysCtlClockSet() 为我们的项目设置时钟，参数如下：
  - SYSCTL_SYSDIV_10|SYSCTL_USE_PLL|SYSCTL_XTAL_16MHZ|SYSCTL_OSC_MAIN

- 使用直接寄存器访问模型指令设置 RCGC2 以启用 GPIO PORTB、PORTC 和 PORTD：
  - SYSCTL_RCGC2_R = SYSCTL_RCGC2_GPIOB|SYSCTL_RCGC2_GPIOC|SYSCTL_RCGC2_GPIOD;

- 使用软件驱动模型 API 函数 GPIOPinTypeGPIOOutput()，参数为 GPIO_PORTB_BASE, GPIO_PIN_0，将 PB0 设置为输出引脚。

- 使用软件驱动模型 API 函数 GPIOPinTypeGPIOOutput()，参数为 GPIO_PORTC_BASE, GPIO_PIN_4，将 PC4 设置为输出引脚。

- 使用软件驱动模型 API 函数 GPIOPinTypeGPIOInput()，参数为 GPIO_PORTB_BASE, GPIO_PIN_3，将 PD3 设置为输入引脚。

- 使用系统控制 API 函数 SysCtlPeripheralReady(SYSCTL_PERIPH_GPIOB)、SysCtlPeripheralReady(SYSCTL_PERIPH_GPIOC)、SysCtlPeripheralReady(SYSCTL_PERIPH_GPIOD) 检查三个端口是否准备好被访问。这三个函数可以按位或在一起，返回值应赋给布尔变量 res。

- 使用 if() 语句检查返回值 res 是 True 还是 False。

- 如果返回的 res 为 True，表示端口 B、端口 C 和端口 D 已准备好，将使用无限 while(1) 循环通过 PB0 向 EduBASE Trainer 连续发送 HIGH 或 LOW 以打开或关闭 LED PB0。同时，通过 PC4 向 EduBASE Trainer 中的扬声器发送 400-Hz 信号。

- 在 while() 循环内部，使用指令 ui32Input = GPIOPinRead(GPIO_PORTD_BASE, GPIO_PIN_3); 从连接到 DIP 开关 SW1 的 PD3 引脚获取输入值。实际上，此指令用于获取 PORTD 中所有 8 位（引脚）的值。

- 为了检查 PD3 引脚是否为 HIGH，表示 DIP-SW1 被按下，使用带有条件 ((ui32Input & 0x8) == 0x8) 的 if() 语句。PORTD 中的位 3 (P3) 是 00001000B = 0x8；因此，将 0x8 与 ui32Input 进行按位与运算以检查 PD3 是否为 1 (HIGH)。

- 如果 PD3 为 1，将调用 GPIO API 函数 GPIOPinWrite(GPIO_PORTB_BASE, GPIO_PIN_0, 0x1); 将 PB0 设置为 1 以打开 EduBASE Trainer 中的 LED PB0。

- 还将调用另一个 GPIO 函数 GPIOPinWrite(GPIO_PORTC_BASE, GPIO_PIN_4, 0x10); 将 PC4 设置为 1，以在发送到 EduBASE Trainer 中扬声器的 400-Hz 信号的前半周期发送 HIGH。

- 将调用系统控制 API 函数 SysCtlDelay(50000); 将程序延迟约 1.25 ms，以保持 LED PB0 开启一段时间，并为发送到扬声器的 400-Hz 信号提供半周期时间 (1.25 ms)。

- 然后再次调用相同的 GPIO API 函数 GPIOPinWrite(GPIO_PORTB_BASE, GPIO_PIN_0, 0x0); 将 PB0 重置为 0 以关闭 LED PB0。

- 还将调用另一个 GPIO 函数 GPIOPinWrite(GPIO_PORTC_BASE, GPIO_PIN_4, 0x0); 将 PC4 重置为 0，以在发送到 EduBASE Trainer 中扬声器的 400 Hz 信号的前半周期发送 LOW。

- 将调用系统控制 API 函数 SysCtlDelay(50000); 将程序延迟约 1.25 ms，以保持 LED PB0 关闭一段时间，并为发送到扬声器的 400-Hz 信号提供另一个半周期时间 (1.25 ms)。

- 应添加一些必要的结束大括号以完成 while() 循环、if() 语句和主程序。

## 4.3.5 包含路径设置和静态库链接

现在，您需要通过添加包含路径来包含系统头文件，并通过将该库添加到项目中来链接静态 TivaWare™ Peripheral Driver Library。

请参阅第 4.5.7.3.3.4 节，将此包含路径添加到项目中。执行以下操作以将此库与我们的项目链接：

- 在“项目”窗格中，展开 Target 文件夹，右键单击 Source Group 1 文件夹，然后选择 Add Existing Files to Group > Source Group 1。
- 浏览查找库，即 TivaWare™ Peripheral Driver Library，它位于主机计算机上的 C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk，该库为 driverlib.lib。
- 单击选择该库，然后单击 Add 按钮将其添加到项目中。

现在，您可以通过 Project>Build target 菜单项编译程序。但是，在将程序下载到 EVB 的闪存之前，请确保您使用的调试器是 Stellaris ICDI。您可以按以下方式进行检查：

- 转到 Project > Options for Target 'Target 1' 菜单项以打开 Options 向导。
- 在打开的 Options 向导中，单击 Debug 选项卡。
- 确保 Use: 框中显示的调试器是 Stellaris ICDI。否则，您可以单击下拉箭头从列表中选择此调试器。

## 4.3.6 演示您的程序

执行以下操作以运行程序并检查运行结果：

- 转到 Flash>Download 菜单项将程序下载到闪存 ROM。
- 转到 Debug>Start/Stop Debug Session 开始调试程序。单击 32KB 内存大小限制消息框上的 OK 按钮以继续。
- 然后转到 Debug>Run 菜单项运行程序。

当项目运行时，当您将 DIP-SW1 滑动到 ON 位置或按下 SW2 位置开关时，LED PB0 将亮起。当按下 SW2 开关或 DIP-SW1 保持在 ON 位置时，还会向扬声器发送 400-Hz 信号。当您将 DIP-SW1 滑回 OFF 位置时，LED PB0 将停止闪烁，且不向扬声器发送信号。

基于这些结果，尝试回答以下问题：

- 您可以修改代码来控制其他 LED，例如 PB1~PB3，方法是检查 EduBASE Trainer 中的其他 DIP 开关，例如 DIP-SW2~DIP-SW4 吗？
- 您可以修改代码以其他频率向扬声器发送信号吗？
- 您从这个项目中学到了什么？

## 4.4 Lab4_4

### 4.4.1 目标

本项目旨在构建一个 C 代码程序，以访问和控制所有四个 LED，并结合所有 DIP 开关，通过 EduBASE Trainer 中的扬声器驱动不同的声音输出。请参阅图 4.39 以获取有关 EduBASE Trainer 中安装的一些常用外设硬件配置的更多详细信息。在本实验中，我们尝试使用直接寄存器访问 (DRA) 编程模型构建此项目。

### 4.4.2 数据分配

从图 4.39 可以看出，四个 DIP 开关 sw1 ~ sw4 连接到端口 D 的四个引脚 PD3 ~ PD0，四个 LED PB0 ~ PB3 连接到 TM4C123GXL EVB 的 GPIO 端口中端口 B 的四个引脚 PB0 ~ PB3。此外，PC4 引脚通过 TM4C123GXL EVB 上的 J4 的引脚 4 连接到扬声器。要启用并设置这三个 GPIO 端口（端口 B~D）的时钟，应使用以下数据和寄存器：

- RCGC2 寄存器中的位 1、2 和 3 应设置为 1 以启用端口 B、端口 C 和端口 D（请参阅图 4.28）。
- 端口 D 方向寄存器中的四个位（位 0~3）应重置为 0，以使 PD0 ~ PD3 工作作为输入引脚，端口 B 方向寄存器中的四个位（位 0~3）应设置为 1，以使 PB0 ~ PB3 工作作为输出引脚。
- 端口 C 方向寄存器中的位 4 应设置为 1，以使 PC4 工作作为输出引脚。

该项目旨在执行以下功能：

- 16 MHz 主振荡器晶体用作时钟源，输入到 PLL 时钟发生器以生成 400 MHz 输出。然后使用软件分频器 10 从 PLL 输出（带有默认的分频-by-2 分频器）中获取 40 MHz 系统时钟。因此，此 40 MHz 时钟的时钟周期为 0.025 µs。
- 当按下不同的 DIP 开关时，相关 LED 将亮起，并且带有特定频率的相关声音将发送到 EduBASE Trainer 中的扬声器。每个开关与相关声音的关系如下：
- 如果按下 DIP-SW1：向扬声器发送 400 Hz 信号。
- 如果按下 DIP-SW1 和 SW2：向扬声器发送 600 Hz 信号。
- 如果按下 DIP-SW1、SW2 和 SW3：向扬声器发送 800 Hz 信号。
- 如果按下所有四个 DIP 开关：向扬声器发送 1000 Hz 信号。
- 如果按下 DIP-SW2、SW3 和 SW4：向扬声器发送 1200 Hz 信号。
- 如果按下 DIP-SW2 和 SW3：向扬声器发送 1400 Hz 信号。
- 对于 DIP 开关的所有其他组合，向扬声器发送 200 Hz 信号。

声音信号以方波形式发送，半周期为 HIGH，另一半周期为 LOW。因此，我们需要以半周期时间发送 HIGH 信号，并以另一半周期发送 LOW 信号到扬声器。每个频率的声音信号半周期时间可以按以下方式计算：

- 通过将所需频率除以 1 来确定整个周期时间。
- 将半周期时间除以系统时钟周期时间以获取延迟时间计数。
- 使用此延迟时间计数来调用相关子程序，以该频率发送该信号。

