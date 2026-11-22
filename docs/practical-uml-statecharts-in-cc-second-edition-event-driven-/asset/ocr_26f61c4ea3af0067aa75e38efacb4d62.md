![](bbox=[0.103, 0.106, 0.908, 0.436])

Figure 9.5: DPP test application running in a DOS console.

```
Listing 9.4 BSP for the DPP application with the "Vanilla" kernel on DOS
(file <<qp>/pc/examples\\80x86\\dos\\tcpp1011\\dpp\\bsp.c)

#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
...

/* Local-scope objects-----------------------------------------------*/
static void interrupt (*_oldDosTmrISR)();
static void interrupt (*_oldDosKbdISR)();
static uint32_t _l_delay = 0UL; /* limit for the loop counter in busyDelay() */

#define TMR_VECTOR 0x08
#define KBD_VECTOR 0x09

/* ... ---------------------------------------------------------------*/
(1) void interrupt ISR_tmr(void) {
(2)     QF_INT_UNLOCK(dummy); /* unlock interrupts */
(3)     QF_tick(); /* call QF_tick() outside of critical section */
(4)     QF_INT_LOCK(dummy); /* lock interrupts again */
(5)     outportb(0x20, 0x20); /* write EOI to the master 8259A PIC */
    /* ... ---------------------------------------------------------------*/
}
```