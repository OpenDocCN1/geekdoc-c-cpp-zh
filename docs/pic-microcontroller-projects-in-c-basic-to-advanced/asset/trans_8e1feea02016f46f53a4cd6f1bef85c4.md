

```c
#define Multiply 14
#define Divide 15
```

```c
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

```c
//
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();

    return;
}
```

```c
//
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);

    return;
}
```

```c
//
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);

    return;
}
```

```c
//
// This function clears the screen
//
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```

```c
// This function moves the cursor to position row,column
//
void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40 * (row-1) + column;
    while(BusyXLCD());
    setDDRamAddr( ddaddr );
}
```

```c
// This function gets a key from the keypad and returns it to calling program
//
unsigned char getkeypad()
{
    unsigned char i, Key = 0;
    PORTC = 0x01;            // Start with column 1
    while((PORTC & MASK) == 0) // While no key pressed
    {
        PORTC = (PORTC << 1); // next column
        Key++;               // column number
        if(Key == 4)
        {
            PORTC = 0x01;    // Back to column 1
            Key = 0;
        }
    }
    __delay_ms(20);          // Switch debounce
    for(i = 0x10; i != 0; i <<=1) // Find the key pressed
    {
        if((PORTC & i) != 0)break;
        Key += Key + 4;
    }
    PORTC = 0x0F;
    while((PORTC & MASK) != 0); // Wait until key released
    __delay_ms(20);          // Switch debounce
    // Return key number
    return( Key );
}
```

图 6.15（续）

```c
// Start of MAIN program
//
void main()
{
    unsigned char MyKey, i,j,op[10];
    unsigned long Calc, Op1, Op2;

    ANSELB = 0;          // Configure PORTB as digital
    ANSELC = 0;          // Configure PORTC as digital
    TRISB = 0;           // PORTB are outputs (LCD)
    TRISC = 0xF0;        // RC4-RC7 are inputs

    OpenXLCD(FOUR_BIT & LINES_5X7); // Initialize LCD
    while(BusyXLCD());   // Wait if the LCD is busy
    WriteCmdXLCD(DON);   // Turn Display ON
    while(BusyXLCD());   // Wait if the LCD is busy
    WriteCmdXLCD(0x06);  // Move cursor right
    putsXLCD("CALCULATOR"); // Display heading
    Delay_Seconds(2);    // 2 s delay
    LCD_Clear();         // Clear display

    // Program loop
    //
    for(;)               // Endless loop
    {
        MyKey = 0;
        Op1 = 0;
        Op2 = 0;

        LCD_Move(1,1);   // Move to row = 1,column = 1
        putrsXLCD("No1: "); // Display No1:
        while(1)         // Get first no
        {
            MyKey = getkeypad();
            if(MyKey == Enter)break; // IF ENTER pressed
            MyKey++;       // Key number pressed
            if(MyKey == 10)MyKey = 0; // If 0 key pressed
            putcXLCD(MyKey+'0');
            Op1 = 10 * Op1 + MyKey; // First number in Op1
        }

        LCD_Move(2,1);   // Move to row = 2,column = 1
        putrsXLCD("No2: "); // Display No2:
        while(1)         // Get second no
        {
            MyKey = getkeypad();
            if(MyKey == Enter)break; // IF ENTER pressed
            MyKey++;
            if(MyKey == 10)MyKey = 0;
            putcXLCD(MyKey + '0');
            Op2 = 10 * Op2 + MyKey;
        }

        LCD_Clear();
        LCD_Move(1,1);
        putrsXLCD("Op: ");

        MyKey = getkeypad();
        LCD_Clear();
        LCD_Move(1,1);
        putrsXLCD("Res=");
        switch(MyKey)
        {
        case Plus:
            Calc = Op1 + Op2;
            break;
        case Minus:
            Calc = Op1 - Op2;
            break;
        case Multiply:
            Calc = Op1 * Op2;
            break;
        case Divide:
            Calc = Op1/Op2;
            break;
        }

        Itoa(op, Calc, 10);
        putrsXLCD(op);
        Delay_Seconds(5);
        LCD_Clear();
    }
}
```

图 6.15
（续）

## 项目 6.3——高/低游戏

### 项目描述

本项目使用 4×4 键盘和 LCD 创建经典的高/低游戏。对于不熟悉如何玩该游戏的读者，本版本游戏的规则如下：

- 计算机将生成 1 到 32767 之间的一个秘密随机数。
- LCD 的第一行将显示 "Guess Now..."。
- 玩家将通过在键盘上输入一个数字并按下 ENTER 键来尝试猜出该数字。
- 如果猜测的数字高于秘密数字，则 LCD 的底行将显示 "HIGH—Try Again"。
- 如果猜测的数字低于秘密数字，则 LCD 的底行将显示 "LOW—Try Again"。
- 如果玩家猜中了数字，则底行将显示 "Well Done..."。
- 程序等待 5 秒，然后游戏重新开始。

### 生成随机数

在我们的程序中，将使用 mikroC Pro for PIC 库函数 "srand" 和 "rand" 生成一个随机整数。必须使用整数参数（或称为“种子”）调用函数 "srand"，以初始化随机数生成器库。 thereafter，每次调用函数 "rand" 时，都将在 1 到 32767 之间生成一个新的随机数。如果使用相同的“种子”对函数 "srand" 进行调用来重新启动程序，则生成的 _数字集_ 是相同的。因此，如果在重置微控制器后重新启动游戏，将生成相同的一组数字。

### 框图

该项目的框图如图 6.10 所示。

键盘上的按键布局如下所示：

1 2 3 A
4 5 6 B
7 8 9 C
* 0 # D

当在键盘上按下按键时，mikroC Pro for PIC 将返回以下数字：

| 按下的按键 | 返回的数字 |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| A | 4 |
| 4 | 5 |
| 5 | 6 |
| 6 | 7 |
| B | 8 |
| 7 | 9 |
| 8 | 10 |
| 9 | 11 |
| C | 12 |
| * | 13 |
| 0 | 14 |
| # | 15 |
| D | 16 |

在我们的程序中，将使用按键 "C" 作为 ENTER 键。此外，我们将在程序中更正按键编号，例如，当在键盘上按下 "7" 时，将返回 7 而不是上表中的 9。

### 电路图

该项目的电路图如图 6.16 所示。LCD 与之前的项目一样连接到 PORTB。键盘的行和列连接到 PORTC。

![](img/1211a917271e756b4192a7e17be95088_209_0.png)

图 6.16：项目的电路图。

### 项目 PDL

本项目的 PDL 如图 6.17 所示。

```text
BEGIN
Declare keypad port number
Define LCD to microcontroller pin connections
Configure PORTB as digital
Initialize keypad library
Initialize LCD
Display heading "High/Low Game"
Set new game flag
Wait 2 s
DO FOREVER
IF new game flag is set THEN
    Clear LCD
    Turn OFF cursor
    Generate a random number (secret number)
    Display "Guess Now" on row 1
ENDIF
Read and display (on row 2) numbers until ENTER is pressed
IF entered number > secret number THEN
    Display "HIGH—Try Again"
    Wait 1 s
    Clear second row of LCD
ELSE IF entered number < secret number THEN
    Display "LOW—Try Again"
    Wait 1 s
    Clear second row of LCD
ELSE IF entered number = secret number THEN
    Display "Well Done..."
    Wait 5 s
    Set new game flag
ENDIF
END
```

图 6.17：项目的 PDL。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC 程序命名为 MIKROC-HILO.C，该项目的程序清单如图 6.18 所示。

## 使用键盘和 LCD 的高/低游戏

本项目使用 4×4 键盘和 LCD 实现高/低游戏。程序生成 1 到 32767 之间的随机数，并期望玩家猜出该数字。LCD 显示屏的第一行显示“Guess Now.”。

然后，玩家通过键盘输入一个数字并按下 ENTER 键来猜测该数字。如果猜测的数字大于生成的数字，则 LCD 底行将显示消息“HIGH– Try Again”。

如果猜测的数字小于生成的数字，则 LCD 底行将生成消息“LOW– Try Again”。另一方面，如果玩家正确猜出数字，则 LCD 底行将显示消息“Well Done.”。

游戏将在 5 秒延迟后重新开始。

本项目中的微控制器是 PIC18F45K22，如前所述，由 8 MHz 晶振驱动。一个 4×4 键盘连接到 PORTC。LCD 连接到 PORTB。

程序员：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKROC-HILO.C

```c
// Declare LCD connections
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

// End of LCD connections

// Declare keypad connection
char keypadPORT at PORTC;
// End of keypad connection

#define ENTER_KEY 12
```

图 6.18：项目的程序清单。

