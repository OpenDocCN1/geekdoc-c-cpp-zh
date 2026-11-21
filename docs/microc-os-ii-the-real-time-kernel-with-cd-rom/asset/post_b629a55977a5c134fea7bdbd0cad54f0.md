
## OS_CRITICAL_METHOD == 3

Some compilers provide you with extensions that allow you to obtain the current value of the processor status word (PSW) and save it into a local variable declared within a C function. The variable can then be used to restore the PSW, as shown in Listing 3.1.

### Listing 3.1 Saving and restoring the PSW.

```
void Some_uCOS_II_Service (arguments)
{
    OS_CPU_SR  cpu_sr;                                       (1)

    .
    cpu_sr = get_processor_psw();                            (2)
    disable_interrupts();                                    (3)
    .
    /* Critical section of code */                           (4)
    .
    set_processor_psw(cpu_sr);                               (5)
    .
}
```

- L3.1(1) OS_CPU_SR is a µC/OS-II data type that is declared in the processor-specific file OS_CPU.H. When you select this critical section method, OS_ENTER_CRITICAL() and OS_EXIT_CRITICAL(), always assume the presence of the cpu_sr variable. In other words, if you use this method to protect your own critical sections, you need to declare a cpu_sr variable in your function.

- L3.1(2) To enter a critical section, a function provided by the compiler vendor is called to obtain the current state of the PSW (condition code register, processor flags, or whatever else this register is called for your processor). I called this function get_processor_psw() for sake of discussion, but it likely has a different name for your compiler.

- L3.1(3) Another compiler-provided function (disable_interrupt()) is of course called to disable interrupts.

- L3.1(4) At this point, the critical code can execute.

- L3.1(5) After the critical section has completed, interrupts can be reenabled by calling another compiler-specific extension that, for sake of discussion, I call set_processor_psw(). The function receives as an argument the previous state of the PSW. It's assumed that this function restores the processor PSW to this value.

Because I don't know what the compiler functions are (there is no standard naming convention), the µC/OS-II macros are used to encapsulate the functionality as shown:

```
#define OS_ENTER_CRITICAL() \
    cpu_sr = get_processor_psw(); \
    disable_interrupts();

#define OS_EXIT_CRITICAL() \
    set_processor_psw(cpu_sr);
```

## 3.01 Tasks

A task is typically an infinite loop function, as shown in Listing 3.2.

### Listing 3.2 A task is an infinite loop.

```
void YourTask (void *pdata)                                (1)
{
    for (;;) {                                             (2)
        /* USER CODE */
        Call one of uC/OS-II's services:
        OSFlagPend();
        OSMboxPend();
        OSMutexPend();
        OSQPend();
        OSSemPend();
        OSTaskDel(OS_PRIO_SELF);
        OSTaskSuspend(OS_PRIO_SELF);
        OSTimeDly();
        OSTimeDlyHMSM();
        /* USER CODE */
    }
}
```

- L3.2(1) The return type must always be declared void. An argument is passed to your task code when the task first starts executing. Notice that the argument is a pointer to a void, which allows your application to pass just about any kind of data to your task. The pointer is a universal vehicle used to pass your task the address of a variable, a structure, or even the address of a function if necessary! It is possible (see Example #1 in Chapter 1) to create many identical tasks, all using the same function (or task body). For example, you could have four asynchronous serial ports that each are managed by their own task. However, the task code is actually identical. Instead of copying the code four times, you can create a task that receives a pointer to a data structure that defines the serial port's parameters (for example, baud rate, I/O port addresses, and interrupt vector number.) as an argument.

- L3.2(2) You could also use a while (1) statement, if you prefer. A task looks just like any other C function that contains a return type and an argument, but it never returns.

Alternatively, the task can delete itself upon completion, as shown in Listing 3.3. Note that the task code is not actually deleted; µC/OS-II simply doesn't know about the task anymore, so the task code does not run. Also, if the task calls OSTaskDel(), the task never returns.

### Listing 3.3 A task that deletes itself when done.

```
void YourTask (void *pdata)
{
    /* USER CODE */
    OSTaskDel(OS_PRIO_SELF);
}
```

µC/OS-II can manage up to 64 tasks; however, the current version of µC/OS-II uses two tasks for system use. I recommend that you don't use priorities 0, 1, 2, 3, OS_LOWEST_PRIO-3, OS_LOWEST_PRIO-2, OS_LOWEST_PRIO-1, and OS_LOWEST_PRIO because I might use them in future versions of µC/OS-II. However, if you need to keep your application as tight as possible, then go ahead and use whatever priorities you need, as long as you don't use OS_LOWEST_PRIO. OS_LOWEST_PRIO is a #define constant, defined in the file OS_CFG.H. Therefore, you can have up to 63 of your own application tasks unless you decide to not use the top and bottom four priorities as I recommend. In this case, you “can” have up to 56 of your own tasks.

- Each task must be assigned a unique priority level from 0 to OS_LOWEST_PRIO-2, inclusively. The lower the priority number, the higher the priority of the task. µC/OS-II always executes the highest priority task ready to run. In the current version of µC/OS-II, the task priority number also serves as the task identifier. The priority number (i.e., task identifier) is used by some kernel services, such as OSTaskChangePrio() and OSTaskDel().

In order for µC/OS-II to manage your task, you must create a task by passing its address along with other arguments to one of two functions: OSTaskCreate() or OSTaskCreateExt(). OSTaskCreateExt() is an extended version of OSTaskCreate() and provides additional features. These two functions are explained in Chapter 4, “Task Management.”

## 3.02 Task States

Figure 3.2 shows the state transition diagram for tasks under µC/OS-II. At any given time, a task can be in any one of five states.

The TASK DORMANT state corresponds to a task that resides in program space (ROM or RAM) but has not been made available to µC/OS-II. A task is made available to µC/OS-II by calling either OSTaskCreate() or OSTaskCreateExt(). These calls are simply used to tell µC/OS-II the starting address of your task, what priority you want to give to the task being created, how much stack space your task uses, and so on. When a task is created, it is made ready to run and placed in the TASK READY state. Tasks can be created before multitasking starts or dynamically by a running task. If multitasking has started and a task created by another task has a higher priority than its creator, the created task is given control of the CPU immediately. A task can return itself or another task to the dormant state by calling OSTaskDel().

Multitasking is started by calling OSStart(). OSStart() must only be called once during startup and starts the highest priority task that has been created during your initialization code. The highest priority task is thus placed in the TASK RUNNING state. Only one task can be running at any given time. A ready task does not run until all higher priority tasks are either placed in the TASK WAITING state or are deleted.

### Figure 3.2 Task states.

![](img/48effe1f78ef38c2e815fdb3029fd137_109_0.png)

The running task can delay itself for a certain amount of time by calling either OSTimeDly() or OSTimeDlyHMSM(). This task would be placed in the TASK WAITING state until the time specified in the call expires. Both of these functions force an immediate context switch to the next highest priority task that is ready to run. The delayed task is made ready to run by OSTimeTick() when the desired time delay expires (see Section 3.11 “Clock Tick” on page 108). OSTimeTick() is an internal function to uC/OS-II and thus, you don’t have to actually call this function from your code.

The running task may also need to wait until an event occurs by calling either OSFlagPend(), OSSemPend(), OSMutexPend(), OSMboxPend(), or OSQPend(). If the event did not already occur, the task that calls one of these functions is placed in the TASK WAITING state until the occurrence of the event. When a task pends on an event, the next highest priority task is immediately given control of the CPU. The task is made ready when the event occurs or when a timeout expires. The occurrence of an event can be signaled by either another task or an ISR.

A running task can always be interrupted, unless the task or uC/OS-II disables interrupts as we have seen. The task thus enters the ISR RUNNING state. When an interrupt occurs, execution of the task is suspended, and the ISR takes control of the CPU. The ISR can make one or more tasks ready to run by signaling one or more events. In this case, before returning from the ISR, uC/OS-II determines if the interrupted task is still the highest priority task ready to run. If the ISR makes a higher priority task ready to run, the new highest priority task is resumed; otherwise, the interrupted task is resumed.

When all tasks are waiting either for events or for time to expire, uC/OS-II executes an internal task called the idle task, OS_TaskIdle().
