
defined memory type, and some regions have additional memory attributes. The memory type and attributes determine the behavior of accesses to the region.

In order to correctly and effectively access the desired memory region to perform the selected operations, we need to have a clear and full picture about the memory requirements and some important memory properties.

There are so many different memory properties applied on memory systems in most popular microcontroller systems. However, in this section we only limit our discussions on some most important properties, such as memory endianness, memory access attributes, and behavior of memory accesses. For some memory properties listed below, we will not cover them in this part since they are not very important from the point of view of applications:

- Memory data alignment and unaligned data access
- Memory exclusive accesses
- Memory barriers
- Memory access permissions

First let's take care of the memory requirements.

## 6.5.1 Memory Requirements

In Section 6.2, we provided a detailed discussion about the memory architecture used in the TM4C123GH6PM MCU system. From Figure 6.1, it can be found that different types of memories can be connected to the processor and peripherals via different buses. Although the bus size is 32 bits in the Cortex®-M4 MCU, the memories can also be connected with other width in the bus, such as 8 bits, 16 bits, 64 bits, and 128 bits, and so on, if related conversion hardware exists.

In the TM4C123GH6PM MCU system, the used memories are categorized as SRAM (Static RAM), EEPROM, Flash Memory, and ROM, as shown in Figure 6.1. However, there is no real limitation on what kind of memories can be used in this system. For instance, the SRAM can be replaced by DRAM (Dynamic RAM), SDRAM (Synchronous DRAM), DDR SDRAM (Double Data Rate SDRAM), and so on. Also, the program codes could be in the Flash memory, RAM, EPROM, EEPROM, and even ROM.

The memory size used in a microcontroller system is also flexible. Some low-cost Cortex®-M MCUs have only 8 KB of Flash memory and 4 KB of on-chip SRAM. In the TM4C123GH6PM MCU system, the default memory capacity for the SRAM is 512 MB, but only 32 KB of SRAM is used for this system. Similarly, the default size for the Flash memory is 512 MB, however, only 256 KB has been used by the TM4C123GH6PM MCU system.

The only requirement for the data memory, such as SRAM, is that the memory must be byte addressable and the memory interface needs to support byte, half-word, and word conversions.

For the memory spaces used for external RAM and external device, as shown in Figure 6.14, the user needs to refer to the specifications of the memory chips and peripherals connected to those spaces.

The most popular memory types include:

- Normal : The processor can change the order of transactions to improve the efficiency or to perform speculative reads.
- Device : The processor keeps transaction order relative to other transactions to Device or Strongly ordered memory.
- Strongly Ordered : The processor preserves transaction order relative to all other transactions.

The different ordering requirements for Device and Strongly ordered memory mean that the memory system can buffer a write to Device memory, but must not buffer a write to Strongly ordered memory.

The additional memory attribute is the Execute Never (XN). This means that the processor prevents instruction accesses. Any attempt to fetch an instruction from an XN region causes a memory management fault exception.

Table 6.15 shows the different requirements for the different memory regions used in the TM4C123GH6PM MCU memory system.

The Code, SRAM, and external RAM regions can hold user's programs and data. These regions can be accessed by instructions. However, it is recommended that programs always use the Code region. This is because the processor has separate buses that enable instruction fetches and data accesses to be occurred simultaneously.

## 6.5.2 Memory Access Attributes

In the last section we discussed the memory requirements, and different memory regions can be accessed with various methods. Besides these requirements, the memory map also

Table 6.15. Requirements to use different memory regions.

| Address Range | Memory Region | Memory Type | XN | Description |
|---|---|---|---|---|
| 0x00000000–0x1FFFFFFF | Code | Normal | – | Executable region for program code. Can also put data here. |
| 0x20000000–0x3FFFFFFF | SRAM | Normal | – | Executable region for data. Can also put code here. This region includes bit band and bit band alias areas. |
| 0x40000000–0x5FFFFFFF | Peripheral | Device | XN | This region includes peripheral registers mapping & bit band and bit band alias areas. |
| 0x60000000–0x9FFFFFFF | External RAM | Normal | – | Executable region for data. |
| 0xA0000000–0xDFFFFFFF | External Device | Device | XN | External device memory. |
| 0xE0000000–0xE00FFFFF | Private Peripheral Bus | Strongly-Ordered | XN | This region includes the NVIC, System timer, and system control block. |
| 0xE0100000–0xFFFFFFFF | Vendor-Specific Memory | Device | XN | This region include vendor-specific memory space. |

defines the memory attributes of the access. The most popular memory attributes used in the Cortex®-M4 processor system are:

- Bufferable: The instructions or data written to the memory can be carried out by a writing buffer, and the processor can continue execute the next instruction.
- Cacheable: The data read out from the memory can be copied to a memory cache, and it can be used then next time it is accessed. In this way, the data processing can be speeded up to improve the execution efficiency of instructions.
- Executable: The processor can fetch and execute instructions from this memory region.
- Sharable: Data in this memory space can be shared by multiple bus systems. The memory system needs to ensure coherency of data among different bus systems in the sharable memory space.

The processor bus interfaces send out the memory access attributes information to the memory controller for each instruction and data processing. If the MPU is present and the MPU region configurations are re-programmed, the default memory attributes can be overridden.

Only the Executable and Bufferable attributes affect the operations of the most applications in Cortex®-M4 microcontroller systems. The Cacheable and Sharable attributes are generally used by a cache controller, as shown in Table 6.16.

However, the Sharable attribute is often needed and used in systems where multiple cores or processors and multiple cache units with cache coherency control. The cache controller needs to make sure that the value is coherent with other cache units when a sharable data is used.

Usually, there is no any cache memory or cache controller available for the Cortex®-M4 microcontroller. However, a cache unit can be added into the microcontroller to improve the memory accessing performances and behaviors.

## 6.5.3 Memory Endianness

The so-called memory endianness is to define how to store or arrange data bytes into words in the memory system and registers. As you know, each data word is composed of four data bytes. In Cortex®-M4 microcontroller system, there are two memory endian formats; the little endian and the big endian.

Table 6.16. Memory attributes related to different memory types.

| Bufferable | Cacheable | Memory Type |
|---|---|---|
| 0 | 0 | Strongly ordered. The processor must wait until the current instruction is complete before the next instruction can be executed. |
| 1 | 0 | Device. The processor can use the write buffer to execute the current instruction while continuing to the next instructions unless the next instruction is also needs a memory access. |
| 0 | 1 | Normal memory access with Write Through (WT) cache. |
| 1 | 1 | Normal memory access with Write Back (WB) cache. |

![](img/29c1e26d256d271a32813b5132218e81_410_0.png)

Figure 6.19. Memory little endian format.

### 6.5.3.1 The Little Endian Format

In general, the Cortex®-M4 processor views memory as a linear collection of bytes numbered in ascending order starting from zero. For example, bytes 0~3 hold the first stored word, and bytes 4~7 hold the second stored word. In other words, the lowest byte should be located on the top of the memory space, and the highest byte should be in the bottom of the memory space, just as shown in Figure 6.19a.

However, when each word is loaded from the memory and stored into a register, the lowest byte should be loaded to the lowest byte in a register, and the higher byte should be loaded into the higher byte in the register, as shown in Figure 6.19b.

It can be found from Figure 6.19a that the lowest byte (byte0) is located at the top or lowest memory address (A + 0), the low byte (byte1) is in the low address (A + 1), the high byte (byte2) is in the high address (A + 2), and the highest byte (byte3) is located at the bottom memory address (A + 3). These four bytes make up a single 32-bit word and are stored in the memory in this way, which is called memory little endian format.

When loading this word into a register, each byte is loaded into the corresponding byte location shown in Figure 6.19b.

In summary, in the little endian format, the processor stores the Least Significant Byte (LSB) of a word at the lowest-numbered byte, and the Most Significant Byte (MSB) at the highest-numbered byte.

For most microcontroller systems, including the Cortex®-M4, the little endian format is used.

### 6.5.3.2 The Big Endian Format

Optionally the data can be stored in the memory in the big endian format, which means that the bytes 4~7 hold the first stored word, and bytes 0~3 hold the second stored word. In other words, the highest byte is located on the top of the memory space (lowest address) and the lowest byte is in the bottom of the memory space (highest address), just as shown in Figure 6.20a.

However, when each word is loaded from the memory and stored into a register, the highest byte should be loaded to the highest byte in a register, and the lower byte should be loaded into the lower byte in the register, as shown in Figure 6.20b.

It can be found from Figure 6.20a that the highest byte (byte3) is located at the top or lowest memory address (A + 0), the high byte (byte2) is in the high address (A + 1), the low byte (byte1) is in the high address (A + 2), and the lowest byte (byte0) is located at
