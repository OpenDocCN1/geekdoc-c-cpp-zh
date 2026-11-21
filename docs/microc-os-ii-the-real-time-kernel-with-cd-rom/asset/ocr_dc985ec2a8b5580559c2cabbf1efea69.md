+   L14.4(1) OSTaskStkInit_FPE_x86() starts by decomposing the TOS into its segment and offset components.

+   L14.4(2) We then convert the address of the TOS into a linear address. Remember that on the 80x86 (real mode), the segment is multiplied by 16 and added to the offset to form the actual memory address.

+   L14.4(3) We then determine the size of the stack (in number of bytes). Remember that with uC/OS-II, you must declare a stack using the OS_STK data type, which can represent an 8-bit wide stack, a 16-bit wide stack, or a 32-bit wide stack. For the Borland compiler, the stack width is 16 bits. but it's always better to use the C operator sizeof().

+   L14.4(4) The linear address for the BOS is then determined by subtracting the number of bytes allocated to the stack from the TOS address. You should note that I added 15 bytes to the bottom of the stack and ANDed it with 0xFFFFFFF0L so that I align the BOS on a paragraph boundary (i.e., a 16-byte boundary).

+   L14.4(5) From the BOS's linear address, we determine the new segment of the BOS.

+   L14.4(6) A far pointer with an offset of 0x0000 is then created and assigned to the new BOS pointer.

+   L14.4(7) To initialize the floating-point emulation variables of the task's stack, we can simply copy the bottom of the calling task's stack into the new stack. You should note that the calling task must have also been created from a task that has it stack initialized with the floating-point emulation variables. Failure to do this can cause unpredictable results. The Borland Floating-Point Emulation (FPE) library assumes that about 300 bytes, starting at SS:0x0000, are reserved to hold floating-point emulation variables. This information applies to the 'large-memory model' only. Note that I decided to copy 384 bytes (0x0180). It turns out that you don't need to copy this many bytes, but I find it safe to add a little extra in case of expansion. Your task stack, therefore, must have at least 384 bytes plus the anticipated stack requirements of your task (including ISR nesting, of course). Note that _SS is a Borland pseudo-register that allows the code to obtain the current value of the CPU's stack segment register. Also, I decided to use the ANSI function memcpy() because Borland most likely optimized this function.

+   L14.4(8) The next step to determine the normalized address of the TOS. We first need to subtract 16 bytes because we aligned the stack on a page boundary. If I could guarantee that you would always align your stacks to a paragraph boundary, I would not have to do this.

+   L14.4(9) The new TOS is determined by making a far pointer using the new segment [found in L14.4(6)] and the new size of the stack (aligned to a paragraph).

+   L14.4(10) The final step is to move the BOS up by 384 bytes in case the BOS is used to perform stack checking [i.e., if your application calls OSTaskStkChk()].

+   L14.4(11)

+   L14.4(12) If you use stack checking, uC/OS-II needs to know the size of the new stack. Of course, we don't want to start the stack check from the bottom of the original stack but in fact the new stack.

Figure 14.6 shows what OSTaskStkInit_FPE_x86() does. Note that paragraph alignment is not shown.