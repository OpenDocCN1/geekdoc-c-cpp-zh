# ULTRASONIC HUMAN HEIGHT MEASUREMENT

In this project the height of a person is found and displayed on a LCD. The project uses the PING))) Ultrasonic distance measuring transducer pair, connected to RD0 pin of a PIC18F45K22 microcontroller, operated from an 8 MHz crystal.

The LCD is connected to the microcontroller as follows:

| Microcontroller | LCD |
|---|---|
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | R/S |
| RB6 | RW |

The program assumes that the transducer pair is mounted on a pole 200 cm above the ground level where the person stands.

Author: Dogan Ibrahim
Date: September 2013
File: XC8-HEIGHT.C

```
#include <xc.h>
#include <plib/xlcd.h>
#include <stdlib.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

// Ultrasonic module connection
#define Ultrasonic PORTDbits.RD0
#define Ultrasonic_Direction TRISDbits.TRISD0
// End of Ultrasonic module connections

#define Pole_Height 200

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
```

Figure 6.53: MPLAB XC8 Program Listing.