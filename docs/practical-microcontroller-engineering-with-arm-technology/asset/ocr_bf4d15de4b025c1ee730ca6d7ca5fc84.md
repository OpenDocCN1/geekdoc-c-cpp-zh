![](bbox=[0.18, 0.09, 0.82, 0.31])

Similar to this rack, the stack in a microcontroller system has the same function and operational procedure. There a stack is also a first-in-last-out device. A stack can be considered as a block of special memory space with first-in-last-out property. The specialty is that this piece of memory space performs a first-in-last-out function.

In the ARM® Cortex™-M4 system, the stack always operates on 32-bit data. A PUSH instruction is used to save a 32-bit data or an instruction from a register into the stack, and a POP instruction is used to retrieve a 32-bit data or instruction from the stack to a register. The current stack address is stored in the Stack Pointer register SP, and this address can be automatically adjusted by executing each PUSH and POP instruction.

In the Cortex™-M4 memory system, the stack uses a full-descending operation mode. This means that the stack pointer SP points to the bottom or the largest address of the stack area at the beginning or after the system is reset. For each PUSH operation, the processor first decrements the SP by 4, and then it stores the data (32-bit) in the memory location pointed by SP. In a POP operation, the data of the memory location pointed by SP is read, and then the SP is incremented by 4.

Figure 2.12 shows an example of pushing and popping a 32-bit data item into/from the stack space.

Referring to Figure 2.12a, the operational procedure to PUSH a data or an instruction from a register to the stack is as follows:

+   1. Initially the Stack Pointer register SP is initialized to point to the bottom of the stack by assigning 0x20007FFF to the SP.
+   2. After some pushing and popping operations, some data items are pushed into the stack space and the SP now points to the current address 0x20007000 where some data are stored.
+   3. Before performing the PUSH operation, the content on the SP will be first decreased by 4 to adjust the SP to point to a new address 0x20006FFC to reserve 4 contiguous bytes to store a 32-bit data or instruction.
+   4. Then the PUSH instruction is executed to push 4 bytes, MSB, MS, LS, and LSB, into the stack area starting from the lower address 0x20006FFC which is pointed by the SP.
+   5. When the PUSH operation is done, the SP points to the Most Significant Byte (MSB) with the lower address 0x20006FFC. When the next PUSH operation is executed, first the SP performs another -4 operation, and it follows the same operational procedure as above to push another data or instruction into the stack space.