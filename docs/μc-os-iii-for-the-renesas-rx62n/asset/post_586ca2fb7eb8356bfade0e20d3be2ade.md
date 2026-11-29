
L7-1(5) If the user is not attempting to switch to the same task that is currently running, OSSched() calls the code that will perform the context switch (see Chapter 8, "Context Switching" on page 155). As the code indicates, however, the task level scheduler calls a task-level function to perform the context switch.

Notice that the scheduler and the context switch runs with interrupts disabled. This is necessary because this process needs to be atomic.

## 7-4-2 OSIntExit()

The pseudo code for the ISR level scheduler, OSIntExit() is shown in Listing 7-2. Note that interrupts are assumed to be disabled when OSIntExit() is called.

```
void OSIntExit (void)
{
    if (OSIntNestingCtr == 0) {
        return;
    }
    OSIntNestingCtr--;
    if (OSIntNestingCtr > 0) {
        return;
    }
    if (OSchedLockNestingCtr > 0) {
        return;
    }
    Get highest priority ready;
    Get pointer to OS_TCB of next highest priority task;
    if (OSCTXSwHookPtr != OSCtxSwPtr) {
        Perform ISR level context switch;
    }
}
```

Listing 7-2 OSIntExit() pseudocode

- L7-2(1) OSIntExit() starts by making sure that the call to OSIntExit() will not cause OSIntNestingCtr to wrap around. This would be extremely unlikely occurrence, but not worth taking a chance that it might.

- L7-2(2) OSIntExit() decrements the nesting counter as OSIntExit() is called at the end of an ISR. If all ISRs have not nested, the code simply returns. There is no need to run the scheduler since there are still interrupts to return to.

- L7-2(3) OSIntExit() checks to see that the scheduler is not locked. If it is, OSIntExit() does not run the scheduler and simply returns to the interrupted task that locked the scheduler.

- L7-2(4) Finally, this is the last nested ISR (we are returning to task-level code) and the scheduler is not locked. Therefore, we need to find the highest priority task that needs to run.

- L7-2(5) Again, we extract the highest priority OS_TCB from OSRdyList[].

- L7-2(6) If the highest-priority task is not the current task, µC/OS-III performs an ISR level context switch. The ISR level context switch is different as it is assumed that the interrupted task's context was saved at the beginning of the ISR and it is only left to restore the context of the new task to run. This is described in Chapter 8, "Context Switching" on page 155.

## 7-4-3 OS_SchedRoundRobin()

When the time quanta for a task expires and there are multiple tasks at the same priority, µC/OS-III will select and run the next task that is ready to run at the current priority. OS_SchedRoundRobin() is the code used to perform this operation. OS_SchedRoundRobin() is either called by OSTimeTick() or OS_IntQTask(). OS_SchedRoundRobin() is found in OS_CORE.C.

OS_SchedRoundRobin() is called by OSTimeTick() when you selected the Direct Method of posting (see Chapter 9, "Interrupt Management" on page 165). OS_SchedRoundRobin() is called by OS_IntQTask() when selecting the Deferred Post Method of posting, described in Chapter 8.

The pseudo code for the round-robin scheduler is shown in Listing 7-3.

```
void OS_SchedRoundRobin (void)
{
    if (OSSchedRoundRobinEn == TRUE) {       (1)
        return;
    }
    if (Time quanta counter > 0) {           (2)
        Decrement time quanta counter;
    }
    if (Time quanta counter > 0) {
        return;
    }
    if (Number of OS_TCB at current priority level < 2) { (3)
        return;
    }
    if (OSSchedLockNestingCtr > 0) {         (4)
        return;
    }
    Move OS_TCB from head of list to tail of list;   (5)
    Reload time quanta for current task;     (6)
}
```

Listing 7-3 OS_SchedRoundRobin() pseudocode

- L7-3(1) OS_SchedRoundRobin() starts by making sure that round robin scheduling is enabled. Recall that to enable round robin scheduling, one must call OSSchedRoundRobinCfg().

- L7-3(2) The time quanta counter, which resides inside the OS_TCB of the running task, is decremented. If the value is still non-zero then OS_SchedRoundRobin() returns.

- L7-3(3) Once the time quanta counter reaches zero, check to see that there are other ready-to-run tasks at the current priority. If there are none, return. Round robin scheduling only applies when there are multiple tasks at the same priority and the task doesn't complete its work within its time quanta.

- L7-3(4) OS_SchedRoundRobin() also returns if the scheduler is locked.

- L7-3(5) Next, OS_SchedRoundRobin() moves the OS_TCB of the current task from the head of the ready list to the end.

- L7-3(6) The time quanta for the task at the head of the list are loaded. Each task may specify its own time quanta when the task is created or through OSTaskTimeQuantaSet(). If specifying 0, µC/OS-III assumes the default time quanta, which corresponds to the value in the variable OSSchedRoundRobinFitTimeQuanta.

## 7-5 SUMMARY

µC/OS-III is a preemptive scheduler so it will always execute the highest priority task that is ready to run.

µC/OS-III allows for multiple tasks at the same priority. If there are multiple ready-to-run tasks, µC/OS-III will round robin between these tasks.

Scheduling occurs at specific scheduling points, when the application calls µC/OS-III functions.

µC/OS-III has two schedulers: OSSched(), which is called by task-level code, and OSIntExit() called at the end of each ISR.

## Context Switching

When µC/OS-III decides to run a different task (see Chapter 7, "Scheduling" on page 141), it saves the current task’s context, which typically consists of the CPU registers, onto the current task’s stack and restores the context of the new task and resumes execution of that task. This process is called a Context Switch.

Context switching adds overhead. The more registers a CPU has, the higher the overhead. The time required to perform a context switch is generally determined by how many registers must be saved and restored by the CPU.

The context switch code is generally part of a processor’s port of µC/OS-III. A port is the code needed to adapt µC/OS-III to the desired processor. This code is placed in special C and assembly language files: OS_CPU.H, OS_CPU_C.c and OS_CPU_A.ASM. Chapter 18, "Porting µC/OS-III" on page 343, Porting µC/OS-III provides more details on the steps needed to port µC/OS-III to different CPU architectures.

In this chapter, we will discuss the context switching process in generic terms using a fictitious CPU as shown in Figure 8-1. Our fictitious CPU contains 16 integer registers (R0 to R15), a separate ISR stack pointer, and a separate status register (SR). Every register is 32 bits wide and each of the 16 integer registers can hold either data or an address. The program counter (or instruction pointer) is R15 and there are two separate stack pointers labeled R14 and R14'. R14 represents a task stack pointer (TSP), and R14' represents an ISR stack pointer (ISP). The CPU automatically switches to the ISR stack when servicing an exception or interrupt. The task stack is accessible from an ISR (i.e., we can push and pop elements onto the task stack when in an ISR), and the interrupt stack is also accessible from a task.

![](img/ef2060a572efd7e3a5e73acf821080ba_157_0.png)

Figure 8-1 Fictitious CPU

In µC/OS-III, the stack frame for a ready task is always setup to look as if an interrupt has just occurred and all processor registers were saved onto it. Tasks enter the ready state upon creation and thus their stack frames are pre-initialized by software in a similar manner. Using our fictitious CPU, we'll assume that a stack frame for a task that is ready to be restored is shown in Figure 8-2.

The task stack pointer points to the last register saved onto the task's stack. The program counter and status registers are the first registers saved onto the stack. In fact, these are saved automatically by the CPU when an exception or interrupt occurs (assuming interrupts are enabled) while the other registers are pushed onto the stack by software in the exception handler. The stack pointer (R14) is not actually saved on the stack but instead is saved in the task's OS_TCB.
