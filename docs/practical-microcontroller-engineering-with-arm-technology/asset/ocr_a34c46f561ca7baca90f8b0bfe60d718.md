![](bbox=[0.103, 0.098, 0.812, 0.267])

Figure 6.32. The running result of the DRAFlashInit project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

erased from 0s to 1s. Since 1 KB of bytes should be erased starting from 0x2000 when performing this erase operation, a 1-KB block starting from 0x2000 to 0x23FF should be erased to 0xFF. You can confirm this by scrolling down to the address 0x23FF in the Memory 1 window if you like.

Our project is successful. Click on the Start/Stop Debug Session item to stop the project.

Now let's take care of programming the flash memory block in the buffered words with the DRA Method. In this method, 32-word will be written into 32 Flash Write Buffer n Registers (FWBn) and then written into the desired flash memory block.

# 6.7.1.3 Programming Flash Memory for Buffered Words with the DRAM Method

As we discussed in Section 6.2.2.2, the 32 FWBn registers (FWB0–FWB31) are 32-bit registers used to store the contents to be written into the related Flash memory when a Flash Write Buffer Write operation is executed. The address of each of these registers is determined by the bits [6:0] in the FMA register. The values on bits [6:0] in the FMA must be 0 to provide a continuous 2^7 = 128-byte (32-word) space in the flash memory array where the 32-word can be written into. Therefore the register FWB0 corresponds to the address in bits [6:0] in the FMA, which is 0x000. The FWB1 corresponds to the address that equals (bits [6:0] of FMA) + 0x4 = (0x004) and so on. Only the FWBn registers that have been updated since the previous buffered Flash memory write operation can be written into the related flash array. The Flash Write Buffer Valid (FWBVAL) register shows which registers have been written since the last buffered Flash memory writing operation.

# 6.7.1.3.1 The Buffer Words Programming Procedure

To program 32 words with a single buffered Flash memory write operation, perform the following operations:

+   1. Write the 32 source data into the 32 FWBn registers.
+   2. Write the target address to the FMA register. This address must be a 32-word aligned address, which is, bits [6:0] in FMA must be 0s.
+   3. Write the Flash memory write key and the WRBUF bit to the FMC2 register. Depending on the value of the KEY bit in the BOOTCFG register, the value 0xA442 or 0x71D5 must be written into the WRKEY field for a Flash memory write to occur.