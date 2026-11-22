| Bits | 31 - 3 | 2 | 1 | 0 |
|---|---|---|---|---|
| Cortex-M4 | CONTROL | | SPSEL | TMPL |
| Cortex-M4 with FPU | CONTROL | FPCA | SPSEL | TMPL |

Figure 2.7. Bit functions and structures of the CONTROL Register.

+   • Indicate whether the current executed codes use the Floating Point Unit (FPU) or not if the Cortex®-M4 contained a FPU.

Figure 2.7 shows the bit functions and structures for Cortex®-M4 MCU with and without FPU. The function of each bit (bits 0~2) on this CONTROL register is:

+   • TMPL (Bit 0): Thread Mode Privilege Level. This bit is used to define the privileged level in the Thread mode. Under the Thread mode, it is the privileged level when this bit is 0 (default). It is unprivileged level when this bit is 1. The processor is always in the privileged level when it works in the Handler Mode

+   • SPSEL (Bit 1): Select the Stack Pointer. Under the Thread mode, it uses a Main Stack Pointer (MSP) when this bit is 0 (default). Otherwise, it uses a Process Stack Pointer (PSP) when this bit is 1. When it works in the Handler mode, this bit is always 0. This means that the Handler mode always uses a Main Stack Pointer (MSP).

+   • FPCA (Bit 2): Floating-Point Context Active bit. This bit is only available in the Cortex®-M4 with a FPU involved. The exception handler uses this bit to determine whether registers in the FPU need to be saved when an exception occurred. When this bit is 0 (default), it indicates that no any FPU has been used and therefore there is no need to save any register in FPU. However, if this bit is set to 1, an FPU has been used and related registers in the FPU need to be saved. The FPCA bit is automatically set when a floating point instruction is executed. This bit can be cleared by hardware on exception entry.

Bits 3~31 in this register are reserved for the future usage. More detailed discussion about the CONTROL register can be found in Sections 4.5.2 and 4.5.3 in Chapter 4.

# 2.2.1.3 The Architecture of the Floating-Point Registers

The Cortex®-M4 MCU provides an optional Floating-Point Unit (FPU). Additional registers are needed to support floating data operations if this FPU is used. These registers include Floating-Point Data Processing Registers (FPPDR) and Floating-Point Status and Control Register (FPSCR).

The FPPDR are composed of 32 single-precision registers, S0~S31, or 16 double-precision registers, D0~D15, respectively. Each of the 32-bit single-precision registers S0 to S31 can be accessed using floating-point instructions. These registers can also be accessed as a pair or double-precision registers D0 to D15 (64-bit). The configuration of these registers is shown in Figure 2.8.

One point to be noted is that the FPU in the Cortex®-M4 does not support double-precision floating-point calculations, but you can still use floating instructions to transfer double-precision data.

All floating-point data calculations are under the control of the Floating-Point Status and Control Register (FPSCR). This register provides the following control functions:

+   • Define the floating-point operation behaviors.

+   • Provide status information about the floating-point operation results.