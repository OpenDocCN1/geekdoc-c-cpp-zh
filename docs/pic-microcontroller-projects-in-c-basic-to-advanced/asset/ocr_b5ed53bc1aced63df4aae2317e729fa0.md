# BLUETOOTH COMMUNICATION

This project is about Bluetooth communication in a project. In this project a Bluetooth module is used in slave mode. A PIC is used in master mode. Messages sent to the slave module are displayed on an LCD.

The Easy Bluetooth board (www.mikroe.com) is used in this project, connected to PORTC of an EasyPIC V7 development board. An LCD is connected to PORTB of the microcontroller as in the previous projects.

Author: Dogan Ibrahim
Date: September 2013
File: MIKROE-BLUE1.C

```
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;
sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define RESET PORTC.RC1

const CMD = 1;
const AOK = 2;
const CONN = 3;
const END = 4;

unsigned char Command_Mode, temp, Response, Data_Received;
unsigned char Buffer[6], Txt[16];
unsigned char Cnt = 0;
unsigned char i = 0;

// UART receive interrupt handler. In Command Mode we get the following responses:
// CMD, AOK, END, CONN. The interrupt handler returns responses in command mode
// and also stores the received data from the master
//
void interrupt(void)
{
if(PIR1.RC1IF == 1) // Is this a UART receive interrupt ?
```

# Figure 7.15: mikroC Pro for the PIC Program.