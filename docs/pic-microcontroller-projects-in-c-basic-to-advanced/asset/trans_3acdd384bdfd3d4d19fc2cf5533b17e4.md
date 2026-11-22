

![](img/1211a917271e756b4192a7e17be95088_569_0.png)

## COLLECTOR 处理器

COLLECTOR 处理器由带有内置 CAN 模块的 PIC18F258 微控制器和 MCP2551 收发器芯片组成。微控制器由 8-MHz 晶振驱动。MCLR 输入连接到外部复位按钮。微控制器的模拟输入 AN0 连接到 LM35DZ 型半导体温度传感器。该传感器可测量 0–100 °C 范围内的温度，并产生与测量温度成正比的模拟电压，即输出为 10 mV/°C。例如，在 20 °C 时，输出电压为 200 mV。

微控制器的 CAN 输出（RB2/CANTX 和 RB3/CANRX）连接到 MCP2551 型 CAN 收发器芯片的 TXD 和 RXD 输入。该芯片的 CANH 和 CANL 输出直接连接到端接的双绞线 CAN 总线。MCP2551 是一种八引脚芯片，支持最高 1 Mb/s 的数据速率。该芯片可驱动最多 112 个节点。连接到芯片引脚 8 的外部电阻控制 CANH 和 CANL 的上升和下降时间，从而降低 EMI。对于高速操作，此引脚应连接到地。芯片引脚 5 输出等于 VDD/2 的参考电压。

## DISPLAY 处理器

与 COLLECTOR 处理器一样，DISPLAY 处理器由 PIC18F258 微控制器和 MCP2551 收发器芯片组成。微控制器由 8-MHz 晶振驱动。MCLR 输入连接到外部复位按钮。微控制器的 CAN 输出（RB2/CANTX 和 RB3/CANRX）连接到 MCP2551 的 TXD 和 RXD 输入。收发器芯片的 CANH 和 CANL 引脚连接到 CAN 总线。一个 LCD 连接到微控制器的 PORTC 以显示温度值。

程序清单分为两部分：COLLECTOR 程序和 DISPLAY 程序。系统的操作如下：

- DISPLAY 处理器通过 CAN 总线向 COLLECTOR 处理器请求当前温度。
- COLLECTOR 处理器读取温度，对其进行格式化，并通过 CAN 总线发送到 DISPLAY 处理器。
- DISPLAY 处理器从 CAN 总线读取温度，然后在 LCD 上显示它。
- 上述过程每秒重复一次。

## DISPLAY 程序

图 7.147 显示了名为 CAN-DISPLAY.C 的 DISPLAY 程序的程序清单。在程序开始时，PORTC 引脚配置为输出，RB3 配置为输入（CANRX），RB2 配置为输出（CANTX）。在本项目中，CAN 总线比特率选择为 100 kb/s。在微控制器时钟频率为 8 MHz 时，时序参数计算结果为

/* *************************** CAN BUS EXAMPLE - NODE: DISPLAY *************************** */

这是 CAN 总线示例的 DISPLAY 节点。在本项目中使用 PIC18F258 型微控制器。使用 MCP2551 型 CAN 总线收发器将微控制器连接到 CAN 总线。微控制器由 8 MHz 晶振和外部复位按钮驱动。

微控制器的 CANRX 和 CANTX 引脚分别连接到收发器芯片的 RXD 和 TXD 引脚。收发器芯片的 CANH 和 CANL 引脚连接到 CAN 总线。

一个 LCD 连接到微控制器的 PORT C。环境温度从另一个 CAN 节点读取并在 LCD 上显示。

LCD 连接到微控制器的方式如下：

| 微控制器 | LCD |
|---|---|
| RC0 | D4 |
| RC1 | D5 |
| RC2 | D6 |
| RC3 | D7 |
| RC4 | RS |
| RC5 | EN |

CAN 速度参数如下：

| 微控制器时钟： | 8 MHz |
| CAN 总线比特率： | 100 Kb/s |
| Sync_Seg： | 1 |
| Prop_Seg： | 6 |
| Phase_Seg1： | 6 |
| Phase_Seg2： | 7 |
| SJW： | 1 |
| BRP： | 1 |
| 采样点： | 65% |

作者：Dogan Ibrahim
日期：2013 年 10 月
文件：CAN-DISPLAY.C

```c
/* *************************** CAN BUS EXAMPLE - NODE: DISPLAY *************************** */

// LCD module connections
sbit LCD_RS at RC4_bit;
sbit LCD_EN at RC5_bit;
sbit LCD_D4 at RC0_bit;
sbit LCD_D5 at RC1_bit;
sbit LCD_D6 at RC2_bit;
sbit LCD_D7 at RC3_bit;

sbit LCD_RS_Direction at TRISC4_bit;
sbit LCD_EN_Direction at TRISC5_bit;
sbit LCD_D4_Direction at TRISC0_bit;
sbit LCD_D5_Direction at TRISC1_bit;
sbit LCD_D6_Direction at TRISC2_bit;
sbit LCD_D7_Direction at TRISC3_bit;
// End LCD module connections

void main()
{
    unsigned char temperature, dat[8];
    unsigned char init_flag, send_flag, flag, dt, len, read_flag;
    char SJW, BRP, Phase_Seg1, Phase_Seg2, Prop_Seg, btx[4];
    long id, mask;

    TRISC = 0;            // PORTC are outputs (LCD)
    TRISB = 0x08;         // RB2 is output, RB3 is input
    //
    // CAN BUS Parameters
    //
    SJW = 1;
    BRP = 1;
    Phase_Seg1 = 6;
    Phase_Seg2 = 7;
    Prop_Seg = 6;

    init_flag = _CAN_CONFIG_SAMPLE_THRICE &
                _CAN_CONFIG_PHSEG2_PRG_ON &
                _CAN_CONFIG_STD_MSG &
                _CAN_CONFIG_DBL_BUFFER_ON &
                _CAN_CONFIG_VALID_XTD_MSG &
                _CAN_CONFIG_LINE_FILTER_OFF;

    send_flag = _CAN_TX_PRIORITY_0 &
                _CAN_TX_XTD_FRAME &
                _CAN_TX_NO_RTR_FRAME;

    read_flag = 0;

    // Initialise CAN module
    //
    CANInitialize(SJW, BRP, Phase_Seg1, Phase_Seg2, Prop_Seg, init_flag);

    // Set CAN CONFIG mode
    //
    CANSetOperationMode(_CAN_MODE_CONFIG, 0xFF);

    // mask = -1;
    //
    // Set all MASK1 bits to 1's
    //
    CANSetMask(_CAN_MASK_B1, mask, _CAN_CONFIG_XTD_MSG);
    //
    // Set all Mask2 bits to 1's
    //
    CANSetMask(_CAN_MASK_B2, mask, _CAN_CONFIG_XTD_MSG);
    //
    // Set id of filter B2_F3 to 3
    //
    CANSetFilter(_CAN_FILTER_B2_F3, B2_F3, _CAN_CONFIG_XTD_MSG);
    //
    // Set CAN module to NORMAL mode
    //
    CANSetOperationMode(_CAN_MODE_NORMAL, 0xFF);

    // Configure LCD
    //
    Lcd_Init(); // initialized LCD
    Lcd_Cmd(_LCD_CLEAR); // Clear LCD
    Lcd_Out(1,1,"CAN BUS"); // Display heading on LCD
    Delay_ms(1000); // Wait for 2 seconds

    // Program loop. Read the temperature from Node:COLLECTOR and display
    // on the LCD continuously
    //
    for(;) // Endless loop
    {
     Lcd_Cmd(_LCD_CLEAR); // Clear LCD
     Lcd_Out(1,1,"Temp = "); // Display "Temp = "
     //
     // Send a message to Node:COLLECTOR and ask for data
     //
     dat[0] = 'T'; // Data to be sent
     id = 500; // Identifier
     CANWrite(id, dat, 1, send_flag); // Send T
     //
     // Get temperature from node:COLLECTOR
     //
     dt = 0;
     while(dt = CANRead(&id, dat, &len, &read_flag));
     if(dt == 3)
     {
     temperature = dat[0];
     ByteToStr(temperature,txt); // Convert to string
     Lcd_Out(1,8,txt); // Output to LCD
     Delay_ms(1000); // Wait 1 second
     }
    }
}
```

图 7.147：DISPLAY 程序清单。
图 7.147（续）

- SJW - 1
- BRP - 1
- Phase_Seg1 - 6
- Phase_Seg2 - 7
- Prop_Seg - 6

mikroC Pro for PIC CAN 总线函数 CANInitialize 用于初始化 CAN 模块。时序参数和初始化标志作为参数指定在此函数中。初始化标志由以下按位 AND 组成

```
init_flag = _CAN_CONFIG_SAMPLE_THRICE &
_CAN_CONFIG_PHSEG2_PRG_ON &
_CAN_CONFIG_STD_MSG &
_CAN_CONFIG_DBL_BUFFER_ON &
_CAN_CONFIG_VALID_XTD_MSG &
_CAN_CONFIG_LINE_FILTER_OFF;
```

此处指定对总线采样三次，指定标准标识符，启用双缓冲，并关闭行滤波器。

然后，操作模式设置为 CONFIGURATION，并指定了滤波器掩码和滤波器值。掩码 1 和掩码 2 均设置为全 1（-1 是写入 0xFFFFFFFF 的简写，即将所有掩码位设置为 1），因此要求所有滤波器位匹配。

缓冲区 2 的滤波器 3 设置为值 3，以便接收缓冲区接受值为 3 的标识符。

然后将操作模式设置为 NORMAL。程序随后配置 LCD，并在 LCD 上显示消息“CAN BUS”1 秒。

主程序循环连续执行，并以 **for** 语句开始。在此循环内，LCD 被清除，文本“TEMP= ”在 LCD 上显示。然后字符“T”通过总线发送，标识符等于 500（COLLECTOR 节点滤波器设置为接受标识符 500）。这是向 COLLECTOR 节点发送温度读数的请求。程序随后从 CAN 总线读取温度，将其转换为数组 **txt** 中的字符串，然后在 LCD 上显示它。经过 1 秒延迟后，上述过程重复。

## COLLECTOR 程序

图 7.148 显示了名为 CAN-COLLECTOR.C 的 COLLECTOR 程序的程序清单。此程序的初始部分与 DISPLAY 程序相同。在这里，接收滤波器设置为 500，以便程序可以接受标识符为 500 的消息。

