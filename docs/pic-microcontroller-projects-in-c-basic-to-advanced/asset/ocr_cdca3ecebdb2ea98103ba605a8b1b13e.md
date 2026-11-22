# /**********************************************************
 CALCULATOR WITH KEYPAD AND LCD
 **********************************************************/

In this project a 4 x 4 keypad is connected to PORTB of a PIC18F45K22 microcontroller. Also an LCD is connected to PORTC. The project is a simple calculator which can perform integer arithmetic.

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

The keys are organised as follows:

```
0 1 2 3
4 5 6 7
8 9 10 11
12 13 14 15
```

The keys are labeled as follows:

```
1 2 3 4
5 6 7 8
9 0 * /
+ - * /
```

```
Author: Dogan Ibrahim
Date: August 2013
File: XC8-KEYPAD.C
**********************************************************/
```

```
#include <xc.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <spi/delays.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 80000000

#define MASK 0xF0
#define Enter 11
#define Plus 12
#define Minus 13
```

Figure 6.15: MPLAB XC8 Program Listing.