

```c
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
    char temp;

    Chip_Select = 0;        // Enable DAC chip

    // Send High Byte
    temp = (value >> 8) & 0x0F;    // Store bits 8:11 to temp
    temp |= 0x30;        // Define DAC setting (choose 1x gain)
    WriteSPI1(temp);        // Send high byte via SPI

    // Send Low Byte
    temp = value;        // Store bits 0:7 to temp
    WriteSPI1(temp);        // Send low byte via SPI

    Chip_Select = 1;        // Disable DAC chip
}
```

```c
// Timer interrupt service routine. Program jumps here at every 200 us
//
void interrupt isr (void)
{
    TMR0L = 156;        // Reload timer register

    // Get sine wave samples and send to DAC
    //
    Value = (unsigned int)sins[Count];    // Send to DAC converter
    DAC(Value);
    Count++;
    if(Count == 100)Count = 0;
    INTCONbits.TMR0IF = 0;    // Clear timer interrupt flag
}
```

```c
void main()
{
    unsigned char i;

    ANSELC = 0;
    PI_Select_Direction = 0;
    SCK_Direction = 0;
    SDO_Direction = 0;

    Chip_Select = 1;        // Disable DAC
}
```

### 图 6.40 续

```c
OpenSPI1(SPI_FOSC_4, MODE_00, SMPMID);
// Initialize SPI module

//
// Generate the sine wave samples offline and load into an array called sins
//
for(i = 0; i < 100; ++i)sins[i] = offset + Amplitude * sin(R * i);

//
// Configure TIMER0 interrupts
//
T0CON = 0xC3;       // TIMER0 in 8-bit mode
TMR0L = 156;        // Load Timer register
INTCON = 0xA0;      // Enable global and Timer0 interrupts
for(;;)
{                   // Wait for interrupts
}
```

### 图 6.40 续

微控制器具有相等的开启和关闭时间，以下 PDL 显示如何轻松生成该信号：

```
BEGIN
Configure RB0 as digital output
DO FOREVER
    Set RB0 = 1
    Wait 0.5 ms
    Set RB0 = 0
    Wait 0.5 ms
ENDDO
END
```

这段代码的问题是生成的频率不准确，原因有二：首先，内置的延迟函数并非旨在非常准确；其次，循环内其他指令的执行时间未被考虑在内。

如前面的波形生成项目中所述，可以使用定时器中断例程生成准确的方波信号。在 ISR 中，我们只需切换要生成波形的输出引脚即可。以下示例对此进行了说明。在此示例中，从 PIC18F45K22 微控制器的端口引脚 RD0 生成一个频率为 1 kHz（周期 = 1 ms）的方波信号。

所需的 mikroC Pro for PIC 程序清单如图 6.41（MIKROC-WAVE6.C）所示。在主程序中，PORTD 配置为模拟输出，引脚 RD0 配置为输出引脚。Timer0 配置为每 500 µs 产生一次中断。在 ISR 中，切换引脚 RD0，并清除定时器中断标志，以便处理器可以接受进一步的中断。

## 生成方波

在本项目中，生成一个频率为 1 kHz 的方波信号。程序使用定时器中断将信号发送到输出。

Timer0 配置为每 0.5 ms 提供一次中断。在 ISR 内部切换输出引脚，从而生成方波信号。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-WAVE6.C

```c
#define OUT_PIN LATD.LATD0
//
// Timer ISR. Program jumps here at every 0.5 ms
//
void interrupt (void)
{
    TMR0L = 131; // Reload timer register
    OUT_PIN = ~OUT_PIN; // Toggle the output pin
    INTCON.TMR0IF = 0; // Clear timer interrupt flag
}

void main()
{
    ANSELD = 0; // Configure PORTD as digital
    TRISD = 0;
    OUT_PIN = 0;
    // Configure TIMER0 interrupts
    //
    T0CON = 0xC2; // TIMER0 in 8-bit mode
    TMR0L = 131; // Load Timer register
    INTCON = 0xA0; // Enable global and Timer0 interrupts
    for(;;)
    {
    }
}
```

### 图 6.41：mikroC Pro for PIC 程序清单

![](img/1211a917271e756b4192a7e17be95088_245_0.png)

### 图 6.42：生成的波形。

为了以 500 µs 的间隔向 Timer0 加载值以产生中断，计算方法如下（预分频器为 8）：

```
TMR0L = 256 - \frac{Time}{4 * clockperiod * prescaler}
```

或

```
TMR0L = 256 - \frac{500}{4 * 0.125 * 8} = 131
```

图 6.42 显示了生成的波形。在此图中，纵轴为每格 1 V，横轴为每格 1 ms。

生成方波的另一种准确方法是使用微控制器的 PWM 模块（第 2 章，示例 2.1）。PWM 模块使用微控制器上的 CCP1、CCP2、CCP3 等端口。但不幸的是，此模块不能用于生成周期较大的 PWM 信号，例如 20 ms。使用 PWM 模块的优点是，一旦配置完成，该模块即可独立于中央处理器（CPU）工作，因此 CPU 可以处理其他任务，而 PWM 模块正在运行。

本节给出了一个示例，以展示如何编程 PWM 模块。在此程序中，需要生成一个 20 kHz（周期 = 50 µs）的方波，其开启和关闭时间均为 25 µs。输出信号将在微控制器的引脚 RC2（CCP1）上可用。所需的程序清单如图 6.43（MIKROC-WAVE7.C）所示。PWM 模块配置如下：

要加载到 Timer2 寄存器的值可以按以下方式计算：

PR2 = \frac{PWM period}{TMR2PS * 4 * T_{osc}} - 1

其中 PR2 是要加载到 Timer2 寄存器的值，TMR2PS 是 Timer2 预分频器值，Tosc 是时钟振荡器周期（以秒为单位）。

```c
/********************************************************************
GENERATE SQUARE WAVE
********************************************************************/
In this project a square wave signal with frequency 20 kHz (period 50 us) is generated. The
program uses the built-in PWM module to generate accurate square wave signal.
The output signal is available on pin RC2 (CCP1) of the microcontroller.
Author: Dogan Ibrahim
Date: September 2013
File: MIKROC-WAVE7.C
********************************************************************/
void main()
{
ANSELC = 0; // Configure PORT C as digital
TRISC = 0; // PORT C as output
T2CON = 0b00000101; // Timer 2 with prescaler 4
PR2 = 24; // Load PR2 register of Timer 2
CCPTMRS0 = 0; // Enable PWM
CCPR1L = 0X0C; // Load duty cycle
CCP1CON = 0X2C; // Load duty cycle and enable PWM
for(;;) // Wait here forever
{
}
}
```

### 图 6.43：mikroC Pro for PIC 程序清单。

将数值代入方程，并假设预分频器为 4，振荡器频率为 8 MHz（Tosc = 0.125 µs），PWM 周期为 50 µs，占空比（开启时间）为 25 µs，则得到

PR2 = \frac{50 \times 10^{-6}}{4 \times 4 \times 0.125 \times 10^{-6}} - 1

这将 PR2 得出为 24。

要加载到 PWM 寄存器的 10 位值由以下公式给出（第 2 章）：

CCPR1L : CCP1CON(5 : 4) = \frac{\text{PWM duty cycle}}{\text{TMR2PS} * T_{osc}}

其中高 8 位将加载到寄存器 CCPR1L，两个最低有效位（LSB）将加载到 CCP1CON 的位 4 和 5 中。

或

CCPR1L : CCP1CON(5 : 4) = \frac{25 \times 10^{-6}}{4 \times 0.125 \times 10^{-6}} = 50

该数字的 12 位二进制形式为 "00001100 10"。因此，要加载到 CCP1CON 位 4 和 5 中的值是两个最低有效位，即 "10"。CCP1CON 的位 2 和 3 必须设置为 HIGH 以进行 PWM 操作，位 6 和 7 未使用。因此，CCP1CON 必须设置为（“X”表示不关心）：

XX101100 即十六进制 0x2C

要加载到 CCPR1L 的数字是高 8 位，即 "00001100"，也就是十六进制 0x0C。

![](img/1211a917271e756b4192a7e17be95088_247_0.png)

### 图 6.44：生成的波形。

在程序开始时，PORTC 配置为数字输出端口。然后配置 Timer2 并加载定时器寄存器 PR2 以获得所需周期。PWM 寄存器 CCPR1L 和 CCP1CON 加载占空比（开启时间）并启用 PWM 模块。主程序随后永久等待，PWM 在后台工作以生成所需波形。

图 6.44 显示了生成的波形，其周期正好为 50 µs。在此图中，纵轴为每格 1 V，横轴为每格 10 µs。

该程序的 MPLAB XC8 版本如图 6.45（XC8-WAVE7.C）所示。

```c
/******************************************************************/
GENERATE SQUARE WAVE
/******************************************************************/

In this project a square wave signal with frequency 20 kHz (period 50 µs) is generated. The program uses the built-in PWM module to generate accurate square wave signal.

The output signal is available on pin RC2 (CCP1) of the microcontroller.

Author: Dogan Ibrahim
Date: September 2013
File: XC8-WAVE7.C
/******************************************************************/
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

void main()
{
    ANSELC = 0;               // Configure PORTC as digital
    TRISC = 0;                // PORT C as output

    T2CON = 0b00000101;       // Timer 2 with prescaler 4
    PR2 = 24;                 // Load PR2 register of Timer 2
    CCPTMRS0 = 0;             // Enable PWM
    CCPR1L = 0x0C;            // Load duty cycle
    CCP1CON = 0x2C;           // Load duty cycle and enable PWM

    for(;;)
    {
    } // Wait here forever
}
```

### 图 6.45：MPLAB XC8 程序清单。

