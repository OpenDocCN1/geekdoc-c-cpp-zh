# Listing 13.21 OSStart(). (Continued)

```
OSTCBCur = OSTCBHighRdy;
OSStartHighRdy();
}
}
```

Step through your code and verify that it does what you expect. Specifically, OSStartHighRdy() should start populating CPU registers in the reverse order that they were placed onto the task stack by OSTaskStkInit() (see OS_CPU_C.C). If the order isn't correct, you most likely misaligned the stack pointer. In this case, you must correct OSTaskStkInit() accordingly. The last instruction in OSStartHighRdy() should be a return from interrupt, and, as soon as you execute that code, your debugger should be positioned at the first instruction of OS_TaskIdle(). If this action doesn't happen, you might not have placed the proper start address of the task onto the task stack, and you will most likely have to correct this problem in OSTaskStkInit(). If your debugger ends up in OS_TaskIdle() and you can execute a few times through the infinite loop, you are done with this step and have successfully verified OSTaskStkInit() and OSStartHighRdy().

# Go/No Go Testing

If you don't have access to a source-level debugger but have an LED on your target system, you can write a Go/No Go test. Start by turning off the LED. If OSTaskStkInit() and OSStartHighRdy() works, the LED is turned on by the idle task. In fact, the LED is turned on and off very quickly and appears to always be on. If you have an oscilloscope, you should be able to confirm that the LED is blinking at a roughly 50% duty cycle.

For this test, you need to temporarily modify three files: OS_CFG.H, OS_CPU_C.C, and TEST.C. In OS_CFG.H, you need to disable the statistic task by setting OS_TASK_STAT_EN to 0. In TEST.C, you need to add code to turn off the LED, as shown in Listing 13.22. In OS_CPU_C.C, you need to modify OSTaskIdleHook() to toggle the LED as shown in the pseudocode of Listing 13.23.

The next step is to load the code in your target system and run it. If the LED doesn't toggle, you need to find out what's wrong in either OSTaskStkInit() or OSStartHighRdy(). With such limited and primitive tools, the best you can do is carefully inspect your code until you find what you did wrong!

# Listing 13.22 Modifying main() in TEST.C.

```
#include "includes.h"

void main (void)
{
OSInit();
Turn OFF LED;
OSStart();
}
```