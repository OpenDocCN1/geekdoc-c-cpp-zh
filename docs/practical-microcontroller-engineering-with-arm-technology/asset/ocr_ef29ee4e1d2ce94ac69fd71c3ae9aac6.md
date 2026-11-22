![](bbox=[0.18, 0.09, 0.9, 0.2])

Figure 6.5 Bit field and function on the FMC Register. (Reprinted with the permission of the Texas Instruments Incorporated.)

# ## 6.2.2.6 Flash Memory Data Register (FMD)

This is a 32-bit register and it is used to store the data to be written into the flash array during the writing or programming cycle. This register is not used during erase cycles. The memory mapping address for this register is 0x400FD004.

# ## 6.2.2.7 Flash Memory Control Register (FMC)

This is a 32-bit register and it is used to control the programming and writing operations for the flash array during the writing or programming cycle. The memory mapping address for this register is 0x400FDD008.

This register must be the last register to be programmed since it initiates the memory operation. The four control bits in the lower byte of this register are used to initiate memory operations.

Figure 6.5 shows the bit-field values and related functions of this FMC register. The detailed bit field value and related function of this register is shown in Table 6.2.

# ## 6.2.2.8 Flash Memory Control 2 Register (FMC2)

This register is used to control a 32-word buffer writing or programming operation. The memory mapping address for this register is 0x400FD020.

When this register is written, the Flash memory controller initiates the appropriate access cycle for the location specified by the FMA register. If the access is a write access, the data contained in the FWBn registers are written into the related flash memory array.

This register must be the last register to be programmed as it initiates the memory operation.

Figure 6.6 shows an illustration for bits in this register. Table 6.3 lists bit fields and related functions of this register.

It can be found from Table 6.3 that bits 31:16 in this register contains a Write Key (WRKEY) that can be used to reduce the risk of writing or accessing to the flash memory array. Two possible keys can be chosen based on the KEY value in the BOOTCFG register:

+   - If the KEY value is 0, the value 0x71D5 is written into this WRKEY field.
+   - If the KEY value is 1, the value 0xA442 is written into this WRKEY field.

The bit 0 is a buffered-write control bit (WRBUF) that is used to control a 32-word buffer programming or writing operation. If this bit is set to 1, the 128-byte data stored in the FWB0~FWB31 are written into the flash memory array based on the 32-word aligned address in FMA.