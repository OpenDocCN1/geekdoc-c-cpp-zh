```
while(Response != !Done);
// Wait up to 30 s

Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"Device Found:");
// Display message
Send_Command("SR", AOK);
// Store address of the device just found

UART1_Write_Text("C");
UART1_Write(0x0D);
while(Response != CONN);
// Connect to the slave just found

for(j=0;
{
Uart1_Write_Text("Bluetooth Test");
// Send text to the slave
Uart1_Write(0x0D);
// Send carriage-return
Lcd_Out(1,1,"Sent Message:");
Lcd_Out(2,1,"Bluetooth Test");
Delay_Ms(1000);
Lcd_Cmd(_LCD_CLEAR);
}
}
```

# Figure 7.23 cont'd

interrupt is actually the UART data reception. The command responses are terminated with the line-feed character 0x0A. The program stores the received characters in array Buffer until the line-feed character is received. Then, the program checks to see what type of response this is and sets variable Response accordingly. Response is set to CMD, AOK, Done, or CONNECT.

The Bluetooth device returns the following responses when a command is sent:

| Command | Response |
| --- | --- |
| $$ | CMD<cr><lf> |
| SN<cr> | AOK<cr><lf> |
| SO<cr> | AOK<cr><lf> |
| SM<cr> | AOK<cr><lf> |
| SA<cr> | AOK<cr><lf> |
| SP<cr> | AOK<cr><lf> |
| --<cr> | END<cr><lf> |
| I<cr> | Inquiry, COD=0<cr><lf>\nFound n<cr><lf>\n<address>,<name>,<COD>,<serial port><cr><lf>\nInquiry Done<cr><lf> |
| SR<cr> | AOK<cr><lf> |
| C<cr> | TRYING<cr><lf>\nMasterCONNECT<cr><lf> |