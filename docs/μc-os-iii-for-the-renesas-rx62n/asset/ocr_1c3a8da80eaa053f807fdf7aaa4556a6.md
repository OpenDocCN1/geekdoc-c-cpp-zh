# GENERAL REGISTERS R0 TO R15

This CPU has sixteen general-purpose registers (R0 to R15). R1 to R15 can be used as data register or address register. R0, a general-purpose register, also functions as the stack pointer (SP). The stack pointer is switched to operate as the interrupt stack pointer (ISP) or user stack pointer (USP) by the value of the stack pointer select bit (U) in the processor status word (PSW).

# CONTROL REGISTERS

This CPU has the following nine control registers.

+   - Interrupt stack pointer (ISP)
+   - User stack pointer (USP)
+   - Interrupt table register (INTB)
+   - Program counter (PC)
+   - Processor status word (PSW)
+   - Backup PC (BPC)
+   - Backup PSW (BPSW)
+   - Fast interrupt vector register (FINTV)
+   - Floating-point status word (FPSW)

# INTERRUPT STACK POINTER (ISP)/USER STACK POINTER (USP)

![](bbox=[0.106, 0.705, 0.86, 0.835])

The stack pointer (SP) can be either of two types, the interrupt stack pointer (ISP) or the user stack pointer (USP). Whether the stack pointer operates as the ISP or USP depends on the value of the stack pointer select bit (U) in the processor status word (PSW).