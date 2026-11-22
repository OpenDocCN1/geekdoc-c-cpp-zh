# VOLTMETER WITH LCD DISPLAY

In this project an LCD is connected to PORTB. Also, input port AN0 is used as analog input. Voltage to be measured is applied to AN0. The microcontroller reads the analog voltage, converts into digital, and then displays on the LCD.

Analog input range is 0 to 5 V. A PIC18F45K22 type microcontroller is used in this project, operated with an 8 MHz crystal.

Analog data is read using the Adc_Read built-in function.

The LCD is connected to the microcontroller as follows:

| Microcontroller | LCD |
| :--- | :--- |
| RB0 | D4 |
| RB1 | D5 |
| RB2 | D6 |
| RB3 | D7 |
| RB4 | E |
| RB5 | R/S |
| RB6 | RW |

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LCD1.C

```
#include <xc.h>
#include <stdtlib.h>
#include <plib/adc.h>
#include <plib/delays.h>
#include <plib/timers.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}
```

Figure 5.71: MPLAB XC8 Program Listing.