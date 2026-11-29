
LA-9(1) OSTaskStkInit() is called by OSTaskCreate() and five arguments are passed:

The task's entry point (i.e., the address of the task).

A pointer to an argument that will be passed to the task when the task starts (i.e., p_arg).

The base address of the storage area in RAM of the stack. Typically, a stack is declared as an array of CPU_STKs as shown below.

```
CPU_STK MyTaskStk[stk_size];
```

In this case, the base address is simply &MyTaskStk[0].

The address indicating the stack limit. The RX600 does not provide hardware stack checking and thus this argument is ignored.

The size of the stack is also passed to OSTaskStkInit().

Finally, the “opt” argument of OSTaskCreate() is passed to OSTaskStkInit() in case any of those are needed by OSTaskStkInit() for special options. This is not used in the RX600 port.

LA-9(2) These two arguments are not used in the RX600 port. This notation is used to avoid compiler warnings. The compiler should not generate any code.

LA-9(3) A local pointer is initialized with the address of the top-of-stack to initialize. The pointer is initialized outside the stack area. This is valid since “p_stk” is pre-decremented prior to placing the first value on the stack. In the case of the RX600, the stack grows from high memory to low memory, and thus the initial top of stack is at the highest address of the stack storage area.

LA-9(4) The RX600's Program Status Word (PSW) register is initialized. The initial value allows all interrupts. In other words, when a task starts it allows the MCU to accept interrupts.

LA-9(5) This register corresponds to the program counter. This register is initialized to the address of the task entry point.

LA-9(6) The RX600's Floating-Point Status Word (FPSW) is initialized.

LA-9(7) The general purpose registers are placed on the stack. Each register is initialized to make it easy to identify them on a memory dump or to examine their contents using the HEW debugger immediately after creating the task.

LA-9(8) R1 contains the address of “p_arg”, since this is the register used during a procedure call to pass the first argument for the HEW toolchain.

LA-9(9) The 64-bit accumulator register (ACC) is initialized. Only the higher 48-bits of the accumulator register is initialized and preserved between context switch.

LA-9(10) OSTaskStkInit() returns the new top of stack pointer to OSTaskCreate(). This value is saved in the .Stkptr field of the task’s OS_TCB. The “p_stk” points to the last element pushed onto the stack (i.e., R1).

The stack frame of the task being created is shown in Figure A-1 and uses up to 20 32-bit values on the task’s stack, or 80 bytes. It is thus recommended that OS_CFG_STK_SIZE_MIN in OS_CFG.H be set to at least 32 (128 bytes).

| Register | Value |
| :--- | :--- |
| ACC_hi | (0x12345678) |
| ACC_med | (0xABC) |
| R1 (p_arg) | |
| R2 | (0x20022022) |
| R3 | (0x30033033) |
| R4 | (0x40404040) |
| R5 | (0x50505050) |
| R6 | (0x60606060) |
| R7 | (0x70707070) |
| R8 | (0x80808080) |
| R9 | (0x90909090) |
| R10 | (0x10101010) |
| R11 | (0x11111111) |
| R12 | (0x12121212) |
| R13 | (0x13131313) |
| R14 | (0x14141414) |
| R15 | (0x15151515) |
| FPSW | (0x00000100) |
| PC (p_task) | |
| PSW | (0x00010000) |

p_stk

Lower Memory Address

General Purpose Registers

&p_stk_base[stk_size - 1u]

Higher Memory Address

Figure A-1 Stack frame of task being created.

## A-2-8 OS_CPU_C.C - OSTaskSwHook()

OSTaskSwHook() is called when µC/OS-III performs a context switch. In fact, OSTaskSwHook() is called immediately after saving the context of the task being suspended. The OSTaskSwHook() is called with interrupts disabled.

Listing A-10 shows the code for OSTaskSwHook(). This function is fairly complex and contains a lot of conditional compilation.

```
void OSTaskSwHook (void)
{
#if OS_CFG_TASK_PROFILE_EN > 0u
    CPU_TS  ts;
#ifdef CPU_CFG_INT_DIS_MEAS_EN
    CPU_TS  int_dis_time;
#endif
#endif

#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskSwHookPtr != (OS_APP_HOOK_VOID)0) {      (1)
        (*OS_AppTaskSwHookPtr)();                            (2)
    }
#endif

#if OS_CFG_TASK_PROFILE_EN > 0u
    ts = OS_TS_GET();                                        (3)
    if (OSTCBCurPtr->OSTCBBindRdyPtr) {
        OSTCBCurPtr->CyclesDelta  = ts - OSTCBCurPtr->CyclesStart;
        OSTCBCurPtr->CyclesTotal += (OS_CYCLES)OSTCBCurPtr->CyclesDelta;
    }
    OSTCBHighRdyPtr->CyclesStart  = ts;                      (4)
#endif

#ifdef CPU_CFG_INT_DIS_MEAS_EN
    int_dis_time = CPU_IntDisMeasMaxCurReset();              (5)
    if (OSTCBCurPtr->IntDisTimeMax < int_dis_time) {
        OSTCBCurPtr->IntDisTimeMax = int_dis_time;
    }
#endif

#if OS_CFG_SCHED_LOCK_TIME_MEAS_EN > 0u
    if (OSTCBCurPtr->SchedLockTimeMax < OSSchedLockTimeMaxCur) {
        OSTCBCurPtr->SchedLockTimeMax = OSSchedLockTimeMaxCur;
    }
    OSSchedLockTimeMaxCur = (CPU_TS)0;
#endif
}
```

Listing A-10 OS_CPU_C.C - OSTaskSwHook()

LA-10(1) If the application developer wants a custom function to be called when a context switch occurs, then the developer needs to initialize the value of **OS_AppTaskSwHookPtr** to point to the desired function to call. µC/OS-III initializes **OS_AppTaskSwHookPtr** to NULL when **OSInit()** is called, and thus the application code must set this pointer only after calling **OSInit()**.

The application hook function **must not** make any blocking calls and should perform its function as quickly as possible.

**OSTaskSwHook()** is called from within a critical section.

Examples of application hooks are found in **OS_APP_HOOKS.C**.

LA-10(2) The application level task switch hook is not passed any arguments. However, the global µC/OS-III variables **OSTCBCurPtr** and **OSTCBHighRdyPtr** will point to the **OS_TCB** of the task being switched out and the **OS_TCB** of the task being switched in, respectively.

LA-10(3) This code measures the execution time (in **CPU_TS** units) of each task. This will be used by the statistic task to compute the relative CPU usage (in percentage) that each task uses.

This code checks if **OSTaskSwHook()** is not called from **OSStartHighRdy()** by verifying that **OSTCBCurPtr** is different than **OSTCBHighRdyPtr**.

If task profiling is enabled (i.e., **OS_CFG_TASK_PROFILE_EN** is set to 1), then the current time stamp is obtained. If a new task is being switched in, the period of execution of the task being switched out is computed. This value is accumulated in the **.CyclesTotal** field (a 64-bit value) of the **OS_TCB** for that task.

LA-10(4) OSTaskSwHook() then stores the time stamp read as the time of the beginning of the next execution cycle of the new task being switched in.

The execution time of each task also includes the execution time of any interrupt that occurred while the task was executing. It would be possible to exclude this but would require more overhead on the CPU.

LA-10(5) If CPU_CFG_INT_DIS_MEAS_EN is set to 1, µC/CPU measures the interrupt disable time on a per task basis. This code block simply detects the maximum amount of interrupt disable time (in CPU_TS units) for each task and stores this in the .IntDisTimeMax field of the OS_TCB for the task being switched out.

LA-10(6) If OS_CFG_SCHED_LOCK_TIME_MEAS_EN is set to 1, µC/OS-III keeps track of the maximum amount of time (in CPU_TS units) a task will have the scheduler locked for critical sections. This value is saved in the .SchedLockTimeMax field of the OS_TCB of the task being switched out.

## A-2-9 OS_CPU_C.C - OSTimeTickHook()

OSTimeTickHook() gives the port developer the opportunity to add code that will be called by OSTimeTick(). OSTimeTickHook() is called from the tick ISR and must not make any blocking calls (it would not be allowed to anyway) and must execute as quickly as possible.

Listing A-11 shows the RX600 code for OSTimeTickHook().

```
void OSTimeTickHook (void)
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTimeTickHookPtr != (OS_APP_HOOK_VOID)0) {       (1)
        (*OS_AppTimeTickHookPtr)();                            (2)
    }
#endif
#if (CPU_CFG_TS_EN == DEF_ENABLED)
    CPU_TS_update();                                           (3)
#endif
}
```

Listing A-11 OS_CPU_C.C - OSTimeTickHook()
