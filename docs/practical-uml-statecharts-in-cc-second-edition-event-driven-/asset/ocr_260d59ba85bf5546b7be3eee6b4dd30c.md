reach the processor core. Therefore, you can safely unlock interrupts at the processor level, thus avoiding nesting of critical sections inside ISRs. Listing 7.5 shows the general structure of an ISR in the presence of an interrupt controller.

```
Listing 7.5 General structure of an ISR in the presence of a prioritized interrupt controller

(1) void interrupt ISR(void) { /* entered with interrupts locked in hardware */
(2) Acknowledge the interrupt to the interrupt controller (optional)
(3) Clear the interrupt source, if level triggered
(4) QF_INT_UNLOCK(dummy); /* unlock the interrupts at the processor level */
(5) Handle the interrupt, use QF calls, e.g., QF_tick(), Q_NEW(QF_publish())
(6) QF_INT_LOCK(dummy); /* lock the interrupts at the processor level */
(7) Write End-of-Interrupt (EOI) instruction to the Interrupt Controller
(8) }
```

+   (1) Most processors enter the ISR with interrupts locked in hardware.

+   (2) The interrupt controller must be notified about entering the interrupt. Often this notification happens automatically in hardware before vectoring (jumping) to the ISR. However, sometimes the interrupt controller requires a specific notification from the software. Check your processor's datasheet.

+   (3) You need to explicitly clear the interrupt source, if it is level triggered. Typically you do it before unlocking interrupts at the CPU level, but a prioritized interrupt controller will prevent the same interrupt from preempting itself, so it really does not matter if you clear the source before or after unlocking interrupts.

+   (4) Interrupts are explicitly unlocked at the CPU level, which is the key step of this ISR. Enabling interrupts allows the interrupt controller to do its job, that is, to prioritize interrupts. At the same time, enabling interrupts terminates the critical section established upon the interrupt entry. Note that this step is only necessary when the hardware actually locks interrupts upon the interrupt entry (e.g., the ARM Cortex-M3 leaves interrupts unlocked).

+   (5) The main ISR body executes outside the critical section, so QF services can be safely invoked without nesting critical sections.