
peripheral regions, simultaneously or at the same time. The following buses can be used to access memory or peripheral devices in parallel:

- ICode Bus: Fetch Opcode from the flash ROM.
- DCode Bus: Read constant data from flash ROM.
- System Bus: Read/Write data from SRAM or I/O, fetch opcode from SRAM.
- Private Peripheral Bus (PPB): Read/Write data from internal peripheral devices like NVIC.
- Advanced High-performance Bus (AHB): Read/Write data from high-speed I/O and parallel ports.

The Cortex®-M4 processors can work with either little endian or big endian memory systems. Generally, the Cortex®-M4 is designed with just one endian configuration.

- The ARM® Cortex®-M4 provides a bit-band feature to enable read/write access to individual bits in 1-MB SRAM region (from 0x20000000 to 0x220FFFFF) and one 256-MB I/O Port region (from 0x42000000 to 0x43FFFFFF) in the memory devices used in the Texas Instruments Tiva™ for C Series LaunchPad™ MCU-TM4C123GH6PM. To use this bit-band feature, two parameters are needed: the target memory address and the target bit number to be accessed. An example of using this bit-band feature will be discussed in the next section.

- In the ARM® Cortex®-M4 MCU, an optional unit, Memory Protection Unit (MPU), is provided to enable users to access different memory regions with certain permissions. The MPU is a programmable unit that defines access permissions for different regions. The MPU supports eight programmable regions.

- In Cortex®-M4 MCU systems, the unaligned transfer operations are supported to perform unaligned data transfers.

- The bus interfaces on the ARM® Cortex®-M4 MCU are generic bus interfaces, which means that these kinds of interfaces enable the processors to connect and interface to different types and sizes of memory with various memory controllers. Generally, two types of memories—flash ROM memory for program codes and static RAM (SRAM) for program data—are widely adopted in most Cortex®-M microcontroller systems. However, in some applications, the Electrically Erasable Programmable ROM (EEPROM) is also used in the memory devices.

## 2.3.1 The Memory Map

The memory architectures in the ARM® Cortex®-M4 MCU system provide great flexibilities by dividing the entire memory space into different regions for different usages. This flexibility enables users to use different memory architectures to meet the needs of their special applications. Because different microcontroller vendors developed various memory architectures with different memory sizes and peripheral address locations, in this section we will use a typical memory architecture produced and used in the Texas Instruments Tiva™ for the C Series MCU, TM4C123G family, since we will use this MCU through in this book.

The memory map used in the TM4C123G MCU family is shown in Figure 2.10. It can be found from this memory map shown in Figure 2.10 that the default memory capacity for the flash ROM is 4MB with an address range of 0x00000000~0x0003FFFF. Currently only a 256Kb flash memory is used for user's program codes and exception vector table. Similarly, the default memory capacity for the SRAM is 512KB, but only a 32KB space is available to the users in this map. Additional flash memory and SRAM can be added if more memory spaces are needed for special applications. The memory space used for peripherals has the same situations.

![](img/29c1e26d256d271a32813b5132218e81_66_0.png)

Figure 2.10. The memory map for TM4C123G MCU.

One point to noted is the bit-band feature used in this memory map. By using this bit-band technique, the following advantages can be achieved:

- The number of read-modify-write operations can be reduced.
- Both SRAM and Peripheral space used address aliases to access individual bits in a single, atomic operation.
- The SRAM starts at the base address 0x20000000; equivalently the Bit-banded SRAM can be mapped to start at the base address 0x22000000.
- The Peripheral space starts at the base address 0x40000000; equivalently the Bit-banded peripheral space is mapped to start at the base address 0x42000000.

The relationship between the actual memory address and the bit-band alias can be described by the following equation:

```
Bit-band alias = bit-band base + (byte offset × 0x20) + (bit number × 4).
```

This means that the bit-band alias can be calculated by using this equation. For example, bit-7 at address 0x20002000 is

```
Bit-band alias = 0x20002000 + (0x2000 × 0x20) + (7 × 4) = 0x2204001C
```

## 2.3.2 The Stack Memory

A stack can be considered as a plate rack used in some restaurants. When the restaurant starts, the bus boys push some cleaning plates into this rack, one by one. The first plate is pushed to the bottom and the last plate is pushed to the top, as shown in Figure 2.11a. When the first customer comes, he picks up the top plate by pulling it from the top. When the first plate has been picked up, the second plate goes up and becomes the top one (Figure 2.11b). The second customer does the same pulling from the top to get the second plate. This operational sequence or procedure is called First-In-Last-Out (FILO). The conclusion is: The last plate put into the rack is the first plate removed from the rack. Therefore, the rack is called a first-in-last-out device.

![](img/29c1e26d256d271a32813b5132218e81_67_0.png)

Similar to this rack, the stack in a microcontroller system has the same function and operational procedure. Thus a stack is also a first-in-last-out device. A stack can be considered as a block of special memory space with first-in-last-out property. The specialty is that this piece of memory space performs a first-in-last-out function.

In the ARM® Cortex™-M4 system, the stack always operates on 32-bit data. A PUSH instruction is used to save a 32-bit data or an instruction from a register into the stack, and a POP instruction is used to retrieve a 32-bit data or instruction from the stack to a register. The current stack address is stored in the Stack Pointer register SP, and this address can be automatically adjusted by executing each PUSH and POP instruction.

In the Cortex™-M4 memory system, the stack uses a full-descending operation mode. This means that the stack pointer SP points to the bottom or the largest address of the stack area at the beginning or after the system is reset. For each PUSH operation, the processor first decrements the SP by 4, and then it stores the data (32-bit) in the memory location pointed by SP. In a POP operation, the data of the memory location pointed by SP is read, and then the SP is incremented by 4.

Figure 2.12 shows an example of pushing and popping a 32-bit data item into/from the stack space.

Referring to Figure 2.12a, the operational procedure to PUSH a data or an instruction from a register to the stack is as follows:

- 1. Initially the Stack Pointer register SP is initialized to point to the bottom of the stack by assigning 0x20007FFF to the SP.
- 2. After some pushing and popping operations, some data items are pushed into the stack space and the SP now points to the current address 0x20007000 where some data are stored.
- 3. Before performing the PUSH operation, the content on the SP will be first decreased by 4 to adjust the SP to point to a new address 0x20006FFC to reserve 4 contiguous bytes to store a 32-bit data or instruction.
- 4. Then the PUSH instruction is executed to push 4 bytes, MSB, MS, LS, and LSB, into the stack area starting from the lower address 0x20006FFC which is pointed by the SP.
- 5. When the PUSH operation is done, the SP points to the Most Significant Byte (MSB) with the lower address 0x20006FFC. When the next PUSH operation is executed, first the SP performs another -4 operation, and it follows the same operational procedure as above to push another data or instruction into the stack space.

![](img/29c1e26d256d271a32813b5132218e81_68_0.png)

Figure 2.12. PUSH and POP 32-bit data into/from a stack.

Referring to Figure 2.12b, the operational procedure to POP a data or an instruction from the stack to a register is the following:

- 1. Similarly the Stack Pointer register SP is initialized to point to the bottom of the stack by assigning 0x200007FF to the SP.
- 2. After some pushing and popping operations, some data items are pushed into the stack space and the SP now points to the current address 0x20006000 where the current data item are stored.
- 3. Now perform the POP operation to retrieve the current data item, which is a 32-bit or 4-byte data stored at the addresses 0x20006000~0x20006003, in a sequence of MSB, MS, LS, and LSB Bytes, from the stack and assign them to a 32-bit register.
- 4. When the POP operation is done, the SP will perform an increment-by-4 operation to adjust the SP to point to the MSB Byte of the next valid data in the stack space. The finished SP contains an address 0x20006004.

The most common use for the stack is to call a function or a subroutine. Before entering a function or subroutine, some intermediate data items stored in some registers in the register bank need to be reserved for the future usage, such as when the control is returned back to the main body when the function or subroutine is done. Those data stored in the registers can be reserved by pushing them into the stack and popping them back when the function is done.
