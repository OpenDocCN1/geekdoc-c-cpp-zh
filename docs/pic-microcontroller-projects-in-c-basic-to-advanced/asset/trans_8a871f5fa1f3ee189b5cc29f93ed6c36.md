

```c
// main()
{
    char *Txt;
    unsigned char msg1[] = "AMBIENT TEMPERATURE";
    unsigned char msg2[] = "==================";
    unsigned int temp;
    float mV;
    char *res;
    int status;

    ANSELA = 1;                    // Configure RA0 as analog
    ANSELC = 0;                    // Configure PORTC as digital
    TRISA = 1;                     // Configure RA0 as input

    Open1USART( USART_TX_INT_OFF &
                USART_RX_INT_OFF &
                USART_ASYNCH_MODE &
                USART_EIGHT_BIT &
                USART_CONT_RX &
                USART_BRGH_LOW,
                12);

    puts1USART(msg1);              // Display heading
    Newline();                     // Newline
    puts1USART(msg2);
    Newline();

    // Configure A/D converter
    OpenADC(ADC_FOSC_2 & ADC_RIGHT_JUST & ADC_12_TAD,
            ADC_CH0 & ADC_INT_OFF,
            ADC_TRIG_CTMU & ADC_REF_VDD_VREF & ADC_REF_VDD_VSS);

    for(;;)                        // Endless loop
    {
        SelChanConvADC(ADC_CH0);   // Select channel 0 and start conversion
        while(BusyADC());          // Wait for completion
        temp = ReadADC();          // Read converted data
        mV = temp * 5000/1024;     // Convert to millivolt
        mV = mV/10.0;              // Convert to Degrees Centigrade
        Txt = ftoa(mV, &status);   // Convert to string

        res = strchr(Txt, '.');    // Locate "."
        *(res+3) = '\0';           // Insert NULL character 2 digits after "."
        puts1USART(Txt);
        Newline();
        Delay_Seconds(1);          // Wait 1 s
    }
}
```

图 6.85（续）

### 传输宽度：

- USART_EIGHT_BIT: 8 位发送/接收
- USART_NINE_BIT: 9 位发送/接收

### 从机/主机选择（仅同步模式）：

- USART_SYNC_SLAVE: 同步从机模式
- USART_SYNC_MASTER: 同步主机模式

### 接收模式：

- USART_SINGLE_RX: 单次接收
- USART_CONT_RX: 连续接收

### 波特率：

第二个参数指定要写入波特率发生器寄存器的值，以实现所需的波特率。用于确定波特率的公式如下（FOSC 为振荡器频率）：

### 异步模式，高速：

```
FOSC/(16 * (spbrg + 1))
```

### 异步模式，低速：

```
FOSC/(64 * (spbrg + 1))
```

### 同步模式：

```
FOSC/(4 * (spbrg + 1))
```

putrsUSART：此函数将字符串（包括 NULL 字符）写入 UART。
ReadUSART：此函数从 UART 读取 1 个字节。
WriteUSART：此函数向 UART 写入 1 个字节。

请注意，在图 6.85 中，必须在程序开头包含头文件 usart.h。UART 模块通过使用以下标识符进行初始化：

```
Open1USART(USART_TX_INT_OFF & \
USART_RX_INT_OFF & \
USART_ASYNCH_MODE & \
USART_EIGHT_BIT & \
USART_CONT_RX & \
USART_BRGH_LOW, \
12);
```

第二个参数指定波特率。在低速模式下，所需波特率为 9600，时钟频率为 8 MHz（Fosc）= 8 × 10^6 Hz，则有

9600 = Fosc/(64 * (spbrg + 1))

或

spbrg = [Fosc/(64 * 9600)] - 1 = 12

## 项目 6.11—微控制器与基于 PC 的计算器

### 项目描述

在本项目中，PC 通过 RS232 电缆连接到微控制器。该项目作为一个简单的整数计算器运行，数字和要执行的操作通过 PC 键盘发送到微控制器，结果在 PC 屏幕上显示。

示例计算如下：

```
CALCULATOR PROGRAM
Enter First Number: 12
Enter Second Number: 2
Enter Operation: +
Result = 14
```

### 项目硬件

本项目的电路图如图 6.86 所示。微控制器的串行通信线（RC6 和 RC7）连接到 MAX232 电平转换芯片，然后通过九针连接器连接到 PC 的串行输入端口（COM1）。

### 项目 PDL

本项目的 PDL 如图 6.87 所示。主程序从 PC 键盘接收两个数字和要执行的操作。数字会在 PC 显示器上回显。操作结果也会在显示器上显示。

![](img/1211a917271e756b4192a7e17be95088_306_0.png)

图 6.86：本项目电路图。

```
BEGIN/NEWLINE
Send carriage return to UART
Send line feed to UART
END/NEWLINE
```

主程序：

```
BEGIN
Configure USART to 9600 Baud
DO FOREVER
    Display "CALCULATOR PROGRAM"
    Display "Enter First Number:"
    Read first number
    Display "Enter Second Number:"
    Read second number
    Display "+"
    Read operation
    Perform required operation
    Convert result into string
    Remove leading spaces from the result
    Display Result
    Display line feed
END
ENDDO
```

图 6.87：项目 PDL。

### 项目程序

本项目的程序清单如图 6.88 所示（MIKRO-RS232-2.C）。程序开头定义了程序中使用的各种消息 msg1 到 msg5。然后，使用 mikroC 库例程 Uart1_Init 将 USART 初始化为 9600 波特率。接着，标题 CALCULATOR PROGRAM 在 PC 显示器上显示。程序使用库函数 Uart1_Read 从键盘读取第一个数字。函数 Uart1_Data_Ready 在读取前检查新数据字节是否已就绪。变量 Op1 存储第一个数字。同样，形成另一个循环，第二个数字读入变量 Op2。然后程序读取要执行的操作（+、-、*、/）。所需操作在 switch 语句内执行，结果存储在变量 Cal 中。然后程序通过调用库函数 LongToStr 将结果转换为字符串格式。使用 Ltrim 内置函数从此字符串中删除前导空格，最终结果存储在字符数组 op 中，并发送到 UART 以在 PC 屏幕上显示。

### 测试程序

本程序可以通过在 PC 上使用终端仿真程序进行测试，如上一项目所述。如果您使用 mikroC Pro for PIC 终端仿真器，则在单击 Connect 按钮之前应进行以下设置：

- 新行设置：CR (0x0D)
- 追加新行

键盘数据应在终端仿真器窗口顶部输入，并单击 Send 按钮。

图 6.89 显示了使用 Hyperterm 终端仿真软件运行该程序的示例。

## 项目 6.12—带 LCD 输出的 GPS

### 项目描述

本项目是关于设计一个基于全球定位系统的系统，以在 LCD 显示器上显示当前位置的纬度和经度。

GPS 是一种卫星导航系统，可在全球任何地方、全天 24 小时、各种天气条件下提供时间和位置信息。目前，该系统被机动车、船舶和航空广泛使用。该系统由美国政府维护，任何拥有 GPS 接收器的人都可以免费使用。

## 带 PC 接口的计算器

在本项目中，PC 连接到 PIC18F45K22 微控制器。该项目是一个简单的整数计算器。用户使用 PC 键盘输入数字。结果在 PC 显示器上显示。

可执行以下操作：

- + - * /

本程序使用微控制器的内置 USART。USART 配置为以 9600 波特率运行。

串行 TX 引脚是 RC6，串行 RX 引脚是 RC7。

作者：Dogan Ibrahim
日期：2013 年 9 月
文件：MIKRO-RS232-2.C

```c
#define Enter 13
#define Plus '+' 
#define Minus '-'
#define Multiply '*'
#define Divide '/'

//
// These functions send carriage-return and line-feed to USART
//
void Newline()
{
  Uart1_Write(0x0D);        // Send carriage return
  Uart1_Write(0x0A);        // Send line feed
}

void main()
{
  unsigned char MyKey, i, j, kbd[12];
  unsigned char *Op;
  unsigned long Cal, Op1, Op2, Key;
  unsigned char msg1[] = "CALCULATOR PROGRAM";
  unsigned char msg2[] = " Enter First Number: ";
  unsigned char msg3[] = " Enter Second Number: ";
  unsigned char msg4[] = " Enter Operation: ";
  unsigned char msg5[] = " Result = ";
}
```

图 6.88：mikroC Pro for PIC 程序。

