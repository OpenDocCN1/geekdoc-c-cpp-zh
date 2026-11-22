

## 简单骰子

在本项目中，7个LED连接到PIC18F45K22微控制器的PORTC，微控制器由8 MHz晶振驱动。LED排列成真实骰子的面。当连接到RB0的按钮开关被按下时，骰子图案在LED上显示。显示保持此状态3秒，之后所有LED熄灭，表示系统已准备好再次按下按钮。

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LEDS.C

```
#include <xc.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000

#define Switch PORTBbits.RB0

#define Pressed 0

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++) _delay_ms(10);
    }
}

void main()
{
    unsigned char j = 1;
    unsigned char Pattern;
    unsigned char dice[] = {0x08,0x82,0x22,0x0A,0x55,0x5D,0x77};

    ANSELC = 0;        // Configure PORTC as digital
    ANSELB = 0;        // Configure PORTB as digital
    TRISC = 0;         // Configure PORTC as outputs
    TRISB = 1;         // Configure RB0 as input
    PORTC = 0;         // Turn Off All LEDs

    for(;;)            // Endless loop
    {
        if(Switch == Pressed) // Is switch pressed ?
        {
            Pattern = DICE[J]; // Get LED pattern
            PORTC = Pattern; // Turn on LEDs
            Delay_Seconds(3); // Delay 3 s
            PORTC = 0; // Turn OFF all LEDs
            J = 0; // Initialize J
        }
        ++J; // Increment J
        if(J == 7) J = 1; // Back to 1 if > 6
    }
}
```

图 5.26：MPLAB XC8 程序清单。

图 5.26（续）

LED可以组合以减少I/O需求。图 5.29 显示了项目的框图。

## 项目硬件

项目的电路图如图 5.30 所示。电路基本与图 5.23 相同，增加了一组连接到 PORTD 的 LED。

如果使用 EasyPIC V7 开发板，请确保以下跳线已配置。板载按钮开关 RB0 可以按下以生成骰子数字：

- DIP 开关 SW3：PORTC 开启
- DIP 开关 SW3：PORTD 开启
- 跳线 J17（按钮按下电平）：GND

## 项目 PDL

本项目的操作与前一个项目非常相似。图 5.31 显示了本项目的 PDL。程序开始时，PORTC 和 PORTD 引脚配置为输出，PORTB 的第 0 位（RB0）配置为输入。程序随后在循环中连续运行并检查按钮开关的状态。当开关被按下时，生成 1 到 6 之间的两个伪随机数，并将这些数字发送到 PORTC 和 PORTD。LED 保持此状态 3 秒，之后所有 LED 熄灭，表示可以再次按下按钮以获取下一对数字。

## 简单骰子

在本项目中，7 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。LED 排列成真实骰子的面。当连接到 RB0 的按钮开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，之后所有 LED 熄灭，表示系统已准备好再次按下按钮。

本程序使用伪随机数生成器函数生成 1 到 6 之间的骰子数字。

```
/*
Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-LEDs-1.C
**************************************************/
#define Switch PORTB.RB0
#define Pressed 0
//
// This function generates a pseudorandom integer number
// between 1 and Lim
//
unsigned char Number(unsigned char Lim, int Y)
{
  unsigned char Result;
  static unsigned int Y;
  Y = (Y * 32719 + 3) ^ 32749;
  Result = ((Y % Lim) + 1);
  return Result;
}
```

```
void main()
{
  unsigned char J, Pattern, Seed = 1;
  unsigned char DICE[] = {0x08,0x0D,0x22,0x0A,0x55,0x5D,0x77};
  ANSELC = 0;       // Configure PORTC as digital
  ANSELB = 0;       // Configure PORTB as digital
  TRISC = 0;        // Configure PORTC as outputs
  TRISB = 1;        // Configure RB0 as input
  PORTC = 0;        // Turn Off all LEDs
  for(;;)           // Endless loop
  {
    if(Switch == Pressed)   // Is switch pressed ?
    {
      J = Number(6, Seed); // Generate a Number 1 to 6
      Pattern = DICE[J]; // Get LED pattern
      PORTC = Pattern; // Turn on LEDs
      Delay_ms(3000); // Delay 3 s
      PORTC = 0; // Turn OFF all LED
    }
  }
}
```

图 5.27：适用于 PIC 的修改版 mikroC Pro 骰子程序。

## 项目程序

### 适用于 PIC 的 mikroC Pro

该程序名为 MIKROC-LED6C，程序清单如图 5.32 所示。程序开始时，Switch 定义为 PORTB 的第 0 位，Pressed 定义为 0。骰子数字与要点亮的 LED 之间的关系存储在名为 DICE 的数组中，与前一项目相同。变量 Pattern 是发送到 LED 的数据。程序进入无限循环，连续检查按钮开关的状态。当开关被按下时，通过调用函数 Numbers 生成两个随机数。然后确定并发送到 PORTC 和 PORTD 的要发送到 LED 的位模式。程序随后在无限循环中重复检查按钮开关的状态。

### MPLAB XC8

图 5.33 显示了 MPLAB XC8 版本的程序。同样，这里使用内置随机数生成器函数 rand 来生成骰子数字。

## 项目 5.7——使用更少 I/O 引脚的双骰子项目

### 项目描述

本项目与项目 5.6 类似，但这里共享 LED，使用更少的输入/输出引脚。

表 5.2 中的 LED 可以按表 5.4 所示分组。根据此表我们可以说：

- D4 可以单独出现，
- D2 和 D6 始终在一起，
- D1 和 D3 始终在一起，
- D5 和 D7 始终在一起。

因此，我们可以单独驱动 D4，然后将 D2、D6 对串联驱动，D1、D3 对串联驱动，以及 D5、D7 对串联驱动（实际上，我们可以共享

## 简单骰子

在本项目中，7 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。LED 排列成真实骰子的面。当连接到 RB0 的按钮开关被按下时，骰子图案在 LED 上显示。显示保持此状态 3 秒，之后所有 LED 熄灭，表示系统已准备好再次按下按钮。

本程序使用随机数生成器函数。
* 作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-DICE-1.C

```
#include <xc.h>
#include <stdlib.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000
#define Switch PORTBbits.RB0
#define Pressed 0
//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}
void main()
{
    unsigned char J, Pattern, Seed = 1;
    unsigned char DICE[] = {0x08,0x02,0x22,0x0A,0x55,0x5D,0x77};
    ANSELC = 0; // Configure PORTC as digital
    ANSELB = 0; // Configure PORTB as digital
    TRISC = 0; // Configure PORTC as outputs
    TRISB = 0; // Configure PORTB as input
    PORTC = 0; // Turn OFF all LEDs
    srand(1); // Initialize rand function

    for(;;)
    {
    if(Switch == Pressed)
    {
    j = rand() / 6553 + 1; // Generate a number 1 to 6
    Pattern = DICE[j]; // Get LED pattern
    PORTC = Pattern; // Turn on LEDs
    Delay_Seconds(3); // Delay 3 s
    PORTC = 0; // Turn OFF all LEDs
    }
    }
}
```

图 5.28：修改版 MPLAB XC8 骰子程序。

图 5.28（续）

![](img/1211a917271e756b4192a7e17be95088_102_0.png)

图 5.29：项目框图。

![](img/1211a917271e756b4192a7e17be95088_102_1.png)

图 5.30：项目电路图。

