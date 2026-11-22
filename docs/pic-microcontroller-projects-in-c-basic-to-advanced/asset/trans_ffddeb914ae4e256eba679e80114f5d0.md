

## 微型电子琴

在本项目中，一个 4 x 4 键盘连接到 PIC18F45K22 微控制器的 PORTC。蜂鸣器连接到端口引脚 RE1。键盘的组织方式是按下一个键会播放一个音符。键盘上的音符组织如下：

| C4 | D4 | E4 | F4 |
|---|---|---|---|
| G4 | A4 | B4 | C5 |
| C#4 | D#4 | F#4 | G#4 |
| A4# | | | |

```
Author: Dogan Ibrahim
Date: September 2013
File: MIKROC-MUSIC.C
```

```
//******************************************************************/
// Keypad module connections
char keypadPort at PORTC;
// End of keypad module connections
//
//
// Start of MAIN program
//
void main()
{
unsigned char MyKey;
unsigned Notes[] = {0,262,294,330,349,392,440,494,524,277,311,370,415,466};
ANSELE = 0; // Configure PORTE as digital
ANSELC = 0; // Configure PORTC as digital
TRISC = 0xF0; // RC4-RC7 are inputs
Keypad_Init(); // Initialize keypad library
Sound_Init(&PORTB, 1); // Initialize sound library
// Program loop
//
for(;) // Endless loop
{
do
MyKey = Keypad_Key_Press(); // Get code of pressed key
while(!MyKey);
if(MyKey <= 13)Sound_Play(Notes[MyKey], 100); // Play the note
}
}
```

图 6.57: mikroC Pro for PIC 程序清单。

在此循环中，确定按下键的代码，并将其用作 Notes 数组的索引，以播放对应按键的音符。按下键时，音符播放最短为 100 ms。有效键码范围为 1 到 13，代码大于 13 的键不会播放。

## 项目 6.7—带 LCD 显示器的频率计

### 项目描述

在本项目中，我们探讨带 LCD 显示器的简单频率计的设计。

测量外部信号频率基本上有两种方法。

### 方法 I

这可能是最简单的方法。要测量频率的信号连接到微控制器计数器（定时器）的时钟输入。计数器在已知时间窗口内启用，并读取总计数。由于每个计数对应外部信号的一个时钟脉冲，我们可以轻松确定其频率。例如，假设时间窗口设置为 1 s，且计数器在 1 s 结束时达到 1000，则信号频率为 1 kHz。因此，我们可以直接将计数器值显示为信号的频率（单位：赫兹）。这样，使用 16 位计数器，我们可以测量高达 65,535 Hz 的频率。如果使用 32 位计数器，可测量的最大频率将为 4,294,967,295 Hz。对于高频测量，我们实际上可以使用 16 位计数器，并在每次计数器溢出（65535–0）时递增一个变量。然后可以通过将该变量乘以 65536 并加上当前计数器读数来得到总计数。

使用 1 s 时间窗口的好处是，我们可以通过简单读取计数器值来直接以赫兹显示频率。这也意味着测量分辨率为 1 Hz，对于大多数测量来说是可接受的。将时间窗口增加到 10 s 会将分辨率提高到 0.1 Hz。另一方面，将时间窗口减小到 0.1 s 会将分辨率降低到 10 Hz。图 6.58 说明了这种方法。

### 方法 II

在此方法中，测量信号两个或多个连续沿之间的时间。然后可以轻松计算周期和频率。一旦检测到信号的前沿，计数器（定时器）即开始计数。当检测到下一个前沿时，计数器停止。然后可以轻松计算经过的时间，从而得到信号的周期和频率。例如，假设计数器配置为使用内部时钟以 1 µs 的速率计数，如果两个沿之间的经过时间为 1000 µs，则信号周期为 1 ms（1 kHz）。测量精度取决于内部时钟的精度和外部信号的频率稳定性。为了提高精度，有时会采集超过两个信号沿。

![](img/1211a917271e756b4192a7e17be95088_263_0.png)

图 6.58: 频率测量—方法 I。

![](img/1211a917271e756b4192a7e17be95088_264_0.png)

图 6.59: 项目电路图。

在本项目中，将通过设计频率计系统来说明方法 I 的使用。

### 使用方法 I

图 6.59 显示了项目的电路图。在此设计中，Timer0 以 16 位计数器模式使用。要测量频率的外部信号施加到 Timer0 时钟输入 T0CKI (RA4)。LCD 连接到微控制器的 PORTB，与之前的 LCD 项目一样。

Timer1 用于创建 1 s 时间窗口。由于微控制器时钟频率较高，无法使用 Timer1 生成 1 s 延迟。相反，定时器配置为每 250 ms 产生一个中断，当产生 4 个中断时，假设已过去 1 s。

```
BEGIN
Configure PORTA and PORTB as digital
Configure RA4 (T0CKI) as input
Initialize LCD
DO FOREVER
    Clear Timer0 registers
    Load Timer1 registers for 250 ms interrupt
    Clear Overflow and Carry
    Enable Overflow and Timer1
    Wait until 1 s elapsed (Cnt = 4)
    Stop Timer0 and Timer1
    Calculate Timer0 count
    Convert count into string
    Clear Display
    Display heading "Frequency (Hz)"
    Display the frequency
    Wait 1 s
ENDDO
END
```

图 6.60: 项目的 PDL。

假设分频器设置为 8，要加载到 Timer1 寄存器以在 250 ms（250,000 µs）间隔产生中断的值，可根据以下公式计算：

TMR0L = 65536 - Time / (4 * clockperiod * prescaler)

or

TMR0L = 65536 - 250000 / (4 * 0.125 * 8) = 3036

十进制 3036 等同于十六进制 0x0BDC。因此，TMR0H = 0x0B 且 TMR0L = 0xDC。

### 项目 PDL

项目 PDL 如图 6.60 所示。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 6.61 (MIKROC-FREQ1.C) 所示。在程序开始时，PORTA 和 PORTB 配置为数字模式。RA4 配置为输入，LCD 已初始化，光标已禁用。

## 频率计

本项目是一个频率计。要测量频率的信号施加到 PIC18F45K22 微控制器的引脚 RA4 (T0CKI)，该微控制器使用 8 MHz 晶体振荡器工作。该项目测量频率并在 LCD 上以 Hz 显示。

测量分辨率为 1 Hz。该项目可以测量从 1 Hz 到几 MHz 的频率。

该项目使用 2 个定时器，TIMER0 和 TIMER1。TIMER1 用于打开宽度为 1 s 的时间窗口。在此期间，外部信号的脉冲递增计数器。1 s 结束时，两个定时器都停止。TIMER0 中的计数直接以 Hz 给出频率。

两个定时器都产生中断以提高精度。TIMER0 使用一个名为“Overflow”的变量来查找它溢出了多少次（如果有）。此变量用于计算总计数。TIMER1 每 250 ms 中断一次，并在每次中断时递增名为 Cnt 的变量。当 Cnt = 4 时，假设已过去 1 s。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-FREQ01.C

```
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define PULSE PORTA.RA4

unsigned int Overflow;
unsigned char Cnt;
// Timer interrupt service routineProgram jumps here at every 10 ms
//
void interrupt (void)
{
if((INTCON.TMR0IF == 1))
{
    // Increment Overflow count
    INTCON.TMR0IF = 0;    // Clear Timer0 interrupt flag
}
if(PIR1.TMR1IF == 1)
{
    // Reload timer register
    TMR1H = 0x0B;
    TMR1L = 0x0DC;
    Cnt++;
    PIR1.TMR1IF = 0;    // Clear Timer1 interrupt flag
}
}

void main()
{
    unsigned char Txt[11];
    unsigned long Elapsed;
    unsigned char b_Byte, H_Byte;

    ANSELA = 0;    // Configure PORTA as digital
    ANSELB = 0;
    TRISA.RA4 = 1;    // RA4 is input
    Lcd_Init();    // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF);    // Disable cursor

// Configure TIMER0 for 16-bit mode, no prescaler, clock provided by external
// signal into pin TOCKI. Timer is not started here
//
    TOCON = 0x28;    // TIMER0 16-bit,no prescaler,TOCKI clk

// Configure Timer1 for 250 ms Overflow. Timer1 is not started here
//
    T1CON = 0x36;

    PIE1 = 0x01;    // Enable TIMER1 interrupts
    PIR1.TMR1IF = 0;    // Clear TIMER1 interrupt flag
    INTCON = 0xE0;    // Enable TIMER0 and TIMER1 interrupts

for(;;)
{    // Wait for interrupts
    TMR0H = 0;    // Clear Timer0 registers
    TMR0L = 0;
    TMR1H = 0x0B;    // Load Timer1 registers
    TMR1L = 0x0DC;
    //
    Overflow = 0;    // Clear Overflow count
    Cnt = 0;
//
}
}
```

图 6.61: mikroC Pro for PIC 程序清单。

