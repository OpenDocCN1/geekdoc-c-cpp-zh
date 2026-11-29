

## CPU.H

Many CPUs have different word lengths and CPU.H declares a series of type definitions that ensure portability. Specifically, at Micrium, C data types int, short, long, char, etc., are not used. Instead, clearer data types are defined. Consult compiler documentation to determine whether the standard declarations described below must be changed for the CPU/compiler used. When using a 32-bit CPU, the declarations below should work without change.

```
typedef void CPU_VOID,
typedef unsigned char CPU_CHAR,
typedef unsigned char CPU_BOOLEAN,
typedef unsigned char CPU_INT08U,
typedef signed char CPU_INT08S,
typedef unsigned short CPU_INT16U,
typedef signed short CPU_INT16S,
typedef unsigned int CPU_INT32U,
typedef signed int CPU_INT32S,
typedef unsigned long CPU_INT64U;
typedef signed long CPU_INT64S;
typedef float CPU_FP32;
typedef double CPU_FP64;
typedef volatile unsigned int CPU_REG;
typedef volatile CPU_INT08U CPU_REG08;
typedef volatile CPU_INT16U CPU_REG16;
typedef volatile CPU_INT32U CPU_REG32;
typedef volatile CPU_INT64U CPU_REG64;
typedef void (*CPU_FNCT_VOID)(void);
typedef void (*CPU_FNCT_PTR)(void *);
typedef CPU_INT32U CPU_ADDR;
typedef CPU_INT32U CPU_DATA;
typedef CPU_ADDR CPU_SIZE_T;
typedef CPU_ADDR CPU_STK;
typedef CPU_STK *CPU_STK_PTR; (1)
typedef CPU_ADDR CPU_STK_SIZE;
typedef CPU_INT16U CPU_ERR; (2)
typedef CPU_INT32U CPU_TS; (3)
```

- (1) Especially important for µC/OS-III is the definition of the CPU_STK data type, which sets the width of a stack entry. Specifically, is the width of data pushed to and popped from the stack 8 bits, 16 bits, 32 bits or 64 bits?

- (2) CPU_SR defines the data type for the processor's status register (SR) that generally holds the interrupt disable status.

- (3) The CPU_TS is a time stamp used to determine when an operation occurred, or to measure the execution time of code.

CPU.H also declares macros to disable and enable interrupts: CPU_CRITICAL_ENTER() and CPU_CRITICAL_EXIT(), respectively. Finally, CPU.H declares function prototypes for a number of functions found in either CPU_C.C or CPU_CORE.C.

## CPU_C.C

This is an optional file containing CPU-specific functions to set the interrupt controller, timer prescalers, and more. Most implementations will not contain this file.

## CPU_CFG.H

This is a configuration file to be copied into the product directory and changed based on the options to exercise in µC/CPU. The file contains #define constants that may need to be changed based on the desired use of µC/CPU. For example, to assign a “name” to the CPU, the name can be queried and displayed. Also, to name the CPU, one must specify the length of the ASCII string.

## CPU_CORE.C

This file is generic and does not need to be changed. However it must be included in all builds. CPU_CORE.C defines such functions as CPU_Init(), CPU_CntLeadZeros(), and code to measure maximum CPU interrupt disable time.

CPU_Init() must be called before calling OSInit().

CPU_CntLeadZeros() is used by the µC/OS-III scheduler to find the highest priority ready task (see Chapter 7, “Scheduling” on page 141). CPU_CORE.C implements a count leading zeros in C. However, if the processor used provides a built-in instruction to count leading zeros, define CPU_CFG_LEAD_ZEROS_ASM_PRESENT, and replace this function by an assembly language equivalent (in CPU_A.ASM). It is important to properly declare CPU_CFG_DATA_SIZE in CPU.H for this function to work.

CPU_CORE.C also includes code that allows you to read timestamps. µC/CPU timestamps (CPU_TS) are 32-bit values. However, µC/CPU can return a 64-bit timestamp since µC/CPU keeps track of overflows of the low part of the 64-bit timestamp. Also use timestamps to determine when events occur, or to measure the execution time of code. Timestamp support requires a 16- or 32-bit free-running counter/timer that can be read. The code to read this timer will be placed in the BSP (Board Support Package) of the evaluation board or target board used.

## CPU_CORE.H

This header file is required by `CPU_CORE.C` to define function prototypes.

## CPU_A.ASM

This file contains assembly language code to implement such functions as disabling and enabling interrupts, a more efficient count leading zeros function, and more. At a minimum, this file should implement `CPU_SR_Save()` and `CPU_SR_Restore()`.

`CPU_SR_Save()` reads the current value of the CPU status register where the current interrupt disable flag resides and returns this value to the caller. However, before returning, `CPU_SR_Save()` must disable all interrupts. `CPU_SR_Save()` is actually called by the macro `CPU_CRITICAL_ENTER()`.

`CPU_SR_Restore()` restores the CPU's status register to a previously saved value. `CPU_SR_Restore()` is called from the macro `CPU_CRITICAL_EXIT()`.

## 18-2 µC/OS-III PORT

Table 18-2 shows the name of µC/OS-III files and where they are typically found.

| File | Directory |
|---|---|
| OS_CPU.H | \\Micrium\\Software\\uCOS-III\\Ports\\<processor>\\<compiler>\\ |
| OS_CPU_A.ASM | \\Micrium\\Software\\uCOS-III\\Ports\\<processor>\\<compiler>\\ |
| OS_CPU_C.C | \\Micrium\\Software\\uCOS-III\\Ports\\<processor>\\<compiler>\\ |

Table 18-2 µC/OS-III files and directories

Here, `<processor>` is the name of the processor that the `OS_CPU.*` files apply to, and `<compiler>` is the name of the compiler that these files assume because of the different assembly language directives that different tool chains use.

## OS_CPU.H

This file must define the macro `OS_TASK_SW()`, which is called by `OSSched()` to perform a task-level context switch. The macro can translate directly to a call to `OSCtxSw()`, trigger a software interrupt, or a `TRAP`. The choice depends on the CPU architecture.

OS_CPU.H must also define the macro OS_TS_GET() which obtains the current time stamp. It is expected that the time stamp is type CPU_TS, which is typically declared as at least a 32-bit value.

OS_CPU.H also defines function prototypes for OSCtxSw(), OSIntCtxSw(), OSStartHighRdy() and possibly other functions required by the port.

## OS_CPU_A.ASM

This file contains the implementation of the following assembly language functions:

- OSStartHighRdy()
- OSCtxSw()
- OSIntCtxSw()

and optionally,

- OSTickISR()

OSTickISR() may optionally be placed in OS_CPU_A.ASM if it does not change from one product to another. The functions in this file are implemented in assembly language since they manipulate CPU registers, which is typically impossible from C. The functions are described in Appendix A, “µC/OS-III API Reference” on page 383.

## OS_CPU_C.C

This file contains the implementation of the following C functions:

- OSIdleTaskHook()
- OSTaskHook()
- OSStatTaskHook()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskReturnHook()
- OSTaskStkInit()
- OSTaskSwHook()
- OSTimeTickHook()

The functions are described in Appendix A, “µC/OS-III API Reference” on page 383. OS_CPU_C.C can declare other functions as needed by the port, however the above functions are mandatory.

## 18-3 BOARD SUPPORT PACKAGE (BSP)

A board support package refers to code associated with the actual evaluation board or the target board used. For example, the BSP defines functions to turn LEDs on or off, reads push-button switches, initializes peripheral clocks, etc., providing nearly any functionality to multiple products/projects.

Names of typical BSP files include:

- BSP.C
- BSP.H
- BSP_INT.C
- BSP_INT.H

All files are generally placed in a directory as follows:

```
\Micrium\Software\EvalBoards\<manufacturer>\
<board_name>\<compiler>\BSP\
```

Here, <manufacturer> is the name of the evaluation board or target board manufacturer, <board_name> is the name of the evaluation or target board and <compiler> is the name of the compiler that these files assume, although most should be portable to different compilers since the BSP is typically written in C.

## BSP.C and BSP.H

These files normally contain functions and their definitions such as BSP_Init(), BSP_LED_On(), BSP_LED_Off(), BSP_LED_Toggle(), BSP_PB_Rd(), and others. It is up to the user to decide if the functions in this file start with the prefix BSP_. In other words, use LED_On() and PB_Rd() if this is clearer. However, it is a good practice to encapsulate this type of functionality in a BSP type file.

In BSP.C, add CPU_TS_TmrInit() to initialize the µC/CPU timestamp feature. This function must return the number 16 if using a 16-bit timer and 0 for a 32-bit timer.

CPU_TS_TmrGet() is responsible for reading the value of a 16- or 32-bit free-running timer. If the timer is 16 bits, this function will need to return the value of the timer, but shifted to the left 16 places so that it looks like a 32-bit timer. If the timer is 32 bits, simply return the

