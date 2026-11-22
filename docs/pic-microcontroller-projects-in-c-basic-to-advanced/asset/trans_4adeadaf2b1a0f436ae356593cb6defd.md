

```c
void main()
{
    unsigned long Vin, mV;
    char op[10];

    ANSELB = 0;        // Configure PORTB as digital
    ANSELA = 1;        // Configure RA0 as analog
    TRISB = 0;         // Configure PORTB as outputs
    TRISA = 1;         // Configure RA0 as input

    // Configure the LCD to use 4-bits, in multiple display mode
    //
    Delay_Seconds(1);
    OpenXLCD(FOUR_BIT & LINES_5X7);

    // Configure the A/D converter
    //
    OpenADC(ADC_FOSC_2 & ADC_RIGHT_JUST & ADC_20_TAD,
            ADC_CH0 & ADC_INT_OFF,
            ADC_TRIG_CTMU & ADC_REF_VDD_VSS & ADC_REF_VDD_VSS);

    while(BusyXLCD());
    WriteCmdXLCD(DON);     // Wait if the LCD is busy
    while(BusyXLCD());     // Turn Display ON
    while(BusyXLCD());
    WriteCmdXLCD(0x06);    // Wait if the LCD is busy
    putsXLCD("VOLTMETER"); // Move cursor right
    Delay_Seconds(2);      // Display heading
    LCD_Command(2);        // 2 s delay
    LCD_Clear();           // Clear display

    for(;;)                // Endless loop
    {
        LCD_Clear();       // Clear LCD
        SelChanConvADC(ADC_CH0); // Select channel 0 and start conversion
        while(BusyADC());  // Wait for completion
        Vin = ReadADC();   // Read converted data
        mV = (Vin * 5000) >> 10; // Move result x 5000/1024
        LCD_Move(1,1);     // Move to row = 1, column = 1
        putsXLCD("mV = "); // Display "mV = "
        mV = (Vin * 5000) >> 10; // mv = Vin x 5000/1024
        itoa(op, mV, 10);  // Convert mV into ASCII string
        //
        // Display result on LCD
        //
        LCD_Move(1,6);     // Move to row = 1, column = 6
        putsXLCD(op);      // Display the measured voltage
        Delay_Seconds(1);  // Wait 1 s
    }
}
```

## 项目 5.13—生成声音

### 项目描述

本项目展示了如何使用简单的蜂鸣器生成不同频率的声音。本项目展示了如何使用蜂鸣器播放简单的旋律“生日快乐”。

图 5.72 显示了本项目的框图。

### 项目硬件

蜂鸣器是一种小型压电器件，受激时会发出声音输出。通常，蜂鸣器使用方波信号（也称为脉冲宽度调制（PWM）信号）来激励。信号的频率决定了生成声音的音调，信号的占空比可用于增加或降低音量。大多数蜂鸣器的工作频率范围为 2–4 kHz。生成声音所需的 PWM 信号可以使用 PIC 微控制器的 PWM 模块来产生。

在本项目中，一个蜂鸣器通过晶体管开关连接到 PIC18F45K22 类型微控制器的引脚 RC2，如图 5.73 所示。

如果您使用的是 EasyPIC V7 开发板，应选择以下跳线：

- J21: 选择 RC2

### 项目 PDL

演奏旋律时，每个音符以特定的时长和特定的频率演奏。此外，两个连续音符之间需要一定的间隔。从中央 C（即 C4）开始的音乐音符频率如下所示。音符的泛音是通过将频率加倍获得的。例如，C5 的频率为 2 × 262 = 524 Hz。

| 音符 | C4 | C4# | D4 | D4# | E4 | F4 | F4# | G4 | G4# | A4 | A4# | B4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hz | 261.63 | 277.18 | 293.66 | 311.13 | 329.63 | 349.23 | 370 | 392 | 415.3 | 440 | 466.16 | 493.88 |

![](img/1211a917271e756b4192a7e17be95088_158_0.png)

图 5.72：项目框图。

![](img/1211a917271e756b4192a7e17be95088_159_0.png)

图 5.73：项目电路图。

要演奏一首歌曲的曲调，我们需要知道其音乐音符。每个音符以特定的时长演奏，两个连续音符之间有一定的时间间隔。

接下来我们想知道如何生成具有所需频率和时长的声音。幸运的是，mikroC Pro for PIC 编译器提供了一个声音库，包含以下两个函数：

- **Sound_Init**：此函数用于指定声音设备连接到哪个端口和哪个引脚
- **Sound_Play**：此函数从初始化函数指定的端口引脚生成具有指定频率（赫兹）和时长（毫秒）的方波信号。上表中给出的频率已近似为其最接近的整数，因为该函数仅接受整数频率。

在本项目中，我们将生成经典的“生日快乐”旋律，因此我们需要知道音符及其时长。这些在下表中给出，其中时长以毫秒为单位，应乘以 400 以获得正确值。

| 音符 | C4 | C4 | D4 | C4 | F4 | E4 | C4 | D4 | C4 | G4 | F4 | C4 | C4 | C5 | A5 | F4 | E4 | D4 | A4# | A4# | A4 | F4 | G4 | F4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 时长 | 1 | 1 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 3 | 1 | 1 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 4 |

本项目的 PDL 如图 5.74 所示。基本上，使用两个表来存储音符及其对应的时长。然后，在循环中调用 Sound_Play 函数来播放所有音符。旋律在 3 秒延迟后重复。

```
BEGIN
Create Notes and Durations tables
Initialize the Sound library
DO FOREVER
DO for all notes
play the note with specified duration
Delay 100 ms
ENDDO
ENDDO
Wait 3 s
END
```

图 5.74：本项目的 PDL。

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单（MIKROC-SOUND1.C）如图 5.75 所示。表 Notes 和 Durations 分别存储每个音符的频率（赫兹）和时长（1/400 毫秒）。初始化声音库后，建立一个无限循环，在该循环中，每个音符以指定的时长播放。每个音符之间使用 100 毫秒的间隔。可以更改时长和间隔以增加或降低旋律的速度。

### MPLAB XC8

MPLAB XC8 编译器没有内置声音库。但是，我们可以编写自己的函数来生成声音。我们可以生成用于驱动蜂鸣器的精确方波的方法基本有两种：使用处理器内置的 PWM 模块，或编写定时器中断服务例程。PWM 模块的问题是无法使用 PWM 模块生成音频频率信号。在本节中，我们将了解如何开发定时器中断服务例程来生成音频频段的方波。

我们希望生成的音乐音符频率在几百到几千赫兹的范围内。我们将使用 Timer0 的 16 位中断模式，这样每次产生中断时，我们都会切换连接到蜂鸣器的输出端口引脚。因此，我们将有效地生成方波。

当 TIMER0 以 16 位模式运行时，要在时间 T 后产生中断，应加载到寄存器 TMR0H 和 TMR0L 的值由以下公式给出

```
TMR0H:TMR0L = 65,536 – T/4 x Tosc x Prescaler value
```

我们的时钟频率为 8 MHz，其周期为 Tosc = 0.125 μs。如果将预分频器设置为 2，则上述方程变为

```
TMR0H:TMR0L = 65,536 – T
```

```
/*************************************************
PLAYING MELODY
*************************************************/
```

在本项目中，一个蜂鸣器连接到使用 8 MHz 晶体的 PIC18F45K22 微控制器的端口引脚 RC2。

该程序播放经典的“生日快乐”旋律。

```
Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-SOUND1.C
###############################################################/
#define Max_Notes 25

void main()
{
    unsigned char i;

    unsigned int Notes[Max_Notes] =
    {
        262, 262, 294, 262, 349, 330, 262, 262, 294, 262, 392,
        349, 262, 262, 524, 440, 349, 330, 294, 466, 466, 440,
        349, 392, 349
    };

    unsigned char Durations[Max_Notes] =
    {
        1, 1, 2, 2, 3, 1, 1, 2, 2, 2, 3, 1, 1, 2, 2, 2, 2,
        1, 1, 2, 2, 2, 3
    };

    ANSELC = 0;        // Configure PORTC as digital
    Sound_Init(&PORTC, 2);   // Initialize the Sound library

    for(;;)            // Endless loop
    {
        for(i = 0; i < Max_Notes; i++)    // Do for all notes
        {
            Sound_Play(Notes[i], 400*Durations[i]);   // Play the notes
            Delay_ms(100);            // Note gap
        }
        Delay_Ms(3000);        // Repeat after 3 s
    }
}
```

### 图 5.75：mikroC Pro for PIC 程序清单。

产生中断的时间 T 取决于我们希望生成的波形的频率 f。当发生中断时，如果输出信号处于逻辑 1，则将其清除为 0；如果处于逻辑 0，则将其置为 1。假设我们希望生成占空比相等的方波，则时间 T（微秒）由以下公式给出

T = 500,000/f

