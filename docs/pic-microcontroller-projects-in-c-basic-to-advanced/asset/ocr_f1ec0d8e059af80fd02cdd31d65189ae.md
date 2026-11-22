# /* *************************** RFID LOCK *************************** */

This project is about using an RFID receiver and a passive RFID tag to operate a relay to open a lock.

An 13.56 MHz CR95HF type RFID reader chip is used in the design, operated in accordance with the standard ISO/IEC 14443 Type A. The communication between the chip and the microcontroller is established using a standard UART interface. The CR95HF chip is clocked from a 27.12 MHz crystal.

A compatible passive RFID tag is used in the design. The UID of the tag is read and if it is an acceptable tag then the relay is operated to open the lock. The relay operates for 5 s to open the lock and then stops. The program then waits for other activations.

An LCD is used to display various messages about the operation of the lock. The relay is connected To RC0 pin of the microcontroller via a transistor switch. The lock is assumed to operate when the Relay is energized.

An 8 MHz crystal is used for the PIC18F45K22 microcontroller in the project. The PLL is enabled so that the effective microcontroller clock rate is X4. i.e. 32 MHz.

Author: Dogan Ibrahim
Date: September 2013
File: MIKROC-RFID2.C

```
/* LCD Module connections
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
// End LCD module connections

#define IRQ_IN LATC.RC6        // IRQ_IN is also the UART TX pin
#define SS1_0 LATA.RA2         // SS1_0 pin
#define SS1_1 LATE.RE1         // SS1_1 pin
#define RELAY LATC.RC0         // Relay

unsigned char Info[50];
unsigned char CMD, LEN, ErrorFlag, ID[30];
// This function initializes the chip after power-up so that it is in Ready state
// See the CR95HF Data sheet for the delays
```

# Figure 7.42: mikroC Pro for PIC Program.