# 12.2.2.3 The MPU Region Number Register (MPUNUMBER)

This is a 32-bit register, but only the lowest three bits (bits 2~0) are used to indicate which memory region (0~7) is used currently. In fact, this register is used to select which memory region is referenced by the MPU Region Base Address Register (MPUBASE) and MPU Region Attribute and Size (MPUATTR) registers. Normally, the required region number should be written to this register before accessing the MPUBASE or the MPUATTR register. However, the region number can be changed by writing to the MPUBASE register with the VALID bit set. This write updates the value of the REGION field in that register.

In the TM4C123GH6PM MCU system, the MPU supports up to 8 (0~7) memory regions.

# 12.2.2.4 MPU Region Base Address Register (MPUBASE)

This is a 32-bit register used to hold the valid base address of the MPU region selected by the MPU Region Number Register (MPUNUMBER) register and can update the value stored in the MPUNUMBER register. To change the current region number and update the MPUNUMBER register, write the MPUBASE register with the VALID bit set.

Although the default base address, ADDR bit field, takes 27 bits (bits 31~5), in real applications, this ADDR field takes only bits 31:N on the MPUBASE register. Bits (N - 1) : 5 are reserved. The actual value N is determined by the region size specified by the SIZE field in the MPU Region Attribute and Size (MPUATTR) register as

```
N = Log2(SIZE)
```

If the region size is configured to 4 GB in the MPUATTR register, there is no valid ADDR field. In this case, the region occupies the complete memory map, and the base address is 0x0000_0000. The base address should be aligned to the size of the region. For example, a 64-KB region must be aligned on a multiple of 64 KB, for example, at 0x0001_0000 or 0x0002_0000.

The bit configuration of this register is shown in Figure 12.3.

The bit VALID is used to indicate whether the region number stored in the MPUNUMBER register is updated and equal to the number stored in the REGION bit field in this register or not. If this VALID is 1, the region number in the MPUNUMBER register is updated and equal to the value in the REGION bit field in this register. Otherwise if this VALID is 0, this means that the region number in the MPUNUMBER register is not updated and the processor updates the base address based on the non-updated region number stored in the MPUNUMBER register and ignores the number in the REGION bit field in this register.

The value in the bit field REGION contains the current region number. When writing, this value is written into the MPUNUMBER register; when reading, it returns the current region number stored in the MPUNUMBER register.

| 31 | ... | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| ADDR | | | VALID | | REGION | |

Figure 12.3. The bit configuration of the MPUBASE register.