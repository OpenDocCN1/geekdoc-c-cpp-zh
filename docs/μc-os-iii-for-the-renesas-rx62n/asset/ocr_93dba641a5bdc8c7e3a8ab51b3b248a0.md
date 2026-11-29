# A-1 OS_CPU.H

OS_CPU.H contains processor- and implementation-specific #defines constants, macros, and typedefs. OS_CPU.H is shown in Listing A-1.

```
#ifndef OS_CPU_H                                    (1)
#define OS_CPU_H
#ifdef OS_CPU_GLOBALS                               (2)
#define OS_CPU_EXT
#else
#define OS_CPU_EXT  extern
#endif

/*
*********************************************************************************************************
*                                               MACROS
*********************************************************************************************************
*/

#if    OS_CFG_TS_EN == 1u
#define OS_TS_GET()              (CPU_TS)CPU_TS_Get32()    (3)
#else
#define OS_TS_GET()              (CPU_TS)0u
#endif

/*
*********************************************************************************************************
*                                               PROTOTYPES
*********************************************************************************************************
*/

void   OSCtxSw                 (void);                (4)
void   OSIntCtxSw              (void);
void   OSStartHighRdy          (void);

void   OS_CPU_TickInit(void);                         (5)

#endif
```