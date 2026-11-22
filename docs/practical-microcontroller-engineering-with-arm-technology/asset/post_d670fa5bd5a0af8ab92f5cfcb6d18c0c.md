
## Table 6.12. Bit-banding regions in SRAM and Peripheral.

| Address Range | Memory Region | Instruction and Data Accesses |
| :--- | :--- | :--- |
| 0x20000000–0x200FFFFFF | SRAM Bit-Band Region (1 MB) | This SRAM memory space can be accessed as normal SRAM, but this region can also be accessed via bit-band alias region. |
| 0x22000000–0x23FFFFFF | SRAM Bit-Band Alias Region (32 MB) | Data accesses to this region are remapped to the SRAM bit band region. A write operation is performed as read-modify-write. Instruction accesses are not remapped. |
| 0x40000000–0x400FFFFFF | Peripheral Bit-Band Region (1 MB) | This peripheral memory range can be accessed as normal peripheral space, but this region can also be accessed via bit-band alias region. |
| 0x42000000–0x43FFFFFF | Peripheral Bit-Band Alias Region (32 MB) | Data accesses to this region are remapped to the peripheral bit-band region. A write operation is performed as read-modify-write. Instruction accesses are not permitted. |

means that this first 1 MB can be accessed as normal SRAM or Peripheral memory mapping spaces, but they can also be accessed via different memory regions called the bit-band alias regions.

A bit-band region maps each word in a bit-band alias region to a single bit or the Least Significant Bit (LSB) in the bit-band region. Since each word contains 32 bits, the 1 MB bit-band region can be mapped to 32-MB bit-band alias regions. The memory map has two 32-MB alias regions that map to two 1-MB bit-band regions:

- Accesses to the 32-MB SRAM alias region map to the 1-MB SRAM bit-band region.
- Accesses to the 32-MB peripheral alias region map to the 1-MB peripheral bit-band region.

The mapping relationships between the bit-band regions and the bit-band alias regions for the SRAM and the peripheral are shown in Table 6.12.

Within the 1-MB bit-band region, each bit is mapped to a 32-bit word in the bit-band alias region, and each bit in the bit-band region can be mapped to the Least Significant Bit (LSB) of a 32-bit word in the bit-band alias region. In this way, each word in the bit-band region can be mapped to an LSB of 32 words in the bit-band alias region. When using the bit-band alias regions, the following points should be noted:

- When the bit-band alias address is accessed, this address is remapped into a bit-band address. For reading operations, the word is read and the desired bit location is shifted to the LSB of the returned data. For writing operations, the written bit data is shifted to the required bit location, and a Read-Modify-Write operation is executed.
- For the Cortex®-M4 processor, there is no special instruction to access the bit-band alias addresses. However, when data accesses to these regions that are defined as the bit-band alias address ranges, the addresses can be automatically converted to the bit-band regions.
- The SRAM starts at the base address 0x20000000, and equivalently the Bit-banded SRAM can be mapped to start at the base address 0x22000000.
- The Peripheral space starts at the base address 0x40000000, and equivalently the Bit-banded peripheral space is mapped to start at the base address 0x42000000.

Let's take a closer look at the mapping relationship between the bit-band region and bit-band alias region for SRAM and the peripheral memory space.

## 6.4.1 The Mapping Relationship Between the Bit-Band Region and the Bit-Band Alias Region

The relationship between the bit-band region address and the bit-band alias address can be described by the following equation:

Bit-band alias = bit-band-base + (byte_offset x 32) + (bit_number x 4)

This means that the bit-band alias address can be calculated by using this equation, where:

- The bit-band-base is the starting address of the bit-band alias regions. For the SRAM, it is 0x22000000, and for the peripheral it is 0x42000000.
- The byte_offset is the number of the bytes in the bit-band region that contains the targeted bit.
- The bit_number is the bit position, 0~7, of the targeted bit.

For example, bit-7 (bit_number) at the address 0x22002000 (bit-band-base) is

Bit-band alias = 0x22002000 + (0x2000 x 32) + (7 x 4) = 0x2204201C

Based on this equation, some remapping bit-band addresses in the SRAM alias region are shown in Table 6.13. The remapping bit-band addresses in the peripheral alias region are shown in Table 6.14.

It can be found from these tables that both the bit-band region of the SRAM and the bit-band region of the peripheral memory space can be accessed via bit-band aliased addresses, which means that as long as an access to the bit-band alias address is created, it can be automatically converted or remapped to the associated bit-band address in either SRAM or the peripheral memory space. In fact, both bit-band region and the bit-band alias region are physically the same memory region but they can be accessed in two different ways.

## 6.4.2 The Advantages of Using the Bit-Band Operations

The advantages of using the bit-band alias to access the memory space include the following:

- Allows a single load/store operation to access to a single data bit to simplify the data writing operations.

## Table 6.13. Remapping of bit-band addresses in the SRAM alias region.

| Bit-Band Range | Bit-Band Alias Region |
| :--- | :--- |
| 0x20000000 bit[0] | 0x22000000 bit[0] |
| 0x20000000 bit[1] | 0x22000004 bit[0] |
| 0x20000000 bit[2] | 0x22000008 bit[0] |
| 0x20000000 bit[3] | 0x2200000C bit[0] |
| 0x20000000 bit[4] | 0x22000010 bit[0] |
| 0x20000000 bit[5] | 0x22000014 bit[0] |
| 0x20000000 bit[6] | 0x22000018 bit[0] |
| 0x20000000 bit[7] | 0x2200001C bit[0] |
| ...... | ...... |
| 0x20000000 bit[31] | 0x2200007C bit[0] |
| 0x20000004 bit[0] | 0x22000080 bit[0] |
| 0x20000004 bit[1] | 0x22000084 bit[0] |
| ...... | ...... |
| 0x20000004 bit[31] | 0x220000FC bit[0] |
| ...... | ...... |
| 0x200FFFFFFC bit[31] | 0x23FFFFFFC bit[0] |

## Table 6.14. Remapping of bit-band addresses in the peripheral alias region.

| Bit-Band Range | Bit-Band Alias Region |
| :--- | :--- |
| 0x40000000 bit[0] | 0x42000000 bit[0] |
| 0x40000000 bit[1] | 0x42000004 bit[0] |
| 0x40000000 bit[2] | 0x42000008 bit[0] |
| 0x40000000 bit[3] | 0x4200000C bit[0] |
| 0x40000000 bit[4] | 0x42000010 bit[0] |
| 0x40000000 bit[5] | 0x42000014 bit[0] |
| 0x40000000 bit[6] | 0x42000018 bit[0] |
| 0x40000000 bit[7] | 0x4200001C bit[0] |
| ...... | ...... |
| 0x40000000 bit[31] | 0x4200007C bit[0] |
| 0x40000004 bit[0] | 0x42000080 bit[0] |
| 0x40000004 bit[1] | 0x42000084 bit[0] |
| ...... | ...... |
| 0x40000004 bit[31] | 0x420000FC bit[0] |
| ...... | ...... |
| 0x400FFFFFFC bit[31] | 0x43FFFFFFC bit[0] |

| Without Bit-Band | Write Operation | With Bit-Band |
|---|---|---|
| LDR R1, =0x20000004; Set address | | LDR R1, =0x22000000; Set address |
| LDR R0, [R1]; Read | | MOV R0, #1; Set data |
| ORR.W R0, #0x1; Modify bit value | | STR R0, [R1]; Write data |
| STR R0, [R1]; Write back data | | |
| Without Bit-Band | Read Operation | With Bit-Band |
| LDR R1, =0x20000004; Set address | | LDR R1, =0x22000000; Set address |
| LDR R0, [R1]; Read data | | LDR R0, [R1]; Read data |
| UBFX.W R0, R0, #0, #1; Extract bit[0] | | |

Figure 6.15. Bit data writing and reading with and without a bit-band.

- Allows a single load/store operation to access to a single data bit to simplify the data reading operations.

Figure 6.15 shows an example of performing data bit writing and reading operations with and without bit-band method.

It can be found from Figure 6.15 that four assembly instructions are used to perform a data bit writing operations without the bit-band support, but only three instructions are used to do the same job with the bit-band alias method. A situation similar to that of the reading operations occurred.

Regularly, to modify a data bit value in the ARM® Cortex®-M4 system, a three-step operation, read-modify-write, should be performed. This means that at least three instructions are needed to complete this modification. However, with the bit-band region support, this modification only needs two steps, modify and write (without read), which means that only two instructions are needed to complete this modification.

To get a clearer picture about the bit-band technology, we try to use the following example to illustrate the mapping relationships between the bit-band region and the bit-band alias region with SRAM. Similar ideas can be obtained for the peripheral memory regions.

## 6.4.3 An Illustration Example of Using Bit-Band Alias Addresses

Figure 6.16 shows an example to illustrate how to map a 32-bit-band alias word to a related 1-MB bit-band region for SRAM.

Based on the mapping equation shown in Section 6.4.1, the following bit-band alias words, namely the LSB or bit[0] of the following bit-band alias words, can be mapped to related bits on the bit-band region:

- 1. The bit[0] of the alias word at 0x22000000 maps to bit[0] of the bit-band byte at 0x20000000 = 0x22000000 = 0x22000000 + (0+32) * (0 +4). In this mapping, the bit-band base is 0x20000000, the byte offset is 0, and the bit number is 0.
- 2. The bit[0] of the alias word at 0x2200001C maps to bit[7] of the bit-band byte at 0x20000000 = 0x2200001C = 0x22000000 + (0+32) * (7+4). In this mapping, the bit-band base is 0x20000000, the byte offset is 0 and the bit number is 7.
- 3. The bit[0] of the alias word at 0x23FFFFFF0 maps to bit[0] of the bit-band byte at 0x200FFFFFF = 0x23FFFFFF0 = 0x22000000 + (0xFFFFFF-32) + (0+4). In this
