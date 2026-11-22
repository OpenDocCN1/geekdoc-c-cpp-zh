DMB instruction. The DMB instructions do not affect the ordering or execution of instructions that do not access memory.

The function of the DSB is to ensure that all memory accesses are completed before next instruction is executed. In other words, all instructions that come after DSB (in program order) do not execute until the DSB instruction completes.

The function of the ISB is to ensure that all previous instructions are completed before executing any new instruction. In other words, all instructions following the ISB instruction are fetched from the cache or memory, but cannot be executed until the ISB is completed.

The CMSIS-Compliant device driver provides similar C functions for these three instructions:

+   1. void_DMB(void);
+   2. void_DSB(void);
+   3. void_ISB(void);

By using these functions, users can perform the same functionalities in C codes as the assembly codes did.

# 4.3.4.13 Miscellaneous Instructions

In addition to instruction set we discussed above, the Cortex-M4 processor also provides some other useful instructions, such as Breakpoint (BKPT), No Operation (NOP), and Send Event (SEV). These instructions cannot be clearly categorized into certain related instruction groups. Therefore they can be considered as miscellaneous instructions.

The syntaxes for these miscellaneous instructions are shown in Table 4.17. The CMSIS-Compliant device driver provides similar C functions for these three instructions:

+   1. __BKPT (1nmed);
+   2. __NOP ();
+   3. __SEV();

By using these functions, users can perform the same functionalities in C codes as the assembly codes did.

Table 4.17. The syntaxes and functions for miscellaneous instruction.

| Instruction | Function | Flags |
|---|---|---|
| BKPT #immned; | Set a breakpoint for a program to enable program to enter debug mode. The immned is an expression evaluating to an integer in the range 0~255. Generally the immed indicates the address line in which the instruction is stopped and debugged. | --- |
| NOP; | No any operation and just do nothing. The time delay caused by the NOP instruction is not guaranteed and the processor may remove it from the pipeline before it can be executed. | --- |
| SEV; | Send an event to all processors, and set the single bit event register to 1. | --- |