+   L3.13(4)
+   L3.13(5) We only want to allow the scheduler to execute when all nesting fuctions are complete. OSSchedUnlock() is called from a task because events could have made higher priority tasks ready to run while scheduling was locked.

# 3.08 Idle Task

µC/OS-II always creates a task (also called the idle task) that is executed when none of the other tasks are ready to run. The idle task, OS_TaskIdle(), is always set to the lowest priority, OS_LOWEST_PRIO. The code for the idle task is shown in Listing 3.14. The idle task can never be deleted by application software.

# Listing 3.14 The µC/OS-II idle task.

```
void  OS_TaskIdle (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

pdata = pdata;
for (;;) {
    OS_ENTER_CRITICAL();
    OSIdleCtr++;                          (1)
    OS_EXIT_CRITICAL();
    OSTaskIdleHook();                     (2)
}
}
```

+   L3.14(1) OS_TaskIdle() increments a 32-bit counter called OSIdleCtr, which is used by the statistics task (see Section 3.09, “Statistics Task”) to determine the percentage of CPU time actually being consumed by the application software. Interrupts are disabled and then enabled around the increment because on 8- and most 16-bit processors, a 32-bit increment requires multiple instructions that must be protected from being accessed by higher priority tasks or ISRs.

+   L3.14(2) OS_TaskIdle() calls OSTaskIdleHook(), which is a function that you can write to do just about anything you want. You can use OSTaskIdleHook() to STOP the CPU so that it can enter low-power mode. This feature is useful when your application is battery powered. OS_TaskIdle() must always be ready to run, so don't call one of the PEND functions, OSTimeDly???() functions, or OSTaskSuspend() from OSTaskIdleHook().