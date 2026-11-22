```
UART1_Write_Text(msg);
UART1_Write(0x0D);
Delay_Ms(500);
}while(Response != Resp);
}
//
// Start of MAIN program
//
void main()
{
ANSELB = 0; // Configure PORTB as digital
ANSELC = 0; // Configure PORTC as digital
TRISC1_bit = 0; // Configure RC1 as an output
//
// Enable UART receive interrupts
//
PIE1.RCIE = 1; // Clear UART1 interrupt flag
INTCON.PEIE = 1; // Enable UART1 interrupts
INTCON.GIE = 1; // Disable global interrupts
LCD_Init(); // Initialize LCD
Lcd_Cmd(_LCD_CLEAR); // Clear LCD
Lcd_Cmd(_LCD_CURSOR_OFF); // Cursor off
Lcd_Out(1,1,"Cmd Mode"); // Display message
UART1_Init(9600); // Initialize UART to 9600 Baud
RESET = 0; // Reset the Bluetooth module
Delay_Ms(100);
RESET = 1;
Delay_Ms(1000); // End of Resetting the Bluetooth module
do // Send $$$ for command mode
{
UART1_Write_Text("$$$"); // Get into command mode
Delay_Ms(1000);
}while(Response != CMD);
Lcd_Out(1,1,"Send Commands");
Send_Command("SN,Bluetooth-Master",AOK); // Set device name
Send_Command("SO,Master",AOK); // Set extended status
Send_Command("SM,1",AOK); // Set to master mode
Send_Command("SA,1",AOK); // Enable authentication
Send_Command("SP,1234",AOK); // Set pass code
Lcd_Out(1,1,"Look For Devices");
Lcd_Out(2,1,"Wait 30 secs");
UART1_Write_Text("I",0); // Look for Bluetooth devices (wait 30 s)
UART1_Write(0x0D); // Send carriage-return
```

# Figure 7.23
cont'd