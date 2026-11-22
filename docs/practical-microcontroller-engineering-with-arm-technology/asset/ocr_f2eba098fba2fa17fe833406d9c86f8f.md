# Table 6.12. Bit-banding regions in SRAM and Peripheral.

| Address Range | Memory Region | Instruction and Data Accesses |
| :--- | :--- | :--- |
| 0x20000000–0x200FFFFFF | SRAM Bit-Band Region (1 MB) | This SRAM memory space can be accessed as normal SRAM, but this region can also be accessed via bit-band alias region. |
| 0x22000000–0x23FFFFFF | SRAM Bit-Band Alias Region (32 MB) | Data accesses to this region are remapped to the SRAM bit band region. A write operation is performed as read-modify-write. Instruction accesses are not remapped. |
| 0x40000000–0x400FFFFFF | Peripheral Bit-Band Region (1 MB) | This peripheral memory range can be accessed as normal peripheral space, but this region can also be accessed via bit-band alias region. |
| 0x42000000–0x43FFFFFF | Peripheral Bit-Band Alias Region (32 MB) | Data accesses to this region are remapped to the peripheral bit-band region. A write operation is performed as read-modify-write. Instruction accesses are not permitted. |

means that this first 1 MB can be accessed as normal SRAM or Peripheral memory mapping spaces, but they can also be accessed via different memory regions called the bit-band alias regions.

A bit-band region maps each word in a bit-band alias region to a single bit or the Least Significant Bit (LSB) in the bit-band region. Since each word contains 32 bits, the 1 MB bit-band region can be mapped to 32-MB bit-band alias regions. The memory map has two 32-MB alias regions that map to two 1-MB bit-band regions:

+   - Accesses to the 32-MB SRAM alias region map to the 1-MB SRAM bit-band region.
+   - Accesses to the 32-MB peripheral alias region map to the 1-MB peripheral bit-band region.

The mapping relationships between the bit-band regions and the bit-band alias regions for the SRAM and the peripheral are shown in Table 6.12.

Within the 1-MB bit-band region, each bit is mapped to a 32-bit word in the bit-band alias region, and each bit in the bit-band region can be mapped to the Least Significant Bit (LSB) of a 32-bit word in the bit-band alias region. In this way, each word in the bit-band region can be mapped to an LSB of 32 words in the bit-band alias region. When using the bit-band alias regions, the following points should be noted:

+   - When the bit-band alias address is accessed, this address is remapped into a bit-band address. For reading operations, the word is read and the desired bit location is shifted to the LSB of the returned data. For writing operations, the written bit data is shifted to the required bit location, and a Read-Modify-Write operation is executed.