
```c
if(c == 0x00)
{
    Lcd_Out(1,1,"Protocol Error");    // Error. Reset the device
    while(1);
}
else Lcd_Out(1,1,"Protocol Set ");
    Delay_Ms(1000);
}
//
// This function reads the data length and then reads all the data and displays
// on the LCD in hexadecimal format
//
void Get_Data()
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
            Info[j] = Uart1_Read();    // Get the character
            if(j == 0)
            {
                LEN = Info[0];        // Get the data length
                Cnt = LEN + 1;
            }
            i++;
            if(i == Cnt)flag = 1;    // If no more data, exit the loop
        }
    }
    ID[0] = 0x0;
    for(i=1; i < Cnt; i++)
    {
        ByteToHex(Info[i], Txt);    // Convert to hex
        strcat(ID, Txt);        // Append to ID
    }
}
//
// This function sends RAQ to the card and receives ATAQ response. The response
// is displayed on the LCD
//

## Figure 7.42 cont'd

```c
void RAQI()
{
 unsigned char i, Cnt, flag, c;
 unsigned char Txt[3];

 WriteUart(0x04);       // Send IDN command
 WriteUart(0x02);       // Send length
 WriteUart(0x26);       // Send length
 WriteUart(0x07);       // Send length

 c = ReadUart();        // Read result code
 ErrorFlag = 0;         // Assume no error

 if(c != 0x80)          // If error
 {
   c = ReadUart();      // Read length
   ErrorFlag = 1;       // Set error flag
   return;
 }

 Get_Data();            // Get data
}

//
// This function receives the UID of the card and displays on the LCD
//
void UID()
{
 unsigned char i, Cnt, flag, c;
 unsigned char Txt[3];

 WriteUart(0x04);       // Send IDN command
 WriteUart(0x03);       // Send length
 WriteUart(0x93);       // Send length
 WriteUart(0x20);       // Send length
 WriteUart(0x08);       // Send length

 c = ReadUart();        // Get result code
 if(c != 0x80)
 {
   ErrorFlag = 1;       // error flag
   c = ReadUart();      // Read length
   return;
 }

 Get_Data();            // Get data and display it
}

void main()
{
ANSELA = 0; // Configure PORTA as digital
ANSELB = 0; // Configure PORTB as digital
ANSELC = 0; // Configure PORTC as digital
ANSELE = 0; // Configure PORTE as digital
TRISA.RA2 = 0; // Configure RA2 as output
IRQ_IN = 1;
TRISE.RE1 = 0; // Configure RE1 as output
TRISC.RC0 = 0; // Configure RC0 as output
TRISC.RC6 = 0; // Configure RC6 as output
RELAY = 0; // Relay OFF to start with

Lcd_Init(); // Initialize LCD
Delay_ms(10);

SSL_0 = 0; // Configure CR95HF to use UART
SSI_1 = 0; // Configure CR95HF to use UART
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
 RELAY = 1; // Energize the relay
 Delay_Ms(5000); // Wait for 5 s
 RELAY = 0; // de-energize the relay
 Lcd_Cmd(_LCD_CLEAR); // Clear LCD
 }
 }
 else
 {
 Lcd_Out(1,1,"Ready..."); // Error detected. Ready to try again
 }
 Delay_Ms(500); // Wait before re-try
}
```

## Figure 7.42 cont'd

Both SPI and I²C are serial bus protocol standards. The SPI protocol was initially developed and proposed by Motorola for use in microprocessor and microcontroller-based interface applications. In a system that uses the SPI bus, one device acts as the master and other devices act as slaves. The master initiates a communication and also provides clock pulses to the slave devices.

The I²C is a two-wire bus and was initially developed by Philips for use in low-speed microprocessor-based communication applications.

In this project, we shall be looking at the operation of the MSSP module in the SPI mode.

## MSSP in the SPI Mode

The SPI mode allows 8 bits of data to be synchronously transmitted and received simultaneously. In the master mode, the device uses three signals, and in the slave mode, a fourth signal is used. In this project, we shall be looking at how to use the MSSP module in the master mode since in most microcontroller applications the microcontroller is the master device.

In the master mode, the following pins of the PIC18F45K22 microcontroller are used for SPI1 interface:

- Serial data out (SDO1) - Pin RC5
- Serial data in (SDI1) - Pin RC4
- Serial clock (SCK1) - Pin RC3

And for SPI2 interface:

- Serial data out (SDO2) - Pin RD4
- Serial data in (SDI2) - Pin RD1
- Serial clock (SCK2) - Pin RD0

Figure 7.43 shows the block diagram of the PIC18F45K22 microcontroller MSSP module when operating in the SPI mode.

## SPI Mode Registers

The MSSP module has three registers when operating in the SPI master mode, ‘x’ is 1 or 2 and corresponds to the SPI module used:

- MSSP control register (SSPxCON1),
- MSSP status register (SSPxSTAT),
- MSSP receive/transmit buffer register (SSPxBUF),
- MSSP shift register (SSPxSR, not directly accessible).

![](img/1211a917271e756b4192a7e17be95088_397_0.png)

Figure 7.43: MSSP Module in the SPI Mode.

## SSPxSTAT

This is the status register with the lower 6 bits read only and the upper two bits read/write. Figure 7.44 shows the bit definitions of this register. Only bits 0, 6, and 7 are related to operation in the SPI mode. Bit 7 (SMP) allows the user to select the input data sample time. When SMP = 0, input data are sampled at the middle of data output time, and when SMP = 1, the sampling is done at the end. Bit 6 (CKE) allows the user to select the transmit clock edge. When CKE = 0, transmit occurs on transition from the idle to active clock state, and when CKE = 1, transmit occurs on transition from the active to the idle clock state. Bit 0 (BF) is the buffer full status bit. When BF = 1, receive is complete (i.e. SSPxBUF is full), and when BF = 0, receive is not complete (i.e. SSPxBUF is empty).

## SSPxCON1

This is the control register (Figure 7.45) used to enable the SPI mode and to set the clock polarity and the clock frequency. In addition, the transmit collision detection (bit 7), and receive overflow detection (bit 6) are indicated by this register.

## Operation in the SPI Mode

Figure 7.46 shows a simplified block diagram with a master and a slave device communicating over the SPI bus. In this diagram, SPI module 1 is used. The SDO1 output of the master device is connected to the SDI1 input of the slave device, and the SDI1 input of the master device is connected to the SDO1 output of the slave device. The clock SCK1 is derived by the master device. The data communication is as follows:

| SMP | CKE | D/A | P | S | R/W | UA | BF |
|---|---|---|---|---|---|---|---|
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |

- Bit 7 **SMP**: SPI Data Input Sample bit
  - 1 = Input data sampled at the end of data output time
  - 0 = Input data sampled at middle of data output time
- Bit 6 **CKE**: SPI Clock Edge Select bit
  - 1 = Transmit occurs on transition from active to idle clock state
  - 0 = Transmission occurs on transition from Idle to active clock state
- Bit 0 **BF**: Buffer Full Status bit
  - 1 = Receive complete SSPxBUF is full
  - 0 = Receive not complete SSPxBUF is empty

Figure 7.44: SSPxSTAT Register Configuration. Only the Bits when Operating in the SPI Master Mode are Described.
