
## Appendix A

### µC/CPU Port to the RX62N

µC/CPU consists of files that encapsulate common CPU-specific functionality and CPU compiler specific data types. This appendix describes the adaptation of µC/CPU to the Renesas RX62N as it relates to µC/OS-III. This port was done by Micrium/Renesas and these files will most likely not need to be changed. This port is specific to the Renesas RX62N MCUs. For the Renesas RX610 family, the µC/CPU RX610 port must be used.

In µC/CPU, each variable, function, #define constant, or macro is prefixed with CPU_. This makes it easier to identify them as belonging to the µC/CPU module when invoked by other modules, or application code.

The µC/CPU files are found in the following three directories:

```
\Micrium\Software\uC-CPU\CPU_CORE.C
\Micrium\Software\uC-CPU\CPU_CORE.H
\Micrium\Software\uC-CPU\CPU_DEF.H
\Micrium\Software\uC-CPU\Cfg\Template\CPU_CFG.H
\Micrium\Software\uC-CPU\RX62N\bsp\CPU.H
\Micrium\Software\uC-CPU\RX62N\GNU\RX\CPU.H
```

#### B-1 CPU_CORE.C

CPU_CORE.C contains C code that is common to all CPU architectures and this file must not be changed. Specifically, CPU_CORE.C contains functions to allow µC/OS-III and the application to obtain time stamps, measure the interrupt disable time of the CPU_CRITICAL_ENTER() and CPU_CRITICAL_EXIT() macros, a function that emulates a count leading zeros instruction (since the RX does not have that instruction built-in) and a few other functions.

The application code must call CPU_Init() before it can call any other µC/CPU function. This call should be placed in main(), before calling µC/OS-III's OSInit().

#### B-2 CPU_CORE.H

CPU_CORE.H contains function prototypes for the functions provided in CPU_CORE.C and allocation of the variables used by the module to measure interrupt disable time. This file must not be modified.

#### B-3 CPU_DEF.H

CPU_DEF.H contains miscellaneous #define constants used by the µC/CPU module. This file must not be modified.

#### B-4 CPU_CFG.H

CPU_CFG.H contains a template to configure µC/CPU for the actual project. CPU_CFG.H determines whether to enable measurement of the interrupt disable time, whether the CPU implements a count leading zeros instruction in assembly language, or whether it will be emulated in C, and more.

The file CPU_CFG.H should be copied to the application directory of the project and modified as necessary. In other words, the original CPU_CFG.H file that comes with the distribution should not be modified.

Listing B-1 shows the recommended values for the Renesas RX62N.

```c
#define CPU_CFG_NAME_EN          DEF_ENABLED            (1)
#define CPU_CFG_NMI_SIZE         32u                    (2)
#define CPU_CFG_TS_32_EN         DEF_ENABLED            (3)
#define CPU_CFG_TS_64_EN         DEF_ENABLED
#define CPU_CFG_TS_WORD_SIZE     CPU_WORD_SIZE_32       (4)
#if DEF_ENABLED
#define CPU_CFG_INT_DIS_MEAS_EN
#endif
#define CPU_CFG_INT_DIS_MEAS_OVRHD_NBR   1u             (6)
#if 0
#define CPU_CFG_LEAD_ZEROS_ASM_PRESENT
#endif
```

Listing B-1 CPU_CFG.H recommended values

B-1(1) An ASCII name can be assigned to the CPU by calling `CPU_NameSet()`. This could be useful for debugging purposes. It is recommended to use the following name: "Renesas RX62N". The following is an example of usage of the `CPU_NameSet()` function.

```
CPU_ERR err;

void main (void)
{
    ;
    CPU_Init();
    CPU_NameSet("Renesas RX62N", &err);
    ;
}
```

B-1(2) The name of the CPU should be limited to 31 characters plus a NUL, unless this value is changed.

B-1(3) These #defines enable the code that is used to measure time stamps. The application can obtain a 32-bit timestamp by calling `CPU_TS_Get32()` and a 64-bit timestamp by calling `CPU_TS_Get64()`. Either function must be called more often than the overflow rate of the timer used to make timestamp measurements. On the RX62N, a 16-bit timer running at 48 MHz / 32 (or 1.5 MHz) is used and thus, if either of these functions are used, they must be called at least within 43.69 milliseconds. To make sure this happens, a call to `CPU_TS_Update()` is added in `OSTimeTickHook()`, which is called every one millisecond. `CPU_TS_Update()` calls both `CPU_TS_Get32()` and `CPU_TS_Get64()` internally.

B-1(4) This #define determines the size of the CPU timestamp timer's word. If the size of the CPU timestamp timer is not a binary multiple of 8-bit octets (e.g., 20-bits or even 24-bits), then the next lower, binary-multiple octet word size should be configured (e.g., to 16-bits). However, the minimum supported word size for CPU timestamp timers is 8-bits.

B-1(5) This #define determines whether interrupt disable time will be measured. This is a useful feature during development, but should be turned off when deploying the system, because measuring interrupt disable time adds measurement artifacts.

B-1(6) This #define determines how many iterations will be performed when determining the overhead involved in measuring interrupt disable time. For the Renesas RX62N, the recommended value is 1.

B-1(7) The Renesas RX62N instruction set does not contain a Count Leading Zeros (CLZ) instruction and thus this feature is emulated in C by the function CPU_CntLeadZeros() (see CPU_CORE.C).

#### B-5 µC/CPU FUNCTIONS IN BSP.C

µC/CPU requires two Board Support Package (BSP) specific functions:

```
CPU_TS_TmrInit()
CPU_TS_TmrRd()
```

These functions are typically implemented in BSP.C of the evaluation or target board.

The Renesas RX62N processor contains only 16-bit and 8-bit timers. Since there is no support for 32-bit timer, µC/CPU functions are used to extend the precision in software. If the application code uses the µC/CPU functions CPU_TS_Get32() or CPU_TS_Get64(), these functions must be called more often than the overflow rate of the timer. In other words, if the timer is being incremented at 1.5 MHz, then CPU_TS_Get32() or CPU_TS_Get64() must be called within 43.69 milliseconds. As mentioned in section B-4 on page 860, CPU_TS_Update() is called by OSTimeTickHook() every one millisecond to avoid the application code to maintain this update.

##### B-5-1 µC/CPU FUNCTIONS IN BSP.C, CPU_TS_TmrInit()

For the RX62N, the CMT1 is used for time stamping purposes, where the RX62N's more powerful and flexible timers are saved for user applications. Listing B-2 shows how to initialize the CMT1.

```
#if (CPU_CFG_TS_TMR_EN == DEF_ENABLED)
void  CPU_TS_TmrInit (void)
{
    CPU_INT08U  nka;
    CPU_INT16U  n;
    CPU_INT32U  freq;


    MSTP(CMT1)       = 0;    /* enable the timer in the module stop register      */ /* (1) */
    CMT.CMSTR0.BIT.STR1 = 0;   /* stop timer                                        */ /* */
    cks              = 1;    /* set clock                                         */ /* */
    CMT1.CMCR.BIT.CKS  = cks;  /*   0  sets divider by 8                            */ /* */
    /*   1  sets divider by 8                            */ /* */
    /*   2  sets divider by 32                           */ /* */
    /*   3  sets divider by 128                          */ /* */
    /*   3  sets divider by 512                          */ /* */

    CMT1.CMCOR       = 0xFFFF; /* compare match not used                            */ /* */
    CMT1.CMCNT       = 0;      /* clear counter register                            */ /* */
    CMT1.CMCR.BIT.CMIE = 0;    /* disable compare match interrupt                   */ /* */
    CMT.CMSTR0.BIT.STR1 = 1;   /* start timer                                       */ /* */

    n   = 3 + ((cks & 3) << 1);   /* Set the count rate of the timestamp timer         */ /* */
    freq = BSP_CPU_ClkFreq() >> n;

    CPU_TS_TmrFreqSet(freq);
}
#endif
```

Listing B-2 BSP.C, CPU_TS_TmrInit()

B-2(1) CMT1 is initialized as a free-running counter that does not cause any interrupts. The peripheral clock on the YRDKRX62N evaluation board available with this book is set to 48 MHz, since this frequency is convenient for other peripherals. With a divider of 32, CMT1 will increment at a 1.5 MHz rate and thus, will overflow every 43.69 milliseconds. For accurate time stamp measurements, CMT1 needs to be read more often than this overflow rate.
