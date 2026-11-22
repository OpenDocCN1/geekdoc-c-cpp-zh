
The UARTs initialisation program and header are listed here for reference.

```c
/**
---------------------------------------------
DualUarts.c
---------------------------------------------**/
#include "C8051F020.H"
#include <stdio.h>    /* prototype declarations for I/O functions */
#include "DualUarts.h"

extern bit sio_port;

/* 'sio_port' is declared and set in the main program */
/* according to which UART one intends to use (0 = UART0, 1 = UART1) */
/* It is used here in the 'putchar' and '_getkey' routines */
/* If both UARTs are being used, then you would need to set the sio_port */
/* bit to the correct UART before issuing the 'printf' command */
/* and obviously, both UARTs must be initialised */

/*

// Copy and paste this routine in the main application program
// in order to program the UARTs.
// Moreover, you would need to declare
//
// bit sio_port;
//
// as a global variable in the main application program
//
//---------------------------------------------
// UART_Selector function
//---------------------------------------------
//

// Remember to configure XBR0, XBR2 and P1MDOUT according to which UART you use
//

void UART_Selector (void)
{
    // UART0 can use Timer 1 or Timer 2 as the baud rate generator
    // UART1 can use Timer 1 or Timer 4 as the baud rate generator
    // set the following #define statements as required:

#define UART_IN_USE 0
#define TIMER_FOR_UART 1
#define BAUD_RATE 115200UL

#if (UART_IN_USE == 0)
sio_port = 0;

// SIO port to use (0 = UART0, 1 = UART1), used in DualUarts.c
SetUpUART(UART_IN_USE, BAUD_RATE, TIMER_FOR_UART);

#if (TIMER_FOR_UART == 1)
#message "Set Up UART0, at BAUD_RATE bps using Timer 1"
#elif (TIMER_FOR_UART == 2)
#message "Set up UART0, at BAUD_RATE bps using Timer 2"
#else
#error "Wrong Timer for UART0"
#endif
#endif
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_181_0.png)

```c
#if (UART_IN_USE == 1)
    sio_port = 1;
    // SIO port to use (0 = UART0, 1 = UART1), used in DualUarts.c
    SetUpUART(UART_IN_USE, BAUD_RATE, TIMER_FOR_UART);

#if (TIMER_FOR_UART == 1)
    #message "Set up UART1, at BAUD_RATE bps using Timer 1"
    #elif (TIMER_FOR_UART == 4)
    #message "Set up UART1, at BAUD_RATE bps using Timer 4"
    #else
    #error "Wrong Timer for UART1"
    #endif
#endif

}
*/

/*-------------------------------------------------------------*/

/*-------------------------------------------------------------
The following putchar function replaces the one in the library.
-------------------------------------------------------------*/

char putchar (char c)
{
char d;

if (sio_port == 0)      /* UART0 */
{
while (!TI0);
TI0 = 0;
SBUF0 = c;
}
else                    /* UART1 */
{
while (!((SCON1 & TI))); /* While TI1 = 0 */
SCON1 &= ~TI;      /* TI1 = 0 */
SBUF1 = c;
}

for(d=0; d<10; d++);   /* just a delay if needed, depending on receiving device requirement */

return (c);
}

/**-----------------------------------------------------------
The following _getkey function replaces the one in the library.
------------------------------------------------------------*/

char _getkey (void)
{
 char c;

 if (sio_port == 0)
 {
 while (!RI0);
 c = SBUF0;
 RI0 = 0;
 }
 else
 {
 while (!(SCON1 & RI1)); /* While RI1 = 0 */
 c = SBUF1;
 SCON1 &= ~RI1; /* RI1 = 0 */
 }

 return (c);
}

/**-----------------------------------------------------------
Set up any UART in mode 1, 8-bit, variable baud rate
UART 0 can use Timers 1 or 2 as the baud rate generator
UART 1 can use Timers 1 or 4 as the baud rate generator
------------------------------------------------------------*/

void SetUpUART(unsigned char UART, unsigned long BaudRate, unsigned char Timer)
{
 #message "Remember to set XBR0, XBR2 and P1MDOUT correctly"
 if (UART == 1) /* Set up UART 1 */
 {
 switch (Timer)
 {

// Setup RS232 UART1 in the Silicon Labs chip using Timer 1 or Timer 4
// For UART0 to use timer 1, set it in mode 1, 8-BIT AUTO-RELOAD.
// to generate baud rate. SMOD1 = 0 (divisor 32) and T1M = 1 (use SYSCLK)
// so baud rate formula is
// Baud rate = 22.1184 MHz / (32 * (256 - TH1))
// TH1 = 256 - [(22118400/(32 * BR)]
// = 256 - (691200/BR)
// For 9600 baud TH1 = 184 = 0xB8
// For 115.2K baud TH1 = 250 = 0xFA
//
// Similarly for Timer 4
// Serial interrupt is NOT enabled

case 1:
    CKCON |= T1M;      // T1M = 1, use SYSCLK for timer 1
    PCON &= ~SMOD1;    // SMOD1 = 0, baud rate divide by 2 disabled for UART 1
    SCON1 = 0x50;      // 8-bit UART variable baud rate, mode 1, REN1 enabled
    TMOD &= 0x0F;      // Clear Timer 1 control bits

TMOD |= T1M1; // Set to mode 2
TH1 = ~(SYSCLK/32UL/BaudRate);
TR1 = 1; // start timer 1
SCON1 |= TI1; // Indicate TX1 ready for UART 1
break;

case 4:
CKCON |= T4M; // T4M = 1, use SYSCLK for timer 4
SCON1 = 0x50; // SCON1: Mode 1, 8-bit UART, enable receiver
T4CON = TCLK1 + RCLK1; // T4CON: Use T4 for Baud Rate Tx and Rx on UART1
RCAP4 = ~(SYSCLK/32UL/BaudRate); // set Timer reload value for baud rate
T4 = RCAP4; // initialize Timer value
T4CON |= TR4; // TR4: T4 Run
SCON1 |= TI1; // TI1: Set TI1 to send first char of UART1
break;

}
}
else /* Set up UART 0 */
{
switch (Timer)
{

//////////////////////////////////////////////////////////////
// Setup RS232 UART0 in the Silicon Labs chip using Timer 1 or Timer 2
// For UART0 to use timer 1, then set it in mode 1, 8-BIT AUTO-RELOAD.
// to generate baud rate. SMOD1 = 0 (divisor 32) and T1M = 1 (use SYSCLK)
// so baud rate formula is
// Baud rate = 22.1184 MHz / (32 * (256 - TH1))
// TH1 = 256 - (22118400/(32 * BR))
// = 256 - (691200/BR)
// For 9600 baud TH1 = 184 = 0xB8
// For 115.2K baud TH1 = 250 = 0xFA
//
// Similarly if using Timer 2
// Serial interrupt is NOT enabled
//////////////////////////////////////////////////////////////

case 1:
CKCON |= T1M; // T1M = 1, use SYSCLK for timer 1
PCON &= ~SMOD0; // SMOD0 = 0, baud rate divide by 2 disabled for UART 0

SCON0 = 0x50; // 8-bit UART variable baud rate, REN0 enabled
TMOD &= 0x0F; // Clear Timer 1 control bits
TMOD |= T1M1; // Set to mode 2
TH1 = ~(SYSCLK/32UL/BaudRate);
TR1 = 1; // start timer 1
TI0 = 1; // Indicate TX0 ready, for UART 0
break;

case 2:
    SCON0 = 0x50; // SCON: Mode 1, 8-bit UART, enable receiver
    T2CON = 0x34; // T2CON: Use T2 for Baud Rate on UART0
    RCAP2 = ~(SYSCLK/32UL/BaudRate); // set Timer reload value for baud rate
    T2 = RCAP2; // initialise Timer value
    TR2 = 1; // TR2: T2 Run
    TI0 = 1; // TI0: Set TI0 to send first char of UART0
    break;
}
}
}
```

## SIMPLY CLEVER

![](img/916e12cdc2251a7cd262f5f07fa7bd16_184_0.png)

### We will turn your CV into an opportunity of a lifetime

Do you like cars? Would you like to be a part of a successful brand? We will appreciate and reward both your enthusiasm and talent. Send us your CV. You will be surprised where it can take you.

Send us your CV on www.employerforlife.com

Click on the ad to read more

Header file to be include in the main program when using DualUARTS.c file

```c
/**----------------------------------------------*/
DualUarts.h
----------------------------------------------*/
#ifndef _DUAL_UARTS_H_
#define _DUAL_UARTS_H_

#define SYSCLK (22118400UL)

char putchar (char c);
char _getkey (void);

void SetUpUART(unsigned char UART, unsigned long BaudRate, unsigned char Timer);

#endif // _DUAL_UARTS_H_

/**----------------------------------------------*/
```

Or else we may write separate routines for UART0 and UART1 such as:

```c
/*------------------------------------------------------------
The following putcharU0 function uses UART0
--------------------------------------------------------------*/

char putcharU0 (char c)
{
  char d;

  while (!TI0);
  TI0 = 0;
  SBUF0 = c;
  for (d=0; d<2; d++);   /* just a delay if needed, since no hand shaking */
  return (c);
}

/*------------------------------------------------------------
The following putcharU1 function uses UART1
--------------------------------------------------------------*/
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_187_0.png)
