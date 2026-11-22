```
// ----------------------------------------------------------------
// ----------------------------------------------------------------
/* MySystem.h */

#ifndef _MYSYSTEM_H_
#define _MYSYSTEM_H_

#define SYSCLK  22118400    // SYSCLK frequency in Hz
#define BAUDRATE 115200UL   // Baud rate of UART in bps

void DISABLE_Watchdog (void);
void PORT_Init (void);
void SYSCLK_Init (void);
void PORT_Init (void);

#endif // _MYSYSTEM_H_
```

```
// ----------------------------------------------------------------
// MySystem.c

#include "C8051F020.h"

// ----------------------------------------------------------------
// SYSCLK_Init
// ----------------------------------------------------------------
//
// This routine initializes the system clock to use an 22.1184MHz crystal
// as its clock source.
//

void SYSCLK_Init (void)
{
   unsigned int i;      // delay counter
   OSCXCN = 0x67;       // start external oscillator with
                        // 22.1184MHz crystal
```