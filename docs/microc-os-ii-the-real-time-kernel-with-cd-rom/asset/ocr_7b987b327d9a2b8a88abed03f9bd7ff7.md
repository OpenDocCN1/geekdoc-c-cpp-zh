# Listing 13.1  OS_CPU.H (Continued)

```
typedef float        FP32;      /* Single precision floating point */          (2)
typedef double       FP64;      /* Double precision floating point */         ..

typedef unsigned int OS_STK;    /* Each stack entry is 16-bit wide   */      (3)
typedef unsigned short OS_CPU_SR; /* Define size of CPU status register */   (4)

/*
*********************************************************************************************************
*                                               Processor Specifics
*********************************************************************************************************
*/

#define  OS_CRITICAL_METHOD   ??                         (5)

#if      OS_CRITICAL_METHOD == 1
#define  OS_ENTER_CRITICAL()  ????                       (6)
#define  OS_EXIT_CRITICAL()   ????
#endif

#if      OS_CRITICAL_METHOD == 2
#define  OS_ENTER_CRITICAL()  ????                       (7)
#define  OS_EXIT_CRITICAL()   ????
#endif

#if      OS_CRITICAL_METHOD == 3
#define  OS_ENTER_CRITICAL()  ????                       (8)
#define  OS_EXIT_CRITICAL()   ????
#endif

#define  OS_STK_GROWTH        1      /* Stack growth (0=Up, 1=Down) */      (9)
#define  OS_TASK_SW()         ????                       (10)
```

# 13.03.01  Compiler-Specific Data Types

Because different microprocessors have different word lengths, the port of µC/OS-II includes a series of type definitions that ensures portability. Specifically, µC/OS-II code never makes use of C's short, int, and long data types because they are inherently nonportable.

To complete the data-type section, you need to consult your compiler documentation and find the standard C data types that correspond to the types expected by µC/OS-II.

L13.1(1) I defined integer data types that are both portable and intuitive. The INT16U data type, for example, always represents a 16-bit unsigned integer. µC/OS-II and your application code can now assume that the range of values for variables declared with this type is from 0 to