events by value ("zero-copy" policy); even in case of publishing events that often involves multicasting the same event to multiple subscribers. The actual event instances are either constant events statically allocated at compile time or dynamic events allocated at runtime from one of the event pools that the framework manages. Listing 1.3 provides examples of publishing static events and posting dynamic events from the ISRs of the "Fly 'n' Shoot" version for the Stellaris board (file <qpp>/qpc/examples \cortex-m3\vanilla\iar\game-ev-lm3s811\bsp.c). In Section 1.7.3 you will see other examples of event posting from active objects in the state machine code.

```
Listing 1.3 Generating, posting, and publishing events from the ISRs
in bsp.c for the Stellaris board

(1) void ISR_SysTick(void) {
(2)     static QEvent const tickEvt = { TIME_TICK_SIG, 0 };
(3)     QF_publish(tickEvt); /* publish the tick event to all subscribers */
(4)     QF_tick(); /* process all armed time events */
(5)     /* ... */
(6)     void ISR_ADC(void) {
(7)         static uint32_t adcLPS = 0;
(8)         static uint32_t wheel = 0;
(9)         unsiged long tmp;
(10)        ADCIntClear(ADC_BASE, 3);
(11)        ADCSequenceDataGet(ADC_BASE, 3, &tmp); /* read the data from the ADC */
(12)        /* last order low-pass filter: time constant = 2^n samples */
        /* TP = (1/2^n)/(1-((2^n - 1)/(2^n))), */
        /* e.g., n=1, y(k) = y(k-1) + x(k)/8 */
        /* y(k) = (y(k-1)*7 + x(k))/8 => y = (x - y)/8 */
        adcLPS += (((int)tmp - (int)adcLPS + 4) >> 3); /* Low-Pass-Filter */
        /* compute the next position of the wheel */
        tmp = (((1 << 10) - adcLPS) * (BSP_SCREEN_HEIGHT - 2)) >> 10;
        if (tmp != wheel) {
            Object*OsEvt = Q_NEW(ObjectOsEvt, PLAYER_SHIP_MOVE_SIG);
            OsEvt->x = (uint8_t)GAME_SHIP_X; /* x-position is fixed */
            OsEvt->y = (uint8_t)tmp;
            QACTIVE_POST_FIFO(AO_ship, (QEvent*)OsEvt); /* post to the Ship AO */
            wheel = tmp; /* save the last position of the wheel */
        }
    }
} ...
```