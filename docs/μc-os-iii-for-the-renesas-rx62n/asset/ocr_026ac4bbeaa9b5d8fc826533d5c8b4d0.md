# \uC-CPU

This is the main µC/CPU directory.

**CPU_CORE.C** contains C code that is common to all CPU architectures. Specifically, this file contains functions to measure the interrupt disable time of the CPU_CRITICAL_ENTER() and CPU_CRITICAL_EXIT() macros, a function that emulates a count leading zeros instruction and a few other functions.

**CPU_CORE.H** contains function prototypes for the functions provided in CPU_CORE.C and allocation of the variables used by the module to measure interrupt disable time.

**CPU_DEF.H** contains miscellaneous #define constants used by the µC/CPU module.

# \Cfg\Template

This directory contains a configuration template file (CPU_CFG.H) that must be copied to the application directory to configure the µC/CPU module based on application requirements.

**CPU_CFG.H** determines whether to enable measurement of the interrupt disable time, whether the CPU implements a count leading zeros instruction in assembly language, or whether it will be emulated in C, and more.

# <architecture>

The name of the CPU architecture that µC/CPU was ported to. The "<" and ">" are not part of the actual name.

# <compiler>

The name of the compiler or compiler manufacturer used to build code for the µC/CPU port. The "<" and ">" are not part of the actual name.

The files in this directory contain the µC/CPU port, see Chapter 18, "Porting µC/OS-III" on page 343 for details on the contents of these files.

**CPU.H** contains type definitions to make µC/OS-III and other modules independent of the CPU and compiler word sizes. Specifically, one will find the declaration of the CPU_INT16U, CPU_INT32U, CPU_FP32 and many other data types. This file also specifies whether the CPU is a big or little endian machine, defines the CPU_STK data type used by µC/OS-III, defines the macros OS_CRITICAL_ENTER() and OS_CRITICAL_EXIT(), and contains function prototypes for functions specific to the CPU architecture, and more.