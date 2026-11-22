
unsigned char getkeypad()
{
    unsigned char i, Key = 0;

    PORTC = 0x01;        // Start with column 1
    while((PORTC & MASK) == 0)  // While no key pressed
    {
        PORTC = (PORTC << 1);   // next column
        Key++;
        if(Key == 4)
        {
            PORTC = 0x01;       // Back to column 1
            Key = 0;
        }
    }
    Delay_Ms(20);        // Switch debounce

    for(i = 0x10; i != 0; i <<=1)   // Find the key pressed
    {
        if((PORTC & i) != 0) break;
        Key += 4;
    }
    PORTC = 0x0F;
    while((PORTC & MASK) != 0);     // Wait until key released
    Delay_Ms(20);                   // Switch debounce
    return (Key);                   // Return key number
}

//
// Start of MAIN program
//
void main()
{
    unsigned char MyKey, i, j, op[12];
    unsigned long Calc, Op1, Op2;
    char *lcd;

    ANSELB = 0;        // Configure PORTB as digital
    ANSELC = 0;        // Configure PORTC as digital
    TRISB = 0;         // PORTB are outputs (LCD)
    TRISC = 0xF0;      // RC4-RC7 are inputs

    //
    // Configure LCD
    //
    Lcd_Init();        // Initialize LCD
}

### 图 6.13 续

Lcd_Cmd(_LCD_CLEAR); // Clear LCD
Lcd_Out(1,1,"CALCULATOR"); // Display CALCULATOR
Delay_ms(2000); // Wait 2 s
Lcd_Cmd(_LCD_CLEAR); // Clear display

//
// Program loop
//
// for(;;) // Endless loop
{
    MyKey = 0;
    Op1 = 0;
    Op2 = 0;

    Lcd_Out(1,1,"No1: "); // Display No1:
    while(1) // Get first no
    {
        MyKey = getkeypad();
        if(MyKey == Enter)break; // If ENTER pressed
        MyKey++; // Key number pressed
        if(MyKey == 10)MyKey = 0; // If 0 key pressed
        Lcd_Chr_Cp(MyKey + '0');
        Op1 = 10 * Op1 + MyKey; // First number in Op1
    }

    Lcd_Out(2,1,"No2: "); // Display No2:
    while(1) // Get second no
    {
        MyKey = getkeypad();
        if(MyKey == Enter)break; // If ENTER pressed
        MyKey++; // Key number pressed
        if(MyKey == 10)MyKey = 0; // If 0 key pressed
        Lcd_Chr_Cp(MyKey + '0');
        Op2 = 10 * Op2 + MyKey; // Second number in Op2
    }

    Lcd_Cmd(_LCD_CLEAR); // Clear LCD
    Lcd_Out(1,1,"Op: "); // Display Op:
    MyKey = getkeypad(); // Get operation
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,"Res="); // Display Res=
    switch(MyKey) // Perform the operation
    {
    case Plus:
        Calc = Op1 + Op2; // If ADD
        break;
    case Minus:
        Calc = Op1 - Op2; // If Subtract
        break;
    case Multiply:
        Calc = Op1 * Op2; // If Multiply
        break;
    }

### 图 6.13 续

case Divide:
    Calc = Op1/Op2;             // If Divide
    break;
}
LongToStr(Calc, op);          // Convert to string in op
lcd = Trim(op);               // Remove leading blanks
Lcd_Out_Cp(lcd);              // Display result
Delay_ms(5000);               // Wait 5 s
Lcd_Cmd(_LCD_CLEAR);          // Clear LCD
}

### 图 6.13 续

消抖处理是在按下开关键后等待约 20 ms，并在开关键释放后也等待约 20 ms。在本项目中，触点消抖在函数 getkeypad 中完成。

## 使用内置键盘功能的程序

在图 6.13 的程序清单中，已开发出名为 getkeypad 的函数，用于从键盘读取按键。mikroC Pro for PIC 语言具有一个内置键盘库，其中包含函数 Keypad_Key_Press 和 Keypad_Key_Click，可在按下按键时从键盘读取按键。返回的键代码为 1–16（请注意，返回的按键编号不是从 0 到 15）。图 6.14 显示了使用 Keypad_Key_Click 函数实现计算器项目的修改程序（MIKROC-KEYPAD2.C）清单。电路图与图 6.11 相同。

在使用任何键盘函数之前，必须先调用 Keypad_Init 函数来初始化键盘库。此外，必须在程序开头声明键盘的连接端口。在本项目中，键盘连接到 PORTC，必须在程序开头做出以下声明：

```
char keypadPort at PORTC;
```

## 带键盘和 LCD 的计算器

在本项目中，一个 4 x 4 键盘连接到 PIC18F45K22 微控制器的 PORTC。另外，一个 LCD 连接到 PORTB。该项目是一个简单的计算器，可以执行整数运算。

按键标记如下：

```
1 2 3 4
5 6 7 8
9 0 Enter
+ - * /
```

本版本的程序使用了内置键盘库。

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：MIKROC-KEYPAD2.C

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

// Keypad module connections
char keypadPort at PORTC;
// End of keypad module connections

#define Enter 12
#define Plus 13
#define Minus 14
#define Multiply 15
#define Divide 16

//
// Start of MAIN program
//
void main()
```

### 图 6.14：修改后的 mikroC Pro for PIC 程序清单。

```
{
    unsigned char MyKey, j, op[12];
    unsigned long Calc, Op1, Op2;
    char *lcd;

    ANSELB = 0;     // Configure PORTB as digital
    ANSELC = 0;     // Configure PORTC as digital
    TRISB = 0;      // PORTB are outputs (LCD)
    TRISC = 0xF0;   // RC4-RC7 are inputs

    Keypad_Init();  // Initialize keypad library

    // Configure LCD
    //
    Lcd_Init();     // Initialize LCD
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,"CALCULATOR"); // Display CALCULATOR
    Delay_ms(2000);   // Wait 2 s
    Lcd_Cmd(_LCD_CLEAR); // Clear display

    // Program loop
    //
    for(;;) {       // Endless loop
    {
        MyKey = 0;
        Op1 = 0;
        Op2 = 0;

        Lcd_Out(1,1,"No1: ");   // Display No1:
        while(1) {      // Get first no
        {
            do
            MyKey = Keypad_Key_Click();
            while(!MyKey);

            while(MyKey);     // If ENTER pressed
            if(MyKey == Enter)break;
            if(MyKey == 10)MyKey = 0;   // If 0 key pressed
            Lcd_Chr_Cp(MyKey + '0');
            Op1 = 10 * Op1 + MyKey; // First number in Op1
        }

        Lcd_Out(2,1,"No2: ");   // Display No2:
        while(1) {      // Get second no
        {
            do
            MyKey = Keypad_Key_Click();
            while(!MyKey);

            while(MyKey);     // If ENTER pressed
            if(MyKey == Enter)break;
            if(MyKey == 10)MyKey = 0;   // If 0 key pressed
            Lcd_Chr_Cp(MyKey + '0');
            Op2 = 10 * Op2 + MyKey; // Second number in Op2
        }
    }
}
```

### 图 6.14 续

Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"Op: ");        // Display Op:
do
MyKey = Keypad_Key_Click(); // Get operation
while(!MyKey);
Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"Res: ");       // Display Res=
switch(MyKey)               // Perform the operation
{
case Plus:
    Calc = Op1 + Op2;           // If ADD
    break;
case Minus:
    Calc = Op1 - Op2;           // If Subtract
    break;
case Multiply:
    Calc = Op1 * Op2;           // If Multiply
    break;
case Divide:
    Calc = Op1/Op2;             // If Divide
    break;
}
LongToStr(Calc, op);        // Convert to string in op
lcd = Ltrim(op);            // Remove leading blanks
Lcd_Out_Cp(lcd);            // Display result
Delay_ms(5000);             // Wait 5 s
Lcd_Cmd(_LCD_CLEAR);        // Clear LCD
}

![](img/1211a917271e756b4192a7e17be95088_202_0.png)

## MPLAB XC8

图 6.15 显示了 MPLAB XC8 版本程序的程序清单。请注意，使用 MPLAB XC8 编译器时，默认的 LCD 连接略有不同，其中 RB4 连接到 E 而不是 RS，RB5 连接到 RS 而不是 E。另外，LCD 的 RW 引脚连接到微控制器的 RB6。

/**********************************************************
 CALCULATOR WITH KEYPAD AND LCD
 **********************************************************/

在本项目中，一个 4 x 4 键盘连接到 PIC18F45K22 微控制器的 PORTB。另外，一个 LCD 连接到 PORTC。该项目是一个简单的计算器，可以执行整数运算。

LCD 与微控制器的连接如下：

| 微控制器 | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | R/S |
| RB6 | RW |

按键组织如下：

```
0 1 2 3
4 5 6 7
8 9 10 11
12 13 14 15
```

按键标记如下：

```
1 2 3 4
5 6 7 8
9 0 * /
+ - * /
```

作者：Dogan Ibrahim
日期：2013 年 8 月
文件：XC8-KEYPAD.C
**********************************************************/

#include <xc.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <spi/delays.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 80000000

#define MASK 0xF0
#define Enter 11
#define Plus 12
#define Minus 13

### 图 6.15：MPLAB XC8 程序清单。
