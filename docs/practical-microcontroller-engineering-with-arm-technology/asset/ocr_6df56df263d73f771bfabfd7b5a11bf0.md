To perform flash memory blocks writing and erasing operations under the controls of the Flash Control and Flash Write Buffer, let's take a look at the 32-word flash memory write buffer.

# ## 6.2.2.2 The 32-Word Flash Memory Write Buffer

A 32-word write buffer provides the capability to perform faster write accesses to the Flash memory by programming two 32-bit words at a time, allowing 32 words to be programmed in the same time as 16-word would take. The data for the buffered write is written to 32 Flash Write Buffers (FWBn) registers (n = 0–31).

These flash buffer registers (FWB0–FWB31) are 32-words aligned with Flash memory. The so-called 32-word aligned address means that each register's address is an aligned offset address that is determined by bits [6:0] in the flash memory address register FMA. The values on bits [6:0] in the FMA must be 0 to provide a continuous 2^7 = 128-byte (32-word) space in the flash memory array where the 32-word can be written into. Therefore the register FWB0 corresponds to the address in bits [6:0] in the FMA, which is 0x00. The FWB1 corresponds to the address that equals bits [6:0] of FMA + 0x4 = (0x04) and so on. Only the FWBn registers that have been updated since the previous buffered Flash memory write operation can be written into the related flash array. The Flash Write Buffer Valid (FWBVAL) register shows which registers have been written since the last buffered Flash memory write validation operation. This register is a 32-bit register, and each bit is for each of the 32 FWBn registers, where bit-n of FWBVAL corresponds to FWBn. The FWBn register has to be updated if the corresponding bit in the FWBVAL register is set to 1.

To program 32-words with a single buffered Flash memory write operation, perform the following operations:

+   1. Write the 32 source data into the 32 FWBn registers.
+   2. Write the target address to the FMA register. This address must be a 32-word aligned address, which is bits [6:0] in FMA must be 0x0.
+   3. Write the Flash memory write key and the WRBUF bit to the FMC2 register. Depending on the value of the KEY bit in the BOOTCFG register, the value 0xA442 or 0x71D5 must be written into the WRKEY field for a Flash memory write to occur.
+   4. Poll the FMC2 register until the WRBUF bit is cleared or waited for the PMTS interrupt to be signaled.

Figure 6.2 shows a functional block diagram to illustrate how to write a 32-bit data into the flash memory and how to program 32-word data into the flash array using the FWBn.

![](bbox=[0.19, 0.75, 0.89, 0.9])

**Figure 6.2.** Writing a 32-bit word and 32-word data into flash memory.