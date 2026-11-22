
![](img/e827a1dffa5276576313dc41ef4c7c70_230_0.png)

FIGURE 2.41 The three-stage multiplication pipeline of the FPS AP-120B. Notation as used in figure 2.39. (Diagram courtesy of Floating Point Systems Inc.)

Floating-point arithmetic is performed in a 38-bit format (10-bit radix-2 exponent and a 28-bit two's complement mantissa). This representation has a dynamic range 10^±153 and a precision of eight decimal places. It provides significantly more precision than IBM 32-bit radix-16 format (10^±78 and six decimal places). Extra guard digits are also kept during the arithmetic operation in order to minimise loss of precision. The conversion of numbers between the format used by the host computer and the internal 38-bit format of the AP-120B takes place as the numbers are transferred between the machines.

Input and output to the AP-120B is performed by an I/O port (iop) or a general programmable I/O port (gpiop). The iop provides either 16- or 38-bit direct memory access to the main data memory of the AP-120B, by 'stealing' memory cycles as required. Data transfer rates of 1.5 Mword/s into the AP and 1.3 Mword/s out of the AP are obtained. The 16-bit wide port is used for analog-to-digital input, display outputs and standard peripherals. The 38-bit wide port also contains a full adder and can be wired for a variety of data format conversions. As well as normal I/O this port can be used to link one AP-120B to another. The iop occupies one circuit board of the AP-120B, and can accommodate up to 256 external devices. The gpiop is a programmable I/O channel which provides up to 3 Mword/s continuous transfer with 'in-flight' format conversion including fixed-point to floating-point. It contains two 18 MIPS microprocessors and occupies three circuit boards. It is used typically to interface with discs, real-time displays, video cameras and other computers.

The architecture of the AP-120B with a 64K standard main data memory can be expressed in the ASM notation of §1.2.4 as follows:

```
C(AP-120B) = I1 [{Fp3s( + ), Fp3s(*)} y x38
{P1, M1, M1 - a, M2, M3, P2]}h
I1 = { i1647 - M4}
P1(S-pad) = B16 - M16x16
M1(main data) = 8 {2M4k, 508(MOS)}
M2(table) = M64k, x38
M3(X, Y data pads) = 2M32, x38
M4(program) = M4k, 64(bipolar)
P2(iop) = 256D - IO16 - a
```

## 2.5.3 Technology

The AP-120B is designed for reliability and therefore uses only well proven components and technologies, under conditions well clear of any operating limits. As a result mean time between failure (MTBF) of the hardware is typically several months to a year. The logic of the computer is made from low-power Schottky bipolar TTL (transistor-transistor logic) chips with a level of integration varying from a few gates per chip to a few hundred gates per chip. Typical gate delays in this logic technology are 3–5 ns. Various registers in the computer are also made in this logic technology. These are the S-pad and data-pad registers, and the subroutine return stack. The 50 ns program source memory and the 167 ns table memory both use 1K Schottky bipolar memory chips, whereas the slower and larger main data memory uses either 4K or 16K MOS memory chips.

It is interesting to compare the CRAY X-MP with the AP-120B from the point of view of technology, speed and power consumption, as they represent opposite extremes. The CRAY X-MP uses high-speed and high-power bipolar ECL technology with sub-nanosecond gate delays and a clock period of 9.5 ns, leading to the need for a large freon cooling system to dissipate a total of about 115 kW. The AP-120B on the other hand uses mostly low-power technology and consequently has a much longer clock period of 167 ns. However this permits the use of air cooling and limits the total power consumption to about 1.3 kW.

## 2.5.4 Instruction set

There are no vector instructions per se on the FPS AP-120B. Instead a 64-bit instruction is issued every clock period that has fields which control the operation of all units in the computer during that clock period. As an example, if the field FM (see below) controlling the multiplication pipeline is activated (i.e. bit 51 of the instruction is one), then all data in the multiplication pipeline are advanced to the next stage. The pipeline must therefore be activated three times to 'push' one pair of arguments completely through the three-stage pipeline and thereby complete one multiplication operation. A further activation of the pipeline is necessary for every subsequent element of a vector operation. This would most likely be set within a loop. The format of the single universal instruction is shown in figure 2.42. The notation for the data sources and destinations corresponds with figure 2.39. For a complete description of the instruction the reader is referred to the AP-120B Processor Handbook (FPS 1976a). In order to indicate the operation of the instruction, we give below examples of the uses of the data fields:

### (1) S-pad group (control of 16-bit integer ALU and 16-bit registers)

SOP specifies dyadic S-pad operation, e.g. ADD, SUB, MOV, AND, OR, EQUIV; operands are SPS and SPD registers; result goes to SPD.

![](img/e827a1dffa5276576313dc41ef4c7c70_232_0.png)

FIGURE 2.42 The data fields in the 64-bit instruction of the FPS AP-120B. This single instruction controls the operation of all units in the computer at every clock period. (Diagram courtesy of Floating Point Systems Inc.)

- SPS number (4 bits) of 16-bit source register.
- B if 1, reverses bits of source register before performing operation.
- SPD number of 16-bit destination register.
- SH specifies single left or right shift, or double right shift after operation.
- SOP1 specifies monadic operations on data in SPD register when SOP = 0, e.g. increment (+ 1), decrement (- 1) or complement SPD register.
- SPEC control, conditional and branch instructions.

### (2) Floating-point adder group

- FADD specifies dyadic operations, e.g. FADD, FSUB, AND, OR, EQUIV using data in A1 and A2. Intermediate results are moved one segment down the pipeline to the next buffer register.
- A1 source of data to be loaded into first adder input register, e.g. FM (multiplier output), DPX, TM.
- A2 source of data to be loaded into second adder input.
- FADD1 specifies monadic operations on data in A2 when FADD = 0, e.g. convert A2 to integer, sign-magnitude or two's complement; take absolute value.

### (3) I/O group (controls I/O and transfers to and from buses), e.g.

- DPBS -> SPD data-pad bus contents to S-pad destination.
- DPBS -> TMA data-pad bus contents to table memory address register.
- SPFN -> PNLBS output of S-pad to panel bus.
- INTA interrupt acknowledge; device address put in DPBS.

### (4) Branch group

- COND condition for branch, e.g. always, on flag, on arithmetic error, return jump from subroutine, on FA or SPFN =, /=, >=, > 0.0.
- DISP if branch true next address is current address + DISP - 16, relative jump of - 16 to + 15.

### (5) Data-pad group (controls transfers to and from data pads X and Y)

- DPA current data-pad address.
- DPX load data pad X from DPBS, FA or FM.
- DPY load data pad Y from DPBS, FA or FM.
- DPBS selects DPX, DPY, MD, SPFN or TM to be sent to data-pad bus.
- XR data-pad register with address DPA + XR – 4 is sent to DPX.
- YR data-pad register with address DPA + YR – 4 is sent to DPY.
- XW DPX is sent to data-pad register with address DPA + XW – 4.
- YW DPY is sent to data-pad register with address DPA + YW – 4.

### (6) Floating-point multiply group

- FM multiply or no operation. Intermediate results are moved one stage down the pipeline to the next buffer register.
- M1 loaded from FM, DPX, DPY or TM.
- M2 loaded from FA, DPX, DPY or MD.

### (7) Memory group (controls transfers to and from main data and table memories)

- M1 load memory input register from FA, FM or DPBS.
- MA increment or decrement memory-address register by one, or read from SPFN, and initiate data memory cycle.
- DPA increment or decrement data-pad address by one or set address from SPFN.
- TMA as DPA but for table memory.

## 2.5.5 Software

Software for the AP-120B, except for device drivers, is written in FORTRAN, so that it may be compiled to run on a variety of host computers. It may be subdivided into the following categories:

- (1) operating system;
- (2) program development software;
- (3) application libraries.

The operating system consists of an executive APEX and a set of diagnostic routines APTTEST. The executive controls transfers of data between the host and the AP-120B, transfers AP programs from the host to the AP program source (PS) memory and initiates the execution of programs in the AP. The operation of APEX is illustrated in figure 2.43. Most user programs will be FORTRAN programs that call either upon AP-120B maths library programs
