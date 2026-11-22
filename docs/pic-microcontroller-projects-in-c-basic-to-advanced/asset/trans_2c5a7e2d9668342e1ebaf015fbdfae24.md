

![](img/1211a917271e756b4192a7e17be95088_145_0.png)

图 5.65: 项目框图。

在本书中，我们将按照以下表格将 LCD 连接到微控制器：

| LCD 引脚 | 微控制器引脚 |
|---|---|
| D4 | RB0 |
| D5 | RB1 |
| D6 | RB2 |
| D7 | RB3 |
| RS | RB4 |
| E | RB5 |

## 项目硬件

图 5.65 显示了项目的框图。微控制器读取模拟电压，将其转换为数字，进行格式化，然后在 LCD 上显示。

项目的电路图如图 5.66 所示。要测量的电压（0 至 5 V 之间）施加到端口 AN0，该端口在软件中配置为模拟输入。LCD 如前所述连接到微控制器的 PORTB。使用电位计调节 LCD 显示器的对比度。

## 项目 PDL

项目的 PDL 如图 5.67 所示。程序开始时，PORTB 配置为输出，PORTA 配置为输入。然后配置 LCD 和 A/D 转换器。程序随后进入无限循环，其中模拟输入电压转换为数字并在 LCD 上显示。此过程每秒重复一次。

## 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序清单（MIKROC-LCD1.C）如图 5.68 所示。程序开始时，使用若干 *sbit* 语句定义 LCD 与微控制器之间的连接。PORTB 定义为输出，PORTA 定义为输入。然后配置 LCD，文本“VOLTMETER”在 LCD 上显示 2 秒。通过将寄存器 ADCON1 设置为 0x80 配置 A/D，使 A/D 结果右对齐，Vref 电压设置为 VDD（+5 V），且所有 PORTA 引脚配置为模拟输入。消息“VOLTMETER”在 LCD 第一行显示 2 秒。

主程序循环以 for 语句开始。在该循环中，LCD 被清除，使用语句 Adc_Read(0) 从通道 0（引脚 AN0）读取模拟数据。转换后的数字数据存储在变量 Vin 中，该变量声明为 unsigned long。A/D 转换器宽 10 位，因此有 1024 个步骤（0–1023），对应参考电压 5000 mV。每个步骤对应 5000 mV/1024 = 4.88 mV。在循环中，变量 Vin 通过乘以 5000 并

```
BEGIN
    Configure PORTB as digital outputs
    Configure RA0 as input
    Configure LCD
    Display heading LCD
    Configure the A/D converter
DO FOREVER
    Read analog data (voltage) from channel 0
    Format the data
    Display the data (voltage)
    Wait 1 s
END DO
END
```

图 5.67: 项目的 PDL。

## 带 LCD 显示的电压表

在本项目中，LCD 连接到 PORTB。此外，输入端口 AN0 用作模拟输入。要测量的电压施加到 AN0。微控制器读取模拟电压，将其转换为数字，然后在 LCD 上显示。

模拟输入范围为 0 至 5 V。本项目使用 PIC18F45K22 类型微控制器，配合 8 MHz 晶体振荡器工作。

模拟数据使用 Adc_Read 内置函数读取。

LCD 连接到微控制器如下：

| 微控制器 | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | RS |
| RB5 | E |

```
/*
Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-LCD1.C
*******************************************************************/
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

void main()
{
    unsigned long Mv, mV;
    unsigned char op[12];
    unsigned char j,lcd[5];
}
```

图 5.68: mikroC Pro for PIC 程序清单。

```
char *str;

ANSELB = 0;     // Configure PORTB as digital
ANSELA = 1;     // Configure RA0 as analog
TRISB = 0;      // Configure PORTB as outputs
TRISA = 1;      // Configure RA0 as input

//
// Configure LCD
//
Lcd_Init();     // LCD is connected to PORTB
Lcd_Cmd(_LCD_CLEAR);               // Hide cursor
Lcd_Cmd(_LCD_CURSOR_OFF);
Lcd_Out(1,1,"VOLTMETER");
Delay_ms(2000);

//
// Configure A/D converter. AN0 is used in this project.
//
ADCON1 = 0x80;    // Use AN0 and Vref = +5 V

//
// Program loop
//
for(;;) {       // Endless loop
    Lcd_Cmd(_LCD_CLEAR);   // Clear LCD
    Vin = Adc_Read(0);     // Read from channel 0 (AN0)
    Lcd_Out(1,1,"mV = ");  // Display "mV = "
    mV = Vin * 5000 >> 10; // mV = Vin x 5000/1024
    LongToStr(mV, op);     // Convert to string into op
    str = Ltrim(op);       // Remove leading spaces

    //
    // Display result on LCD
    //
    Lcd_Out(1,6,str);      // Output to LCD
    Delay_ms(1000);        // Wait 1 s
}
```

图 5.68（续）

除以 1024。除法通过右移 10 位完成。此时，变量 mV 包含以毫伏为单位的转换数据。

调用函数 LongToStr 将 mV 转换为字符数组 op 中的字符串。LongToStr 将长整型变量转换为固定宽度为 12 个字符的字符串。如果生成的字符串少于 12 个字符，则数据左侧填充前导空格。使用内置函数 Ltrim 删除这些前导空格，并将数据存储在名为 str 的字符变量中。调用函数 Lcd_Out 从第 1 行第 6 列开始在 LCD 上显示数据。例如，如果测量电压为 1267 mV，则在 LCD 上显示为

```
mV = 1267
```

表 5.12: MPLAB XC8 LCD 函数

| 函数 | 描述 |
| :--- | :--- |
| BusyXLCD | 检查 LCD 控制器是否忙 |
| OpenXLCD | 配置 LCD 的 I/O 端口线并初始化 |
| putcXLCD | 向 LCD 写入一个字节数据 |
| putsXLCD | 将数据存储器中的字符串写入 LCD |
| putrsXLCD | 将程序存储器中的字符串写入 LCD |
| ReadAddrXLCD | 从 LCD 控制器读取地址字节 |
| ReadDataXLCD | 从 LCD 控制器读取一个字节 |
| SetCGRamAddr | 设置字符发生器地址 |
| SetDDRamAddr | 设置显示数据地址 |
| WriteCmdXLCD | 向 LCD 写入命令（在发送命令前 LCD 不得忙） |

上述过程在 1 秒延迟后重复。

## MPLAB XC8

由于 LCD 函数的原因，MPLAB XC8 版本的程序稍微复杂一些。表 5.12 列出了可用的 MPLAB XC8 LCD 函数。请注意，使用这些函数时，必须在程序开头包含头文件“xlcd.h”。

LCD 库要求在使用 LCD 库的程序中包含以下延迟函数：

- DelayFor18TCY：延迟 18 个周期
- DelayPORXLCD：延迟 15 ms
- DelayXLCD：延迟 5 ms

假设微控制器时钟频率为 4 MHz，则指令周期时间为 1 µs。时钟频率为 8 MHz 时，指令周期时间为 0.5 µs。图 5.69 显示了如何针对 4 MHz 和 8 MHz 时钟频率大约获得上述延迟函数。18 个周期的延迟通过 NOP 操作获得，每个 NOP 操作执行一个周期。没有“return”语句的函数结束需要两个周期。当使用“return”语句时，BRA 语句分支到函数末尾，在那里执行 RETURN 0 以从函数返回，从而增加两个周期。例如，以下函数执行需要四个周期：

```
void test(void)
{
   nop();    : 1 cycle
   nop();    : 1 cycle
}        : RETURN 0, takes 2 cycles
```

### 4 MHz 时钟

```
#include<delays.h>

void DelayFor18TCY(void)
{
    Nop(); Nop(); Nop(); Nop();     // 18 cycle delay
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
void DelayPORXLCD(void)
{
    // 15 ms delay
    Delay1KTCYx(15);
}
```

```
void DelayXLCD(void)
{
    Delay1KTCYx(5);     // 5 ms delay
}
```

### 8 MHz 时钟

```
#include<delays.h>

void DelayFor18TCY(void)
{
    Nop(); Nop(); Nop(); Nop();     // 18 cycle delay
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
void DelayPORXLCD(void)
{
    // 15 ms delay
    Delay1KTCYx(30);
}
```

```
void DelayXLCD(void)
{
    Delay1KTCYx(10);     // 5 ms delay
}
```

图 5.69: 4 MHz 和 8 MHz 时钟的 LCD 延迟函数。

