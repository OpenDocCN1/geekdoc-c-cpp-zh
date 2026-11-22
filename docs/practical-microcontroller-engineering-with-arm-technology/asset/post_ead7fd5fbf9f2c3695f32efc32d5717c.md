
The TEQ instruction performs a bitwise exclusive OR operation on the value in the Rn and the value of the Operand2. This is the same as the EORS instruction, except that it discards the result. This instruction can be used to test if two values are equal without affecting the V or C flags.

The following example instructions perform related compare and bit test functions:

- 1. CMP R0, R1;
- 2. CMN R2, #1;
- 3. TST R0, 0x101;
- 4. TEQ R1, 0x80;

The first instruction CMP R0, R1 is to compare the content of R0 with the content of R1. The related flag bit will be set if R0>R1 (N=0), if R0<R1 (N=1), and if R0=R1 (Z=1).

The second instruction CMN R2, #1 is to compare if the R2 equal to -1. In fact, the so-called compare with negative is to subtract the NOT value of the Operand2 from the Rn. Here it is to subtract ~1 from the R2, or R2 – (NOT 1) = R2 – (-1) = R2 + 1.

The third instruction TST R0, 0x101 is to test whether bit [0] and bit [8] in the R0 is zeros since an AND operation is performed between these two bits in the R0 and the immediate constant 0x101 = 000100000001B. If the running result of this instruction is 0, which means that both bit[0] and bit[8] in the R0 is 0. The flag bit Z is set to 1. But the content of the R0 keeps unchanged.

The fourth instruction TEQ R1, 0x80 is to test whether the content of the R1 is equal to 0x80. The flags bit Z and N will be affected based on the running result. Still the content of the R1 keeps unchanged.

## 4.3.4.8 Program Flow Control Instructions

The Cortex-M4 processor provides 10 program branch and control instructions. These instructions are used to control the program flows and executed with certain conditions or without any conditions. So these instructions provide intelligent control ability for the microcontrollers. These instructions can be divided into five groups based on their functions:

- 1. Unconditional Branches
- 2. Conditional Branches
- 3. Compare and Branches
- 4. Table Branches (TBB, TBH)
- 5. Conditional Executions (If-Then or IT)

The unconditional branch instructions include:

- Branch to Label (B <label>)
- Branch with Link (BL <label>)
- Branch Indirect (BX Rn)
- Branch Indirect with Link (BLX Rn)
- Branch Wider (B.W <label>)

The conditional branch instructions are same with those unconditional branch instructions, and the only difference is that a condition <cond> is attached with each related instruction for the conditional branch instructions.

In fact, all B, BL, BLX, BX, and B.W can be either unconditional or conditional branch instructions depending on whether the optional condition <cond> item is attached with each branch instruction.

The compare and branch instructions include:

- Compare and Branch if Zero (CBZ)
- Compare and Branch if Nonzero (CBNZ)

The Table Branch instructions include:

- Table Branch Byte (TBB)
- Table Branch Half Word (TBH)

The conditional execution has only one instruction, If-Then or IT block instruction. By using the IT block instruction, up to four subsequent instructions can be conditionally executed based on the condition provided by the IT instruction and the Application Program Status Register (APSR) value.

The syntax and functions of these branch instructions are shown in Table 4.13. The following points should be noted when using Table 4.13:

- The Label is a PC-Relative address and it can be expressed as an address label. Different branch instructions have different ranges for this address label. Refer to Table 4.13 to get more details about the range for each branch instruction.

- The <cond> is one of the 14 possible condition suffixes shown in Table 4.14. All branch instructions use these suffixes to compare with the current condition values in the Application Program Status Register (APSR), exactly the values on four flag bits: N, Z, C and V. If the comparison result is True, the branch occurs. Otherwise if the comparison result is False, the branch has not happened and the program continues running the next instruction.

- For branching instructions, the Rn is a register that contains the target address to be branched to. For CBZ and CBNZ instructions, the Rn is an operand register holding an operand. For TBB and TBH instructions, the Rn contains the address of the table and the Rm contains an index into the table.

- Both BL and BLX instructions perform a Branch and a Link function, which means that before branching the program to an address label (directly) or an address stored in a register Rn (indirect), write the address of the next instruction to the Link Register (LR), or register R14, to reserve the returning point for this branch operation. These two instructions are mostly used for calling functions or subroutines since they execute the branch and save return address (next instruction’s address) to the Link Register (LR) at the same time, so the processor can branch back to the original program after the function or subroutine call is finished.

- Both BX and BLX are indirect branch instructions, which means that the program is branched to an address that is stored in the register Rn, not a direct address label.

- For the IT instruction, the <x><y><z> indicates the number of possible executable subsequent instructions included in this IT block. Each of <X>, <Y>, and <Z> can either be T (true) or E (else) for the condition (cond). The number of T or E appeared in an IT instruction block determined the number of subsequent instructions involved in this IT block.

| Instruction | Function | Flags |
|---|---|---|
| B Label; | Branch program to Label unconditionally. Branch range: -16MB ~ 16MB | - |
| B {cond}, Label | Branch program to Label if the {cond} is True. Branch range: -16MB ~ 16MB (inside IT block), -1 MB ~ 1 MB (outside IT block) | - |
| B.W {cond}, Label | Branch program widely to Label if the {cond} is True. W indicates that a 32-bit version of branch instruction is used for wider range | - |
| BL {cond} Label; | Branch and Link program to Label either conditionally (with {cond} item) or unconditionally (without {cond} item). Branch range: -16MB ~ 16MB | - |
| BX {cond} Rn; | Branch (indirect) program to the address indicated in the Rn if the {cond} is True. This instruction also creates a UsageFault exception if bit[0] of the Rn is 0 | - |
| BLX {cond} Rn; | Branch (indirect) and Link program to the address indicated in the Rn if the {cond} is True. This instruction also creates a UsageFault exception if bit[0] of the Rn is 0 | - |
| CBZ Rn, Label | Compare the content of the Rn with 0, branch the program to Label if the Rn is 0. Rn must use lower registers (R0~R7) | - |
| CBNZ Rn, Label | Compare the content of the Rn with 0, branch the program to Label if the Rn is not 0. Rn must use lower registers (R0~R7) | - |
| TBB [Rn, Rm]; | Branch program to [Rn + Rm]. The Rn contains the address of the table and the Rm contains an index into the table. The offset in the Rm is a single byte. | - |
| TBH [Rn, Rm, LSL #n] | Branch program to [Rn + Rm]. The Rn contains the address of the table and the Rm contains an index into the table. The offset in the Rm is a half-word | - |
| IT <X><Y><Z> cond | IT block instruction allows up to four subsequent instructions to be executed or not based on the condition (cond) provided by the IT instruction | - |

The <X> indicates the execution condition for the second instruction in the IT block, and the <Y> indicates the execution condition for the third instruction in the IT block, and the <Z> indicates the execution condition for the fourth instruction in the IT block.

- The IT block instruction can have up to four subsequent instructions, and even a branch instruction can be involved into an IT block. However, the B {cond}, Label is the only conditional instruction that can be either inside or outside an IT block. All other branch instructions must be conditional inside an IT block, and must be unconditional outside the IT block.

Figure 4.15 shows some branch and compare-branch instruction examples.

The TBB instruction is used to branch the program to a location inside a branch table and all entries in that table are arranged as a byte array. The maximum offset relative to the base address is 2 x 2^8 = 512 B, which is stored in the Rm. The TBH instruction is used to branch a program to a location inside the branch table, and all entries in that table are
