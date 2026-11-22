+   - For the Cortex®-M4 processor, there is no special instruction to access the bit-band alias addresses. However, when data accesses to these regions that are defined as the bit-band alias address ranges, the addresses can be automatically converted to the bit-band regions.
+   - The SRAM starts at the base address 0x20000000, and equivalently the Bit-banded SRAM can be mapped to start at the base address 0x22000000.
+   - The Peripheral space starts at the base address 0x40000000, and equivalently the Bit-banded peripheral space is mapped to start at the base address 0x42000000.

Let's take a closer look at the mapping relationship between the bit-band region and bit-band alias region for SRAM and the peripheral memory space.

# 6.4.1 The Mapping Relationship Between the Bit-Band Region and the Bit-Band Alias Region

The relationship between the bit-band region address and the bit-band alias address can be described by the following equation:

Bit-band alias = bit-band-base + (byte_offset x 32) + (bit_number x 4)

This means that the bit-band alias address can be calculated by using this equation, where:

+   - The bit-band-base is the starting address of the bit-band alias regions. For the SRAM, it is 0x22000000, and for the peripheral it is 0x42000000.
+   - The byte_offset is the number of the bytes in the bit-band region that contains the targeted bit.
+   - The bit_number is the bit position, 0~7, of the targeted bit.

For example, bit-7 (bit_number) at the address 0x22002000 (bit-band-base) is

Bit-band alias = 0x22002000 + (0x2000 x 32) + (7 x 4) = 0x2204201C

Based on this equation, some remapping bit-band addresses in the SRAM alias region are shown in Table 6.13. The remapping bit-band addresses in the peripheral alias region are shown in Table 6.14.

It can be found from these tables that both the bit-band region of the SRAM and the bit-band region of the peripheral memory space can be accessed via bit-band aliased addresses, which means that as long as an access to the bit-band alias address is created, it can be automatically converted or remapped to the associated bit-band address in either SRAM or the peripheral memory space. In fact, both bit-band region and the bit-band alias region are physically the same memory region but they can be accessed in two different ways.

# 6.4.2 The Advantages of Using the Bit-Band Operations

The advantages of using the bit-band alias to access the memory space include the following:

+   - Allows a single load/store operation to access to a single data bit to simplify the data writing operations.