L3.17(1) I've already discussed why OS_TaskStat() has to wait for the flag OSStatRdy to be set to TRUE in the previous paragraphs. The task code executes every second and basically determines how much CPU time is actually consumed by all the application tasks. When you start adding application code, the idle task gets less of the processor's time, and OSIdleCtr is not allowed to count as high as it did when nothing else was running. Remember that OSStatInit() saved this maximum value in OSIdleCtrMax.

L3.17(3) Every second, the value of the idle counter is copied into the global variable OSIdleCtrRun. This variable thus holds the maximum value of the idle counter for the second that just passed. This value is not used anywhere else by µC/OS-II but can be monitored (and possibly displayed) by your application. The idle counter is then reset to 0 for the next measurement.

L3.17(4) CPU use (Equation [3.1]) is stored in the variable OSCPUUsage

```
[3.1]
OSCPUUsage(%) = 100 x (1 - OSIdleCtr / OSIdleCtrMax)
```

L3.17(2) Equation 3.1 needs to be re-written because OSIdleCtr / OSIdleCtrMax will always yield 0 because of the integer operation. The new equation is

```
[3.2]
OSCPUUsage(%) = (100 - 100 x OSIdleCtr / OSIdleCtrMax)
```

Multiplying OSIdleCtr by 100 limits the maximum value that OSIdleCtr can take, especially on fast processors. In other words, in order for the multiplication of OSIdleCtr to not overflow, OSIdleCtr must never be higher than 42,949,672! With fast processors, it's quite likely that OSIdleCtr can reach this value. To correct this potential problem, all we need to do is divide OSIdleCtrMax by 100 instead as shown in Equation 3.3.

```
[3.3]
OSCPUUsage(%) = (100 - OSIdleCtr / ((OSIdleCtrMax) / 100))
```

The local variable max is thus precomputed to hold OSIdleCtrMax, divided by 100.

L3.17(5) After the computation is performed, OS_TaskStat() calls OSTaskStatHook(), a user-definable function that allows the statistic task to be expanded. Indeed, your application can compute and display the total execution time of all tasks, the percentage of time actually consumed by each task, and more (see Chapter 1, Example #3).

# 3.10 Interrupts Under µC/OS-II

µC/OS-II requires that an interrupt service routine (ISR) be written in assembly language. However, if your C compiler supports in-line assembly language, you can put the ISR code directly in a C source file.