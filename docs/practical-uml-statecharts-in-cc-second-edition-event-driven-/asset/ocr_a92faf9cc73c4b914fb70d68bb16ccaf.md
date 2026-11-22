```
(6) CCTL0 = CCIE; /* CCR0 interrupt enabled * /
* /
void QK_onIdle(void) { /* see NOTE202 * /
__low_power_mode_0(); /* adjust the low-power mode to your application * /
* /
void BSP_signalPeds(enum BSP_PedsSignal sig) {
if (sig == PEDS_DONT_WALKA) {
LED_on();
}
else {
LED_off();
}
}
/* QK_onKicker(char const Q_ROM * const Q_ROM_VAR file, int line) * /
(void)file; /* avoid compiler warning * /
(void)line; /* avoid compiler warning * /
}
```

+   (1) QK-nano can use the ISRs synthesized by the C compiler. In MSP430, as in most CPUs, the ISRs are entered with interrupts locked.

+   (2) The macro QK_ISR_ENTRY() informs QK-nano about entering the ISR.

> **NOTE**
> 
> Even though this macro does not do anything in this particular port, I like to use it for symmetry with the QK_ISR_EXIT(). This also allows me to change the interrupt-locking policy without modifying the ISRs.

+   (3) The ISR calls the QP-nano service designed for the ISR context.

+   (4) The macro QK_ISR_EXIT() informs QK-nano about exiting the ISR.

+   (5) The BSP initialization configures the system clock tick timer to tick at the predefined rate BSP_TICKS_PER_SEC (I set to 20Hz in bsp.h).

+   (6) The startup callback enables the system clock-tick ISR. This is the only ISR in the PELICAN crossing application.