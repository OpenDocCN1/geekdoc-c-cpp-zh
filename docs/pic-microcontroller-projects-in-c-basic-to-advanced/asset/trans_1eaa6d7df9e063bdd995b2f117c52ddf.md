
## 随机闪烁 LED

在本项目中，8 个 LED 连接到 PIC18F45K22 微控制器的 PORTC，微控制器由 8 MHz 晶振驱动。

程序使用伪随机数生成器生成 0 到 32767 之间的数字。然后将该数字除以 128，将其限制在 1 到 255 之间。得到的数字发送到微控制器的 PORTC。此过程每秒重复一次。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8_LED1.C

```
#include <xc.h>
#include <stdlib.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(i = 0; i < s; i++)
    {
        for(i = 0; i < 100; i++)_delay_ms(10);
    }
}

void main()
{
    unsigned int p;
    ANSELC = 0; // Configure PORTC as digital
    TRISC = 0; // Configure PORTC as output
    srand(10); // initialise random number seed
    for(;;) // Endless loop
    {
        p = rand(); // Generate a random number
        p = p % 128; // Number between 1 and 255
        PORTC = p; // Send to PORTC
        Delay_Seconds(1); // 1 s delay
    }
}
```

图 5.13：MPLAB XC8 程序清单。

![](img/1211a917271e756b4192a7e17be95088_85_0.png)

图 5.14：项目电路图。

如果您使用 EasyPIC V7 开发板，请确保以下跳线已配置：

DIP 开关 SW3：PORTC 开启

### 项目 PDL

本项目的 PDL 非常简单，如图 5.15 所示。

```
BEGIN
Configure RC0 as digital input
Configure RC6, RC7 as digital outputs
DO FOREVER
IF RC0 = logic 0 THEN
Turn OFF GREEN LED
Turn ON RED LED
ELSE
Turn OFF RED LED
Turn ON GREEN LED
ENDIF
ENDDO
END
```

图 5.15：项目 PDL。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-LED4.C，程序清单如图 5.16 所示。程序的操作非常简单。使用 for 语句建立一个无限循环，并在该循环中检查端口引脚 RC0。如果 RC0 处于逻辑 0，则 RED LED 亮起；否则，GREEN LED 亮起。请注意，在程序中，PORTC 的各个引脚被配置为输入或输出。我们也可以设置 TRISC = 1，将 RC0 配置为输入，其他引脚（RC1:RC7）配置为输出。

```
/********************************************************************
                                LOGIC PROBE
====================================================================

This is a logic probe project. In this project 2 colored LEDs are connected to PORTC pins
RC6 (RED) and RC7 (GREEN). In addition, RC0 is used as the probe input.

If the logic probe is at logic 0 then the RED LED is turned ON. Otherwise, the GREEN LED is
turned ON.

Author:  Dogan Ibrahim
Date:    August 2013
File:    MIKROC-LED4.C
====================================================================*/
#define RED_LED     PORTC.RC6
#define GREEN_LED   PORTC.RC7

void main()
{
  ANSELC = 0;
  TRISC0_bit = 1;       // Configure RC0 as input
  TRISC6_bit = 0;       // Configure RC6 as output
  TRISC7_bit = 0;       // Configure RC7 as output

  for(;;)               // Endless loop
  {
    if(PROBE == 0)      // If the signal is LOW
    {
      GREEN_LED = 0;    // Turn OFF GREEN LED
      RED_LED = 1;      // Turn ON RED LED
    }
    else
    {
      RED_LED = 0;      // Turn OFF RED LED
      GREEN_LED = 1;    // Turn ON GREEN LED
    }
  }
}
```

图 5.16：mikroC Pro for PIC 程序清单。

### MPLAB XC8

MPLAB XC8 程序名为 XC8-LED4.C，程序清单如图 5.17 所示。

### 进一步开发

该逻辑探针的问题在于，即使探针未连接任何数字信号，或信号处于高阻态（即三态），其中一个 LED 也始终亮着。我们可以进一步开发该项目，以便也能检测高阻态，并且不点亮任何 LED。

图 5.18 显示了修改后的电路图。请注意，电路前端使用了一个晶体管（BC108）。电路的工作原理如下。

晶体管配置为发射极跟随器级，其基极通过 100-K 电阻由微控制器的输出引脚 RC4 控制。外部信号也通过 10-K 电阻施加到晶体管的基极。晶体管的发射极通过 100-K 电阻连接到微控制器的输入引脚 RC3。引脚 RC4 向晶体管基极施加逻辑电平，然后引脚 RC3 确定外部信号（探针）的状态，如表 5.1 所示。例如，在设置 RC4 = 1 后，如果检测到 RC3 = 1，并且在设置 RC4 = 0 后再次检测到 RC3 = 1，则探针必须处于逻辑 1。

图 5.19 显示了修改后项目的 mikroC Pro for PIC 程序清单。程序名为 MIKROC-LED4-1.C。在程序开始时，为使用的 I/O 引脚赋予符号。然后，这些 I/O 引脚被配置为输入或输出。程序在无限循环中执行，实现表 5.1 中的逻辑。在晶体管基极信号改变后使用一个小延迟（1 ms，虽然几个微秒应该足够），以便晶体管稳定下来。

图 5.20 显示了等效的 MPLAB XC8 程序，名为 XC8-LED4-1.C。

## 项目 5.5—LED 骰子

### 项目描述

这是一个基于 LED、按钮开关和使用 8 MHz 晶振的 PIC18F45K22 微控制器的简单骰子项目。项目的框图如图 5.21 所示。

## 逻辑探针

这是一个逻辑探针项目。在本项目中，2 个彩色 LED 连接到 PORTC 引脚 RC6（红色）和 RC7（绿色）。此外，RC0 用作探针输入。

如果逻辑探针处于逻辑 0，则 RED LED 亮起。否则，GREEN LED 亮起。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LED4.C

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define PROBE PORTCbits.RC0
#define RED_LED PORTCbits.RC6
#define GREEN_LED PORTCbits.RC7

void main()
{
    ANSELC = 0;
    TRISCbits.RC0 = 1;    // Configure PORTC as digital
    TRISCbits.RC6 = 0;    // Configure RC0 as input
    TRISCbits.RC7 = 0;    // Configure RC6 as output
    // Configure RC7 as output

    for(;;)    // Endless loop
    {
        if(PROBE == 0)    // If the signal is LOW
        {
            GREEN_LED = 0;    // Turn OFF GREEN LED
            RED_LED = 1;    // Turn ON RED LED
        }
        else
        {
            RED_LED = 0;    // Turn OFF RED LED
            GREEN_LED = 1;    // Turn ON GREEN LED
        }
    }
}
```

图 5.17：MPLAB XC8 程序清单。

![](img/1211a917271e756b4192a7e17be95088_89_0.png)

图 5.18：修改后的电路图。

如图 5.22 所示，LED 的排列方式使得它们亮起时显示的数字如同真实骰子一样。项目的操作如下：通常，所有 LED 都熄灭，以指示系统已准备好生成新的骰子数字。按下开关会生成 1 到 6 之间的随机骰子数字，并在 LED 上显示 3 s。3 s 后，LED 再次熄灭。

### 项目硬件

项目的电路图如图 5.23 所示。七个代表骰子面的 LED 以电流源方式连接到 PIC18F45K22 微控制器的 PORTC。

表 5.1：图 5.18 的施加和检测逻辑电平

| 探针状态 | 施加到 RC4 | 在 RC3 检测到 |
| :--- | :--- | :--- |
| 探针处于高阻态 | 1 | 1 |
| | 0 | 0 |
| 探针处于逻辑 1 | 1 | 1 |
| | 0 | 0 |
| 探针处于逻辑 0 | 1 | 1 |
| | 0 | 0 |

## 逻辑探针

这是一个逻辑探针项目。在本项目中，2 个彩色 LED 连接到 PORTC 引脚 RC6（红色）和 RC7（绿色）。项目前端使用了一个晶体管。引脚 RC4 连接到晶体管的基极。晶体管的发射极连接到微控制器的引脚 RC3。文中的表 5.1 解释了如何检测探针信号的逻辑状态。

如果逻辑探针处于逻辑 0，则 RED LED 亮起。如果逻辑电平为 1，则 GREEN LED 亮起。如果探针未连接任何逻辑信号或信号处于高阻态，则没有 LED 亮起。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-LED4.C

```
#define RED_LED PORTC.RC6
#define GREEN_LED PORTC.RC7
#define TRIS_RED_LED TRISC.RC6
#define TRIS_GREEN_LED TRISC.RC7
#define TSTOUT PORTC.RC4
#define TSTIN PORTC.RC3

void main()
{
  ANSELC = 0;       // Configure PORTC as digital
  TRISC_bit = 0;    // Configure RC5 as output
  TRISC4_bit = 0;   // Configure RC4 as output
  TRISC5_bit = 0;   // Configure RC4 as output
  TRISC3_bit = 1;   // Configure RC3 as input

  for(;;)           // Endless loop
  {
    TSTOUT = 1;     // Set RC4 = 1
    Delay_ms(1);    // Small delay
    if(TSTIN == 1)  // Check RC3. If RC3 = 1
    {
      TSTOUT = 0;   // Set RC4 = 0
      Delay_ms(1);  // Small delay
      if(TSTIN == 0) // Check RC3. If RC3 = 0
      {
        GREEN_LED = 0;  // High-impedance state
        RED_LED = 0;
      }
      else
      {
        RED_LED = 0;
        GREEN_LED = 1;  // Probe at logic 1
      }
    }
    else
    {
      TSTOUT = 0;
      Delay_ms(1);    // Small delay
      if(TSTIN == 0)
      {
        GREEN_LED = 0;
        RED_LED = 1;   // Probe at logic 0
      }
    }
  }
}
```

图 5.19：mikroC Pro for PIC 程序清单。
