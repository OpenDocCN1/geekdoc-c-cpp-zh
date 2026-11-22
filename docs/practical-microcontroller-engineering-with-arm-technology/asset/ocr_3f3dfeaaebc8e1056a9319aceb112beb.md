| Instruction | Function | Flags |
| :--- | :--- | :--- |
| BFC Rd, #lsb, #width; | Clears width bits in Rd, starting at the low bit position lsbtb (1st bit) to the (lsb + width - 1) bit. Other bits in Rd are unchanged. | -- |
| BFI Rd, Rn, #lsb, #width; | Replaces width bits in Rd starting at the low bit position lsbtb (1st bit), with width bits from Rn starting at bit[0]. Other bits in Rd keep unchanged. | -- |
| CLZ Rd, Rn; | Count the number of leading zeros in Rn and return result to Rd. If all bits in Rn are 0, it returns 32. If bit [31] in Rn is 1, it returns 0. | -- |
| SBFX Rd, Rn, #lsb, #width; | Rd ← Extract a bit-field from Rn and sign extends it to 32 bits. | -- |
| UBFX Rd, Rn, #lsb, #width; | Rd ← Extract a bit-field from Rn and zero extends it to 32 bits. | -- |

+   - Signed Bit-Field Extract (SBFX)
+   - Unsigned Bit-Field Extract (UBFX)

The syntaxes and functions of these shift and rotate instructions are shown in Table 4.11. The following points should be noted when using Table 4.11:

+   - The Rd is the destination register.
+   - The Rn is the operand register.
+   - The lsbtb is the first-bit or starting-bit position of the least significant bit of the bit field. For example, if a lsbtb is 5 and a width is 3, which means that the starting position in the Rd should be bit [5] and the ending bit should be bit [7] (lsbtb + width - 1 = 5 + 3 - 1 = 7). All bits in this field (bit [5]~bit [7]) belong to the selected or target bit field. The lsbtb must be in the range 0 to 31, and the width must be in the range 1~32.
+   - The BFC instruction is used to clear a bit field in the register Rd. The range of selected bit field starts from the lsbtb bit and ends at lsbtb + width - 1 bit. Refer to Figure 4.14 to get more details about this instruction.
+   - The BFI instruction is used to replace a bit field in the Rd with the content of a bit field in the Rn starting at bit [0]. The range of the bit field is from lsbtb to lsbtb + width - 1.
+   - The CLZ instruction is used to count the leading zeros before the first bit whose value is 1 in the operand register Rn and return the result to the destination register Rd.
+   - The SBFX instruction is used to extract a bit field from the register Rn, sign extends it to 32 bits, and writes the result to the destination register Rd.
+   - The UBFX instruction is used to extract a bit field from the register Rn, zero extends it to 32 bits, and writes the result to the destination register Rd.

For example, the following instructions perform the related clear and insert functions:

+   1. BFC R4, #8, #12 ; Clear bit 8 to bit 19 (12 bits) of R4 to 0.
+   2. BFI R9, R2, #5, #14 ; Replace bit 5 to bit 18 (14 bits) of R9 with bit 0 to bit 13 from R2.