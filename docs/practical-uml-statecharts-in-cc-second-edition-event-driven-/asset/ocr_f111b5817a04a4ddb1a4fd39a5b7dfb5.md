```
uint8_t const *block;
QF_INT_LOCK(dummy);
while ((block = QS_getBlock(sfifo)) != (uint8_t *)0) {
    QF_INT_UNLOCK(dummy);
    /* busy-wait until TX FIFO empty */
(9)    while ((inportb(l_uart_base + 5) & (1 << 5)) == 0) {
    }
    while (fifo == 0) {       /* any bytes in the block? */
        outputb(l_uart_base + 0, *block++);
    }
    fifo = UART_16550_TXFIFO_DEPTH;   /* re-load 16550 Tx FIFO depth */
    QF_INT_LOCK(dummy);
}
QF_INT_UNLOCK(dummy);
/*..........................................................................*/
(10)   QSTimeCtr QS_onGetTime(void) {   /* see Listing 11.18 */
    ...
}
#endif   /* Q_SPY */
/*..........................................................................*/
```

+   (1) The macro QS_INIT() initializes the QS component. The macro returns FALSE when the initialization fails (e.g., the specified COM port cannot be opened).

+   (2) Failing to initialize QS causes an error. Note that the assertion only fires when QS is active because the dummy version of the QS_INIT() macro always returns TRUE (see Listing 11.4(2)).

+   (3) The QK preemptive kernel calls the QK_onIdle() callback function from the idle loop (see Section 10.3.5 in Chapter 10). This callback is an ideal place to perform output of the trace data in the least intrusive way. The QS output in the QK_onIdle() function uses the QS_getBlock() API, which I already discussed in Listing 11.9 in Section 11.3.7.

+   (4) The function UART_config() configures one of the standard UARTs of the 80x86-based PC (COM1-COM4).

+   (5) The callback function QS_onStartup() initializes the QS component.

+   (6) The function QS_onStartup() must always initialize the QS trace buffer by calling QS_initBuf() (see Section 11.3.7).

+   (7) The callback QS_onCleanup() function performs cleanup of QS. This function has nothing to clean up in this case.