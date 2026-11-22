# 4-DIGIT 7-SEGMENT DISPLAY EVENT COUNTER

In this project four common cathode 7-segment LED displays are connected to PORTD of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal. Four PORTA pins are used to enable/disable the LEDs. In addition, external interrupt input INT0 (RB0) is used to receive external events. An event is assumed to occur if pin INT0 goes from logic 0 to logic 1.

The program uses two ISR routines: the timer routine is used to refresh the Display every 5 ms. External interrupt ISR is used to increment the event count. The event count is displayed continuously on the 7-segment displays.

In this version of the program leading zeroes are blanked.

Author: Dogan Ibrahim
Date: August 2013
File: XC8-EVENT2.C
**************************/

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 80000000
#define DIGIT1 PORTAbits.RA0
#define DIGIT2 PORTAbits.RA1
#define DIGIT3 PORTAbits.RA2
#define DIGIT4 PORTAbits.RA3
unsigned int Cnt = 0;
unsigned char flag = 0;
unsigned int D1,D2,D3,D4,D5,D6;
//
// This function finds the bit pattern to be sent to the port to display a number
// on the 7-segment LED. The number is passed in the argument list of the function.
//
unsigned char Display(unsigned char no)
{
  unsigned char Pattern;
  unsigned char SEGMENT[] = {0x3F,0x06,0X5B,0X4F,0X66,0X6D,0X7D,0X07,0X7F,0X6F};
  Pattern = SEGMENT[no]; // Pattern to return
  return (Pattern);
}
//
// Interrupt Service Routine
//
```

Figure 6.7: MPLAB XC8 Program Listing.