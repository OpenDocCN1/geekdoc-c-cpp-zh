# /* *******************************************************
PLAYING MELODY
******************************************************* */

In this project a buzzer is connected to port pin RC2 of a PIC18F45K22 microcontroller, operating with an 8 MHz crystal.

The program plays the classical “Happy Birthday” melody.

Author: Dogan Ibrahim
Date: August 2013
File: XC8-SOUND1.C

```
/* ******************************************************* */

#include <xc.h>

#pragma config MCLE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000
#define BUZZER LATCbits.LATC2
#define Max_Notes 25

unsigned char TIMER_H, TIMER_L;

unsigned int Notes[Max_Notes] =
{
    262, 262, 296, 349, 330, 262, 262, 296, 392,
    349, 262, 262, 524, 440, 349, 330, 296, 466, 466, 440,
    349, 392, 349
};

unsigned char Durations[Max_Notes] =
{
    1, 1, 2, 2, 3, 1, 1, 2, 2, 3, 1, 1, 2, 2, 2, 2,
    1, 1, 2, 2, 3
};

// Timer interrupt service routine
void interrupt isr(void)
{
    TMR0H = TIMER_H;
    TMR0L = TIMER_L;
    BUZZER = ~BUZZER;
    INTCONbits.TMR0IF = 0;
}

// This function generates millisecond delays
```

Figure 5.76: MPLAB XC8 Program Listing.