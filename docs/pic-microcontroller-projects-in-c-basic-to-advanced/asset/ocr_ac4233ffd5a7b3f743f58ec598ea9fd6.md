```
ANSELA = 0; // Configure PORTA as digital
ANSELB = 0; // Configure PORTB as digital
ANSELC = 0; // Configure PORTC as digital
ANSELE = 0; // Configure PORTE as digital
TRISA.RA2 = 0; // Configure RA2 as output
IRQ_IN = 1;
TRISC.RC0 = 0; // Configure RC0 as output
TRISC.RE1 = 0; // Configure RE1 as output
TRISC.RC6 = 0; // Configure RC0 as output
RELAY = 0; // Relay OFF to start with

Lcd_Init(); // Initialize LCD
Delay_ms(10);

SSL_0 = 0; // Configure CR95HF to use UART
SSI_1 = 0; // Configure CR95HF to se UART
Initialize_CR95HF(); // Ready mode after power-up

UART1_Init(57600); // Initialize UART to 57600 Baud

Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor
Lcd_Cmd(_LCD_CLEAR); // Clear LCD
Lcd_Out(1,1,"RFID LOCK"); // Display heading on LCD
Delay_Ms(2000); // Wait 1 s for the display
Lcd_Cmd(_LCD_CLEAR);

// Select the protocol used (14443 Type A)
//
Select_Protocol_14443A();
Delay_Ms(2000); // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
Lcd_Out(1,1,"READY"); // Display "READY" message

//
// This is the tag detection and relay energization part of the program
//
while(1)
{
 RAQ(); // Send RAQ and get ATAQ
 UID(); // get serial number

 if(ErrorFlag == 0) // if no errors in RAQ and UID
 {
 if(ID[0] == 'A' && ID[1] == 'D' && ID[2] == '3' && ID[3] == 'D' && // if tag matches ?
 ID[4] == '9' && ID[5] == '1' && ID[6] == '0' && ID[7] == '7')
 {
 Lcd_Cmd(_LCD_CLEAR);
 Lcd_Out(1,1,"Opened"); // Display "Opened" message
 Relay = 1; // Energize the relay
 Delay_Ms(5000); // Wait for 5 s
 RELAY = 0; // de-energize the relay
```

# Figure 7.42 cont'd