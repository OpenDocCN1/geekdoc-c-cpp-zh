

```c
Lcd_Cmd(_LCD_CURSOR_OFF);       // Disable cursor
Lcd_Out(1,1,"HEIGHT");        // Display heading
Delay_Ms(2000);               // Wait 2 s
//
// Configure Timer 0 as a counter to operate in 16-bit mode with 1 ms
// count time. The prescaler is set to 2. The timer is stopped at this point.
//
T0CON = 0x00;
//
// Start of program loop
// Send a pulse, start timer, get echo, stop timer, calculate distance and display
// for(;;)
{
    Ultrasonic_Direction = 0;     // RD0 in output mode
    TMR0H = 0;                    // Clear high byte of timer
    TMR0L = 0;                    // Clear low byte of timer

    Ultrasonic = 0;
    Delay_us(5);
    Ultrasonic = 1;               // Send a PULSE to Ultrasonic module
    Delay_us(5);
    Ultrasonic = 0;
    Ultrasonic_Direction = 1;     // RD0 in input mode
    while(Ultrasonic == 0);       // Wait until echo is received
    T0CON.TMR0ON = 1;             // Start Timer0
    while(Ultrasonic == 1);
    T0CON.TMR0ON = 0;             // Stop Timer0
    Th = TMR0H;                  // Read timer low byte
    Tl = TMR0L;                  // Read timer high byte
    Tm = Th * 256 + Tl;          // Timer as 16 bit value
    //
    // Now find the distance to person's head
    Tm = Tm/2;                       // Tm is half the time
    Tm = 34 * Tm;
    Tm = Tm / 1000;                // Divide by 1000
    h = (unsigned int)Tm;          // h is the distance to person's head
    Person_Height = Pole_Height - h; // Person's height
    //
    // Now display the height
    IntToStr(Person_Height, Txt);    // Convert into string to display
    Lcd_Cmd(_LCD_CLEAR);           // Clear LCD
    Lcd_Out(1,1,"Height (cm)");    // Display heading
    Lcd_Out(2,1, Txt);             // Display the height
    Delay_Ms(1000);                // Wait 1 s
}
}
```

## 超声波人体身高测量

在本项目中，将测得的人体身高并在LCD上显示。该项目使用PING)))超声波测距换能器对，连接到PIC18F45K22微控制器的RD0引脚，由8 MHz晶振驱动。

LCD与微控制器的连接如下：

| 微控制器 | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | RS |
| RB6 | RW |

该程序假设换能器对安装在一个人站立地面以上200 cm的杆子上。

作者：Dogan Ibrahim
日期：2013年9月
文件：XC8-HEIGHT.C

```c
#include <xc.h>
#include <plib/xlcd.h>
#include <stdlib.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

// Ultrasonic module connection
#define Ultrasonic PORTDbits.RD0
#define Ultrasonic_Direction TRISDbits.TRISD0
// End of Ultrasonic module connections

#define Pole_Height 200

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

// This function creates 18 cycles delay for the xlcd library
//
// void DelayFor18TCY( void )
// {
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    return;
}

// This function creates 15 ms delay for the xlcd library
//
// void DelayPORXLCD( void )
// {
    __delay_ms(15);
    return;
}

// This function creates 5 ms delay for the xlcd library
//
// void DelayXLCD( void )
// {
    __delay_ms(5);
    return;
}

// This function clears the screen
//
// void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}

// This function moves the cursor to position row,column
//
// void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40 * (row-1) + column;

    while(BusyXLCD());
    SetDDRamAddr(ddaddr);
}

void main()
{
    unsigned long Tm;
    unsigned char Tl, Th;
    unsigned int n, Person_Height;
    char Txt[10];

    ANSELB = 0;       // Configure PORTB as digital
    ANSELD = 0;       // Configure PORTD as digital

    OpenXLCD(FOUR_BIT & LINES_5X7); // Initialize LCD

    while(BusyXLCD());    // Wait if the LCD is busy
    WriteCmdXLCD(DON);    // Turn Display ON
    while(BusyXLCD());    // Wait if the LCD is busy
    WriteCmdXLCD(0x06);   // Move cursor right
    while(BusyXLCD());    // Wait if the LCD is busy
    Delay_Seconds(2);     // 2 sec delay
    LCD_Clear();          // Clear display
    //
    // Configure Timer 0 as a counter to operate in 16-bit mode with 1 ms
    // count time. The prescaler is set to 2. The timer is stopped at this point.
    //
    T0CON = 0x00;
    //
    // Start of program loop
    // Send a pulse, start timer, get echo, stop timer, calculate distance and display
    //
    for(;;)
    {
        Ultrasonic_Direction = 0;   // RD0 in output mode
        TMR0H = 0;      // Clear high byte of timer
        TMR0L = 0;      // Clear low byte of timer

        Ultrasonic = 0;
        Delay_us(3);
        Ultrasonic = 1;
        Delay_us(5);
        Ultrasonic = 0;

        Ultrasonic_Direction = 1;   // RD0 in input mode
        while(Ultrasonic == 0);     // Wait until echo is received
        T0CONbits.TMR0ON = 1;       // Start Timer0
        while(Ultrasonic == 1);
        T0CONbits.TMR0ON = 0;       // Stop Timer0
        Tl = TMR0L;     // Read timer low byte
        Th = TMR0H; // Read timer high byte
        Tm = Th * 256 + Tl; // Timer as 16 bit value
        //
        // Now find the distance to person's head
        Tm = Tm / 2; // Tm is half the time
        Tm = 34 * Tm;
        Tm = Tm/1000; // Divide by 1000
        h = (unsigned int)Tm; // h is the distance to person's head
        Person_Height = Pole_Height - h; // Person's height
        //
        // Now display the height
        //
        itoa(Txt, Person_Height, 10); // Convert into string to display
        LCD_Clear(); // Clear LCD
        LCD_Move(1,1);
        printf(LCD_PutChar("Height (cm)")); // Display heading
        LCD_Move(2,1);
        putsXLCD(Txt); // Display the height
        Delay_Seconds(1); // Wait 1 s
    }
}
```

图6.53：MPLAB XC8程序清单。

图6.53（续）

干燥空气中声速的温度依赖关系由以下公式给出

Speed = 331.4 + 0.6Tc.

其中速度单位为米/秒，Tc为环境温度（摄氏度）。在15 °C时，声速接近340 m/s。

### MPLAB XC8

MPLAB XC8程序名为XC8-HEIGHT.C，如图6.53所示。请注意，尽管LCD连接到微控制器的PORTB，但以下引脚连接与图6.49不同：

- RB4连接到LCD的E引脚。
- RB5连接到LCD的RS引脚。
- RB6连接到LCD的RW引脚。

## 项目6.6——微型电子琴

### 项目描述

本项目旨在设计一种基于微控制器的微型电子琴，使用带有16个键的4×4键盘产生一个八度音阶内的音乐音符。图6.54显示了项目的框图。

![](img/1211a917271e756b4192a7e17be95088_260_0.png)

图6.54：项目框图。

![](img/1211a917271e756b4192a7e17be95088_260_1.png)

图6.55：项目电路图。

```
BEGIN
   Store musical notes in a table
   Configure PORTE as digital
   Configure PORTC as digital
   Initialize Keypad library
   Initialize Sound library
DO FOREVER
   Get the code of the key pressed
   IF this is a valid key code (< 13)
      Play the note corresponding to this note
   ENDIF
ENDDO
END
```

图6.56：项目的PDL。

音乐音符在键盘上的配置如下：

C4   D4   E4   F4
G4   A4   B4   C5
C4#  D4#  F4#  G4#
A4#

音符的频率如下

| 音符 | C4 | C4# | D4 | D4# | E4 | F4 | F4# | G4 | G4# | A4 | A4# | B4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hz | 261.63 | 277.18 | 293.66 | 311.13 | 329.63 | 349.23 | 370 | 392 | 415.3 | 440 | 466.16 | 493.88 |

### 项目硬件

项目的电路图如图6.55所示。键盘连接到微控制器的PORTC。蜂鸣器连接到端口引脚RE1。

### 项目PDL

项目的PDL如图6.56所示。

### 项目程序

mikroC Pro for PIC

mikroC Pro for PIC的程序清单如图6.57所示（MIKROC-MUSIC.C）。该程序非常简单。音符存储在名为Notes的数组中。程序初始化键盘库和声音库。然后，形成一个无限循环，并

