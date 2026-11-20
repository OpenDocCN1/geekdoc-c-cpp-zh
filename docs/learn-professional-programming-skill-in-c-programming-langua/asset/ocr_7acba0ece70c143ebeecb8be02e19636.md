# Segment Registers

The microprocessor or CPU contains the following types of segment registers:

+   - Code Segment CS
+   - Stack Segment SS
+   - Data Segment DS
+   - Extra Segment ES

# Code Segment CS

It is a 16-bit register that contains the address of 64 KB segment with processor instructions. The processor uses CS register for all accesses to instructions referenced by instruction pointer (IP) register. This register cannot be changed directly. It is automatically updated during far jump, far call and far return instructions.

# Stack Segment SS

It is a 16-bit register that contains the address of 64KB segment with program stack. By default, the processor assumes that all the data referenced by the stack pointer (SP) and base pointer (BP) registers are located in the stack segment. This register can be changed directly using the POP instructions.

# Data Segment DS

It is a 16-bit register that contains the address of 64KB segment with the program data. By default, the processor assumes that all the data referenced by the general purposes registers (AX, BX, CX, and DX) and index registers (SI, DI) are located in the data segment. The DS register can be changed directly using POP and LDS instructions.

# Extra Segment ES

It is a 16-bit register that contains the address of 64KB segment, usually with program data. By default, the processor assumes that the DI register references the ES segment in string manipulation instructions. The ES register can be changed directly using POP and LES instructions.