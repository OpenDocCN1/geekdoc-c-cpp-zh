# Table 13.1 Port summary.

| Name | Type | File | C or Assembly? | Complexity |
| :--- | :--- | :--- | :--- | :--- |
| BOOLLEAN | Data Type | OS_CPU.H | C | 1 |
| INT8U | Data Type | OS_CPU.H | C | 1 |
| INT8S | Data Type | OS_CPU.H | C | 1 |
| INT16U | Data Type | OS_CPU.H | C | 1 |
| INT16S | Data Type | OS_CPU.H | C | 1 |
| INT32U | Data Type | OS_CPU.H | C | 1 |
| INT32S | Data Type | OS_CPU.H | C | 1 |
| FP32 | Data Type | OS_CPU.H | C | 1 |
| FP64 | Data Type | OS_CPU.H | C | 1 |
| OS_STK | Data Type | OS_CPU.H | C | 2 |
| OS_CPU_SR | Data Type | OS_CPU.H | C | 2 |
| OS_CRITICAL_METHOD | #define | OS_CPU.H | C | 3 |
| OS_STK_GROWTH | #define | OS_CPU.H | C | 1 |
| OS_ENTER_CRITICAL() | Macro | OS_CPU.H | C | 3 |
| *OS_EXIT_CRITICAL() | Macro | OS_CPU.H | C | 3 |
| OSStartHighRdy() | Function | OS_CPU_A.ASM | Assembly | 2 |
| OSCtxSw() | Function | OS_CPU_A.ASM | Assembly | 3 |
| OSIntCtxSw() | Function | OS_CPU_A.ASM | Assembly | 3 |
| OSTickISR() | Function | OS_CPU_A.ASM | Assembly | 3 |
| OSTaskStkInit() | Function | OS_CPU_C.C | C | 3 |
| OSInitHookBegin() | Function | OS_CPU_C.C | C | 1 |
| OSInitHookEnd() | Function | OS_CPU_C.C | C | 1 |
| OSTaskCreateHook() | Function | OS_CPU_C.C | C | 1 |
| OSTaskDelHook() | Function | OS_CPU_C.C | C | 1 |
| OSTaskSwHook() | Function | OS_CPU_C.C | C | 1 |
| OSTaskStatHook() | Function | OS_CPU_C.C | C | 1 |
| OSTCBInitHook() | Function | OS_CPU_C.C | C | 1 |
| OSTimeTickHook() | Function | OS_CPU_C.C | C | 1 |
| OSTaskIdleHook() | Function | OS_CPU_C.C | C | 1 |

# 13.00 Development Tools

As previously stated, because µC/OS-II is written mostly in ANSI C, you need an ANSI C compiler for the processor you intend to use. Also, because µC/OS-II is a preemptive kernel, you should only use a C compiler that generates reentrant code.