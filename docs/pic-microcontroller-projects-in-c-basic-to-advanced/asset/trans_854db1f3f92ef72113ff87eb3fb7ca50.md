
```
// const char character[] = {0,4,31,2,4,0,0};
void CustomChar(char pos_row, char pos_char) {
    char i;
    Lcd_Cmd(64);
    for (i = 0; i <= 7; i++) Lcd_Chr_CP(character[i]);
    Lcd_Cmd(_LCD_RETURN_HOME);
    Lcd_Chr(pos_row, pos_char, 0);
}
//
// Start of Main program
//
void main()
{
    ANSELB = 0; // Configure PORTB as digital
    TRISB = 0; // Configure PORTB pins as output

    Lcd_Init(); // Initialize LCD
    Lcd_Cmd(_LCD_CLEAR); // Clear display
    Lcd_Cmd(_LCD_CURSOR_OFF); // Cursor off

    Lcd_Out(1, 1, "Right arrow"); // Display text "Right arrow"
    CustomChar(1, 13); // Display the "right arrow" symbol
    while(1); // End of program, wait here forever
}
```

### 图 5.82（续）

![](img/1211a917271e756b4192a7e17be95088_169_0.png)

### 图 5.83：LCD 显示屏。

配置为数字输出端口。LCD 被初始化、清屏，并关闭光标。然后，调用 Lcd_Out 函数显示文本“Right arrow”，起始位置为 LCD 的第 1 行第 1 列。函数 CustomChar 由编译器生成，该函数在指定的行和列位置显示创建的字体。

图 5.83 显示了 LCD 显示屏的图片。

## 项目 5.15——数字温度计

### 项目描述

本项目介绍了一款数字温度计的设计。使用模拟温度传感器来感知温度，并将温度显示在 LCD 上。数字温度计的框图如图 5.84 所示。

本项目使用 LM35DZ 类型模拟温度传感器。这是一个三引脚小型传感器，提供与所测温度成正比的模拟输出电压。输出电压公式为

V₀ = 10 mV/°C

例如，在 20 °C 时，输出电压为 200 mV；在 25 °C 时为 250 mV，以此类推。

### 电路图

本项目的电路图如图 5.85 所示。温度传感器连接到微控制器的模拟输入 AN0 (RA0)。LCD 连接到 PORTB，与之前的 LCD 项目相同。

### 项目 PDL

本项目的 PDL 非常简单，如图 5.86 所示。

![](img/1211a917271e756b4192a7e17be95088_170_0.png)

### 图 5.84：数字温度计框图。

![](img/1211a917271e756b4192a7e17be95088_171_0.png)

### 图 5.85：本项目电路图。

### 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序名为 MIKROC-THERMO.C，该项目的程序清单如图 5.87 所示。在项目开始时，使用 sbit 语句定义微控制器与 LCD 之间的连接。

```
BEGIN
    Define LCD connections
    Configure PORTA and PORTB as digital
    Configure RA0 (AN0) as input
    Initialize LCD
DO FOREVER
    Read temperature from channel 0
    Convert reading into millivolts
    Divide by 10 to find the temperature in Degrees C
    Convert temperature into string
    Display
    Display reading "Temperature"
    Display the temperature
    Wait 1 s
ENDDO
END
```

### 图 5.86：本项目的 PDL。

```
/********************************************************************
 Digital Thermometer
 ====================================================================

This project is a digital thermometer with LCD display. An LM35DZ type analog temperature sensor is used to sense the temperature. The sensor is connected to analog input AN0 (RA0) of a PIC18F45K22 microcontroller operating with an 8 MHz crystal. The program reads the temperature every second and displays it on the LCD.

+   Programmer: Dogan Ibrahim
+   Date: September 2013
+   File: MIKROC-THERMO.C
```

```
/* LCD module connections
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
/* End LCD module connections */

void main()
{
 unsigned char Txt[14];
 unsigned int temp;
 float mv;
 float tempC;

 ANSELA = 0; // Configure PORTA as digital
 ANSELB = 0; // Configure PORTB as digital
 TRISA.RA0 = 1; // RA0 is input
 Lcd_Init(); // Initialize LCD

 Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor

 for(;;)
 {
 temp = ADC_Read(0); // Read from channel 0
 mv = temp * 5000.0/1024.0; // Convert to mV
 mv = mv/10.0; // mV is now the Degrees C
 Floattostr(mv, txt); // Convert to string
 Lcd_Cmd(_LCD_CLEAR); // Clear LCD
 Lcd_out(1,1,"Temperature"); // Display heading
 Lcd_out(2,1,Txt); // Display temperature
 Delay_ms(1000); // Wait 1 s and repeat
 }
}
```

### 图 5.87：mikroC Pro for PIC 程序清单。

PORTA 被配置为数字输入。LCD 被初始化、清屏，并关闭光标。程序的其余部分在无限循环中执行。在此，从模拟通道 0 (AN0 或 RA0) 读取温度，通过乘以 5000 并除以 A/D 转换器分辨率（10 位）将其转换为毫伏，然后除以 10 以求得温度。随后将温度转换为字符串并在 LCD 上显示。本程序使用浮点运算来查找并显示温度，以提高精度。

## 中级 PIC18 项目

### 章节大纲

- 项目 6.1——使用外部中断的四位多路复用七段发光二极管事件计数器 175
- 项目描述 175
- 项目硬件 177
- 项目 PDL 179
- 项目程序 179
- mikroC Pro for PIC 179
- 修改后的程序 186
- MPLAB XC8 186

- 项目 6.2——带键盘和液晶显示器的计算器 190
- 项目描述 190
- 项目硬件 191
- 项目 PDL 192
- 项目程序 192
- 使用内置键盘功能的程序 198
- MPLAB XC8 201

- 项目 6.3——大小游戏 206
- 项目描述 206
- 生成随机数 207
- 框图 207
- 电路图 208
- 项目 PDL 209
- 项目程序 209
- mikroC Pro for PIC 209

- 项目 6.4——生成波形 214
- 项目描述 214
- DAC 转换器 215
- SPI 总线 216
- 生成锯齿波 217
- 项目 PDL 219
- 项目程序 219
- mikroC Pro for PIC 219
- 修改后的锯齿波程序 222
- MPLAB XC8 226
- 生成三角波 229
- 生成任意波形 229

- 生成正弦波 234
- mikroC Pro for PIC 236
- 生成方波 239

- 项目 6.5——超声波人体身高测量 248
- 项目描述 248
- 项目硬件 249
- 项目 PDL 251
- 项目程序 252
- mikroC Pro for PIC 252
- MPLAB XC8 258

- 项目 6.6——微型电子琴 258
- 项目描述 258
- 项目硬件 260
- 项目 PDL 260
- 项目程序 260
- mikroC Pro for PIC 260

- 项目 6.7——带 LCD 显示器的频率计 262
- 项目描述 262
- 方法 I 262
- 方法 II 262
- 项目 PDL 264
- 项目程序 264
- mikroC Pro for PIC 264

- 项目 6.8——反应计时器 268
- 项目描述 268
- 项目硬件 269
- 项目 PDL 269
- 项目程序 270
- mikroC Pro for PIC 270

- 项目 6.9——温度和相对湿度测量 277
- 项目描述 277
- 复位 277
- 传输起始序列 278
- 转换命令 279
- 应答 279
- 状态寄存器 279
- 信号输出转换 280
- 框图 281
- 电路图 281
- 项目 PDL 282
- 项目程序 282
- mikroC Pro for PIC 282

- 项目 6.10——带 RS232 串行输出的温度计 290
- 项目描述 290
- 项目硬件 293
- 项目 PDL 294
- 项目程序 294
- mikroC Pro for PIC 294
- 程序测试 297
- 使用 USB-RS232 转换器线缆 297
- 使用 USB UART 端口 299
- MPLAB XC8 299

- 项目 6.11——微控制器与基于 PC 的计算器 304
- 项目描述 304
- 项目硬件 304
- 项目 PDL 304
- 项目程序 306
- 程序测试 306

- 项目 6.12——带 LCD 输出的 GPS 306
- 项目描述 306
- 项目硬件 310
- 项目 PDL 312
- 项目程序 313
- mikroC Pro for PIC 313

- 项目 6.13——开关温度控制 317
- 项目描述 317
- 项目硬件 318
- 项目 PDL 319
- 项目程序 319
- mikroC Pro for PIC 319

在本章中，我们将使用各种外围设备开发更复杂的项目。与前一章一样，每个项目的项目描述、硬件设计、PDL、完整程序清单和程序描述将详细介绍。

## 项目 6.1——使用外部中断的四位多路复用七段发光二极管事件计数器

### 项目描述

本项目与项目 5.10 类似，但此处使用微控制器的定时器中断来刷新显示器。在项目 5.10 中，微控制器一直忙于更新显示器，因此无法执行任何其他任务。例如，如果我们希望在每次计数之间设置 1 秒延迟的计数器，则无法使用项目 5.10 中给出的程序，因为在程序等待 1 秒期间无法更新显示器。

本项目将设计一个基于外部中断的事件计数器，每次检测到外部事件时计数加一并在七段显示器上显示。在本项目中，外部中断输入 INT0 (RB0) 用作事件输入。一个事件被认为是
