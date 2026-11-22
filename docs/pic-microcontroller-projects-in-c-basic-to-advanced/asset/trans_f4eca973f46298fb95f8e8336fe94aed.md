

### 主程序

```
Main Program:
BEGIN
Define LCD - microcontroller interface
Assign symbols MODE, UP, DOWN to port pins
Configure PORTB, PORTC, PORTD as digital
Configure RD0, RD1, RD2 as inputs
Initialize LCD
Initialize I²C bus
IF SETUP button
CALL Set_Date_Time to read new date and time values
CALL SET_RTC to load the new values into clock chip
ENDIF
DO FOREVER
CALL Read_Date_Time to read date and time from the clock chip
CALL Convert_Date_Time to convert into displayable format
CALL Display_Date_Time to display the date and time on the LCD
ENDDO
END
```

```
BEGIN/Set_Date_Time
Display maximum field value
WHILE MODE button not pressed
IF UP button pressed
Increment value
IF value > maximum
Set value = minimum
ENDIF
ENDIF
IF DOWN button pressed
Decrement value
IF value < minimum
Set value = maximum
ENDIF
ENDIF
WEND
Return new value to the calling program
END/Set_Date_Time
```

```
BEGIN/Set_RTC
Convert date and time into BCD
Load date and time to the clock chip
END/Set_RTC
```

```
BEGIN/Read_Date_Time
Get date and time from the clock chip
END/Read_Date_Time
```

```
BEGIN/Convert_Date_Time
```

### 图 7.64：项目 PDL.

```
Convert date and time into ASCII for display
END/Convert_Date_Time
BEGIN/Display_Date_Time
Display converted date on row 1
Display converted time on row 2
END/Display_Date_Time
```

### 图 7.64 续。

- 继续按住 UP 按钮，直到显示 8。
- 按 MODE 按钮将字段更改为分钟：
  - 分钟：
  - 59
- 继续按住 UP 按钮，直到显示 10。
- 按 MODE 按钮将字段更改为秒：
  - 秒：
  - 59
- 继续按住 UP 按钮，直到显示 15。
- 按 MODE 按钮终止设置。时钟应从设置的日期和时间开始工作。

在程序开始时，LCD 与微控制器之间的连接已定义。符号 MODE、UP、DOWN 和 SETUP 被分配到端口位，PORTB、PORTC、PORTD 配置为数字，RD0、RD1 和 RD2 引脚配置为输入。然后，初始化 LCD 和 I2C 模块。如果在复位期间按下 MODE 按钮（MODE = 0），程序进入 SETUP 阶段。在此阶段，如前所述，通过 UP/DOWN/MODE 按钮使用函数 Set_Date_Time 读取新的日期和时间值。此函数在 LCD 的第一行显示要修改的字段。用户通过按 UP 或 DOWN 按钮更改显示的值。当显示所需值时，按 MODE 按钮移动到下一个字段。此过程持续到选择最后一个字段值，然后程序调用函数 SET_RTC 将新的日期和时间值加载到 PCF8583 的寄存器中。

程序的其余部分在无限循环中执行。在此处，使用函数 Read_Date_Time 从 PCF8583 读取日期和时间。调用函数 Convert_Date_Time 将这些值转换为可在 LCD 上显示的形式。最后，调用函数 Display_Date_Time 显示日期和时间。

## 实时时钟

本项目关于使用 RTC 芯片 PCF8583 设计一个精确的实时时钟（RTC）。

PCF8583 芯片连接到 PIC18F45K22 微控制器的 I2C 引脚（模块 E1）。PCF8583 与微控制器之间的连接如下（SDA 和 SCL 线通过电阻上拉）：

| PCF8583 | 微控制器 |
|---------|----------|
| SDA     | SDA1 (RC4) |
| SCL     | SCL1 (RC3) |

PCF8583 的时钟定时由 32.768 kHz 晶体提供。使用 3 个按钮开关来初始设置时钟：

- MODE (RD0)：选择要设置的日期或时间字段
- UP (RD1)：递增值
- DOWN (RD2)：递减值

LCD 连接到微控制器的 PORTB，以帮助设置时钟并实时显示时钟数据。

微控制器使用 8 MHz 晶体运行，PLL 禁用（即实际运行时钟频率为 8 MHz）。

软件有 2 个阶段：SETUP 和 RUNNING。如果在启动期间按下 MODE 按钮，则进入 SETUP 阶段。在此阶段，时钟设置为当前日期和时间。如果在启动期间未按下 MODE 按钮，则进入 RUNNING 阶段，这是时钟的正常运行状态，日期和时间在 LCD 上以以下格式显示：

```
dd-mm-yyyy
hh:mm:ss
```

作者：Dogan Ibrahim  
日期：2013 年 10 月  
文件：MIKROC-12C.C

```
******************************************************************
```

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
```

### 图 7.65：mikroC Pro for PIC 程序。

```
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections
```

```
#define MODE PORTD.RD0        // MODE button
#define UP PORTD.RD1         // UP button
#define DOWN PORTD.RD2       // DOWN button
#define SETUP 0
```

```
unsigned char seconds, minutes, hours, day, month, year;
unsigned char newsecond, newmonth, newyear, newhour, newminutes, newseconds;
// This function reads the Date and Time from the RTC chip
void Read_Date_Time()
```

```
{
  I2C1_Start();              // Send START bit to RTC chip
  I2C1_Wr(0xD0);             // Address the RTC chip
  I2C1_Wr(0x02);             // Start from address 2 (seconds)
  I2C1_Repeated_Start();     // Start repeated START bit
  I2C1_Wr(0xD1);             // Address the RTC chip for reading
  seconds = I2C1_Rd(1);      // Read seconds, send ack
  minutes = I2C1_Rd(1);      // Read minutes, send ack
  hours = I2C1_Rd(1);        // Read hours, send ack
  day = I2C1_Rd(1);          // Read year/day, send ack
  month = I2C1_Rd(0);        // Read month, no ack (last byte)
  I2C1_Stop();               // Send STOP bit to RTC chip
}
```

```
//
// This function converts the date-time into correct format for displaying on the LCD. The
// numbers in RTC memory are in BCD form and are converted as follows:
//
// extract upper byte, shift right 4 bits, multiply by 10, add lower byte.
//
// For example, number 25 in RTC memory is stored as 31. I.e bit pattern: "0001 0101".
//
// After the conversion we obtain the required number 25.
//
// Convert_Date_Time()
```

```
{
  seconds = ((seconds & 0xF0) >> 4)*10 + (seconds & 0x0F);
  minutes = ((minutes & 0xF0) >> 4)*10 + (minutes & 0x0F);
  hours   = ((hours & 0xF0) >> 4)*10 + (hours & 0x0F);
  month   = ((month & 0x10) >> 4)*10 + (month & 0x0F);
  year    = (day & 0xC0) >> 6;
  day     = ((day & 0x30) >> 4)*10 + (day & 0x0F);
}
```

### 图 7.65 续

```
// Display the date and time on the LCD
//
void Display_Date_Time()
{
    //
    // Write day, month, year as: dd=mm=xxxx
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
// This function gets the date and Time from the user via the 3 buttons. New values
// of Date and Time are returned to the calling program. Initially the maximum values
// are shown and these can be changed using the UP and DOWN buttons.
//
unsigned char Set_Date_Time(unsigned char *str, unsigned char min, unsigned char max)
{
    unsigned char c, Txt[4];
    ByteToStr(max, Txt);
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,str);
    Lcd_Out(1,4,Txt);
    c = max;
    Lcd_Out(2,1,Txt);
    while(MODE == 1)
    {
        if(UP == 0)
        {
            Delay_Ms(10);
            while(UP == 0);
            c++;
            if(c > max)c = min;
        }
        if(DOWN == 0)
        {
            Delay_Ms(10);
            while(DOWN == 0);
        }
    }
```

