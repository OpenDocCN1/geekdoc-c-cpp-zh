
### Figure 2.4 Non-preemptive kernel.

![](img/48effe1f78ef38c2e815fdb3029fd137_70_0.png)

- F2.4(1) A task is executing but is interrupted.
- F2.4(2) If interrupts are enabled, the CPU vectors (jumps) to the ISR.
- F2.4(3) The ISR handles the event and makes a higher priority task ready to run.
- F2.4(4) Upon completion of the ISR, a Return From Interrupt instruction is executed, and the CPU returns to the interrupted task.
- F2.4(5) The task code resumes at the instruction following the interrupted instruction.
- F2.4(6) When the task code completes, it calls a service that the kernel provides to relinquish the CPU to another task.
- F2.4(7) The kernel sees that a higher priority task has been made ready to run (it doesn't necessarily know that it was from an ISR nor does it care), and thus the kernel performs a context switch so that it can run (i.e., execute) the higher priority task to handle the event that the ISR signaled.

The most important drawback of a non-preemptive kernel is responsiveness. A higher priority task that has been made ready to run might have to wait a long time to run because the current task must give up the CPU when it is ready to do so. As with background execution in foreground/background systems, task-level response time in a non-preemptive kernel is nondeterministic; you never really know when the highest priority task will get control of the CPU. It is up to your application to relinquish control of the CPU.

To summarize, a non-preemptive kernel allows each task to run until it voluntarily gives up control of the CPU. An interrupt preempts a task. Upon completion of the ISR, the ISR returns to the interrupted task. Task-level response is much better than with a foreground/background system but is still nondeterministic. Very few commercial kernels are non-preemptive.

## 2.10 Preemptive Kernels

A preemptive kernel is used when system responsiveness is important; therefore, µC/OS-II and most commercial real-time kernels are preemptive. The highest priority task ready to run is always given control of the CPU. When a task makes a higher priority task ready to run, the current task is preempted (suspended), and the higher priority task is immediately given control of the CPU. If an ISR makes a higher priority task ready, when the ISR completes, the interrupted task is suspended, and the new higher priority task is resumed.

The execution profile of a preemptive kernel is shown in Figure 2.5 and described as follows.

### Figure 2.5 Preemptive kernel.

![](img/48effe1f78ef38c2e815fdb3029fd137_71_0.png)

- F2.5(1) A task is executing but is interrupted.
- F2.5(2) If interrupts are enabled, the CPU vectors (jumps) to the ISR.
- F2.5(3) The ISR handles the event and makes a higher priority task ready to run. Upon completion of the ISR, a service provided by the kernel is invoked (i.e., a function that the kernel provides is called).
- F2.5(4)
- F2.5(5) This function knows that a more important task has been made ready to run, and thus, instead of returning to the interrupted task, the kernel performs a context switch and executes the code of the more important task. When the more important task is done, another function that the kernel provides is called to put the task to sleep waiting for the event (i.e., the ISR) to occur.
- F2.5(6)
- F2.5(7) The kernel then sees that a lower priority task needs to execute, and another context switch is done to resume execution of the interrupted task.

With a preemptive kernel, execution of the highest priority task is deterministic; you can determine when it will get control of the CPU. Task-level response time is thus minimized by using a preemptive kernel.

Application code using a preemptive kernel should not use non-reentrant functions unless exclusive access to these functions is ensured through the use of mutual exclusion semaphores, because both a low and a high priority task can use a common function. Corruption of data can occur if the higher priority task preempts a lower priority task that is using the function.

To summarize, a preemptive kernel always executes the highest priority task that is ready to run. An interrupt preempts a task. Upon completion of an ISR, the kernel resumes execution of the highest priority task ready to run (not “necessarily” the interrupted task). Task-level response is optimum and deterministic. µC/OS-II is a preemptive kernel.

## 2.11 Reentrant Functions

A _reentrant function_ can be used by more than one task without fear of data corruption. A reentrant function can be interrupted at any time and resumed at a later time without loss of data. Reentrant functions either use local variables (i.e., CPU registers or variables on the stack) or protect data when global variables are used. An example of a reentrant function is shown in Listing 2.1.

### Listing 2.1 Reentrant function.

```c
void strcpy(char *dest, char *src)
{
    while (*dest++ = *src++) {
        ;
    }
    *dest = NUL;
}
```

Because copies of the arguments to strcpy() are placed on the task’s stack, strcpy() can be invoked by multiple tasks without fear that the tasks will corrupt each other’s pointers.

An example of a non-reentrant function is shown in Listing 2.2. swap() is a simple function that swaps the contents of its two arguments. For the sake of discussion, I assume that you are using a preemptive kernel, that interrupts are enabled, and that Temp is declared as a global integer:

### Listing 2.2 Non-reentrant function.

```c
int Temp;

void swap(int *x, int *y)
{
    Temp = *x;
    *x  = *y;
    *y  = Temp;
}
```

### Figure 2.6 Non-reentrant function.

![](img/48effe1f78ef38c2e815fdb3029fd137_73_0.png)

- F2.6(1) When swap() is interrupted Temp contains 1.
- F2.6(3) The ISR makes the higher priority task ready to run, so at the completion of the ISR, the kernel (assuming µC/OS-II) is invoked to switch to this task. The high priority task sets Temp to 3 and swaps the contents of its variables correctly (i.e., z is 4 and t is 3).
- F2.6(4) The high priority task eventually relinquishes control to the low priority task by calling a kernel service to delay itself for one clock tick (Section 2.32, “Clock Tick”).
- F2.6(5) The lower priority task is thus resumed. Note that at this point, Temp is still set to 3! When the low priority task resumes execution, the task sets y to 3 instead of 1.

Note that this example is simple, so it is obvious how to make the code reentrant. You can make swap() reentrant with one of the following techniques:

- Declare Temp local to swap().
- Disable interrupts before the operation and enable them afterwards.
- Use a semaphore (Section 2.18, “Mutual Exclusion”).
- Other situations are not as easy to solve. An error caused by a non-reentrant function might not show up in your application during the testing phase; it will most likely occur after the product has been delivered! If you are new to multitasking, you need to be careful when using non-reentrant functions.

If the interrupt occurs either before or after swap(), the x and y values for both tasks are correct.

## 2.12 Round-Robin Scheduling

When two or more tasks have the same priority, the kernel allows one task to run for a predetermined amount of time, called a _quantum_, and then selects another task. This process is called _round-robin scheduling or time slicing_. The kernel gives control to the next task in line if

- the current task has no work to do during its time slice or
- the current task completes before the end of its time slice or
- the time slice ends.

µC/OS-II does not currently support round-robin scheduling. Each task must have a unique priority in your application.

## 2.13 Task Priorities

A priority is assigned to each task. The more important the task, the higher the priority given to it. With most kernels, you are generally responsible for deciding what priority each task gets.

## 2.14 Static Priorities

Task priorities are _static_ when the priority of each task does not change during the application’s execution. Each task is thus given a fixed priority at compile time. All the tasks and their timing constraints are known at compile time in a system where priorities are static.

## 2.15 Dynamic Priorities

Task priorities are _dynamic_ if the priority of tasks can be changed during the application’s execution; each task can change its priority at run time. This is a desirable feature to have in a real-time kernel to avoid priority inversions. µC/OS-II provides this feature.

## 2.16 Priority Inversions

_Priority inversion_ is a problem in real-time systems and occurs mostly when you use a real-time kernel. Figure 2.7 illustrates a priority inversion scenario. Task 1 has a higher priority than Task 2, which in turn has a higher priority than Task 3.
