# Table 4.9. The syntaxes for shift and rotate instructions.

| Instruction | Function | Flags |
| :--- | :--- | :--- |
| ASR(S) Rd, Rn, Rs; | Rd <- Rn >> Rs; Rn is shifted right by number of bits stored in Rs | N, Z, C |
| ASR(S) Rd, Rn, #n; | Rd <- Rn >> n; Rn is shifted right by n bits. The range of n is 1 ~ 32 | N, Z, C |
| ASR(S) Rd, Rn; | Rd <- Rn >> Rn; Rn is shifted right by number of bits stored in Rn. | N, Z, C |
| LSL(S) Rd, Rn, Rs; | Rd <- Rn << Rs; Rn is shifted left by number of bits stored in Rs | N, Z, C |
| LSL(S) Rd, Rn, #n; | Rd <- Rn << n; Rn is shifted left by n bits. The range of n is 0 ~ 31 | N, Z, C |
| LSL(S) Rd, Rn; | Rd <- Rn << Rn; Rn is shifted left by number of bits stored in Rn | N, Z, C |
| LSR(S) Rd, Rn, Rs; | Rd <- Rn >> Rs; Rn is shifted right by number of bits stored in Rs | N, Z, C |
| LSR(S) Rd, Rn, #n; | Rd <- Rn >> n; Rn is shifted right by n bits. The range of n is 1 ~ 32 | N, Z, C |
| LSR(S) Rd, Rn; | Rd <- Rn >> Rn; Rn is shifted right by number of bits stored in Rn | N, Z, C |
| ROR(S) Rd, Rn, Rs; | Rd <- Rn rotate right by Rs | N, Z, C |
| ROR(S) Rd, Rn, #n; | Rd <- Rn rotate right by n bits. The range of n is 1 ~ 31 | N, Z, C |
| ROR(S) Rd, Rn; | Rd <- Rn rotate right by Rn | N, Z, C |
| RRX(S) Rd, Rn; | [C, Rd] = [Rn, C]; Rn is shifted right with Carry bit by 1 bit | N, Z, C |

The syntaxes and functions of these shift and rotate instructions are shown in Table 4.9.

The following points should be noted when using Table 4.9:

+   * The S is an optional suffix and if the S is specified, the condition codes on the related flag bits are updated when this instruction is done.
+   * The Rd is a destination register used to store the shifting result.
+   * The Rn is any other register that contains the value to be shifted.
+   * The Rs is a register holding the shift length to be applied to the value in the register Rn. Only the least significant byte is used and its value can be in the range 0~255.
+   * The n is a constant representing the shift length, and its range depends on the instruction.
+   * The running results of most of these arithmetic instructions affect the condition codes in the flag register, such as Negative, Zero, and Carry (NZC) bits.
+   * In all of these instructions, the shifting result is written into the destination register Rd, but the content of the register Rn remains unchanged.
+   * To use 16-bit version of these instructions, all registers used must be low registers (R0~R7). The RRX instruction is not available in 16-bit version.
+   * For arithmetic shift and rotate instructions, only shift right instructions are available. The reason for that is (1) The Logic Shift Left (LSL) instruction is equivalent to Arithmetic Shift left (ASL) instruction and both of them perform the same function, and (2) The Rotate Right (ROR) instruction can work as a Rotate Left (ROL) instruction since a rotate right equivalent to rotate to left since this rotate is a cycle or a closed-loop operation.

Figure 4.9 shows a function description using these shift and rotate instructions to perform related operations. Figure 4.10 shows an example of using the shift and rotate instructions to perform related operations.

# 4.3.4.5 Data Conversion Instructions

The Cortex-M4 processor provides some data conversion and reversion instructions to help users to convert and reverse some data items during the program development to