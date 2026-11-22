

////////////////////////////////////////////////////////////////
// DRAUART.c - Main Application File for UART Module 1 Self-Loop Test
//
//
#include <stdint.h>
#include <stdlib.h>
#include "TM4C123GH6PM.h"
void UART_init(void);
void UART_Transmit(char sdata);
char UART_Receive(void);
int main(void)
{
    uint8_t num = 0;
    char s_data, chr[26];
    UART_Init();
    for(s_data = 'A'; s_data <= 'Z'; s_data = s_data + 1)
    {
        UART_Transmit(s_data);        // transmit a byte of data
        chr[num] = UART_Receive();   // receive a byte of data
        num++;
    }
    while(1);
        // keep program running...
}
void UART_Init(void)
{
    SYSCTL->RCGCGPIO |= 0x02|0x20;    // enable clock to GPIOB & GPIOF
    SYSCTL->RCGCUART |= 0x02;         // enable clock to UART1
    GPIOB->AFSEL = 0x03;              // PB1 & PB0 for UART1 Tx & UART1 Rx
    GPIOB->PCTL = 0x00000011;
    GPIOB->DEN = 0x03;                // PB1 & PB0 as digital pins
    GPIOB->DIR = 0x02;                // PB1 - PF0 as digital output pins
    GPIOB->DIR = 0x0F;
    UART1->CTL &= ~0xFFFFFFFF;        // disable UART1
    UART1->IBRD = 0x8;                // set the integer baud rate part (IBRD = 8)
    UART1->FBRD = 0x2C;               // set fractional baud rate part (FBRD = 44)
    UART1->LCRH = 0x70;               // set frame, 8 data bits, 1 stop, no parity
    UART1->CC = 0x0;                  // set UARTCC as 0 to select System Clock as source
    UART1->CTL |= 0x1;                // enable UART1
}
void UART_Transmit(char sdata)
{
    while((UART1->FR & 0x20) != 0);
    UART1->DR = sdata;
}
char UART_Receive(void)
{
    uint32_t ret;
    char data;
    while((UART1->FR & 0x10) != 0);
    ret = UART1->DR;                  // error occurred...
    if (ret & 0x0F) { GPIOF->DATA = 0xF; }
    else data = (char)(UART1->DR & 0xFF);
    return data;
}

- 5. 第 15 行使用 for() 循环，通过 UART_Transmit() 子程序和 U1TX 引脚连续发送从 A 到 Z 的 26 个大写字母。
- 6. 第 18 行执行子程序 UART_Receive()，从与发送 UARTDR 寄存器相连的接收 UARTDR 寄存器接收大写字母。接收到的字母被发送到数组 chr[] 中存储。
- 7. 第 19 行将数组索引 num 加 1 更新。
- 8. 第 21 行执行无限 while() 循环，以保持项目运行，以便我们稍后可以通过调用堆栈 + 局部变量窗口检查接收到的字母。
- 9. UART_Init() 子程序从第 23 行开始。
- 10. 第 25 行启用并时钟 GPIOB 和 GPIOF，因为我们需要使用 PB1 和 PB0 作为 U1TX 和 U1RX 引脚，通过此 UART 模块 1 传输和接收数据。我们还需要使用 PF3~PF1 显示任何可能发生的错误。
- 11. 第 26 行启用并时钟 UART 模块 1。
- 12. 第 27~29 行的代码用于配置 GPIO 端口 B，即 PB1 和 PB0，以作为备用功能引脚，或 U1TX 和 U1RX 引脚工作。
- 13. 第 30 和 31 行的代码用于将 PF3~PF1 设置为数字输出引脚。
- 14. 第 32 行首先禁用 UART 模块 1，以便我们对其进行配置。需要注意的是，系统复位后，UARTCTL 寄存器中的 TXE 和 RXE 位（第 8 和 9 位）均设置为 1。你不能向该寄存器赋值 0x0 来禁用它，因为如果这样做，TXE 和 RXE 位都会被清零，从而禁用这两个功能。
- 15. 第 33 和 34 行的代码用于配置 UARTIBRD 和 UARTFBRD 寄存器，以设置正确的波特率周期（BRD）值。
- 16. 第 35 行配置 UARTLCRH 寄存器，为该 UART 模块 1 设置所需的异步串行数据通信参数和帧格式。基于此设置（0x60），两个 FIFO 均被禁用，现在两个 FIFO 均作为单字节保持器工作。
- 17. 第 36 行将 UARTCC 寄存器配置为 0x00，以选择系统时钟作为该 UART 模块 1 的时钟源。
- 18. 第 37 行通过将该寄存器与 0x1 进行 OR 操作来设置该寄存器中的 UARTEN 位（第 0 位），从而启用 UART 模块 1。
- 19. 第 39~43 行的代码用于向发送 UARTDR 寄存器传输一个字节的数据。首先使用 while() 循环，通过将 UARTFR 寄存器与 0x20 进行 AND 操作来检查发送器是否为空，以确认位 TXFF（第 5 位）是否为 0。如果该位为 1，则表示发送器已满。此 while() 循环用于检查该位，直到其变为 0。
- 20. 如果该位为 0，数据项 sdata 在第 42 行被发送到发送 UARTDR。
- 21. 子程序 UART_Receive() 从第 44 行开始。
- 22. 由于接收 UARTDR 长度为 12 位，我们需要在第 46 行创建一个 32 位的局部变量 ret 来接收和保存这个 12 位的接收值。局部变量 rdata 用于获取和保存接收到的 8 位数据。
- 23. 第 48 行使用另一个 while() 循环来检查并等待 UARTFR 寄存器中的 RXFE 位（第 4 位），直到其变为 0，这意味着接收 UARTDR 非空且有效数据项已准备好读取。
- 24. 如果 RXFE 位为 0，带有 4 个状态位的接收数据首先被发送到局部变量 ret。
- 25. 然后我们需要在第 50 行通过将 0xF00 与变量 ret 进行 AND 操作来检查是否发生任何错误。如果此 AND 操作结果为 1，表示发生了一些错误，则 PF3~PF0 引脚被设置为点亮三色 LED 以指示此情况。
- 26. 否则，如果没有错误，接收到的数据被发送到局部变量 rdata，并在第 52 行返回到主程序。需要注意的是，由于接收到的数据是一个带有 4 个状态位的 12 位数据项，该值与 0xFF 进行 AND 操作以屏蔽高 4 位，只获取低 8 位数据，并发送到 rdata。

![](img/29c1e26d256d271a32813b5132218e81_698_0.png)

图 8.74. 项目 DRAUART 的运行结果。（经 ARM® Limited 许可复制。版权所有 © ARM Limited。）

### 8.5.6.3 搭建构建和运行项目的环境

在构建项目之前，请确保以下问题已正确设置：

- 本项目使用的调试适配器为 Stellaris ICDI。该适配器可在“项目|目标‘目标 1’的选项”菜单项的调试选项卡中进行配置。

现在转到“项目|构建目标”菜单项来构建项目。然后转到“闪存|下载”菜单项，将项目镜像文件下载到闪存中。通过“调试|启动/停止调试会话”和“运行”菜单项运行项目。

项目运行后，转到“调试|停止”菜单项停止项目。然后打开调用堆栈 + 局部变量窗口，展开 chr 变量。您可以看到所有 26 个大写字母均已发送和接收，如图 8.74 所示。

## 8.5.7 TivaWare™ 外设驱动器库提供的 UART API 函数

通用异步接收发送器 (UART) API 提供了一组用于使用 Tiva™ UART 模块的函数。提供了用于配置和控制 UART 模块、发送和接收数据以及管理 UART 模块中断的函数。

该库提供了 40 多个 UART API 函数。在本节中，我们仅介绍和讨论一些常用且重要的 API 函数。

UART API 函数集可分为四组函数：配置和控制 UART 模块、发送和接收数据，以及处理中断处理。

波特率发生器的时钟源由以下函数处理：

- UARTClockSourceSet()
- UARTClockSourceGet()

配置和控制 UART 可由以下函数处理：

- UARTConfigSetExpClk()
- UARTEnable()
- UARTDisable()
- UARTParityModeSet()
- UARTDMAEnable()
- UARTDMADisable()

通过 UART 发送和接收数据可由以下函数处理：

- UARTCharPut() 和 UARTCharGet()
- UARTCharPutNonBlocking()
- UARTCharGetNonBlocking()
- UARTCharsAvail()
- UARTSpaceAvail()
- UARTBreakCtl()

管理 UART 中断可由以下函数处理：

- UARTIntRegister()
- UARTIntUnregister()
- UARTIntEnable()
- UARTIntDisable()
- UARTIntStatus()
- UARTIntClear() 和 UARTFIFOLevelSet()

让我们根据这些函数的分组，更详细地了解这些 API 函数。

### 8.5.7.1 波特率发生器时钟源 API 函数

本组包含两个 API 函数，表 8.37 显示了这两个函数的函数体和参数。函数 UARTClockSourceSet() 用于为所选 UART 模块选择时钟源，可以是 UART_CLOCK_SYSTEM 或 UART_CLOCK_PIOSC。函数 UARTClockSourceGet() 则执行相反的功能，用于获取所选 UART 模块的当前时钟源。如果使用默认时钟源，则无需使用这些函数。可选的方法是使用 SysCtlClockGet() 函数获取时钟。

