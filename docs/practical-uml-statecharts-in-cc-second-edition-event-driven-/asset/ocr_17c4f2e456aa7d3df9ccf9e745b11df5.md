> **NOTE**
> 
> The prioritized interrupt controller remembers the priority of the currently serviced interrupt and allows only interrupts of higher priority than the current priority to preempt the ISR. Lower- and same-priority interrupts are locked at the interrupt controller level, even though the interrupts are unlocked at the processor level. The interrupt prioritization happens in the interrupt controller hardware until the interrupt controller receives the end-of-interrupt (EOI) instruction.

+   (6) Interrupts are locked to establish critical sections for the interrupt exit.
+   (7) The end-of-interrupt (EOI) instruction is sent to the interrupt controller to stop prioritizing this interrupt level.
+   (8) The interrupt exit synthesized by the compiler restores the CPU registers from the stack, which includes restoring the CPU status register. This step typically unlocks interrupts.

# ## 7.3.3 Internal QF Macros for Interrupt Locking/Unlocking

The QF platform abstraction layer (PAL) uses the interrupt locking/unlocking macros QF_INT_LOCK(), QF_INT_UNLOCK(), and QF_INT_KEY() in a slightly modified form. The PAL defines internally the parameterless macros, shown in Listing 7.6. Please note the trailing underscores in the internal macros' names.

```
Listing 7.6 Internal macros for interrupt locking/unlocking
(file <qc>/qpc/qf/source/qf_pkg.h)

#ifndef QF_INT_KEY_TYPE    /* simple unconditional interrupt locking/unlocking */
#define QF_INT_KEY_TYPE
#define QF_INT_LOCK()       QF_INT_UNLOCK   (ignore)
#define QF_INT_UNLOCK()     QF_INT_UNLOCK   (ignore)
#else
/* policy of saving and restoring interrupt status */
#define QF_INT_KEY_TYPE    QF_INT_KEY_TYPE
#define QF_INT_LOCK()      QF_INT_LOCK   (intLockKey_)
#define QF_INT_UNLOCK()    QF_INT_UNLOCK (intLockKey_)
#endif
```