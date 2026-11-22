+   - The SXTB16 instruction extracts bits[7:0] on Rn and sign extends to 16 bits (Rd[15:0]), and extracts bits [23:16] on Rn and sign extends to 16 bits (Rd[31:16]).
+   - The UXTB16 instruction extracts bits[7:0] on Rn and zero extends to 16 bits (Rd[15:0]), and it extracts bits [23:16] and zero extends to 16 bits (Rd[31:16]).
+   - The REV instruction reverses the byte order in a Word stored in the register Rn. For example, if Rn =0x11223344, which is a word, after the instruction REV Rd , Rn , the Rd =0x44332211. Only the order of each byte, 11, 22, 33, 44, is reversed to: 44, 33, 22,11.
+   - The REV16 instruction only reverses the byte order in each half-word stored in the register Rn independently. For example, if Rn =0x12345678, after executing the instruction: REV16 Rd , Rn , the Rd =0x34127856. It only reverses two bytes in each half-word.
+   - The REVSH instruction reverses byte order in the lower half-word, and it sign extends to 32 bits. For example, if Rn =0x23456789, after the instruction: REVSH Rd , Rn ; is executed, the Rd =0xFFFF8967. First the lower half-word in Rn , 6789 , is reversed in the byte order to: 8967 . Then it is sign extended to 32-bit word by putting 16 '1' into the upper 16-bit since the MSB value of the lower half-word in Rn , bit[15], is 1 (8 -> 1000).
+   - The RBIT instruction reverses the bit order in a 32-bit word. For example, if Rn =0x00000001. After the execution of instruction: RBIT Rd , Rn , the Rd =0x80000000.

Figure 4.11 shows a function description of using these conversion instructions to perform related operations.

Figure 4.12 shows a function description about these reverse instructions. Figure 4.13 shows an example of using the shift and rotate instructions to perform related operations.

# 4.3.4.6 Bit-Field Processing Instructions

The Cortex-M4 processor provides five different bit-field operation instructions. These instructions are used to help users to manipulate and control a single bit or a range of bits in

![](bbox=[0.19, 0.63, 0.8, 0.95])