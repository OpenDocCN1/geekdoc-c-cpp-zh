

```c
// This function creates milliseconds delay. The argument specifies the delay time in ms
//
void Delay_Ms(unsigned int ms)
{
    unsigned int i;
    for(i = 0; i < ms; i++) _delay_ms(1);
}
```

```c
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
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}
```

```c
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}
```

```c
// This function clears the screen
//
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```

```c
//
// This function moves the cursor to position row,column
//
void LCD_Move(unsigned char row, unsigned char column)
{
  char daddr = 40*(row-1) + column;
  while (BusyXLCD());
  SetDDRamAddr( daddr );
}
```

```c
//
// This function sends commands to the Bluetooth module. The response is checked
// after sending a command
//
void Send_Command(const char msg[], unsigned char Resp)
{
  unsigned char i;

  do
  {
    i = 0;
    do
    {
      while(Busy1USART());    // Check if UART is busy
      putc1USART(msg[i]);     // Send to UART
      i++;
    }while(msg[i] != 0x00);   // Until NULL terminator detected

    while(Busy1USART());
    putc1USART(0x0D);         // Send carriage-return at the end
    Delay_Ms(500);
  }while(Response != Resp);
}
```

```c
//
// Start of MAIN program
//
void main()
{
  ANSELB = 0;      // Configure PORTB as digital
  ANSELC = 0;      // Configure PORTC as digital
  TRISCbits.RC1 = 0; // Configure RC1 as an output

  // Enable UART receive interrupts
  //

  PIE1bits.RC1IE = 1;  // Clear UART1 interrupt flag
  INTCONbits.PEIE = 1; // Enable UART1 interrupts
  INTCONbits.GIE = 1;  // Enable global interrupts
}
```

图 7.21 续

```c
//
// Configure the LCD to use 4-bits, in multiple display mode
//
// Delay_Seconds(1);
OpenXLCD(FOUR_BIT & LINES_5X7);

Open1USART(UART_TX_INT_OFF & // Initialize UART
    USART_RX_INT_ON &
    USART_ASYNCH_MODE &
    USART_EIGHT_BIT &
    USART_CONT_RX &
    USART_BRGH_LOW,
    12);
while(BusyXLCD()); // Wait if the LCD is busy
WriteCmdXLCD(DON); // Turn Display ON
while(BusyXLCD()); // Wait if the LCD is busy
WriteCmdXLCD(0x06); // Move cursor right
LCD_Clear(); // Clear LCD
LCD_Move(1,1);
putrsXLCD("Cmd Mode"); // Display message
Command_Mode = 1;
RST = 0; // Getting into Command Mode
Delay_Ms(100); // Reset the Bluetooth module
RST = 1;
Delay_Seconds(1);
do // End of Reset
{ // Get into command mode
    putc1USART('$'); // Into command mode
    while(BusyUSART());
    putc1USART('$');
    while(BusyUSART());
    putc1USART('$');
    Delay_Seconds(1);
}while(Response != 'CMD');

Send_Command("SN,BLUETOOTH2",AOK); // Set device name
Send_Command("SO,SLAVE",AOK); // Set extended status
Send_Command("SM,0",AOK); // Set into slave mode
Send_Command("SA,1",AOK); // Enable authentication
Send_Command("SP,12&4",AOK); // Set pass code
Send_Command("~~", CMD); // Exit command mode
LCD_Move(1,1); // END;
putrsXLCD("Connecting"); // Display message
while(Response != CONN); // Wait until connected

Command_Mode = 0; // Now we are in Data mode
Data_Received = 0;
```

图 7.21 续

```c
LCD_Move(1,1);
putrsXLCD("Connected ");
//
// The received message is displayed inside this loop
//
for(;;) {
// Endless loop
{
i = 0;
while(Data_Received == 0);
// Wait until CR is received
Data_Received = 0;
// Clear data received flag
LCD_Clear();
// Clear LCD
LCD_Move(1,1);
putrsXLCD("Received Data:");
// Display "Received Data." on
LCD_Move(2,1);
// Display the received data
putrsXLCD(Tx);
// Clear buffer for next time
for(i = 0; i < 15; i++)Tx[i] = 0;
}
}
```

图 7.21 续

在UART中，我们使用了putcUSART函数向蓝牙模块发送字符，没有额外的字节。

## 项目 7.2—蓝牙串行通信—主机模式

在本项目中，我们将使用蓝牙模块与PC进行通信。程序将连接到PC，然后向PC发送一条文本消息，该消息将显示在屏幕上。在本项目中，我们的蓝牙设备用作主设备，PC用作从设备。

本项目与前一个项目非常相似。在此，连接建立后，消息“Bluetooth Test”将每秒发送到主设备。LCD用于显示各种消息以及发送到从设备的文本。

### 项目硬件

本项目的电路图和硬件配置与前一个项目中给出的相同。

### 项目PDL

项目PDL如图7.22所示。

### 主程序：

```
BEGIN
  Define connection between LCD and microcontroller
  Configure PORTB and PORTC as digital outputs
  Enable UART receive interrupts
  Initialize LCD
  Initialize UART to 9600 Baud
  Get UART command mode
  Set Device name (command SN)
  Extended status (command SO)
  Slave mode (command SM)
  Enable authentication (command SA)
  Set pass code (command SP)
  Look for Bluetooth devices (command I)
  Save the address of the found Bluetooth device (command SR)
  Configure slave device (command C)
DO FOREVER
  Send text "Bluetooth Test" to the slave device
  Display text "Bluetooth Test" on the LCD
  Wait 1 second
  Clear LCD
END
ENDDO
```

### 中断服务程序：

```
BEGIN
  IF this is a UART receive interrupt
    Read received character
    ELSE IF command mode
      Return CMD
    ELSE IF AOK
      Return AOK
    ELSE IF Return
      Return IDone
    ELSE IF CONNECT
      Return CONN
  ENDIF
END
```

```
BEGIN/ Send_Command
  Send text to UART
  Send carriage-return character to UART
  Wait 500ms
END/Send_Command
```

### 项目程序

### mikroC Pro for PIC

mikroC Pro for PIC程序清单如图7.23所示（MIKROC-BLUE2.C）。以下序列描述了程序执行的操作：

- 进入命令模式（命令 $$$）。
- 通过发送以下命令配置设备（这些命令是可选的，如果需要可以使用默认值）：
  - 设备名称（命令 SN）；
  - 扩展状态（命令 SO）；
  - 从机模式（命令 SM）；
  - 启用身份验证（命令 SA）；
  - 设置密码（命令 SP）；
  - 查找蓝牙设备（命令 I）；
  - 存储找到的蓝牙设备的地址（命令 SR）；
  - 连接到从设备（命令 C）；
  - 每秒向从设备发送文本“Bluetooth Test”。在LCD上显示发送的消息。

在程序开始时，定义了LCD与微控制器之间的连接，将符号RESET分配给端口引脚RC1，并定义了各种模块响应。

主程序将PORTB和PORTC配置为数字，RC1引脚配置为输出引脚。LCD被初始化，UART模块初始化为以9600波特率运行，蓝牙模块被复位。

然后程序通过发送字符"$$$"并等待接收响应字符串"CMD"，将蓝牙模块置于命令模式。此过程重复进行，直到从蓝牙模块收到响应。一旦收到正确响应，就会向模块发送命令以设置设备名称、扩展状态、模式等。函数Send_Command用于向模块发送命令，与前一个项目一样。命令"I,30"查找蓝牙设备，如果找到设备，则获取其地址。命令"SR,I"存储刚找到的设备的地址。命令"C"连接到从设备。然后程序进入一个循环，每秒向从设备发送消息"Bluetooth Test"。

命令和数据在UART数据接收ISR中接收。此处实现的ISR与图7.15中给出的略有不同。在ISR开始时，程序检查

