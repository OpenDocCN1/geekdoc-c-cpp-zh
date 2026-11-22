

```
/*
 * DRALCD.h - Header Files for the LCD Project - DRALCD
 * =======================================================
 */
#include <stdint.h>
#include <stdbool.h>
#include "TM4C123GH6PM.h"
#define RS 1 // 74VHCT595 Q0 bit for RS (Reg Select)
#define EN 2 // 74VHCT595 Q1 bit for (Enable LCD)
#define BL 4 // 74VHCT595 Q2 bit for BL (Backlight)
void delay_ms(int time);
void lcd_us(int time);
void LCD_Cd(int);
void LCD_Cd_Wr(char data, unsigned char control);
void LCD_Cmd(unsigned char cmd);
void LCD_Data(unsigned char data);
void LCD_Init(void);
void SSI2_Write(unsigned char data);
```

图 8.27. 头文件 DRALCD.h 的代码。

移位寄存器 74VHCT595。RS 是位 0 (Q0)，其值为 1，EN 是位 1 (Q1)，其值为 2，BL 是位 2 (Q2)，其值为 4（图 8.18）。

- 3. 第 10–16 行的代码用于声明七个用户定义的子程序，以执行项目中使用的不同功能。

## 8.3.5.4.3 创建 C 源文件 DRALCD.c

创建一个名为 DRALCD.c 的新 C 文件，并将图 8.28 中显示的第一部分代码输入到该 C 文件中。让我们仔细看看这个第一部分源文件，了解它的工作原理。

- 1. 用户定义的头文件 DRALCD.h 首先在第 4 行在此源文件中被包含。
- 2. 在对 LCD 进行任何写入之前，我们首先需要通过 LCD 控制器 SPLC780 重置和初始化 LCD。用户定义的子程序 LCD_Init() 用于此目的，在第 7 行。
- 3. 然后调用另一个用户定义的子程序 LCD_Cmd(0x1)，在第 8 行清除 LCD 并将光标设置在 LCD 面板的主页位置。
- 4. 第 10 到 12 行之间的代码用于通过调用用户定义的子程序 LCD_Data() 将一些字母（例如 WELCOME TO JCSU!）写入 LCD 面板。
- 5. 用户定义的子程序 LCD_Init() 从第 14 行开始。
- 6. 如我们在第 8.3.4.6.2 节中讨论的，要初始化 SSI 模块，首先需要为该模块启用时钟。在第 16 行，访问 RCGCSSI 寄存器中的位 R2（位 2）并将其赋值为 0x4 以启用 SSI2 时钟。
- 7. 在第 17 行，GPIO 端口 B 和 C 都已启用相关时钟。
- 8. 第 19 到 23 行之间的代码用于配置 GPIO 端口 B，以使其引脚 PB7 和 PB4 作为备用功能工作。PB7 用于 SSI2Tx，PB4 用于 SSI2Clk。因此，使用值 0x90 (1001) 配置 AMSEL 和 AFSEL 寄存器，使 PB7 和 PB4 作为 SSI2Tx 和 SSI2Clk 引脚使用备用功能。在第 22 行，配置 GPIO 端口 B 中的 PCTL 寄存器，以使 PB7 和 PB4 能够传输 SSI2Tx 和 SSI2Clk 引脚的数据/控制信号。
- 9. 同样，第 25~27 行的代码用于将 PC6 配置为数字输出引脚，以使其能够向 74VHCT595 传输 CS_LCD 控制信号（上升沿），从而将存储在 8 个串行触发器中的所有 8 位串行数据转换为 8 位并行数据并存储在输出锁存器中。

```c
////////////////////////////////////////////////////////
// DRALCD.c - Main Application File for LCD Project – The First Part Codes
////////////////////////////////////////////////////////

#include "DRALCD.H"

int main(void)
{
 LCD_Init(); // initialize LCD controller
 LCD_Cmd(0x1); // clear screen, move cursor to home
 // Write "WELCOME TO JCSU!" on LCD
 LCD_Data('W'); LCD_Data('E'); LCD_Data('L'); LCD_Data('C'); LCD_Data('O'); LCD_Data('M'); LCD_Data('E');
 LCD_Data('M'); LCD_Data('E'); LCD_Data(' '); LCD_Data('T'); LCD_Data('O'); LCD_Data(' '); LCD_Data('J');
 LCD_Data('"'); LCD_Data('J'); LCD_Data('C'); LCD_Data('S'); LCD_Data('U'); LCD_Data('"'); LCD_Data('!');

void LCD_Init(void) // initialize SSI2 then initialize LCD controller
{
 SYSCTL->RCGCSSI |= 0x04; // enable clock to SSI2
 SYSCTL->RCGCGPIO |= 0x02 | 0x04; // enable clock to Port B and Port C
 // PB7 & PB4 for SSI2Tx and SSI2Clk
 GPIOB->AFSEL |= 0x90; // set PB7 & PB4 for alternate functions
 GPIOB->PCTL &= ~0x00FF0000; // clear PCTL for PB7 & PB4
 GPIOB->PCTL |= 0x02000000; // set PB7 & PB4 for SSI2 function
 GPIOB->DEN |= 0x90; // set PB7 & PB4 as digital function pins
 // PC6 for SSI2Clk alternate and CL_LCD (STCP) clock
 GPIOC->AMSEL &= ~0x40; // disable PC6 analog function
 GPIOC->DIR |= 0x40; // set PC6 as output pin
 GPIOC->DEN |= 0x40; // set PC6 as digital pin
 SSI2->CR1 = 0; // make SSI2 as master and disable SSI2
 SSI2->CPSR = 16; // clock divider as 16 MHz
 SSI2->CR0 = 16; // clock prescaler divide by 16 to get 16 MHz SSI2Clk clock
 SSI2->CR0 = 0x0007; // clock data rate by 1, phase=polarity=0, freescale, data size 8
 SSI2->CR1 = 2; // enable SSI2

 LCD_Cmd_Write(0x30, 0); // LCD controller reset sequence
 delay_ms(5); // send reset code 1 two times to SPLC780
 LCD_Cmd_Write(0x30, 0);
 delay_ms(1);
 LCD_Cmd_Write(0x30, 0); // send reset code 2 to SPLC780
 delay_ms(1);
 LCD_Cmd_Write(0x20, 0); // use 4-bit data mode
 delay_ms(1);
 LCD_Cmd_Write(0x28); // set 4-bit data, 2-line, 5x7 font
 LCD_Cmd_Write(0x06); // move cursor right
 LCD_Cmd_Write(0x0C); // turn on display, cursor off - no blinking
 LCD_Cmd_Write(0x01); // clear screen, move cursor to home
}

void SSI2_Write(unsigned char data)
{
 GPIOA->DATA &= ~0x40; // clear STCP (CS_LCD) in 74VHCT595 to Low (PC6)
 SSI2->DR = data; // write serial data into 74VHCT595
 while(SSI2->SR & 0x10) ; // wait for 74VHCT595 serial data shift done
 GPIOA->DATA |= 0x40; // set CS_LCD (STCP) to High to simulate a positive-going-edge
}
```

图 8.28. 项目 DRALCD 的第一部分源代码。

- 10. 第 28 到 32 行之间的代码用于配置 SSI 模块 2，以使其能够以正确的方式向串行移位寄存器 74VHCT595 传输串行数据。这包括将 SSI 时钟配置（SSICC）寄存器重置为 0 以启用系统时钟（16MHz），配置 SSICPSR 将系统时钟分频 16 以获得 SSI2CLK 的 1 MHz 工作时钟，设置 SSICR0 寄存器以配置 freescale 模式，其中 SP 和 SO 为 0，数据大小为 8 位。在第 32 行，通过将 SSICR1 寄存器中的 SSE 位（位-1）设置为 1 来启用 SSI2。需要注意的是，在配置 SSI 模块 2 之前必须先将其禁用，这是通过第 28 行的代码完成的。

- 11. 第 34~39 行的代码用于通过分别发送两个重置代码（重置代码 1 和重置代码 2）来重置 LCD 控制器。请参阅第 8.3.5.3.3.1 节和图 8.24，LCD 重置过程需要两个重置代码。此重置任务通过调用用户定义的子程序 LCD_cd_Write() 来完成。这里的 cd 表示可以使用此函数处理 LCD 命令和数据。该子程序的第一个参数是 LCD 数据，第二个参数是 LCD 命令。这两个参数将首先被拆分，然后重新组合在一起，通过该子程序发送出去。

- 12. 在第 40 行，再次调用该子程序将 0x20 传输到 LCD 控制器，以配置 LCD 使用 4 位数据模式。请参阅第 8.3.5.3.3.1 节中图 8.24 的步骤 4，以更清楚地了解此配置。

- 13. 第 42~45 行的代码用于为 LCD 设置功能模式、选择显示模式、设置输入模式并清除显示。请参阅第 8.3.5.3.3.2 节和图 8.26，以了解此部分中每行代码的含义。使用用户定义的子程序 LCD_Cmd() 逐个处理并传输这些命令到 LCD 控制器。每个命令首先被拆分为两个 4 位命令，与 RS、E 和 BL 控制位组合在一起，形成最终的 8 位命令，通过串行移位寄存器 74VHCT595 发送到 LCD 控制器。

- 14. 第 45~73 行的代码用于通过 SSI2Tx 引脚通过 74VHCT595 向 SPLC780 写入 8 位串行数据。使用用户定义的子程序 SSI2_Write() 来完成此功能。

- 15. 在第 49 行，将反码 0x40 (10111111) 发送到 GPIO 端口 C 或 PC6 以清除 STCP 并使其为低电平作为 CS_LCD 信号。然后在第 50 行，通过 SSIDR（SSI2 → DR）寄存器将传输的数据发送到 SSI2Tx 引脚。

- 16. 在第 51 行，使用 while() 循环等待此串行数据传输完成。可以通过监控 SSISR 寄存器（SSI2 → SR & 0x10）中的 BSY 位（位 4）来完成。当数据传输完成时，该位被清除为 0。一旦发生这种情况，这意味着所有 8 位串行数据已移入 74VHCT595 中的 8 位触发器寄存器。然后在第 52 行，将 0x40 发送到 PC6 以使 STCP 变为高电平，从而产生上升沿以触发将串行移位触发器中的 8 位数据传输到 8 位并行输出寄存器，并进一步通过 Q4~Q7 (DB7~DB4) 和 Q0~Q2 (RS, E, 和 BL) 输出到 LCD 控制器 SPLC780。

现在让我们处理图 8.29 中显示的源代码的第二部分。

- 17. 用户定义的子程序 LCD_cd_Write() 从第 57 行开始。该子程序涉及两个参数：第一个是 LCD 数据，第二个是 LCD 命令。

- 18. 第 58~59 行的代码用于通过与 0xF0 和 0x0F 进行 AND 运算，从两个参数中分别获取高 4 位数据和低 4 位控制，用于数据和控制。

- 19. 第 61~64 行的代码用于将每个数据片与相关控制命令（如 RS、E 和 BL）组合，形成 8 位串行数据，然后通过 SSI2Tx 引脚发送出去。使用 OR 运算符将数据和命令组合在一起。这些代码还用于为 E 控制信号创建模拟的低到高脉冲，以使 LCD 控制器 SPLC780 能够获取该串行数据（见图 8.25）。

- 20. 另一个用户定义的子程序 LCD_Cmd() 从第 67 行开始。该子程序用于将输入命令拆分为两个 4 位命令，然后与相关控制信号 RS、E 和 BL 组合，形成 8 位串行数据，通过 LCD_cd_Write() 子程序分两次发送出去。

