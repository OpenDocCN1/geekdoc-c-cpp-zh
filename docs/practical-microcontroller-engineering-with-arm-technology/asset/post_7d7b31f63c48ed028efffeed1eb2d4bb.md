
Register R14, which is the returning address to the main program, is fed into the Program Counter (PC) to enable the processor to continue the work from the address stored in the PC.

A similar situation occurred with the interrupts or exceptions. If some exception or interrupt happened, the returning address to the main program (or the next instruction's address in the main program) should be stored into the Link Register before the control can be transferred to the Interrupt Service Routine (ISR). As the ISR is done, the control can be returned to the main program by popping up the returning address to the PC.

The register R15 is the Program Counter (PC). This register keeps the sequence running of the program by automatically updating its content to point to the next instruction's address in the memory. Since the address line is 32 bits wide, each address needs 4 bytes space. Therefore the interval between the neighboring and the adjacent addresses is always 4 (bytes). In other words, the increment of an address is 4. This makes the LSB of an address always 0.

During the programming process, one can use R0~R12 (or r0~r12) to access general-purpose registers in the register bank. For three special registers used in the register bank, one can use different names to access them, such as R13, r13, SP, or sp for the stack pointer register, R14, r14, LR, or lr for the link register, and R15, r15, PC, or pc for the program counter.

### 2.2.1.2.2 The Special Registers in the Cortex®-M4 Core

In addition to those located in the register bank, the Cortex®-M4 core also includes five special registers located in the outside of the register bank, as shown in Figure 2.5. The purposes of these registers are used to monitor the running status of the CPU, system working states, and interrupt/exception masking. These special registers have the following properties:

- They are not memory mapped, which means that you cannot access them by using any memory mapped addresses, instead, you must use special register access instructions such as MSR or MRS.
- They are mainly used for the low-level language programming, such as Assembly, and not for the high-level programming such as C. However, you can access these special registers by using some C functions provided by CMSIS-Core.

Now let's discuss these special registers one by one.

**The Program Status Register** This register can be divided into three different status registers to show the running status of different units:

- Application Program Status Register (APSR)
- Execution Program Status Register (EPSR)
- Interrupt Program Status Register (IPSR)

These three registers can be accessed individually, such as APSR, EPSR, and IPSR, or in combination as one combined register PSR in your program. Different status is presented or reflected by using different bit on these registers. The meaning and purpose of each bit in these registers are shown in Figure 2.6 and Table 2.2.

| Bits | 31 30 29 28 27 | 26:25 | 24 | 23:20 | 19:16 | 15:10 | 9 | 8 7 6 5 4 3 2 1 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| APSR | N Z C V Q | | | GE | | Reserved |
| IPSR | | Reserved | | | | Exception Number |
| EPSR | Reserved | ICI/IT | T | Reserved | ICI/IT | Reserved |

(a) Three individual register - APSR, IPSR and EPSR.

| Bits | 31 30 29 28 27 | 26:25 | 24 | 23:20 | 19:16 | 15:10 | 9 | 8 7 6 5 4 3 2 1 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PSR | N Z C V Q | ICI/IT | T | GE | ICI/IT | Exception Number |

(b) The combined register PSR.

**Figure 2.6.** Structure and bit functions in special registers.

Figure 2.6a shows the bit functions on three different status registers, APSR, IPSR, and EPSR, respectively. Figure 2.6b shows the bit functions on a combined status register PSR. The following important points must be in mind when trying to use these special registers:

- The running status, N, Z, V, and C bits provide information about the execution result of the previous DataPath or ALU operations. The associated bit should be set if a running result is matched. For example, bit Z is set to 1 if the execution result is zero.
- The Q bit is used to indicate whether a sticky saturation occurred. It is set by the SSAT and USAT instructions.
- The GE bits are used to indicate whether a Greater Than or Equal result happened when comparing two operands. These bits do not work for a Cortex™-M3 processor.
- The EPSR cannot be accessed by user's software codes directly using MRS or MSR instructions.
- The IPSR is a read-only register and can be read with the combined PSR.

Next let's take care of the Interrupt Exception Mask Registers.

**The Interrupt Exception Mask Registers** Three special registers, Primary Mask (PRIMASK) register, Fault Mask (FAULTMASK) register, and Base Priority (BASEPRI) register, are mainly used for interrupt or exception masking purpose.

| Bit | Function |
| --- | --- |
| N | Negative Flag |
| Z | Zero Flag |
| C | Carry Flag |
| V | Overflow Flag |
| Q | Sticky Saturation Flag |
| GE[19:16] | Greater Than or Equal Flag for each byte lane |
| ICI/IT | Interrupt-Continuable-Instruction (ICI) bits/IT-THEN (IT) instruction status bit for conditional exception |
| T | Thumb State (Always 1) |
| Exception Number | Indicates which Exception occurred and is underprocessed by CPU |

In the Cortex®-M4 system, the interrupts and exceptions have the following properties:

- All interrupts and exceptions are categorized into two major groups: Maskable or Non-Maskable, which means that those maskable interrupts/exceptions can be masked or disabled by the CPU, but those non-maskable interrupts/exceptions cannot be masked or disabled by the CPU.
- Both maskable and non-maskable interrupts/exceptions are further divided into the different priority levels based on their importance or emergency levels. The smaller the number on the priority level, the higher priority the interrupt/exception has.
- Generally a single bit in a mask register is used to mask (disable) or unmask (enable) certain interrupt/exception to be occurred. A 1 in that bit is to mask (disable) the selected interrupt/exception, and a 0 is to unmask (enable) the associated interrupt/exception.

The PRIMASK register is a Primary Interrupt Mask register, and it uses one bit (bit 0) to (a) mask or disable all maskable interrupts/exceptions when this bit is set to 1 and (b) unmask or enable all maskable interrupts/exceptions when this bit is reset to 0.

Similarly, the FAULTMASK register also uses its bit 0 to enable or disable all maskable interrupts/exceptions. However, one significant difference between the PRIMASK and the FAULTMASK registers is that the latter can be used to block the HardFault exception that belongs to the non-maskable exceptions. By using this register, we can block any further fault by inhibiting the triggering of further faults during fault processing. Another difference is that the FAULTMASK register can be reset to 0 automatically as the exception returns.

The BASEPRI register provides more flexible automatic masking strategies. Unlike the PRIMASK register, the BASEPRI register can perform masking or unmasking functions based on the priority levels of related interrupts/exceptions. In this way, if a higher-level interrupt/exception is being executed or handled, any other lower-level interrupt/exception will not get a response until the current interrupt/exception has been processed.

Unlike the PRIMASK and the FAULTMASK registers, the BASEPRI uses more than one bit to handle different level interrupts and exceptions. The number of bits is determined by the total number of priority levels defined in a microcontroller system. For instance, in most Cortex™-M4 system, either 8 or 16 priority levels are adopted, and therefore this makes the BASEPRI register use either 3 bits or 4 bits to handle those 8 or 16 priority level interrupts.

After resetting, the BASEPRI register is reset to 0, and this disables the operation of the BASEPRI register. A nonzero number, which is equivalent to certain priority level, in the BASEPRI register will enable all interrupts/exceptions that have higher priority levels and will block or disable all other interrupts/exceptions that have the same or lower priority levels compared with the current level.

Generally one should use Assembly language codes to access these interrupt mask registers. However, the CMSIS-Core also provides some functions to access these registers with the C codes. More detailed discussion about these registers can be found in Section 4.5.2 in Chapter 4.

**The CONTROL Register** provides the following controllabilities:

- Select the stack pointer to use either a Main Stack Pointer or a Process Stack Pointer.
- Determine the access level in the Thread mode to use either the Privileged or Unprivileged level.
