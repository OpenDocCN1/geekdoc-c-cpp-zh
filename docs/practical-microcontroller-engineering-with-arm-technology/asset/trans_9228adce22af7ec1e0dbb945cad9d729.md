

```c
///////////////////////////////////////////
// NVICInt.c – Main Application File for the NVIC Interrupt Sample Project
///////////////////////////////////////////
//
#include <stdint.h>
#include <stdlib.h>
#include "TM4C123GH6PM.h"
//
int main(void)
{
    SYSCTL->RCGCGPIO |= 0x08;    // enable clock to PORTD
    SYSCTL->RCGCGPIO |= 0x02;    // enable clock to PORTB
//
    // configure PORTB for LED output
    GPIOB->DIR |= 0x0F;    // set PB0 ~ PB3 as output pins
    GPIOB->DEN |= 0x0F;    // enable PB0 ~ PB3 as digital functions
//
    // configure PORTD3 for rising edge trigger interrupt
    GPIOPD->DIR &= ~0x08;    // make PD3 input pin
    GPIOPD->DEN |= 0x08;    // make PD3 digital pin
    GPIOPD->IS &= ~0x08;    // make PD3 as an edge sensitive
    GPIOPD->IBE &= ~0x08;    // trigger IE is controlled by IEV
    GPIOPD->IEV &= 0x08;    // rising edge trigger
    GPIOPD->ICR |= 0x08;    // clear any prior interrupt on PD3
    GPIOPD->IM |= 0x08;    // unmask interrupt PD3
//
    // enable interrupt PD3 in NVIC and set priority to 3
    NVIC->IP[3] = 6 << 5;    // set interrupt priority to 3
    NVIC->ISER[0] = 0x00000008;    // enable IRQ3
    __enable_irq();    // global enable all IRQs
//
    while(1)    // wait for interrupts
    {
    }
}

void GPIO_Handler(void)    // ISR for PD3 interrupt
{
    GPIOPD->ICR = 0x08;    // clear PD3 interrupt flag
    GPIOB->DATA ^= 15;    // toggle 4 LEDs PB0 ~ PB3 in Trainer
}
```

图 5.23. NVICInt 项目的 C 代码文件。

请参考第 4 章中的第 4.5.7.2.5.3 节，创建一个名为 NVICInt.c 的新 C 文件，并将其添加到项目 NVICInt 中。将图 5.23 所示的代码输入到此文件中。让我们仔细查看此文件，了解其工作原理。

- 首先声明了三个系统头文件，<stdint.h>、<stdlib.h> 和 “TM4C123GH6PM.h”，以便编译器了解本项目中使用的大多数整数和布尔数据类型。第三个头文件中定义了所有 GPIO 端口和 NVIC 中断控制寄存器的所有 CMSIS 核心宏，我们需要使用它们来初始化和配置系统时钟，并启用 GPIO 端口 B 和 D。

- 在第 9 行和第 10 行中，用于 GPIO 端口的系统 RCGCGPIO 时钟门控控制寄存器被赋予两个常数，0x08 和 0x02，这意味着该寄存器中的位 3 和位 1 被设置为 1。我们已在第 4 章的第 4.5.7.2.2.1 节中详细介绍了 GPIO 运行模式时钟门控控制 (RCGCGPIO) 寄存器。事实上，该时钟门控控制寄存器执行与运行模式时钟门控控制 2 (RCGC2) 寄存器相同的控制功能，且两个寄存器具有相同的位字段和位控制功能。请参考第 4 章第 4.5.7.2.2.1 节中的图 4.28，以获取该寄存器的位配置和功能。该 RCGCGPIO 寄存器上最低 6 位（位 5~0）中的每一位分别对应每个 GPIO 端口（端口 F~A）。这意味着位 0 对应端口 A，位 1 对应端口 B，……，位 5 对应端口 F。将这些位中的任何一位设置为 1，则启用相应的端口。位为 0 表示相应的端口被禁用。因此，0x08 → 端口 D，0x02 → 端口 B。如我们在上一节中讨论的，SYSCTL 在 TM4C123GH6PM.h 头文件中定义为结构体类型，而 → 是指向 SYSCTL 结构体类型成员 RCGCGPIO 的指针。

- 在第 12 行和第 13 行中，GPIO 端口 B 上的引脚 3~0 被定义为输出引脚，并启用了数字功能。同样，GPIOB 在 TM4C123GH6PM.h 头文件中也定义为结构体类型。但是，该结构体定义是通过该头文件中的 GPIOA_Type 结构体间接定义的。因此，为了访问其成员（即端口 B 中的两个寄存器 DIR 和 DEN），再次使用了指针运算符 →。当然，如果你不想使用此指针运算符，而更喜欢直接使用寄存器名称，可以使用 GPIO_PORTB_DIR_R 和 GPIO_PORTB_DEN_R 来替换这两行代码，分别为 GPIO_PORTB_DIR_R = 0x0F 和 GPIO_PORTB_DEN_R = 0x0F。

- 在第 15 行和第 16 行中，端口 D 中的引脚 PD3 被配置为输入引脚，并启用了数字功能。在 0x08 前面使用了反相符号 ~（~0x08 = 0xF7），并将其赋值给 GPIO 端口 D 方向寄存器，以将 PD3 设置为输入引脚。这个反相数用于确保 DIR 寄存器中的位 3（即 PD3）为 0（0xF7）。

- 第 17 行到第 21 行之间的代码用于初始化和配置 GPIO 端口 D 上的引脚 PD3，以设置 GPIO 中断控制寄存器，从而使 PD3 在 EduBASE 训练器上的位置开关 SW2 被按下时能够检测并接受上升沿中断信号。该引脚上的中断清除寄存器 (ICR) 应设置为 1，以清除该引脚上可能发生的任何先前中断。

- NVIC 中断优先级寄存器 NVIC → IP[3] 用于设置 GPIO 端口 D 的优先级别。请参考表 5.5 和表 5.18，以获取关于使用 IP[] 寄存器为中断源设置优先级别的更多详细信息。

- 在第 24 行中，NVIC 设置使能寄存器用于为 PD3 设置使能位（位 3）。CMSIS 核心宏 NVIC→ISER[0] 用于执行此使能操作。

- 在第 25 行中，调用了内置函数 __enable_irq() 以执行全局中断使能操作。

- 然后执行一个无限 while() 循环，以等待 PD3 中断的发生。

- 第 30 行到第 31 行之间的代码是 PD3 ISR 或 GPIO 端口 D 中断处理程序的代码。首先，将 GPIO 端口 D 中断清除寄存器 (ICR) 上的位 3 设置为 1，以清除 PD3 引脚上的上升沿触发中断，然后使用数字 15 切换 EduBASE 训练器上的四个 LED。使用此切换操作的目的是：在奇数次接受并处理中断时点亮四个 LED，在偶数次接受并处理中断时熄灭四个 LED。需要注意的是，必须使用十进制数字（15）来替换十六进制数字（0xF）以执行此切换操作，否则你的程序可能无法正常工作。

现在你可以编译、下载并运行程序，以在项目运行时测试中断功能。在编译项目之前，请确保 Project| Options for Target 'Target 1' 下的 Debug 选项卡中的调试器为 Stellaris ICDI。

当项目运行时，按下位置开关 SW2，EduBASE 训练器上的所有四个 LED 应该亮起，当你再次按下该位置开关 SW2 时，它们应该熄灭。

## 5.4.4 使用 TivaWare™ 外设驱动库 API 函数处理 GPIO 中断

在 TM4C123GH6PM MCU 系统中，TivaWare™ 外设驱动库为系统中使用的所有外设提供了所有 API 接口控制函数。但是，对于 GPIO 系统，它提供了两组中断控制器 API 函数：NVIC 中断控制 API 函数和 GPIO 中断控制 API 函数，以支持用户访问大多数 NVIC 控制和 GPIO 端口寄存器，从而对 GPIO 端口系统中使用的所有中断执行配置、设置和控制功能。

TivaWare™ 外设驱动库为最流行和最常用的外设（包括内部和外部外设）提供了所有 API 函数，如我们在第 4 章的第 4.5.7.3 节中讨论的那样。在本节中，我们尝试使用 GPIO 中断机制作为示例，来说明如何调用这些 API 函数来执行和处理与 GPIO 相关的中断。

我们还在第 4 章的第 4.5.7.3.1 节和第 4.5.7.3.2 节中详细讨论了系统控制和 GPIO API 函数。在接下来的章节中，我们将重点详细介绍 NVIC 和 GPIO 中断相关的 API 函数，因为我们需要使用这些 API 函数来开发一个示例项目，以说明如何访问相关寄存器来初始化和配置它们，以执行我们所需的中断控制功能。

由于我们的项目将同时使用 NVIC 和 GPIO 中断相关的 API 函数，因此需要讨论这两者。首先，让我们来看看 NVIC API 函数。

### 5.4.4.1 TivaWare™ 外设驱动库中定义的 NVIC API 函数

如我们所提到的，TivaWare™ 软件包支持多达 154 个中断源和 8 个优先级别。每个可屏蔽中断可以被屏蔽或禁用、启用，或处于待处理状态。集成在 TM4C123GH6PM MCU 中的 NVIC 还支持分组优先级和子优先级配置。

第 5.2.2 节中的表 5.4 显示了外设驱动库提供的完整 NVIC API 函数集，并用于 TM4C123GH6PM MCU 系统。表 5.21 显示了用于一般中断控制功能的最常用 NVIC API 函数。

NVIC 与 Cortex-M4 微处理器紧密耦合。当处理器接受并响应中断时，NVIC 会直接向处理器提供用于处理中断的中断服务例程 (ISR) 地址。此操作消除了对全局中断处理程序的需求，该处理程序需要查询中断控制器以确定中断源并分支到相应的处理程序，从而减少了中断响应时间。

如我们在第 5.2.2 节中提到的，中断处理程序或 ISR 的入口地址可以通过两种方式进行配置或修改，即静态方式或动态方式。必须使用 API 函数 IntEnable() 来使处理器知道中断源的存在
