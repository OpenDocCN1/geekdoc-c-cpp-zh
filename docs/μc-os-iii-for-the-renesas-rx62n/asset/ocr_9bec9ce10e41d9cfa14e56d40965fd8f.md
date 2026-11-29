# ACCUMULATOR (ACC)

![](bbox=[0.156, 0.213, 0.812, 0.256])

Value after reset: Undefined
Note: Bits 15 to 0 are always read as 0. Values written to these bits are ignored.

The accumulator (ACC) is a 48-bit register used for DSP and other instructions. The accumulator is handled as a 64-bit register in access for reading and writing. When data are read from the accumulator, the value of bits 15 to 0 is fixed to 0. The accumulator is also used for the multiply and multiply-and-accumulate instructions; EMUL, EMULU, FMUL, MUL, and RMPA, in which case the prior value in the accumulator is modified by execution of the instruction.

# 2-5 CPU ADDRESSING MODES

An addressing mode is the way for the processor to access the data. Table 2-1 shows the ten addressing modes available on the RX600 CPU. Of course, all of these are transparent to the C programmer but just give C compilers a lot of flexibility.

| Address Mode | Assembly Language Convention | Note |
| :--- | :--- | :--- |
| Immediate | #IMM, #UIMM | 1 |
| Register Direct | Rn | 2 |
| Register Indirect | [Rn] | 3 |
| Register Relative | disp:[Rn] | 4 |
| Post-Increment Register Indirect | [Rn-] | 5 |
| Post-Decrement Register Indirect | [-Rn] | 6 |
| Indexed Register Indirect | [R1,R0] | 7 |
| Control Register Direct | PC, ISP, USP, INTB, PSW, BPC, PSW, BPSW, FINTV, FPSW | 8 |
| PSW Direct | C, Z, S, O, I, U | 9 |
| Program Counter Relative | pcdsp:d | 10 |

Table 2-1 RX600 Addressing Modes