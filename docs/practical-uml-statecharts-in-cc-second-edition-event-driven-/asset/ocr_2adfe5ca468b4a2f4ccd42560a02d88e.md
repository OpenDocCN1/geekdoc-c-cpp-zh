![](bbox=[0.13, 0.1, 0.88, 0.4])

# Figure 11.8: Using channel 0 of the 8254 PIT to generate 32-bit QS timestamp.

time going “backward.” This solution assumes that the function QS_getTime() is called at least once per system clock tick. Listing 11.18 shows the QS timestamp implementation.

```
Listing 11.18 Generating QS timestamp (file <qp>\qp\examples\80x86\qk\tcpp101\11\dpp\bsp.c)
/* Local-scope objects ---------------------------------------------------*/
#ifdef Q_SPY
static QSTimeCtr l_tickTime; /* keeps timestamp at tick */
static uint32_t l_lastTime; /* last timestamp */
#endif
void interrupt ISR_tmr(void) {
    uint8_t pin;
#ifdef Q_SPY
    l_tickTime += 0x10000; /* add 16-bit rollover */
#endif
    QK_ISR_ENTRY(pin, TMR_ISR_PRIO); /* inform QK about entering the ISR */
    QK_tick(); /* call QK_tick() outside of critical section */
    QK_ISR_EXIT(pin); /* inform QK about exiting the ISR */
}
```