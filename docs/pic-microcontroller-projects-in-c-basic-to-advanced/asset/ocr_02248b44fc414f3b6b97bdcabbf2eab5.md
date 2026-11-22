# 7-SEGMENT DISPLAY

In this project a common anode 7-segment LED display is connected to PORTC of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal. The program displays numbers 0 to 9 on the display with a 1 s delay between each output.

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LED8.C

```
#include <xc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000
//
// This function creates seconds delay. The argument specifies the delay time
// in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; ++) _delay_ms(10);
    }
}
void main()
{
    unsigned char Pattern, Cnt = 0;
    unsigned char SEGMENT[] = {0x3F,0x06,0X5B,0X4F,0X66,0X6D,0X7D,0X07,0X7F,0X6F};
    ANSELC = 0;    // Configure PORTC as digital
    TRISC = 0;    // Configure PORTC as outputs
    for(;;)
    {
        Pattern = SEGMENT[Cnt];    // Number to send to PORTC
        Pattern = ~Pattern;    // Invert bit pattern
        PORTC = Pattern;    // Send to PORTC
        Cnt++;    // Increment Cnt
        if(Cnt == 10) Cnt = 0;    // Cnt is between 0 and 9
        Delay_Seconds(1);    // 1 s delay
    }
}
```

Figure 5.47: MPLAB XC8 Program Listing.