

## 表 8.14. 发送到第二个 74VHCT595 及所选 LED 数码管的代码。

| LED 数码管 / Qn 代码 | Q7 | Q6 | Q5 | Q4 | Q3 | Q2 | Q1 | Q0 | 十六进制代码 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 数码管0 | X | X | X | X | 1 | 1 | 1 | 0 | 0xFE |
| 数码管1 | X | X | X | X | 1 | 1 | 0 | 1 | 0xFD |
| 数码管2 | X | X | X | X | 1 | 0 | 1 | 1 | 0xFB |
| 数码管3 | X | X | X | X | 0 | 1 | 1 | 1 | 0xF7 |

- 应将 0xFE 或 11111110B 发送到第一个 74VHCT595，以使 Q3~Q0 = 1110。这将使数码管 0 的阴极为低电平以选择该数码管（高 4 位可以是任意值）。关键是向所选 LED 数码管的阴极发送低电平或 0，以使其开启并显示。

现在让我们构建一个示例项目来访问和接口这些 7 段 LED。

## 8.3.6.3 构建示例 LED 接口项目

我们现在拥有足够的知识和技能来构建一个实际的 LED 接口项目，以串行传输我们想要的字母或数字到 LED 上进行显示。该项目的硬件配置如图 8.32 所示。在 EduBASE ARM® 训练器中，已配置为使用 SSI 模块 2，通过两个级联的串行移位寄存器 74VHCT595 将指令和数据串行传输到 LED。本项目使用的 GPIO 引脚包括：

- PB7: SSI2Tx—向外设 74VHCT595 传输指令/数据。
- PB4: SSI2Clk—为 SSI2 提供时钟以进行串行数据传输。
- PB6: SSI2Rx—从外设接收串行数据（本示例中未使用）。
- PB5: SSI2Fss—提供串行数据传输帧格式（本示例中未使用）。
- PC7: C7_LED—提供 LED 片选信号。在此，它作为触发时钟，启动串行到并行数据转换，将串行移位寄存器中存储的 8 位串行数据转换为 8 位并行数据，以存储在 74VHCT595 寄存器的 8 位输出寄存器中。

在我们的示例应用中，每次 SSI2 通过 DS (SSI2Tx-PB7) 引脚和时钟 SHCP (SSI2Clk-PB4) 引脚向移位寄存器传输 8 位数据后，应向 STPC (CS_7_LED-PC7) 引脚施加一个上升沿（低到高）信号，以将移位寄存器中的 8 位串行数据传输到 8 位并行输出缓冲器或锁存器中。OE 引脚连接到地，以使 8 个锁存输出能够直接传输到输出引脚（图 8.32）。

我们尝试使用直接寄存器访问（DRA）模型来构建此项目。整个编码过程包括以下四个部分：

- 1. 初始化并配置与 SSI2 相关的 GPIO 端口（端口 B 和 C）。
- 2. 初始化并配置 SSI2 模块及相关寄存器（SSICR、SSICPSR、SSICR0 和 SSICR1）。
- 3. 构建一个子程序，用于拆分、组合并传输 8 位指令/数据到 LED，以在所选 LED 上显示所需的字母和数字。
- 4. 构建一些时间延迟函数，以延迟不同的时间段，使 LED 数据传输稳定可靠。

现在让我们先创建一个新的 LED 项目 DRALED。

### 8.3.6.3.1 创建直接寄存器访问 LED 项目 DRALED

执行以下操作以创建新项目 DRALED：

- 1. 打开 Windows 资源管理器窗口，在 C:\ARM Class Projects\Chapter 8 文件夹下创建一个名为 DRALED 的新文件夹。
- 2. 打开 Keil® ARM-MDK µVision®5，转到“项目|新建 µVision 项目”菜单项以创建新的 µVision 项目。在打开的向导中，浏览到上述步骤 1 中创建的新文件夹 DRALED。在文件名框中输入 DRALED，然后单击保存按钮以创建此项目。
- 3. 在下一个向导中，您需要为本项目选择器件（MCU）。展开三个图标：Texas Instruments、Tiva C Series 和 TM4C123X Series，然后通过单击从列表中选择目标器件 TM4C123GH6PM。单击 OK 关闭此向导。
- 4. 接下来将打开软件组件向导，您需要使用此向导为项目设置软件开发环境。展开两个图标：CMSIS 和 Device，在 Sel. 列中勾选 CORE 和 Startup 复选框，然后单击 OK 按钮，因为构建项目需要这两个组件。

由于本项目非常简单，仅一个 C 源文件即可。

### 8.3.6.3.2 创建 C 源文件 DRALED.c

创建一个名为 DRALED.c 的新 C 文件，并将图 8.33 所示的代码输入到此 C 文件中。让我们仔细查看此源文件以了解其工作原理。

- 1. 本文件顶部（第 4-6 行）声明了三个用户定义的子程序。
- 2. 调用 LED_Init() 子程序来初始化和配置 SSI2 寄存器以及 GPIO 端口 B 和 C，以使 PB7 和 PB4 在第 12 行分别作为 SSI2Tx 和 SSI2Clk 引脚工作。
- 3. 使用无限 while() 循环反复向 LED 发送所需的数字。
- 4. 在第 15 和 16 行，调用 SSI2_Write() 子程序将数字 2（0x5B）传输到第三个 LED（Digit3）。
- 5. 同样，第 18-25 行的代码使用 SSI2_Write() 子程序分别将数字 0、1 和 5 传输到第 2、第 1 和第 0 个 LED。
- 6. 子程序 LED_Init() 从第 29 行开始。该子程序的代码与我们在上一个项目中讨论的相同子程序的代码相同。唯一的区别是，使用 GPIO 端口 C 的引脚 7 或 PC7 (CS_7LED) 来替换上一个项目中使用的 PC6，以向 74VHCT595 提供触发信号，启动串行到并行转换。
- 7. 第 45-51 行的代码用于构建子程序 SSI2_Write()。在第 47 行，将 PC7 复位为低电平以选择从设备 74VHCT595 并清除 STCP 输入信号。
- 8. 第 48 行将串行数据写入 SSI2 FIFO 并传输到 SSI2Tx 引脚。
- 9. 第 49 行使用 while() 循环检查 SSI2SR 中的 BSY 位，以等待此数据传输完成。

```c
/////////////////////////////////////////////////////////////////
// DRALED.c - Main Application File for the LED Project
/////////////////////////////////////////////////////////////////
#include <stdlib.h>
#include <at89x51.h>
#include "TMC467xGPIO.H"
void delay_ms(int time);
void LED_init(void);
void SSI2_Write(unsigned char data);

int main(void)
{
    LED_init();
    while(1)
    {
        SSI2_Write(0x5B); // initialize SSI2 that connects to the shift registers
        SSI2_Write(0x7F); // write num 2 to the seven segments
        delay_ms(4);
        SSI2_Write(0x43); // select digit 3
        SSI2_Write(0x43); // write num 0 to the seven segments
        delay_ms(4);
        SSI2_Write(0x4F); // select digit 2
        SSI2_Write(0x6D); // write num 1 to the seven segments
        delay_ms(4);
        SSI2_Write(0x4D); // select digit 1
        SSI2_Write(0x66); // write num 5 to the seven segments
        delay_ms(4);
    }
}

void LED_init(void)
{
    SYSCTL->RCGCGPIO |= 0x02 | 0x04; // enable clock to GPIOB & GPIOC
    SYSCTL->RCGCSSI |= 0x04; // enable clock to SSI2
    GPIOB->AFSEL |= 0xf0; // PB7 & PB4 for alternate function
    GPIOB->PCTL = 0x00FF0000; // PB7 & PB4 for SSI2 Tx & PB4
    GPIOB->PDEN |= 0x00200000; // PB7 & PB4 as digital pins
    GPIOB->DEN |= 0xf0; // PB7 & PB4 as digital pins
    GPIOB->DIR |= 0xf0; // set PCT as digital pin
    GPIOB->ODR |= 0x00; // set PCT as digital pin
    SSI2->CR1 = 0; // disable SSI2 during configuration
    SSI2->CC = 0; // use system clock
    SSI2->CPSR = 16; // SSI2Clk is divided by 16 gates 1 MHz clock
    SSI2->CR0 = 0x0007; // clock rate div by 1, phase=0, mode freescale, data size 8
    SSI2->CR1 = 2; // enable SSI2 as master
}

void SSI2_Write(unsigned char data)
{
    GPIOB->DATA &= ~0x80; // select the slave and clear STCP to Low
    SSI2->DR = data; // output the serial data
    while((SSI2->SR & 0x10)) {} // wait for transmit complete by checking the BSY bit in SSISR
    GPIOB->DATA |= 0x80; // set STCP to High to trigger serial-to-parallel conversion
}

void delay_ms(int time)
{
    int i, j;
    for(i = 0; i < time; i++)
        for(j = 0; j < 3100; j++) {}
}
```

