

以下函数执行需要六个周期：

```
void test(void)
{
    nop();    : 1 cycle
    movl();   : 1 cycle
    return;   : BRA X, 2 cycles
    }       : X: RETURN 0, 2 cycles
```

请注意，我们也可以分别使用 `__delay_ms(15)` 和 `__delay_ms(5)` 来实现 15 ms 和 5 ms 的延迟，而无需使用 `Delay1KTCYx()` 函数。

下面简要介绍常用的 C18 LCD 函数。

## BusyXLCD

此函数用于检查 LCD 控制器是否忙碌，如果控制器忙碌，则不应向 LCD 发送数据或命令。如果控制器忙碌，该函数返回 1，否则返回 0。程序可以通过使用以下语句强制等待，直到 LCD 控制器准备就绪：

```
while(BusyXLCD());
```

请注意，此函数要求 LCD 的 RW 引脚连接到微控制器（而非接地）。

## OpenXLCD

此函数用于配置微控制器 I/O 端口与 LCD 引脚之间的接口。该函数需要一个参数来指定接口模式（4 位或 8 位），以及 LCD 字符模式和使用的行数。应从以下两组中选择一个值并进行逻辑 AND 运算：

- FOUR_BIT
- EIGHT_BIT
- LINE_5X7
- LINE_5X10
- LINES_5X7

`LINES_5X7` 用于多行显示。例如，如果我们使用四线连接连接一个具有单行 5x7 字符的 LCD，则应按如下方式初始化该函数：

```
OpenXLCD(FOUR_BIT & LINE_5X7);
```

对于双行显示，初始化如下：

```
OpenXLCD(FOUR_BIT & LINES_5X7);
```

LCD 与微控制器 I/O 端口之间的实际物理连接在文件 `xlcd.h` 中定义，默认设置在 4 位模式下使用 PORTB 引脚，其中端口的低 4 位（RB0–RB3）连接到 LCD 的高数据线（D4–D7）（有关默认连接的更多信息，请参阅手册 MPLAB C18 C Compiler Libraries）。

LCD 与微控制器之间的默认连接如下所示。请注意，假设 E 和 RS 分别连接到 RB4 和 RB5。如果使用 EasyPIC V7 开发板，则正好相反。此外，在 EasyPIC V7 开发板上，RW 引脚连接到地。

| LCD 引脚 | 微控制器引脚 |
| :--- | :--- |
| E | RB4 |
| RS | RB5 |
| RW | RB6 |
| D4 | RB0 |
| D5 | RB1 |
| D6 | RB2 |
| D7 | RB3 |

可以通过编辑 `xlcd.h` 文件来修改 LCD 与微控制器之间的连接。之后，需要重新编译 `xlcd` 例程并将其添加到目标微控制器的微控制器库中。

## putcXLCD

此函数用向 LCD 写入一个字节。字节作为参数传递给该函数。在以下示例中，字符 "A" 显示在 LCD 上：

```
unsigned char x = 'A';
putcXLCD(x);
```

## putsXLCD

此函数将数据内存中的字符串写入 LCD。当检测到 NULL 字符时，写入停止。此函数的示例用法如下：

```
char txt[] = "My text";
putsXLCD(txt);
```

## putrsXLCD

此函数将程序内存中的字符串写入 LCD。当检测到 NULL 字符时，写入停止。此函数的示例用法如下：

```
putrsXLCD("My Computer");
```

## SetDDRamAddr

此函数设置显示数据地址。例如，使用此函数，我们可以向 LCD 的指定行和列写入数据。在调用此函数之前，应检查 LCD 的忙碌状态。

每个字符占用一个 DDRAM 地址。第一行地址从 00 到 0x27，第二行地址从 0x40 到 0x67。例如，要将光标移动到第二行开头，DDRAM 地址将为 0x40，所需命令为：

```
SetDDRamAddr(0x40);
```

## WriteCmdXLCD

此函数向 LCD 发送命令。可以在命令参数中指定以下命令：

- DOFF 关闭显示
- CURSOR_OFF 启用显示，隐藏光标
- BLINK_ON 启用光标闪烁
- BLINK_OFF 禁用光标闪烁
- SHIFT_CUR_LEFT 将光标左移
- SHIFT_CUR_RIGHT 将光标右移
- SHIFT_DISP_LEFT 将显示向左移动
- SHIFT_DISP_RIGHT 将显示向右移动

此外，可以在参数中指定表 5.13 中给出的 LCD 控制函数来控制 LCD。

重要的是，在向 LCD 控制器发送命令时，控制器不应忙碌（使用 `BusyXLCD` 函数检查）。下面给出了一些示例命令：

```
WriteCmdXLCD(BLINK_ON); // Blink ON
WriteCmdXLCD(1); // Clear LCD
```

## 表 5.13：LCD 函数

| 命令 | 操作 |
|---|---|
| 0x1 | 清除显示 |
| 0x2 | 光标归位 |
| 0x0C | 光标关闭 |
| 0x0E | 下划线光标开启 |
| 0x0F | 闪烁光标开启 |
| 0x10 | 将光标左移一位 |
| 0x14 | 将光标右移一位 |
| 0x80 | 将光标移动到第一行开头 |
| 0xC0 | 将光标移动到第二行开头 |
| 0x94 | 将光标移动到第三行开头 |
| 0xD4 | 将光标移动到第四行开头 |

![](img/1211a917271e756b4192a7e17be95088_154_0.png)

图 5.70：项目电路图。

图 5.70 显示了在使用 MPLAB XC8 编译器时本项目的电路图。请注意，这与图 5.66 类似，但 LCD 的 E 和 RS 引脚互换，并且 RW 引脚连接到微控制器的 RB6 引脚。

本项目的 MPLAB XC8 程序版本如图 5.71 所示（XC8-LCD1.C）。程序中使用了以下函数：

- Delay_Seconds：按指定秒数创建延迟
- DelayFor18TCY：18 周期延迟（xlcd 库所需）
- DelayPORXLCD：15 ms 延迟（xlcd 库所需）
- DelayXLCD：5 ms 延迟（xlcd 库所需）
- LCD_Clear：清除 LCD
- LCD_Move：将光标移动到指定行和列

该程序配置 LCD 和 A/D 转换器。然后，显示标题 "VOLTMETER"，程序进入无限循环。在该循环中，读取通道 0 的外部电压并将其转换为毫伏。然后使用 MPLAB XC8 函数 `itoa` 将电压转换为 ASCII 字符串，并从 LCD 的第 6 列开始显示。经过 1 秒延迟后，此过程重复。

## 带 LCD 显示的电压表

在本项目中，LCD 连接到 PORTB。另外，输入端口 AN0 用作模拟输入。要测量的电压施加到 AN0。微控制器读取模拟电压，将其转换为数字，然后在 LCD 上显示。

模拟输入范围为 0 至 5 V。本项目使用 PIC18F45K22 型微控制器，并使用 8 MHz 晶振运行。

模拟数据使用 Adc_Read 内置函数读取。

LCD 与微控制器的连接如下：

| 微控制器 | LCD |
| :--- | :--- |
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | RS |
| RB6 | RW |

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-LCD1.C

```
#include <xc.h>
#include <stdlib.h>
#include <plib/adc.h>
#include <plib/delays.h>
#include <plib/timers.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HS
#define _XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}
```

图 5.71：MPLAB XC8 程序清单。

```
//
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
//
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}
```

```
//
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}
```

```
//
// This function clears the screen
//
void LCD_clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```

```
//
// This function moves the cursor to position row,column
//
void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40*(row - 1) + column;
    while (BusyXLCD());
    SetDDRamAddr( ddaddr );
}
```

## 图 5.71 续

