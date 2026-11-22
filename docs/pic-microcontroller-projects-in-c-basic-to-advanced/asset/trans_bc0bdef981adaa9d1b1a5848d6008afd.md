

## RFID

本项目涉及使用RFID阅读器和无源RFID标签。项目读取标签上的信息，并将其显示在LCD上。

设计中使用了一种13.56 MHz CR95HF类型的RFID阅读器芯片。该芯片按照标准ISO/IEC 14443 Type A运行。芯片与微控制器之间的通信通过标准UART接口建立。CR95HF芯片由27.12 MHz晶振提供时钟。

设计中使用了一个兼容的无源RFID标签。读取标签的UID，进行格式化，然后在LCD上显示。LCD的连接方式与之前的LCD项目相同。

项目中为PIC18F45K22微控制器使用了8 MHz晶振。启用了PLL，使得有效的微控制器时钟频率为X4，即32 MHz。

作者：Dogan Ibrahim
日期：2013年10月
文件：MIKROC-RFID.C

```
/* LCD module connections
sbit LCD_RS at LATB4_bit;
sbit LCD_EN at LATB5_bit;
sbit LCD_D4 at LATB0_bit;
sbit LCD_D5 at LATB1_bit;
sbit LCD_D6 at LATB2_bit;
sbit LCD_D7 at LATB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections */
```

```
#define IRQ_IN LATC.RC6 // IRQ_IN is also the UART TX pin
#define SSI_1 LATA.RA2 // SSI_0 pin
#define SSI_1 LATE.RE1 // SSI_1 pin
```

```
unsigned char Info[50];
unsigned char cmd[50];
unsigned char CMD, LEN;
//
```

```
// This function initializes the chip after power-up so that it is in Ready State. See the
// CR95HF Data sheet for the delays
//
void Initialize_CR95HF()
{
 Delay_Ms(10); // t4 delay time
}
```

### 图7.36：PIC的mikroC Pro程序。

```
IRQ_IN = 1; // Set IRQ_IN = 1
Delay_us(100); // 10 delay time
IRQ_IN = 0; // Lower IRQ_IN
delay_ms(500); // t2 delay time (typical 250)
IRQ_IN = 1; // IRQ_IN high
Delay_Ms(10); // t3 delay time. The CR95HF is Ready now
}
```

```
//
// This function waits until the UART is ready and sends a bytes to it
//
void WriteUart(unsigned char c)
{
while(Uart1_Tx_Idle() == 0);
Uart1_Write(c);
}
```

```
//
// This function waits until the UART is ready and reads a byte from it
//
unsigned char ReadUart()
{
unsigned char c;
while(Uart1_Data_Ready() == 0);
c = Uart1_Read();
return c;
}
```

```
//
// This function requests short info (IDN) about the CR95HF Chip. The received information
// is stored in character array called info. Received short info is displayed
//
void Request_Short_info()
{
unsigned char i, Cnt, flag, c;
WriteUart(0x01); // Send IDN command
WriteUart(0x00); // Send length
c = ReadUart();
if(c != 0x00)
{
Lcd_Out(1,1,"Error"); // Error, abort
while(1);
}
i = 0;
flag = 0;
Cnt = 0;
while(flag == 0)        // Read the data bytes
{
  if(Uart1_Data_Ready() == 1)
  {
    Info[i] = Uart1_Read();
    if(i == 0)
    {
      LEN = Info[0];        // Store the length
      Cnt = LEN + 1;
    }
    i++;
    if(i == Cnt)flag = 1;  // All data read, terminate loop
  }
}

LCD_Cmd(_LCD_FIRST_ROW);    // To first row of the LCD
for(i=1; i < Cnt; i++)Lcd_Chr_Cp(Info[i]);  // Write short info to LCD
for(i=0; i < Cnt; i++)Info[i] = 0;          // Clear buffer
}
```

### 图7.36（续）

```
// This function selects protocol 14443 Type A
void Select_Protocol_14443()
{
  unsigned char c;

  WriteUart(0x02);        // Send Select Protocol command
  WriteUart(0x02);        // Send length
  WriteUart(0x02);
  WriteUart(0x00);        // Send protocol 14443 Type A

  // Get result code (must be 0x00)
  c = ReadUart();         // Get result code
  LEN = ReadUart();       // get length

  if(c != 0x00)           // If error, abort
  {
    Lcd_Out(1,1,"Protocol Error");
    while(1);
  }
  else
    Lcd_Out(1,1,"Protocol Selected");
}
```

```
// This function reads the data length and then reads all the data and displays on the
// LCD in hexadecimal format
```

### 图7.36（续）

```
// void Get_Data()
{
    unsigned char i, Cnt, flag;
    unsigned char Txt[3];

    i = 0;
    flag = 0;
    Cnt = 0;

    while(flag == 0)        // Read data
    {
        if(Uart1_Data_Ready() == 1)    // If UART has a character
        {
            Info[i] = Uart1_Read();    // Get the character
            if(i == 0)
            {
                LEN = Info[0];        // Get the data length
                Cnt = LEN + 1;
            }
            i++;

            if(i == Cnt)flag = 1;    // If no more data, exit the loop
        }
    }

    LCD_Cmd(_LCD_FIRST_ROW);        // Goto first row of LCD
    for(i=1; i < Cnt; i++)
    {
        ByteToHex(Info[i], Txt);    // Convert to hex
        Lcd_Out_CP(Txt);            // Display in hex
    }
}
```

```
// This function sends RAQ to the card and receives ATAQ response. The response is
// displayed on the LCD
//
void RAQ()
{
    unsigned char i, Cnt, flag, c;
    unsigned char Txt[3];

    WriteUart(0x04);        // Send IDN command
    WriteUart(0x02);        // Send length
    WriteUart(0x02);        // Send length
    WriteUart(0x07);        // Send length

    c = ReadUart();        // Read result code
    if(c == 0x80)
    {
Lcd_Out(1,1,"Read Error");
while(1);
}
Get_Data();       // Get data and display it
}
//
// This function receives the UID of the card and displays on the LCD
//
void UID()
{
    unsigned char i, Cnt, flag, c;
    unsigned char Txt[3];
    WriteUart(0x04);    // Send IDN command
    WriteUart(0x03);    // Send length
    WriteUart(0x93);    // Send length
    WriteUart(0x20);
    WriteUart(0x08);
    c = ReadUart();     // Get result code
    if(c != 0x80)
    {
        c = ReadUart();     // Read length
        while(1);
    }
    Get_Data();       // Get data and display it
}
void main()
{
    ANSELA = 0;       // Configure PORTA as digital
    ANSELB = 0;       // Configure PORTB as digital
    ANSELC = 0;       // Configure PORTC as digital
    ANSELE = 0;       // Configure PORTE as digital
    TRISA.RA2 = 0;    // Configure RA2 as output
    TRISC.RC1 = 1;
    TRISC.RC6 = 0;      // Configure RC6 as output
    TRISC.RC7 = 0;      // Configure RC7 as output
    Lcd_Init();       // Initialize LCD
    Delay_ms(10);
    SSI0 = 0;         // Configure CR95HF to use UART
    SSI1 = 0;         // Configure CR95HF to use UART
    Initialize_CR95HF(); // Ready mode after power-up
    UART1_Init(57600); // Initialize UART to 57600 Baud
Lcd_Cmd(_LCD_CURSOR_OFF);    // Disable cursor
Lcd_Cmd(_LCD_CLEAR);         // Clear LCD
Lcd_Out(1,8,"RFID");         // Display heading on LCD
Delay_Ms(1000);
Lcd_Cmd(_LCD_CLEAR);         // Wait 1 s for the display
//
// Request short info (IDN) about the CR95HF chip
//
// Request short info:
Delay_Ms(2000);              // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
//
// Select the protocol used (14443 Type A)
//
Select_Protocol_14443();
Delay_Ms(2000);              // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
//
// Send RAQ and get ATAQ
//
RAQ();
Delay_ms(1000);
Lcd_Cmd(_LCD_CLEAR);
//
// Read the Tag UID
//
UID();
for(;)                       // Wait here forever
{
}
}
```

### 图7.36（续）

![](img/1211a917271e756b4192a7e17be95088_385_0.png)

### 图7.37：显示CR95HF芯片的ID。

下一步是选择要使用的RF通信协议。为此调用函数Select_Protocol_14443。在本示例中，使用ISO/IEC 14443-A协议。设置协议的命令是0x02。所需协议的协议代码是0x02，参数是0x00，这是以106 kbps发送和接收的推荐设置（参见CR95HF数据手册）。因此，发送到CR95HF的命令是

```
0x02 Protocol select command
0x02 Command length is 2
0x02 Select ISO/IEC 14443-A
0x00 Command parameter
```

芯片返回结果代码和数据长度。如果所需协议成功选定，结果代码必须为0x00。选择协议会自动打开RFID板周围的电磁场，以便可以检测标签。

下一步是发送RAQ请求命令并从芯片接收ATQA响应。为此使用命令0x04（SEND_RECV）。发送RAQ的命令如下：

```
0x04 SEND_RECV command
0x02 Command length 2
0x26 RAQ command
0x07 No of significant bits (RAQ is coded on 7 bits)
```

发出此命令时，标签必须靠近接收器。结果代码0x80对应成功，如果是这种情况，将返回命令长度和数据字节（ATQA）。作者使用的卡片以十六进制格式显示了以下数据：

```
0040280000
```

此数据解码如下（参见ISO/IEC 14443-A规范）：

- 0400 - ATQA响应
二十八的二进制是“0001 1000”。这翻译为
- 位0: 3 = 第一个字节中的有效位数（这里，8），
- 位4: 1 = 奇偶校验错误，0 = 无奇偶校验错误（这里，无奇偶校验错误），
- 位5: 1 = CRC错误，0 = 无CRC错误（这里，该位无意义，因为ATQA响应中没有CRC），
- 位6: 未使用，
- 位7: 1 = 多个标签之间的冲突，0 = 无冲突（这里，无冲突）
- 00 00 - 检测到冲突的索引（这里无冲突）

