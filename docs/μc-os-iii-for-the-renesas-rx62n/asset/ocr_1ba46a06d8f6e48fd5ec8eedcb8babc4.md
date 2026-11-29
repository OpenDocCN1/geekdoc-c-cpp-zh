# 18-1 µC/CPU

CPU-specific code is related to the CPU and the compiler in use, and less so with µC/OS-III. For example, disabling and enabling interrupts and the word width of the stack, whether the stack grows from high-to-low memory or from low-to-high memory and more are all CPU specific and not OS specific. Micrium encapsulates CPU functions and data types into a module called µC/CPU.

Table 18-1 shows the name of µC/CPU files and where they should be placed on the computer used to develop a µC/OS-III-based application.

| File | Directory |
| :--- | :--- |
| CPU_DEF.H | \\Micrium\\Software\\uC-CPU\\ |
| CPU.H | \\Micrium\\Software\\uC-CPU\\<processor>\\<compiler> |
| CPU_C.C | \\Micrium\\Software\\uC-CPU\\<processor>\\<compiler> |
| CPU_CFG.H | \\Micrium\\Software\\uC-CPU\\TEMPLATE |
| CPU_CORE.C | \\Micrium\\Software\\uC-CPU\\ |
| CPU_CORE.H | \\Micrium\\Software\\uC-CPU\\ |
| CPU_A.ASM | \\Micrium\\Software\\uC-CPU\\<processor>\\<compiler> |

Here, <processor> is the name of the processor that the CPU*.* files apply to, and <compiler> is the name of the compiler that these files assume because of different assembly language directives that different tool chains use.

The above source files for the CPU that came with this book are found when downloading the code from the Micrium website.

# CPU_DEF.H

This file should not require any changes. CPU_DEF.H declares #define constants that are used by Micrium software components.