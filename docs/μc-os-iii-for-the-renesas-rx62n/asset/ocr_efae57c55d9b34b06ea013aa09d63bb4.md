# ## 2-4 CPU REGISTERS

| b31 | b0 |
|---|---|
| R0 (SP) * | |
| R1 | |
| R2 | |
| R3 | |
| R4 | |
| R5 | |
| R6 | |
| R7 | |
| R8 | |
| R9 | |
| R10 | |
| R11 | |
| R12 | |
| R13 | |
| R14 | |
| R15 | |

| b31 | b0 |
|---|---|
| ISP (Interrupt stack pointer) | |
| USP (User stack pointer) | |
| INTB (Interrupt table register) | |
| PC (Program counter) | |
| PSW (Processor status word) | |
| BPC (Backup PC) | |
| BPSW (Backup PSW) | |
| FINTV (Fast interrupt vector register) | |
| FPSW (Floating-point status word) | |

| b63 | b16 b15 | b0 |
|---|---|---|
| ACC (Accumulator) | | 0 |

Note: * The stack pointer (SP) can be the interrupt stack pointer (ISP) or user stack pointer (USP) according to the value of the U bit in the PSW register.

Figure 2-3 RX600 Programmer's Model