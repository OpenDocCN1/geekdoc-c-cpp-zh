

```c
unsigned char kp, new_game;
unsigned int GuessNumber, PlayerNumber;
int Diff;

void main()
{
    unsigned char Txt1[4];

    ANSELB = 0;       // Configure PORT B as digital
    ANSELC = 0;       // Configure PORTC as digital
    Keypad_Init();    // Initialize keypad library
    Lcd_Init();       // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF, 1); // Wait 2 s
    Lcd_Out(1, 1, "High/Low Game");
    Delay_ms(2000);

    new_game = 1;
    srand(5);         // Random number seed

    for(;;)           // DO FOREVER
    {
        if(new_game == 1)
        {
            Lcd_Cmd(_LCD_CLEAR);          // Clear LCD
            Lcd_Cmd(_LCD_CURSOR_OFF);     // Turn Off cursor
            Lcd_Out(1, 1, "Guess Now..."); // Display "Guess Now..."
            GuessNumber = rand();         // Generate a random number
        }

        kp = 0;
        PlayerNumber = 0;
        Lcd_Out(2, 1, "");                // Position cursor at 1,1
        while(kp != ENTER_KEY)            // Until ENTER pressed
        {
            do
            {
                kp = Keypad_Key_Click();  // Look for key press
            }while(kp);

            if(kp != ENTER_KEY)           // If not ENTER key
            {
                // 5 is 4, 6 is 5...
                if(kp > 8 && kp < 48 && kp != 9) kp = kp - 1;
                // 7 is 9, 8 is 10...
                if(kp == 14) kp = 0;
                PlayerNumber = 10 * PlayerNumber + kp;
                ByteToStr(kp, Txt1);
                Txt1[0] = Txt1[2];
                Txt1[1] = '\0';
                Lcd_Out_Cp(Txt1);         // Display on LCD
            }
        }
    }
}

Delay_ms(1000);                        // Wait one s
Diff = PlayerNumber - GuessNumber;     // Find the diff

if(Diff > 0)
{
    Lcd_Out(2, 1, "HIGH - Try Again"); // Greater ?
    new_game = 0;                      // Not a new game
    Delay_ms(1000);
    Lcd_Out(2,1, " ");                 // Clear second row
}

if(Diff < 0)
{
    Lcd_Out(2, 1, "LOW - Try Again");  // Less ?
    new_game = 0;                      // Not a new game
    Delay_ms(1000);
    Lcd_Out(2,1, " ");                 // Clear second row
}

if(Diff == 0)
{
    Lcd_Out(2,1,"Well Done...");       // Equal ?
    new_game = 1;                      // New game
    Delay_ms(5000);                    // Wait 5 s to
                                       // re-start game
}                                      // End of for
}                                      // End of program

图 6.18（续）

程序开始时，键盘端口被声明为 PORTC，程序中使用的其他一些变量也被声明。然后，将 PORTB 配置为数字输出，初始化键盘库，初始化 LCD，并在 LCD 上显示消息“高/低游戏”。2 s 延迟后，程序继续在无限循环中运行。

如果是新游戏，LCD 将被清除，消息“立即猜测...”将显示在 LCD 的第一行。然后，通过调用库函数“rand”生成 1 到 32767 之间的随机数，并将该数字存储在变量“GuessNumber”中。请注意，在调用“rand”之前，必须使用整数调用“srand”库函数。

然后检查键盘，并在按下 ENTER 键（键 C）之前接收数字。然后调整按键编号，例如，如果按下 4，程序使用数字 4 而不是 5。同样，如果按下键 0，程序使用数字 0 而不是键盘库例程返回的 14。玩家输入的数字在输入时会显示在 LCD 的第二行，以便玩家可以查看自己输入的内容。玩家按下 ENTER 键后，会引入 1 s 延迟。玩家输入的数字以十进制格式存储在变量“PlayerNumber”中。

然后，程序计算“GuessNumber”中的秘密数字与玩家输入的数字（在 PlayerNumber 中）之间的差值。此差值存储在变量“Diff”中。

如果“Diff”为正，即玩家输入的数字大于秘密数字，则程序显示消息“HIGH - Try Again”，等待一秒钟，并清除 LCD 的第二行，以便玩家尝试另一个数字。

![](img/1211a917271e756b4192a7e17be95088_214_0.png)

图 6.19：来自游戏的显示——游戏开始。

![](img/1211a917271e756b4192a7e17be95088_214_1.png)

图 6.20：来自游戏的显示——用户猜测 258。

![](img/1211a917271e756b4192a7e17be95088_215_0.png)

图 6.21：来自游戏的显示——猜测太低。

如果“Diff”为负，即玩家输入的数字小于秘密数字，则程序显示消息“LOW - Try Again”，等待一秒钟，并清除 LCD 的第二行，以便玩家尝试另一个数字。

如果“Diff”为 0，即玩家输入的数字等于秘密数字，则程序显示消息“Well Done...”，等待 5 s，并设置“new_game”标志，以便程序可以生成一个新的秘密数字。游戏将像以前一样继续。

图 6.19–6.21 显示了游戏中的各种显示。请注意，键盘库中未对键盘按键进行消抖，有时即使您只按一次键，也可能会收到双重按键。按键时应果断且迅速，以避免发生这种情况。

## 项目 6.4—生成波形

### 项目描述

本项目演示了如何使用微控制器生成各种波形。本项目将生成以下波形：锯齿波、三角波、任意波、正弦波和方波。前三种波形将使用数字模拟转换器（DAC）生成。

图 6.22 显示了典型基于微控制器的波形生成系统的框图。在此，微控制器将所需波形作为数字信号生成，然后 DAC 将该信号转换为模拟信号。在实际应用中，DAC 之后使用低通滤波器来清理信号并去除任何高频分量。

![](img/1211a917271e756b4192a7e17be95088_216_0.png)

图 6.22：基于微控制器的波形生成框图。

基本上，波形生成使用两种方法：

- 微控制器实时计算波形点并将其发送到 DAC。
- 波形点存储在查找表中。微控制器从表中读取这些点并将其发送到 DAC（此方法用于生成任何任意波形，或生成更高频率的波形）。

如我们稍后将看到的，将波形点发送到 DAC 的速率决定了波形的频率。

在深入探讨波形生成的细节之前，也许值得先了解 DAC 的工作原理。

### DAC 转换器

DAC 将数字信号转换为模拟信号。典型 DAC 的框图如图 6.23 所示。它具有数字输入（用 D 表示）、模拟输出（用 Vo 表示）以及稳定且精确的电压参考（Vref）。此外，还使用一些控制线，例如片选、增益选项等。数字输入可以是串行或并行形式。在并行转换器中，数字输入的宽度等于转换器的宽度。例如，12 位转换器有 12 个输入位。串行转换器通常使用 SPI 或 I²C 总线，基本上，使用时钟和数据信号将数据发送到转换器。并行转换器提供更快的转换时间，但其封装尺寸更大。

就输出电压而言，DAC 可分为单极性或双极性制造。单极性转换器只能提供正输出电压，而双极性转换器既提供正电压也提供负电压。在本书中，我们将仅使用单极性转换器。

数字输入–输出与电压参考之间的关系由下式给出

$V_o = \frac{DV_{ref}}{2^n}$ (6.1)

其中，$V_o$ 是输出电压，$V_{ref}$ 是参考电压，$n$ 是转换器的宽度。例如，在参考电压为 +5 V 的 12 位转换器（分辨率 = 12 位）中，

$V_o = \frac{5D}{2^{12}} = 1.220 \text{ mV}$ (6.2)

因此，例如，如果输入数字值为 1，则模拟输出电压将为 1.22 mV；如果输入值为 2，则模拟输出电压将为 2.44 mV，以此类推。

在本书中，我们将出于方便和低成本考虑使用串行 DAC。大多数串行 DAC 使用 SPI 总线与微控制器通信。在继续项目之前，了解 SPI 总线的基本原理是值得的。

### SPI 总线

SPI 总线是微控制器与外围设备之间串行通信中最常用的协议之一。SPI 总线是一种主从型总线协议。在此协议中，一个设备（通常是微控制器）被指定为主设备，一个或多个其他设备（通常是传感器、转换器等）被指定为从设备。在最小配置中，仅使用一个主设备和一个从设备。主设备与从设备通信并控制总线上的所有活动。

图 6.24 显示了一个主设备和三个从设备的配置。SPI 总线使用三个信号：时钟（SCK）、数据输入（SDI）和数据输出（SDO）。主设备的 SDO 连接到从设备的 SDI，从设备的 SDO 连接到

