

- 持续按下 UP 按钮，直到显示 0。
- 按下 MODE 按钮返回时钟模式。每日闹钟时间将设置为 10:00:00。

## 项目硬件

项目的电路图如图 7.68 所示。该电路与图 7.62 给出的电路类似，但此处使用了额外的按钮和一个 LED 用于项目的闹钟部分。此外，PCF8583 的闹钟输出引脚（INT）连接到微控制器的 RC2 引脚。请注意，该引脚为低电平有效，即通常为高电平，发生闹钟时变为低电平。

## 项目 PDL

项目 PDL 如图 7.68 所示。

![](img/1211a917271e756b4192a7e17be95088_438_0.png)

图 7.68：项目电路图。

## 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC 程序清单如图 7.69 所示（MIKROC-12C2.C）。程序的主要部分与前一项目中给出的时钟设置和显示程序相同。在程序开始处，定义了 LCD 与微控制器之间的连接。符号 MODE、UP、DOWN、ALARM SETUP、STOP ALARM 和 SETUP 被分配到端口位，PORTB、PORTC、PORTD 被配置为数字，RD0:RD4 引脚配置为输入。然后，初始化 LCD 和 I²C 模块。如果在复位期间按下 MODE 按钮（MODE = 0），程序进入时钟设置阶段。

如果在复位期间按下 ALARM SETUP 按钮，程序进入闹钟设置阶段。此处，如前所述，通过 UP/DOWN/MODE 按钮读取闹钟小时、分钟和秒，使用 Set_Date_Time 函数。然后，调用 Set_RTC_Alarm 函数以加载 PCF8583 寄存器用于每日闹钟，使闹钟每天在选定时间精确发生。此处，闹钟寄存器加载为 0x90，这启用每日闹钟并选择 INT 引脚作为闹钟输出。在显示当前日期和时间时，程序持续检查 INT 引脚的状态（这也可以配置为外部中断，但外部中断引脚用于 LCD），如果该引脚变为 LOW，则认为发生闹钟条件。程序打开 ALARM LED 以指示闹钟条件。当前闹钟条件可以通过按下 STOP ALARM 按钮来清除。按下此按钮会调用 Reset_Alarm_Flag 函数，该函数清除定时器标志（位于控制和状态寄存器的第 0 位），将 INT 引脚设回 HIGH 以停止闹钟条件。

## 项目 7.8—SD 卡项目—将文本写入文件

在本项目和接下来的几个项目中，我们将使用 SD 卡作为存储设备。但在深入了解这些项目的细节之前，我们应该先了解 SD 卡存储设备的基本原理和操作。

SD 卡通常用于许多需要大量非易失性数据存储的电子设备中。一些应用领域如下：

- 数码相机，
- 摄像机，
- 打印机，
- 笔记本电脑，
- GPS 接收机，

## 实时闹钟

本项目关于使用 PCF8583 RTC 芯片设计一个精确的实时闹钟。

PCF8583 芯片连接到 PIC18F45K22 微控制器的 I2C 引脚（模块 1）。PCF8583 与微控制器之间的连接如下。SDA、SCL 和 INT 线通过电阻上拉：

| PCF8583 | 微控制器 |
|---------|----------|
| SDA | SDA1 (RC4) |
| SCL | SCL1 (RC3) |
| INT | RC2 |

PCF8583 的时钟时序由 32.768 kHz 晶体提供。在本项目中，时钟和每日闹钟均可设置。当发生闹钟时，连接到 RD7 引脚的 LED 将点亮。

- MODE (RD0): 进入时钟设置模式。设置期间也可更改字段
- UP (RD1): 增加值
- DOWN (RD2): 减小值
- ALARM SETUP (RD3): 进入闹钟设置模式
- STOP ALARM (RD4): 停止当前闹钟条件

LCD 连接到微控制器的 PORTB，以帮助设置时钟和闹钟时间，并实时显示时钟数据。

微控制器使用 8 MHz 晶体运行，PLL 禁用（即实际运行时钟频率为 8 MHz）。

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：MIKROC-12C22.C

```
// LCD module connections
sbit LCD_RS at LATB4_bit;
sbit LCD_EN at LATB5_bit;
sbit LCD_D4 at LATB0_bit;
sbit LCD_D5 at LATB1_bit;
sbit LCD_D6 at LATB2_bit;
sbit LCD_D7 at LATB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections
```

图 7.69：mikroC Pro for PIC 程序。

```
#define MODE PORTD.RD0 // MODE button
#define UP PORTD.RD1 // UP button
#define DOWN PORTD.RD2 // DOWN button
#define ALARM_SETUP PORTD.RD3 // ALARM SETUP button
#define STOP_ALARM PORTD.RD4 // Alarm stop button
#define ALARM_INT PORTC.RC2 // RTC clock alarm INT pin
#define ALARM_LED PORTD.RD7 // LED connected to RD7
#define SETUP 0
```

```
unsigned char seconds, minutes, hours, day, month, year;
unsigned char newday, newmonth, newyear, newhour, newminutes, newseconds;
//
//
```

```
// This function reads the Date and Time from the RTC chip
//
void Read_Date_Time()
{
 I2C1_Start(); // Send START bit to RTC chip
 I2C1_Wr(0xA0); // Address the RTC chip
 I2C1_Wr(0x02); // Start from address 2 (seconds)
 I2C1_Repeated_Start(); // Issue repeated START bit
 I2C1_Wr(0xA1); // Read from RTC after address
 seconds = I2C1_Rd(1); // Read seconds, send ack
 minutes = I2C1_Rd(1); // Read minutes, send ack
 hours = I2C1_Rd(1); // Read hours, send ack
 day = I2C1_Rd(1); // Read year/day, send ack
 month = I2C1_Rd(0); // Read month, no ack (last byte to read)
 I2C1_Stop(); // Send STOP bit to RTC chip
}
```

```
//
// This function convert the date-time into correct format for displaying on the LCD. The numbers
// in RTC memory are in BCD form and are converted as follows:
// "extract upper byte, shift right 4 bits, multiply by 10, add lower byte".
// For example, number 25 in RTC memory is stored as 37. i.e. bit pattern: "0010 0101". After the
// conversion we obtain the required number 25.
//
```

```
Convert_Date_Time()
{
 seconds = ((seconds & 0xF0) >> 4)*10 + (seconds & 0x0F);
 minutes = ((minutes & 0xF0) >> 4)*10 + (minutes & 0x0F);
 hours = ((hours & 0xF0) >> 4)*10 + (hours & 0x0F);
 month = ((month & 0x10) >> 4)*10 + (month & 0x0F);
 year = (day & 0xC0) >> 6;
 day = ((day & 0x30) >> 4)*10 + (day & 0x0F);
}
```

```
// Display the date and time on the LCD
//
void Display_Date_Time()
{
    //
    // Write day, month, year as: dd=mm=xxxy
    //
    Lcd_Chr(1, 1, (day / 10) + '0');
    Lcd_Chr(1, 2, (day % 10) + '0');
    Lcd_Chr(1, 4, (month / 10) + '0');
    Lcd_Chr(1, 5, (month % 10) + '0');
    Lcd_Chr(1, 10, year + '0');
    //
    // Write hour, minutes, seconds as: hh:mm:ss
    //
    Lcd_Chr(2, 1, (hours / 10) + '0');
    Lcd_Chr(2, 2, (hours % 10) + '0');
    Lcd_Chr(2, 4, (minutes / 10) + '0');
    Lcd_Chr(2, 5, (minutes % 10) + '0');
    Lcd_Chr(2, 7, (seconds / 10) + '0');
    Lcd_Chr(2, 8, (seconds % 10) + '0');
}
```

```
// This function gets the date and Time from the user via the 3 buttons. New values of Date
// and Time are returned to the calling program. Initially the maximum values are shown
// and these can be changed using the UP and DOWN buttons.
//
unsigned char Set_Date_Time(unsigned char *str, unsigned char min, unsigned char max)
{
    unsigned char c, Txt[4];

    ByteToStr(max, Txt);            // Convert maximum value to string in Txt
    Lcd_Cmd(_LCD_CLEAR);            //
    Lcd_Out(1,1,str);               // Display field name (e.g. "DAY-")
    Lcd_Out(2,1,Txt);               // Display maximum value to start with
    c = max;
    while(MODE == 1)                // While MODE button is not pressed
    {
        if(UP == 0)                 // If UP button is pressed (increment)
        {
            Delay_Ms(10);
            while(UP == 0);         // Wait until UP button is released
            c++;                    // Increment value
            if(c > max) c = min;    // If greater than max, rollover to min
        }
        if(DOWN == 0)               // If DOWN button is pressed
        {
            Delay_Ms(10);
            while(DOWN == 0);       // Wait until DOWN button is released
```

图 7.69（续）

