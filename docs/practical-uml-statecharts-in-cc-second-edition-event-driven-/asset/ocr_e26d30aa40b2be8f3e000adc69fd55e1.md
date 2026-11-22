```
(7)     QF_INT_LOCK(dummy);
(8)     block = QS_getBlock(&fifo);    /* try to get next block to transmit */
(9)     QF_INT_UNLOCK(dummy);
(10)    while (fifo != 0) {            /* any bytes in the block? */
(11)        outportb(1_uart_base + 0, *block++);
        )
    #endif
    }
```

+   (1) Idle processing is ideal for implementing trace data output. In this example, I use the `QF_onIdle()` idle callback of the cooperative vanilla kernel (see Section 8.2.4 in Chapter 8).
+   
+   (2) As explained at the end of Section 7.11.1 in Chapter 7, the `QF_onIdle()` idle callback is invoked with interrupts locked and it always must unlock interrupts.
+   
+   (3) The QS trace buffer output is performed only when QS is active, that is, when the macro `Q_SPY` is defined.
+   
+   (4) The Transmitter Holding Register Empty bit of the 16550 UART is checked.
+   
+   (5) The 16550 UART can accept up to the TX FIFO depth bytes (typically 16).
+   
+   (6) The temporary pointer 'block' will hold the return value from `QS_getBlock()`.
+   
+   (7) Interrupts are locked before calling `QS_getBlock()`.
+   
+   (8) The `QS_getBlock()` function is called to obtain the contiguous block of trace data to transmit.
+   
+   (9) Interrupts can be unlocked.
+   
+   (10) The loop continues while there is room in the TX FIFO.
+   
+   (11) The trace byte is written to the Transmitter Holding Register.

# 11.3.8 Dictionary Trace Records

By the time you compile and load your application image to the target, the symbolic information about the object names, function names, and signal names is stripped from the code. Therefore, if you want to have the symbolic information available to the QSPY host-resident component, you need to supply it somehow to the software-tracing system.