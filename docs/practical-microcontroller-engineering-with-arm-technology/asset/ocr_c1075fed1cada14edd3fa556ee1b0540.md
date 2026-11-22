![](bbox=[0.09, 0.08, 0.82, 0.32])

Figure 2.10. The memory map for TM4C123G MCU.

One point to noted is the bit-band feature used in this memory map. By using this bit-band technique, the following advantages can be achieved:

+   - The number of read-modify-write operations can be reduced.
+   - Both SRAM and Peripheral space used address aliases to access individual bits in a single, atomic operation.
+   - The SRAM starts at the base address 0x20000000; equivalently the Bit-banded SRAM can be mapped to start at the base address 0x22000000.
+   - The Peripheral space starts at the base address 0x40000000; equivalently the Bit-banded peripheral space is mapped to start at the base address 0x42000000.

The relationship between the actual memory address and the bit-band alias can be described by the following equation:

```
Bit-band alias = bit-band base + (byte offset × 0x20) + (bit number × 4).
```

This means that the bit-band alias can be calculated by using this equation. For example, bit-7 at address 0x20002000 is

```
Bit-band alias = 0x20002000 + (0x2000 × 0x20) + (7 × 4) = 0x2204001C
```

# 2.3.2 The Stack Memory

A stack can be considered as a plate rack used in some restaurants. When the restaurant starts, the bus boys push some cleaning plates into this rack, one by one. The first plate is pushed to the bottom and the last plate is pushed to the top, as shown in Figure 2.11a. When the first customer comes, he picks up the top plate by pulling it from the top. When the first plate has been picked up, the second plate goes up and becomes the top one (Figure 2.11b). The second customer does the same pulling from the top to get the second plate. This operational sequence or procedure is called First-In-Last-Out (FILO). The conclusion is: The last plate put into the rack is the first plate removed from the rack. Therefore, the rack is called a first-in-last-out device.