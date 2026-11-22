

```c
c--;
if(c < min || c == 255)c = max;    // Decrement value
    // if less than min, rollover to max
ByteToStr(c, Txt);    // Convert selected value to string
Lcd_Out(2,1,Txt);    // Display selected value on LCD
}
Delay_Ms(10);
while(MODE == 0);    // Wait until MODE button is released
return c;    // return number to calling program
}
```

```c
// This function sets the RTC with the new Date and Time values. The number to be sent to
// the RTC chip is divided by 10, shifted left 4 digits, and the remainder is added to it. Thus,
// for example if the number is decimal 25, it is converted into bit pattern '0010 0101' and
// stored at the appropriate RTC memory location
//
void set_RTC()
{
//
```

```c
// Convert Date and Time into a format compatible with the RTC chip
//
seconds = ((newseconds / 10) << 4) + (newseconds % 10);
minutes = ((newminutes / 10) << 4) + (newminutes % 10);
hours   = ((newhour   / 10) << 4) + (newhour   % 10);
month   = ((newmonth  / 10) << 4) + (newmonth  % 10);
day     = (newyear < 6 ) + ((newday / 10) << 4) + (newday % 10);
```

```c
I2C1_Start();    // Send START bit to RTC chip
I2C1_Wr(0xA0);    // Address the RTC chip
I2C1_Wr(0x00);    // Start from address 0
I2C1_Wr(0x80);    // Pause RTC counter
I2C1_Wr(0x00);    // Write to hundredths memory location
I2C1_Wr(hundredths);    // Write to hundredths memory location
I2C1_Wr(seconds);    // Write to seconds memory location
I2C1_Wr(minutes);    // Write to minutes memory location
I2C1_Wr(hours);    // Write to hours memory location
I2C1_Wr(day);    // Write to year/day memory location
I2C1_Wr(month);    // Write to month memory location
I2C1_Stop();    // Send STOP bit
```

```c
I2C1_Start();    // Send START bit to RTC chip
I2C1_Wr(0xA0);    // Address the RTC chip
I2C1_Wr(0);    // Start from address 0 (Configuration reg.)
I2C1_Wr(0);    // Write 0 to Conf reg to start counter
I2C1_Stop();    // Send STOP bit
}
```

```c
void main()
{
    ANSELB = 0;        // Configure PORTB as digital
    ANSELC = 0;        // Configure PORTC as digital
    ANSELD = 0;        // Configure PORTD as digital
    TRISD.RD0 = 1;     // Configure RD0 (MODE)as input
    TRISD.RD1 = 1;     // Configure RD1 (UP) as input
    TRISD.RD2 = 1;     // Configure RD2 (DOWN) as input

    Lcd_Init();        // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor
    Lcd_Cmd(_LCD_CLEAR);      // Clear LCD

    I2C1_Init(100000);   // Initialize I2C module

    // If the MODE button is pressed on startup we must get into SETUP phase
    //
    if(MODE == SETUP)   // If SETUP mode
    {
      while(MODE == SETUP);   // Wait until MODE button is released
      newday = Set_Date_Time("DAY*", 1, 31);   // Get current day
      newmonth = Set_Date_Time("MONTH*", 1, 12); // Get current month
      newyear = Set_Date_Time("YEAR (201x)*", 3, 6); // Get current year (201x)
      newhour = Set_Date_Time("HOUR*", 0, 23);   // Get current hour
      newminutes = Set_Date_Time("MINUTES*", 0, 59); // Get current minutes
      newseconds = Set_Date_Time("SECONDS*", 0, 59); // Get current seconds
      //
      // We have got all the new Date and Time values. Now set the RTC with these values
      //
      Set_RTC();
    }

    //
    // Read the Date and Time from the RTC chip and display on the LCD in the following format:
    // Row 1: dd-mm-yyyy
    // Row 2: hh:mm:ss
    //
    Lcd_Out(1, 1, "dd-mm-2013*");
    Lcd_Out(2, 1, "hh:mm:ss*");
    while(1)
    {
      Read_Date_Time();      // Read Date and Time from RTC chip
      Convert_Date_Time();   // Convert into a form to display
      Display_Date_Time();   // Display Date and Time on the LCD
    }
}
```

## Figure 7.65 续

需要注意的是，PCF8583 RTC 芯片以 BCD 格式存储日期和时间值。例如，如果当前分钟数为 28，它在内部存储为“00101000”（即十进制 40）。函数 Convert_Date_Time 使用以下代码将 BCD 分钟转换为十进制：

```
minutes = ((minutes & 0xF0) >> 4)*10 + (minutes & 0x0F);
```

高半字节（“0010”）向右移动四位，变成十进制 2。然后乘以 10 得到 20。接着加上低半字节（8），得到所需的值 28。

函数 Display_Date_Time 将给定数字除以 10 以提取十位数字。然后，将字符 '0' 加到该数字上将其转换为 ASCII，并使用 LCD_Chr 函数显示。个位数字也通过求除以 10 的余数来确定。同样，该值转换为 ASCII 并在 LCD 上显示。使用以下代码：

```
Lcd_Chr(2, 4, (minutes/10) + '0');
Lcd_Chr(2, 5, (minutes % 10) + '0');
```

在加载时钟寄存器之前，进行相反的过程，即将数字转换为 BCD。例如，使用以下代码转换分钟数：

```
minutes = ((newminutes/10) << 4) + (newminutes % 10);
```

将数字除以 10 以找到十位数字。这个数字向左移动四位，使其占据高半字节位置。然后通过求余数确定个位数字，并将其作为第二个 BCD 数字添加到该数字中。

## MPLAB XC8

MPLAB XC8 编译器支持以下 I²C 函数（程序开头必须包含头文件 <plib/i2c.h>）：

| Function | Description |
| --- | --- |
| Ack2C | 生成确认信号 |
| CloseI2C | 禁用 MSSP 模块 |
| DataRdyI2C | 检查 I²C 缓冲区中是否有可用数据 |
| getcI2C | 从 I²C 总线读取一个字节 |
| IdleI2C | 从 I²C 总线读取字符串（主模式下） |
| IdleI2C | 循环直到 I²C 总线空闲 |
| NotAck2C | 生成非确认条件 |
| putcI2C | 向 I²C 总线写入一个字节 |
| putsI2C | 向 I²C 总线写入字符串 |
| RestartI2C | 生成重新启动条件 |
| StartI2C | 生成启动条件 |
| StopI2C | 生成停止条件 |

该程序基本上与 mikroC Pro for PIC 版本相似，但这里的初始化例程和 LCD 函数不同。此外，LCD 的 E、RS 和 RW 引脚分别连接到端口引脚 RB4、RB5 和 RB6。

MPLAB XC8 版本的程序留给读者作为练习。

## Project 7.7—实时闹钟

本项目是 Project 7.5 的扩展。在本项目中，我们使用 PCF8583 RTC 芯片设置每日闹钟。闹钟时间可以像上一个项目一样设置。使用 LED 指示闹钟状态（也可以使用蜂鸣器），当闹钟发生时 LED 亮起。闹钟状态持续到按下按钮停止闹钟。闹钟每天在同一时间发生。

Figure 7.66 显示了本项目的框图。按钮的功能如下：

- MODE：用于进入时钟设置模式。在重置微控制器时保持此按钮按下。在设置时钟或闹钟时间时，此按钮也用于在字段之间移动。
- UP：在时钟或闹钟设置期间使用。按下按钮会增加所选字段中的值。
- DOWN：在时钟或闹钟设置期间使用。按下按钮会减少所选字段中的值。
- ALARM SETUP：用于进入闹钟设置模式。在重置微控制器时保持此按钮按下。
- STOP ALARM：按下此按钮停止当前闹钟状态（关闭 LED）。闹钟将在每天相同的时间发生。

![](img/1211a917271e756b4192a7e17be95088_436_0.png)

Figure 7.66: 本项目框图。

必须将控制和状态寄存器（地址 0x00）的第 2 位置位，以启用闹钟功能。当闹钟发生时，PCF8583 的 INT 引脚从逻辑 1 变为逻辑 0 以指示闹钟状态。可以通过清除控制和状态寄存器的第 0 位来清除 INT 位。

闹钟功能通过寄存器 0x08 配置。Figure 7.67 显示了该寄存器的位定义。要设置每日闹钟，必须设置以下位：

- Bit 7：闹钟发生时降低 INT 引脚。
- Bit 4：设置每日闹钟。

设置每日闹钟时，忽略日期、月份和年份字段。当闹钟寄存器的内容与相关计数器寄存器匹配时，会生成闹钟。

使用 MODE、UP 和 DOWN 按钮将新日期和时间加载到芯片中，如上一个项目所述。使用 ALARM SETUP、MODE、UP 和 DOWN 按钮将新的每日闹钟时间加载到芯片中。以下步骤以将每日闹钟设置为每天 10:00:00 发生为例：

- 在按下 ALARM SETUP 按钮的同时重置微控制器。
- LCD 应该显示：
  ```
  ALRM HOUR:
  23
  ```
- 继续按下 UP 按钮，直到显示 10。
- 按下 MODE 按钮将字段更改为分钟：
  ```
  ALRM MINS:
  59
  ```
- 继续按下 UP 按钮，直到显示 0。
- 按下 MODE 按钮将字段更改为秒：
  ```
  ALRM SECS:
  59
  ```

![](img/1211a917271e756b4192a7e17be95088_437_0.png)

