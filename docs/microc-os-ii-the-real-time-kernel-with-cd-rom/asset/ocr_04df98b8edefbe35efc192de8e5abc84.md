# Figure 5.1 Delay resolution.

![](bbox=[0.06, 0.12, 0.82, 0.48])

+   F5.1(1) A tick interrupt occurs every 10ms.
+   F5.1(2) Assuming that you are not servicing any other interrupts and that you have interrupts enabled, the tick ISR is invoked.
+   F5.1(3) You might have a few high priority tasks (HPT) waiting for time to expire, so they execute next.
+   F5.1(4) The low priority task (LPT) shown in Figure 5.1 then executes and, upon completion, calls OSTimeDly(1) at the moment shown. μC/OS-II puts the task to sleep until the next tick.
+   F5.1(5)
+   F5.1(6) When the next tick arrives, the tick ISR executes, but this time no HPTs exist to execute, and μC/OS-II executes the task that delayed itself for one tick. As you can see, the task actually delayed for less than one tick! On heavily loaded systems, the task can call OSTimeDly(1) a few tens of microseconds before the tick occurs, and thus the delay results in almost no delay because the task is immediately rescheduled. If your application must delay for at least one tick, you must call OSTimeDly(2) and thus specify a delay of two ticks.