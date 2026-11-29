![](bbox=[0.15, 0.18, 0.85, 0.43])

Figure 12-6 Tick ISR and Timer Task relationship

Figure 12-7 shows timing diagram associated with the timer management task.

![](bbox=[0.15, 0.51, 0.85, 0.755])

Figure 12-7 Timing Diagram

+   F12-7(1) The tick ISR occurs and assumes interrupts are enabled and executes.
+   F12-7(2) The tick ISR signals the tick task that it is time for it to update timers.