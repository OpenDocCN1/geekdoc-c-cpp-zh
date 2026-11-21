
from the stack. Using this scheme, if you call a µC/OS-II service with interrupts either enabled or disabled, the status is preserved across the call. In other words, interrupts are enabled after the call if they were enabled before the call, and interrupts are disabled after the call if they were disabled before the call. Be careful when you call a µC/OS-II service with interrupts disabled because you are extending the interrupt latency of your application. The pseudocode for these macros is shown in Listing 13.4.

## Listing 13.4 Critical method #2.

```
#define OS_ENTER_CRITICAL() \
asm(" PUSH PSW"); \
asm(" DI");
#define OS_EXIT_CRITICAL() \
asm(" POP PSW");
```

Here, I’m assuming that your compiler allows you to execute in-line assembly language statements directly from your C code, as shown in Listing 13.4 (thus the asm() pseudo-function). You need to consult your compiler documentation for this.

The PUSH PSW instruction pushes the ‘Processor Status Word’, PSW (also known as the condition code register, or processor flags) onto the stack. The DI instruction stands for ‘Disable Interrupts’. Finally, the POP PSW instruction is assumed to restore the original state of the interrupt flag from the stack. The instructions I used are only for illustration purposes and may not be actual processor instructions.

Some compilers do not optimize inline code real well and thus, this method may not work because the compiler may not be ‘smart’ enough to know that the stack pointer was changed (by the PUSH instruction). Specifically, the processor you are using may provide a ‘stack pointer relative’ addressing mode which the compiler can use to access local variables or function arguments using an offset from the stack pointer. Of course, if the stack pointer is changed by the OS_ENTER_CRITICAL() macro then all these stack offsets may be wrong and would most likely lead to incorrect behavior.

## OS_CRITICAL_METHOD == 3

Some compilers provide you with extensions that allow you to obtain the current value of the PSW and save it into a local variable declared within a C function. The variable can then be used to restore the PSW, as shown in Listing 13.5.

## Listing 13.5 Saving and restoring the PSW.

```
void Some_uCOS_II_Service (arguments)
{
OS_CPU_SR cpu_sr
.
cpu_sr = get_processor_psw();
disable_interrupts();
/* Critical section of code */
.
set_processor_psw(cpu_sr);
.
}
```

- L13.5(1) OS_CPU_SR is a µC/OS-II data type that is declared in the processor-specific file OS_CPU.H. When you select this critical section method, OS_ENTER_CRITICAL() and OS_EXIT_CRITICAL() always assume the presence of the cpu_sr variable. In other words, if you use this method to protect your own critical sections, you need to declare a cpu_sr variable in your function. However, you do not need to declare this variable in any of the µC/OS-II functions because that's already done.

- L13.5(2) To enter a critical section, a function provided by the compiler vendor is called to obtain the current state of the PSW (condition code register, processor flags, or whatever else this register is called for your processor). I called this function get_processor_psw() for sake of discussion, but it likely has a different name.

- L13.5(3) Another compiler-provided function (disable_interrupt()) is called, of course, to disable interrupts.

- L13.5(4) At this point, the critical code can execute.

- L13.5(5) After the critical section has completed, interrupts can be reenabled by calling another compiler-specific extension that, for sake of discussion, I call set_processor_psw(). The function receives as an argument the previous state of the PSW. It's assumed that this function restores the processor PSW to this value.

Because I don't know what the compiler functions are (there is no standard naming convention), the µC/OS-II macros are used to encapsulate the functionality as shown

## Listing 13.6 Critical method #3.

```
#define OS_ENTER_CRITICAL() \
cpu_sr = get_processor_psw(); \
disable_interrupts();
#define OS_EXIT_CRITICAL() \
set_processor_psw(cpu_sr);
```

## 13.03.03 OS_STK_GROWTH

The stack on most microprocessors and microcontrollers grows from high to low memory. However, some processors work the other way around.

- L13.1(9) µC/OS-II has been designed to be able to handle either flavor by specifying which way the stack grows through the configuration constant OS_STK_GROWTH, as shown.

- Set OS_STK_GROWTH to 0 for low-to-high memory stack growth.

- Set OS_STK_GROWTH to 1 for high-to-low memory stack growth.

The reason this #define constant is provided is twofold. First, OSInit() needs to know where the top-of-stack is when it’s creating OS_TaskIdle() and OS_TaskStat(). Second, if you call OSTaskStkChk(), µC/OS-II needs to know where the bottom-of-stack is (high-memory or low-memory) in order to determine stack usage.

## 13.03.04 OS_TASK_SW()

- L13.1(10) OS_TASK_SW() is a macro that is invoked when µC/OS-II switches from a low priority task to the highest priority task. OS_TASK_SW() is always called from task-level code. Another mechanism, OSIntExit(), is used to perform a context switch when an ISR makes a higher priority task ready for execution. A context switch simply consists of saving the processor registers on the stack of the task being suspended and restoring the registers of the higher priority task from its stack.

In µC/OS-II, the stack frame for a ready task always looks as if an interrupt has just occurred and all processor registers are saved onto it. In other words, all that µC/OS-II has to do to run a ready task is to restore all processor registers from the task’s stack and execute a return from interrupt. You thus need to implement OS_TASK_SW() to simulate an interrupt. Most processors provide either software interrupt or trap instructions to accomplish this task. The ISR or trap handler (also called the exception handler) must vector to the assembly language function OSCtxSw() (see Section 13.04.02, “OSTaskCreateHook();”).

For example, a port for an Intel or AMD 80x86 processor uses an INT instruction, as shown in Listing 13.7. The interrupt handler needs to vector to OSCtxSw(). You must determine how to do this with ‘your compiler/processor.

## Listing 13.7 Critical method #3.

```
#define OS_TASK_SW() asm INT 080H
```

A port for the Motorola 68HC11 processor most likely uses the SWI instruction. Again, the SWI handler is OSCtxSw(). Finally, a port for a Motorola 680x0/CPU32 processor probably uses one of the 16 TRAP instructions. Of course, the selected trap handler is none other than OSCtxSw().

Some processors, such as the Zilog Z80, do not provide a software interrupt mechanism. In this case, you need to simulate the stack frame as closely to an interrupt stack frame as you can. OS_TASK_SW() calls OSCtxSw() instead of vectoring to it. The Z80 is a processor that has been ported to µC/OS and is thus portable to µC/OS-II.

## 13.04 OS_CPU_C.C

A µC/OS-II port requires that you write 10 fairly simple C functions:

- OSTaskStkInit()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskSwHook()
- OSTaskIdleHook()
- OSTaskStatHook()
- OSTimeTickHook()
- OSInitHookBegin()
- OSInitHookEnd()
- OSTCBInitHook()

The only required function is OSTaskStkInit(). The other nine functions must be declared but do not need to contain any code. Function prototypes, as well as a reference manual, is provided at the end of this chapter.

## 13.04.01 OSTaskStkInit()

This function is called by OSTaskCreate() and OSTaskCreateExt() to initialize the stack frame of a task so that the stack looks as if an interrupt has just occurred and all the processor registers have been pushed onto that stack. The pseudocode for OSTaskStkInit() is shown in Listing 13.8.

## Listing 13.8 Pseudocode for OSTaskStkInit().

```
OS_STK *OSTaskStkInit (void (*task)(void *pd),
    void *pdata,
    OS_STK *ptos,
    INT16U opt);
{
   Simulate call to function with an argument (i.e. pdata);   (1)
   Simulate ISR vector;                                       (2)
   Setup stack frame to contain desired initial values of all registers; (3)
   Return new top-of-stack pointer to caller;                 (4)
}
```

Figure 13.2 shows what OSTaskStkInit() needs to put on the stack of the task being created. Note that I assume a stack grows from high to low memory. The discussion that follows applies just as well for a stack growing in the opposite direction.

Listing 13.9 shows the function prototypes for OSTaskCreate(), OSTaskCreateExt(), and OSTaskStkInit(). The arguments in bold font are passed from the create calls to OSTaskStkInit(). When OSTaskCreate() calls OSTaskStkInit(), OSTaskCreate() sets the opt argument to 0x0000 because OSTaskCreate() doesn't support additional options.

## Listing 13.9 Function prototypes.

```
INT8U OSTaskCreate (void (*task)(void *pd),
                    void *pdata,
                    OS_STK *ptos,
                    INT8U prio)

INT8U OSTaskCreateExt (void (*task)(void *pd),
                       void *pdata,
                       OS_STK *ptos,
                       INT8U prio,
                       INT16U id,
                       OS_STK *pbos,
                       INT32U stk_size,
                       void *pext,
                       INT16U opt)
```
