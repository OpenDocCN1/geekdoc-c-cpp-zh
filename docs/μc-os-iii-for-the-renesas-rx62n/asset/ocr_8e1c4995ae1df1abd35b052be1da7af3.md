# CPU.H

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

+   (1) Especially important for µC/OS-III is the definition of the CPU_STK data type, which sets the width of a stack entry. Specifically, is the width of data pushed to and popped from the stack 8 bits, 16 bits, 32 bits or 64 bits?

+   (2) CPU_SR defines the data type for the processor's status register (SR) that generally holds the interrupt disable status.

+   (3) The CPU_TS is a time stamp used to determine when an operation occurred, or to measure the execution time of code.