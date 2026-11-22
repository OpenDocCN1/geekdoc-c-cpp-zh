
```c
char putcharU1 (char c)
{
 char d;

 while (!(SCON1 & TI1)); /* While TI1 = 0 */
 SCON1 &= ~TI1; /* TI1 = 0 */
 SBUF1 = c;

 for (d=0; d<d2; d++); /* just a delay if needed, since no hand shaking */
 return (c);
}
```

```
// ***************************
// TEXT STRING, TERMINATED WITH A NULL, IS TRANSMITTED THROUGH UART0
void TX_STRING_U0(char *text)
{
 while(*text != '\0')
  putcharU0(*text++);
}
```

```
// ***************************
// TEXT STRING, TERMINATED WITH A NULL, IS TRANSMITTED THROUGH UART1
void TX_STRING_U1(char *text)
{
 while(*text != '\0')
  putcharU1(*text++);
}
```

```
/******************************************************************/
```

With these routines, both UARTs can be setup using the 'SetUpUART()' routine for each UARTx. Then we can easily print a string of text to whichever UART we want by using the corresponding 'TX_STRING_Ux()' routine, without the need to use the standard 'printf' (which uses 'putchar()'). We can of course opt to use the 'print' commands with one UART and 'TX_STRING_Ux()' with the other UART; we are completely flexible to do so.

## B.3 Clock

This example is a clock with a blinking LED. It uses 5 tasks, one task keeping track of the seconds, running periodically every second. It sends a signal to the minute task (which is set waiting for a signal) every sixty seconds. The minute task itself then signals the hour task every sixty minutes. Another task, the ‘clock_reset’ task waits for an External 0 (/INT0) interrupt. When this falling edge triggered interrupt happens, the task resets the clock to 23:58:50. The last task simply blinks the LED connected to pin 3.6 every 500ms.

Note the ‘PORT_Init’ task where the UART0 Tx and Rx signals and the /INT0 external input signals are routed to Port 0. The bits to setup can be verified by looking at Figure 1-10, Figure 1-11 and Table 1-4. The ‘UART_Selector( )’ routine is used to initialise the required UART as previously explained in appendix B.2 UART0 and UART1.

```
// ----------------------------------------------------------------
// Clock.c
// ----------------------------------------------------------------
// Copyright (C) 2015
//
// AUTH: PD
// DATE: 21 FEB 15
//
// This program flashes the green LED on the C8051F020 target board, 500ms on, 500ms off
// Example program to demonstrate the use of various PaulOS_F020 commands
// Target: C8051F02x
//
// ----------------------------------------------------------------
// Includes
// ----------------------------------------------------------------
#include "C8051F020.h" /* special function registers 8051F020 */
#include "DualUarts.h" /* UARTs functions header file */
#include "PaulOS_F020.h" /* PaulOS_F020 version system calls definitions */
#include <stdio.h>
#include <stdlib.h>
//
// ----------------------------------------------------------------
// Enumerates
// ----------------------------------------------------------------
```

```
enum eTasks {CLOCK_SEC, CLOCK_MIN, CLOCK_HOUR, CLOCK_RESET, BLINK};
```

```
// ----------------------------------------
// Global CONSTANTS
// ----------------------------------------
```

```
bit sio_port; /* SIO port to use (0 = UART0, 1 = UART1) */
```

```
sbit LED = P1^6; // green LED: '1' = ON; '0' = OFF
sbit INT0 = P0^2; // EXT0 (/INT0) input pin, routed to this port pin // in the port initialisation routine
```

```
struct time { /* structure of the time record */
unsigned char hour; /* hour */
unsigned char min; /* minute */
unsigned char sec; /* second */
};
```

```
struct time ctime = { 12, 58, 30 }; /* storage for clock time values */
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_190_0.png)

```
//--------------------------------------------------------------
// Function PROTOTYPES
//--------------------------------------------------------------
void SYSCLK_Init (void);
void PORT_Init (void);
void DISABLE_Watchdog (void);
void UART_Selector (void);
```

```
//--------------------------------------------------------------
// SYSCLK_Init
//--------------------------------------------------------------
//
// This routine initializes the system clock to use an 22.1184MHz crystal
// as its clock source.
//
void SYSCLK_Init (void)
{
   unsigned int i;         // delay counter
   OSCXCN = 0x67;          // start external oscillator with
                           // 22.1184MHz crystal
   for (i=0; i < 256; i++ ); // wait for oscillator to start
   #ifndef SIMULATOR       // SIMULATOR defined in the C51 Target Tab
      while (!(OSCXCN & 0x80)); // Wait for crystal osc to settle
   #endif
   OSCICN = 0x88;          // select external oscillator as SYSCLK
                           // source and enable missing clock
                           // detector
}
```

```
//--------------------------------------------------------------
// DISABLE_Watchdog
//--------------------------------------------------------------
//
// Disables the watchdog timer
//
void DISABLE_Watchdog (void)
{
   EA = 0;
   WDT0CN = 0xDE;
   WDT0CN = 0xAD;
   EA = 1;
}
```

```
//------------------------------------------
// PORT_Init
//------------------------------------------
//
// Configure the Crossbar and GPIO ports
//
void PORT_Init (void)
{
   XBR0 = 0x04;    // Enable UART 0, UART0EN = 1
                   // TX0 -> P0.0 and RX0 -> P0.1
   XBR1 = 0x04;    // Route INT0 to port pins, INT0E = 1
                   // INT0 -> P0.2
   XBR2 = 0x40;    // Enable crossbar and weak pull-ups
   P0MDOUT |= 0x01;// enable TX0 as a push-pull output
   P1MDOUT |= 0x40;// enable P1.6 (LED) as push-pull output
}
```

```
//------------------------------------------
// UART_Selector
//------------------------------------------
//
// Remember to configure XBR0, XBR2 and P1MDOUT according to which UART you use
//
void UART_Selector (void)
{
   // UART0 can use Timer 1 or Timer 2 as the baud rate generator
   // UART1 can use Timer 1 or Timer 4 as the baud rate generator
   #define UART_IN_USE 0
   #define TIMER_FOR_UART 1
   #define BAUD_RATE 115200UL

#if (UART_IN_USE == 0)
    sio_port = 0;
    /* SIO port to use (0 = UART0, 1 = UART1), used in DualUarts.c */
    SetupUART(UART_IN_USE, BAUD_RATE, TIMER_FOR_UART);

#if (TIMER_FOR_UART == 1)
    #message "Set up UART0, at BAUD_RATE bps using Timer 1"
#elif (TIMER_FOR_UART == 2)
    #message "Set up UART0, at BAUD_RATE bps using Timer 2"
#else
    #error "Wrong Timer for UART0"
#endif
#endif

#if (UART_IN_USE == 1)
    sio_port = 1;
    /* SIO port to use (0 = UART0, 1 = UART1), used in DualUarts.c */
    SetupUART(UART_IN_USE, BAUD_RATE, TIMER_FOR_UART);

#if (TIMER_FOR_UART == 1)
    #message "Set up UART1, at BAUD_RATE bps using Timer 1"
#elif (TIMER_FOR_UART == 4)
    #message "Set up UART1, at BAUD_RATE bps using Timer 4"
#else
    #error "Wrong Timer for UART1"
#endif
#endif
}
```

```
/**********************************************************************/
/* Task 0 'clock_sec' */
/**********************************************************************/
```

```
void clock_sec (void)
{
    OS_PERIODIC_A(0,1,0);    /* Repeat every 1 second */
    while (1)    /* clock is an endless loop */
    {
        if (++ctime.sec == 60)
        {   /* calculate the second */
            ctime.sec = 0;
            OS_SIGNAL_TASK(CLOCK_MIN);
        }

        else printf ("Clock Time: %02bu:%02bu:%02bu\r", /* display time */
            ctime.hour, ctime.min, ctime.sec);

        OS_WAITP();    /* wait for 1 second */
    }
}
```

```
/**********************************************************************/
/* Task 2 'clock_min' */
/**********************************************************************/
```

```
void clock_min (void)
{
    while (1) /* clock is an endless loop */
    {
        OS_WAITS(0); /* wait for 1 second */

        if (++ctime.min == 60)
        { /* calculate the second */
            ctime.min = 0;
            OS_SIGNAL_TASK(CLOCK_HOUR);
        }

        else printf ("Clock Time: %02bu:%02bu:%02bu\r", /* display time */
            ctime.hour, ctime.min, ctime.sec);
    }
}
```

```
/******************************************************************/
/* Task 2 'clock_hour' */
/******************************************************************/
void clock_hour (void)
{
    while (1) /* clock is an endless loop */
    {
    OS_WAITS(0); /* wait for 1 second */

if (++ctime.hour == 24)
    { /* calculate the second */
    ctime.hour = 0;
    }

printf ("Clock Time: %02bu:%02bu:%02bu\r", /* display time */
    ctime.hour, ctime.min, ctime.sec);
    }
}
```

```
/******************************************************************/
/* Task 3 'reset clock' */
/******************************************************************/
```
