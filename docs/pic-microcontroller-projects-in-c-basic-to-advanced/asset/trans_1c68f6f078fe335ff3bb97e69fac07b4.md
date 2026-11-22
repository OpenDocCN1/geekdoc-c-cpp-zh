

```c
ANSELC = 0;
// Configure the USART
Uart1_Init(9600);            // Baud = 9600
// Program loop
for(;;)            // Endless loop
{
    MyKey = 0;
    Op1 = 0;
    Op2 = 0;

    Newline();
    Newline();            // Send newline
    Uart1_Write_Text(msg1);    // Send newline
    Newline();            // Send TEXT
    Newline();            // Send newline

    // Get the first number
    Uart1_Write_Text(msg2);    // Send TEXT to USART
    do    // Get first number
    {
        if(Uart1_Data_Ready())    // If a character ready
        {
            MyKey = Uart1_Read();    // Get a character
            if(MyKey == EnterBreak);    // If ENTER key
            Uart1_Write(MyKey);    // Echo the character
            Key = MyKey - '0';
            Op1 = 10*Op1 + Key;    // First number in Op1
        }
    }while(1);

    Newline();

    // Get the second character
    Uart1_Write_Text(msg3);    // Send TEXT to USART
    do    // Get second number
    {
        if(Uart1_Data_Ready())    // Get a character
        {
            MyKey = Uart1_Read();    // If ENTER key
            if(MyKey == EnterBreak);
            Uart1_Write(MyKey);    // Echo the character
            Key = MyKey - '0';
            Op2 = 10*Op2 + Key;    // Second number in Op2
        }
    }while(1);

    Newline();
    //
    // Get the operation
    //
    Uart1_Write_Text(msg4);
    do {
        if(Uart1_Data_Ready())
        {
            MyKey = Uart1_Read(); // Get a character
            if(MyKey == Enter)break; // If ENTER key
            Uart1_Write(MyKey); // Echo the character
            Key = MyKey;
        }
    }while(1);
    //
    // Perform the operation
    //
    // Newline(); // Calculate
    switch(Key)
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
        case Divide:
            Calc = Op1/Op2; // If Divide
            break;
    }
    LongToStr(Calc, kbd);
    op = Ltrim(kbd);
    Uart1_Write_Text(msg5);
    Uart1_Write_Text(op); // Display result
}
}
```

### Figure 6.88 cont'd
GPS系统由24颗卫星组成，这些卫星在距地球20,000 km高度的六个轨道平面上环绕地球运行。轨道周期约为12小时，因此每颗卫星每天绕地球运行两次。轨道的组织方式使得从地球上的任何一点通常可以看到六颗卫星。要计算位置，至少需要三颗卫星。如果第四颗卫星可用，也可以计算高度。关于GPS系统的理论和运行有很多书籍。此外，互联网上关于此主题也有大量信息。

![](img/1211a917271e756b4192a7e17be95088_311_0.png)

### Figure 6.89: 程序示例运行。

GPS接收器是小型手持设备，用于从卫星接收信息，并在图形显示屏上报告位置（纬度和经度）以及用户的高度。GPS接收器通常提供ASCII输出数据以指示位置和时间信息。这些数据称为NMEA语句，由若干文本组成，每个文本之间用换行符分隔。我们可以读取和解码这些语句以获取当前坐标的信息。

在本项目中，我们将使用一个带有天线的小型GPS接收器板，并在LCD显示屏上显示我们的经度和纬度。

项目的框图如图6.90所示。

## 项目硬件

本项目基于由mikroElektronika制造的GPS Click板（www.mikroe.com）。Click板是为

![](img/1211a917271e756b4192a7e17be95088_311_1.png)

### Figure 6.90: 项目框图。

![](img/1211a917271e756b4192a7e17be95088_312_0.png)

### Figure 6.91: 将GPS Click板连接到EasyPIC V7开发板。（此图的彩色版本，读者请参阅本书的在线版本。）

mikroBUS接口。有许多外围设备的Click板可用，例如LED、A/D转换器、DAC、温度传感器、GPS、继电器、压力传感器、光传感器、加速度计、WiFi、以太网、GSM、指南针等。

mikroBUS是一个2 × 8针母插座，提供接口信号，使许多“Click板”可以连接到此总线。mikroBUS为以下内容提供接口信号：

- 模拟引脚，
- 复位引脚，
- SPI总线引脚（CS、时钟和数据I/O），
- +3.3 V、+5 V、GND，
- PWM输出线，
- 硬件中断引脚，
- UART（TX和RX）引脚，
- I²C总线引脚（时钟和数据）。

EasyPIC V7开发板包含两个相同的mikroBUS连接器，可使最多两个Click板直接连接到板上。图6.91显示GPS Click板连接到EasyPIC V7开发板上的一个mikroBUS连接器。

GPS Click板使用LEA-6S高性能GPS芯片。该板可以通过UART、I²C总线或USB连接与微控制器接口。在本项目中，为简单起见使用UART接口。可以将有源或无源天线连接到该板以提高其灵敏度。工作电压为3.3 V，如果该板在EasyPIC V7开发板外使用，应使用电压调节器提供3.3 V。

图6.92显示了项目的电路图。在此图中，仅显示了到GPS Click板的UART接口（有关此Click板的完整电路图，请参阅mikroelektronika网站）。微控制器的UART TX（RC6）和RX（RC7）引脚直接连接到GPS芯片。PORTB连接到一个LCD，如

![](img/1211a917271e756b4192a7e17be95088_313_0.png)

在以前的项目中。一个LED连接到GPS芯片的Time_Pulse输出以查看设备工作情况。一个天线连接到GPS芯片的RF_IN引脚。

## 项目PDL

GPS接收器生成的NMEA语句以“$”字符开头，后跟语句名称及其参数。每个参数之间用逗号分隔。末尾使用一个校验字节。

下面给出了LEA-6 GPS每秒生成的NMEA语句示例（不同的GPS芯片可能生成不同的语句）：

```
$GPRMC,101241.00,A,5127.36070,N,0003.12726,,0.118,,28813,,A*7F
$GPVTG,,T,,M,0.218,N,0.404,K,A*03
$GPGGA,01241.00,57.36070,N,0003.000,1272,E,1,06,1.0,40.8,M,4.4,M,,*63
$GPGSA,A,329,02,31,25,15,14,,,,,,2.57,1.6,2.01*0C
$GPGSV,2,0,9,24,0,142,25,7,072,21,29,167,189,34,1,52,298,3*79
$GPDLL,517,35744,N,0003,13373E,103109,00,A,465
$GPRMC,101242.00,A,5127.36058,N,0003.12714,E,0.326,,28061.6,40.8,N,454,M,,*6C
```

在微控制器连接到PC并在PC上运行终端仿真器软件后，通过以下程序代码在PC屏幕上获得了上述语句列表。参见项目6.11：

```
Uart1_Init(9600);
for(;;)
```

```
BEGIN
    Define connection between LCD and microcontroller
    Configure PORTB and PORTC as digital output
    Initialize LCD
    Initialize UART to 9600 Baud
    DO
    DO FOREVER
        Read until string "$GPGLL" is detected
        Read until character "*" is detected
        Extract latitude
        Extract longitude
        Display latitude and longitude
        Wait 2 s
    ENDDO
END
```

### Figure 6.93: 项目PDL。

```
{
if(Uart1_Data_Ready() == 1)
{
c = Uart1_Read();
Uart1_Write(c);
}
}
```

当前位置的坐标可以从$GPGLL语句中获得。该语句解码如下：

$GPGLL,517.35744,N,00003.13373,E,103109.00,A,A*65
5127.35744,N 纬度 51度 27.35744分 北纬
00003.1276,E 经度 000度 03.1276分 东经
10124100 定位时间为 10:31:09 UTC
A 数据有效（V = 数据无效）
A 模式（A = 自主，D = 差分）
*65 校验和

程序的PDL如图6.93所示。程序最初搜索字符$GPGLL，然后读取其余文本直到获得换行符。然后提取纬度和经度并在LCD上显示。

## 项目程序

### microC Pro for PIC

mikroC Pro for PIC程序清单如图6.94所示（MIKROC-GPS.C）。在程序开始时，定义LCD与微控制器之间的连接，并将PORTB和PORTC配置为数字。然后初始化LCD，并最初显示消息“无效数据”。然后初始化UART，程序的其余部分在无限循环中执行。

