

![](img/1211a917271e756b4192a7e17be95088_236_0.png)

## 图 6.37：生成的波形。

生成的正弦波幅值为 2 V，频率为 50 Hz，偏移量为 2.5 V。

该项目的电路图如图 6.25 所示，DAC 连接到 PIC18F45K22 微控制器的 PORTC。

要生成的正弦波频率为 50 Hz。该波的周期为 20 ms，即 20,000 µs。假设正弦波包含 100 个采样点，则每个采样点应以 20,000/100 = 200 µs 的间隔输出。因此，我们将配置 Timer0 每隔 200 µs 产生一次中断，并在中断服务程序内输出一个新的正弦波采样点。采样点的值将使用编译器的三角函数 sin 进行计算。

sin 函数的格式如下：

```
sin((2π × Count) / T)
```

其中 T 是波形的周期，等于 100 个采样点。Count 是一个变量，范围从 0 到 100，每次发生定时器中断时在中断服务程序内递增 1。因此，正弦波被分为 100 个采样点，每个采样点以 200 µs 输出。上述公式可改写为：

```
sin (0.0628 × Count)
```

要求波形幅值为 2 V。在参考电压为 ±5 V 且使用 12 位 DAC 转换器（0–4095 个量化电平）的情况下，2 V 等于十进制数 1638。因此，我们将在每个采样点将正弦函数乘以幅值，得到

```
1638 * sin (0.0628 × Count)
```

本项目使用的 D/A 转换器为单极性，无法输出负值。因此，在正弦波中添加一个偏移量将其移位，使其始终为正。偏移量应大于正弦波最大负值的绝对值，当上述 sin 函数等于 1 时，该值为 1638。在本项目中，我们添加了 2.5 V 的偏移量，对应 DAC 输出的十进制值 2048。因此，在每个采样点，我们将计算并向 DAC 输出以下值：

```
2048 + 2457 * sin(0.0628 x Count)
```

为了在每隔 200 µs 产生中断，需要加载到 Timer0 的值如下（分频系数为 8）：

```
TMR0L = 256 - Time / (4 * clockperiod * prescaler)
```

或

```
TMR0L = 256 - 200 / (4 * 0.125 * 8) = 206
```

## mikroC Pro for PIC

图 6.38 显示了 mikroC Pro for PIC 的程序清单（名为 MIKROC-WAVE5.C）。在程序开始处，定义了 DAC 芯片的片选连接。然后，将正弦波幅值设置为 1638，偏移量设置为 2048，并将变量 R 定义为 2π/100。片选方向配置为输出，通过设置 DAC 的片选使能输入禁用 DAC，并初始化 SPI2。使用以下语句在中断服务程序外部离线获取一个周期的正弦波形值。在中断服务程序外部计算这些值的原因是尽量减少中断服务程序内部的时间，以便生成更高频率的正弦波（也可以通过提高时钟频率来生成更高频率的波形。例如，启用时钟 PLL 后，频率可乘以 4 达到 32 MHz）：

```
for(i = 0; i < 100; i++)sin[i] = offset + Amplitude * sin(R * i);
```

主程序随后配置 Timer0 每隔 200 µs 产生一次中断。定时器分频系数取 8，定时器寄存器加载值为 206。主程序随后在无限循环中等待，每当定时器溢出时，处理继续在中断服务程序内进行。

图 6.39 显示了程序生成的波形。从该图可以清楚地看出，生成的正弦波周期为 20 ms，符合设计要求。在此图中，纵轴为每格 1 V，横轴为每格 20 ms。

## 生成正弦波

在本项目中，DAC 连接到微控制器输出，并在 DAC 输出端实时生成一个幅值为 2 V、偏移量为 2.5 V 的 50 Hz 正弦波。

本项目使用 MCP4921 12 位 DAC。该转换器可在 +3.3 V 至 +5 V 范围内工作，典型转换时间为 4.5 ms。DAC 的操作基于标准 SPI 接口。

使用 mikroC Pro for PIC 的三角函数“sin”来计算正弦点。50 Hz 波形的周期 T = 20 ms，即 T = 20,000 us。如果取 100 个点对正弦波进行采样，则每个 Sample 每 200 us 出现一次。因此，我们需要一个定时器中断服务程序，每隔 200 us 产生一次中断，并在该程序内计算一个新的正弦点并将其发送到 DAC。结果是我们将得到一个 50 Hz 正弦波。由于 DAC 是单极性的，我们必须将输出波形移位到高于其最大负值的电平，以便波形始终为正且可由 DAC 输出。

作者：Dogan Ibrahim  
日期：2013 年 9 月  
文件：MIKROC-WAVES.C

```
// DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

#define T 100        // 100 samples
#define R 0.0628     // 2 * PI/T
#define Amplitude 1638   // 2 V * 4096/5 V
#define offset 2048    // 2.5 * 4096/5 V

unsigned char temp, Count = 0;
float Sample;
unsigned int Value;
float sin[100];

//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called “value”
//
void DAC(unsigned int value)
{
   char temp;

   Chip_Select = 0;      // Enable DAC chip

   // Send High Byte
   temp = (value >> 8) & 0X0F;    // Store bits 8:11 to temp
   temp |= 0x30; // Define DAC setting (choose 1x gain)
   SPI1_Write(temp); // Send high byte via SPI
   // Send Low Byte
   temp = value; // Store bits 0-7 to temp
   SPI1_Write(temp); // Send low byte via SPI
   Chip_Select = 1; // Disable DAC chip
}

// Timer ISR. Program jumps here at every 200 µs
void interrupt (void)
{
TMR0L = 206; // Reload timer register

// Get sine wave samples and send to DAC
Value = sin[Count]; // Send to DAC converter
DAC(Value);
Count++;
if(Count == 100)Count = 0;
INTCON.TMR0IF = 0; // Clear timer interrupt flag
}

void main()
{
unsigned char i;
ANSELC = 0; // Configure PORTC as digital
Chip_Select = 1; // Disable DAC
Chip_Select_Direction = 0; // Set CS as output
SPI1_Init(); // Initialize SPI module

// Generate the sine wave samples offline and load into an array called sins
for(i = 0; i < 100; ++i)sin[i] = offset + Amplitude * sin(R * i);

// Configure TIMER0 interrupts
TOCON = 0xC2; // TIMER0 in 8-bit mode
TMR0L = 206; // Load Timer register
INTCON = 0xA0; // Enable global and Timer0 interrupts
for(;;)
{
}
}
```

图 6.38：mikroC Pro for PIC 程序清单。

![](img/1211a917271e756b4192a7e17be95088_240_0.png)

请注意，mikroC Pro for PIC 编译器生成的代码大于 2 K，编译图 6.38 中给出的程序需要该编译器的授权完整版。

## MPLAB XC8

图 6.40 显示了 MPLAB XC8 版本的程序（XC8-WAVE5.C）。在本程序中，通过在程序开始处的配置寄存器定义中添加 PLLCFG = ON 来启用 PLL 时钟倍频器。然后将时钟频率 (_XTAL_FREQ) 更改为 32 MHz。为了在每隔 200 µs 产生中断，需要加载到 Timer0 的值计算如下（分频系数为 16）：

```
TMR0L = 256 - Time / (4 * clockperiod * prescaler)
```

或

```
TMR0L = 256 - 200 / (4 * 0.03125 * 16) = 156
```

请注意，时钟频率现在为 32 MHz，其周期为 0.03125 µs。

## 生成方波

方波可能是最容易生成的波形。如果不需要精确频率，则可以形成一个循环来生成方波信号。例如，假设我们希望在引脚 RB0 上生成 1 kHz（周期 = 1 ms）的方波信号 on pin RB0 of

## 生成正弦波

在本项目中，DAC 连接到微控制器输出，并在 DAC 输出端实时生成一个幅值为 2 V、偏移量为 2.5 V 的 50 Hz 正弦波。

本项目使用 MCP4921 12 位 DAC。该转换器可在 +3.3 V 至 +5 V 范围内工作，典型转换时间为 4.5 ms。DAC 的操作基于标准 SPI 接口。

使用 mikroC PRO for PIC 的三角函数“sin”来计算正弦点。50 Hz 波形的周期 T = 20 ms，即 T = 20,000 us。如果取 100 个点对正弦波进行采样，则每个 Sample 每 200 us 出现一次。因此，我们需要一个定时器中断服务程序，每隔 200 us 产生一次中断，并在该程序内计算一个新的正弦点并将其发送到 DAC。结果是我们将得到一个 50 Hz 正弦波。由于 DAC 是单极性的，我们必须将输出波形移位到高于其最大负值的电平，以便波形始终为正且可由 DAC 输出。

作者：Dogan Ibrahim  
日期：2013 年 9 月  
文件：XC8-WAVES.C

```
#include <xc.h>
#include <math.h>
#include <plib/spi.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP, PLLCFG = ON
#define _XTAL_FREQ 32000000
// DAC module connections
#define Chip_Select PORTCbits.RC0
#define Chip_Select_Direction TRISCbits.TRISC0
// End DAC module connections
// SPI connections
#define SCK_Direction TRISCbits.RC3
#define SDO_Direction TRISCbits.RC5
//
#define T 100 // 100 samples
#define R 0.0628 // 2 * PI/T
#define Amplitude 1638 // 2.5V * 4096/5 V
#define offset 2048 //2.5 * 4096/5 V
unsigned char temp, Count = 0;
float Sample;
unsigned int Value;
float sin[100];
```

图 6.40：MPLAB XC8 程序清单。

