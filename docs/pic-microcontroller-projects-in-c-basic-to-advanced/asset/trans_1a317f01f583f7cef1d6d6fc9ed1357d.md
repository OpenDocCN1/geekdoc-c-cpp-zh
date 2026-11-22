

## 生成三角波形

在本项目部分中，我们将生成具有以下规格的三角波形：

| 输出电压 | 0 至 +5 V |
| 频率 | 100 Hz（周期：10 ms） |
| 步长 | 0.1 ms |

项目的电路图如图 6.25 所示。由于所需周期为 10 ms，波形的上升和下降部分各为 454 µs。因此应加载到定时器寄存器的值应更改为

```
TMR0L = 256 - Time / (4 * clockperiod * prescaler)

or

TMR0L = 256 - 454 / (4 * 0.125 * 8) = 142
```

图 6.33 显示了程序清单（MIKROC-WAVE3.C）。中断服务程序代码也已更改以生成所需的三角波形。

生成的波形如图 6.34 所示，使用 PGSCU250 PC 示波器。垂直轴为每格 1 V，水平轴为每格 5 ms。

## 生成任意波形

在本项目部分中，我们将生成一个任意波形。将绘制波形的一个周期，并提取波形在不同点的值并加载到查找表中。程序将在适当的时间输出数据点以生成所需的波形。

要生成的波形的一个周期形状如图 6.35 所示。假设所需周期为 20 ms（50 Hz）。

## 三角波形生成

本项目展示了如何使用微控制器生成具有指定频率的三角波形。使用 PIC18F45K22 微控制器，配合 8 MHz 晶振。

生成的三角波形由从 0V 到 +5V 的 11 个上升步和 11 个下降步组成，频率为 100 Hz（周期 10 ms，5 ms 上升和 5 ms 下降）。

使用 MCP4921 DAC 芯片将生成的信号转换为模拟信号。这是一个由 SPI 总线信号控制的 12 位转换器。

此版本的程序使用 Timer0 中断以指定频率生成波形。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-WAVE3.C

```
// DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

float Sample = 0.0, Inc = 0.1;

//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
 char temp;

 Chip_Select = 0; // Enable DAC chip

 // Send High Byte
temp = (value >> 8) & 0x0F; // Store bits 8:11 to temp
temp |= 0x30; // Define DAC setting (choose 1x gain)
SPI1_Write(temp); // Send high byte via SPI

 // Send Low Byte
temp = value; // Store bits 0:7 to temp
SPI1_Write(temp); // Send low byte via SPI

 Chip_Select = 1; // Disable DAC chip
}
//
```

图 6.33：mikroC Pro for the PIC 程序清单。

```
// Timer interrupt service routine. Program jumps here at every 10 ms
//
void interrupt (void)
{
    unsigned int DAC_Value;
    TMR0L = 142;    // Reload timer register
    INTCON.TMR0IF = 0;    // Clear timer interrupt flag
    //
    // Generate the Triangle waveform
    //
    DAC_Value = Sample * 4095;
    DAC(DAC_Value);    // Send to DAC converter
    Sample = Sample + Inc;    // Next sample
    if(Sample > 1.0 || Sample < 0)
    {
        Inc = -Inc;
        Sample = Sample + Inc;
    }
}
```

```
void main()
{
    ANSELC = 0;    // Configure PORTC as digital
    Chip_Select = 1;    // Disable DAC
    Chip_Select_Direction = 0;    // Set CS as output
    SPI1_Init();    // Initialize SPI module
    //
    // Configure TIMER0 interrupts
    //
    T0CON = 0x02;    // TIMER0 in 8-bit mode
    TMR0L = 142;    // Load Timer register
    INTCON = 0xA0;    // Enable global and Timer0 interrupts
    for(;;)
    {
        // Wait for interrupts
    }
}
```

### 图 6.33（续）

![](img/1211a917271e756b4192a7e17be95088_232_0.png)

### 图 6.34：生成的三角波形。

![](img/1211a917271e756b4192a7e17be95088_233_0.png)

### 图 6.35：要生成的波形。

波形取以下值：

| 时间 (ms) | 幅度 (V) | 时间 (ms) | 幅度 (V) |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 11 | 5.000 |
| 1 | 0.625 | 12 | 5.000 |
| 2 | 1.250 | 13 | 4.364 |
| 3 | 1.875 | 14 | 3.750 |
| 4 | 2.500 | 15 | 3.125 |
| 5 | 3.125 | 16 | 2.500 |
| 6 | 3.750 | 17 | 1.875 |
| 7 | 4.375 | 18 | 1.250 |
| 8 | 5.000 | 19 | 0.625 |
| 9 | 5.000 | 20 | 0 |
| 10 | 5.000 | | |

项目的电路图如图 6.25 所示。由于所需周期为 20 ms，每个采样时间为 1 ms。应加载到定时器寄存器的值计算如下：

```
TMR0L = 256 - \frac{Time}{4 * clockperiod * prescaler}

or

TMR0L = 256 - \frac{1000}{4 * 0.125 * 8} = 6
```

图 6.36 显示了 mikroC Pro for PIC 程序清单（名为 MIKROC-WAVE4.C）。在程序开头，波形点存储在名为 Waveform 的浮点数组中，并使用名为 Sample 的指针对该数组进行索引。定时器配置为每毫秒产生一次中断。在定时器中断服务程序内部，将波形样本发送到 DAC，并递增指针 Sample 以准备下一个样本。程序的其余部分与前一个项目相同。

## 任意波形生成

本项目展示了如何使用微控制器生成具有指定频率的任意波形。使用 PIC18F45K22 微控制器，配合 8 MHz 晶振。

首先绘制生成的波形，提取波形点并存储在浮点数组中。在此示例中，Waveform 的周期为 20 ms，使用 20 个 Waveform 点定义。

使用 MCP4921 DAC 芯片将生成的信号转换为模拟信号。这是一个由 SPI 总线信号控制的 12 位转换器。

此版本的程序使用 Timer0 中断以指定频率生成波形。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-WAVE4.C

```
/* DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

unsigned char Sample = 0;
//
// Store the waveform points in an array
//
float Waveform[] = {0, 0.625, 1.250, 1.875, 2.5, 3.125, 3.750, 4.375, 5, 5,
5, 5, 5, 4.375, 3.750, 3.125, 2.5, 1.875, 1.250, 0.625};
//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
    char temp;

    Chip_Select = 0; // Enable DAC chip

    // Send High Byte
    temp = (value >> 8) & 0x0F; // Store bits 8:11 to temp
    temp |= 0x30; // Define DAC setting (choose 1x gain)
    SPI1_Write(temp); // Send high byte via SPI

    // Send Low Byte
    temp = value; // Store bits 0:7 to temp
```

图 6.36：mikroC Pro for PIC 程序清单。

```
SPI1_Write(temp);       // Send low byte via SPI
Chip_Select = 1;        // Disable DAC chip
}
```

图 6.36（续）

图 6.37 显示了程序生成的波形。在此，垂直轴为每格 1 V，水平轴为每格 5 ms。

## 生成正弦波形

在本项目部分中，我们将了解如何使用内置三角函数 sin 生成低频正弦波，然后将输出发送到 DAC。

