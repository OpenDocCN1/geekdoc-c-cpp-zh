

![](img/1211a917271e756b4192a7e17be95088_218_0.png)

主设备的SDI。主设备生成SCK信号，以便在总线上传输数据。在每个时钟脉冲中，1位数据从主设备移动到从设备，或从从设备移动到主设备。通信仅在主设备和从设备之间进行，从设备之间不能相互通信。需要注意的是，由于没有识别从设备的机制，任何时候只能有一个从设备处于活动状态。因此，从设备具有使能线（例如CS），这些线通常由主设备控制。主设备与多个从设备之间的典型通信可以如下：

- 主设备使能从设备1。
- 主设备发送SCK信号以读取或写入从设备1的数据。
- 主设备禁用从设备1并使能从设备2。
- 主设备发送SCK信号以读取或写入从设备2的数据。
- 上述过程按需继续。

PIC18F微控制器提供一组或多组专用的SPI总线兼容引脚，以使微控制器能够连接到SPI从设备外设。mikroC Pro for PIC和MPLAB XC8编译器都提供SPI库，以简化SPI总线上的编程和通信。

## 生成锯齿波形

在本项目部分中，我们将按照以下规格生成锯齿波形：

| 输出电压 | 0 到 +5 V |
| 频率 | 100 Hz（周期：10 ms） |
| 步长 | 0.1 ms |

![](img/1211a917271e756b4192a7e17be95088_219_0.png)

图6.25：项目电路图。

项目的电路图如图6.25所示。一种MCP4921型串行DAC连接到PIC18F45K22微控制器的SPI端口（PORTC）。微控制器与DAC之间使用以下连接：

| 微控制器引脚 | DAC引脚 |
| :--- | :--- |
| RC3 (SCK) | SCK |
| RC5 (SDO) | SDI |
| RC0 | CS |

如果您使用的是EasyPIC V7开发板和12位DAC板，只需将DAC板插入开发板的PORTC IDC10连接器，并配置DAC板的DIL跳线以实现上述连接。另外，将DAC板上的参考电压跳线设置为+5 V。

MCP4921是由Microchip Inc.制造的12位串行DAC，具有以下基本规格：

- 12位分辨率，
- 最高20-MHz时钟频率（SPI），
- 快速建立时间4.5 µs，
- 单位或2x增益输出，
- 外部Vref输入，

![](img/1211a917271e756b4192a7e17be95088_220_0.png)

图6.26：MCP4921 DAC引脚布局。

- 2.7–5.5 V工作电压，
- 扩展温度范围（–40到+125 °C），
- 8引脚DIL封装。

图6.26显示了MCP4921的引脚布局。引脚定义如下：

| 引脚 | 描述 |
|---|---|
| Vdd, AVss | 电源和地 |
| CS | 片选（低电平使能芯片） |
| SCK, SDI | SPI总线时钟和数据输入 |
| VOUTA | 模拟输出 |
| VrefA | 参考输入电压 |
| LDAC | DAC输入锁存（将输入数据传输到DAC寄存器。通常接地，以便CS控制数据传输）。 |

数据以2字节形式写入DAC。低字节指定数字输入数据的位D0:D8。高字节由以下位组成：

| 位 | 描述 |
|---|---|
| D8:D11 | 数字输入数据的位D8:D11 |
| SHDN | 1：输出掉电模式，0：禁用输出缓冲器 |
| GA | 输出增益控制：0：增益为2x，1：增益为1x |
| BUF | 0：输入未缓冲，1：输入缓冲 |
| A/B | 0：写入DACA；1：写入DACB（MCP4921仅支持DACA） |

## 项目PDL

项目的PDL如图6.27所示。

## 项目程序

## mikroC Pro for PIC

mikroC Pro for PIC程序名为MIKROC-WAVE1.C，如图6.28所示。在程序开始处，定义了DAC的CS使能输入。PORTC被配置为数字，并使用内置函数SPI_Init初始化SPI总线模块。在主程序中，形成一个无限循环，并在for循环中发送锯齿波形的步骤。由于波形中有11个步骤

```
BEGIN
    Define DAC port
    Configure PORT C as digital
    Initialize SPI module
    DO FOREVER
        Generate 11 step sawtooth wave
        Send the steps to DAC
        Wait 909 µs
    ENDDO
END
```

```
BEGIN/DAC
    Enable DAC
    Send high byte with 1x gain
    Send low byte
    Disable DAC
END/DAC
```

图6.27：项目PDL。

（0–10）在波形中，所需频率为100 Hz，即周期10 ms，那么每个步骤的持续时间应为10,000/11 = 909 µs。使用delay_us函数生成所需的延迟。DAC函数在其参数中接收数字数据（0–4095）并将数据发送到DAC。芯片被使能（CS = 0），并先通过将输出增益设置为1x发送高字节。然后，通过SPI总线发送低字节。

图6.29显示了使用PSCGU250数字示波器获得的输出波形。在此，垂直轴为每格1 V，水平轴为每格5 ms。为清晰起见，图表向下移动了0 V点。请注意，波形的周期约为13 ms（即频率约为77 kHz，而非100 Hz）。这是因为*for*循环内部的语句造成的延迟。我们将在下一节中了解如何提高频率。

mikroC Pro for PIC SPI库支持以下函数（这些函数中的“x”可以是1或2，用于指定要使用的SPI模块编号）：

- SPIx_Init：在主模式下初始化SPI模块，使用Fosc/4时钟，在低到高边沿传输数据，并在间隔中间采样数据。
- SPIx_Init-Advanced：类似于SPIx_Init，但可以选择各种初始化参数。
- SPIx_Read：从SPI总线读取一个字节。
- SPIx_Write：通过SPI总线写入一个字节。

## 锯齿波形生成

本项目展示了如何使用微控制器生成具有指定频率的锯齿波形。使用PIC18F45K22微控制器配合8 MHz晶振。

生成的锯齿波形幅值为0到+5 V，频率为100 Hz（周期：10 ms）。

使用MCP4921 DAC芯片将生成的信号转换为模拟信号。这是一个由SPI总线信号控制的12位转换器。

程序员：Dogan Ibrahim
日期：2013年9月
文件：MIKROC-WAVE1.C

```
/******************************************************************/
// DAC module connections
sbit Chip_Select at RC0_bit;
sbit Chip_Select_Direction at TRISC0_bit;
// End DAC module connections

//
// This function sends 12 bits digital data to the DAC. The data is passed
// through the function argument called "value"
//
void DAC(unsigned int value)
{
  char temp;

  Chip_Select = 0;       // Enable DAC chip

  // Send High Byte
  temp = (value >> 8) & 0x0F;   // Store bits 8:11 to temp
  temp |= 0x30;        // Define DAC setting (choose 1x gain)
  SPI1_Write(temp);    // Send high byte via SPI

  // Send Low Byte
  temp = value;        // Store bits 0:7 to temp
  SPI1_Write(temp);    // Send low byte via SPI

  Chip_Select = 1;   // Disable DAC chip
}

void main()
{
  float i;
  unsigned int DAC_Value;
```

图6.28：mikroC Pro for PIC程序清单。

```
ANSELC = 0;
Chip_Select = 1;
Chip_Select_Direction = 0;
SPI1_Init();
//
// Generate the Sawtooth waveform
//
for(;)
{
    for(i = 0; i <= 1; i = i + 0.1)
    {
        DAC_Value = i * 4095;
        DAC(DAC_Value);
        Delay_us(909);
    }
}
```

图6.28（续）

![](img/1211a917271e756b4192a7e17be95088_223_0.png)

图6.29：生成的锯齿波形。

SPI_Set_Active：设置要使用的活动SPI模块（适用于具有多个SPI模块的处理器）。

## 修改后的锯齿波程序

图6.29中给出的程序可以通过使用定时器生成非常接近909 µs的中断来改进。然后可以在ISR中将数据发送到DAC。

图6.30显示了修改后的程序（MIKROC-WAVE2.C）。Timer0以8位模式使用。要生成909 µs的延迟，加载到定时器寄存器中的值计算如下（项目6.1）

