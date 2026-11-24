3. To call a DOS service routine, the functions intdos and intdosx are used. The DOS services are grouped together under the interrupt number 0x21. The functions intdos and intdosx execute interrupt 0x21 to invoke the specified DOS function. Since these functions always execute interrupt 0x21, the interrupt number is not given as an input to them.

4. Like arguments are given to the functions, similarly inputs are given to ISRs, which determine their behavior. The inputs to ISRs are given by placing the values in the CPU’s (i.e. microprocessor’s) registers. The CPU register is a sort of memory, which is internal to it, provides direct and very fast data access as compared to the external memories like cache, Random Access Memory (RAM) and hard disk. The number of registers in a CPU and their size depends upon the architecture of a microprocessor. The registers available in 8086 microprocessor and its family are shown in Figure 9.7.

| Register | Label |
| :--- | :--- |
| AH (5-8) / AL (7-0) / AX (0-15) | Accumulator Register |
| BH (5-8) / BL (7-0) / BX (0-15) | Base Register |
| CH (5-8) / CL (7-0) / CX (0-15) | Count Register |
| DH (5-8) / DL (7-0) / DX (0-15) | Data Register |
| SI (0-15) | Source Index |
| DI (0-15) | Destination Index |
| IP (0-15) | Instruction Pointer |
| BP (0-15) | Base Pointer |
| SP (0-15) | Stack Pointer |
| ES (0-15) | Extra Segment |
| SS (0-15) | Stack Segment |
| CS (0-15) | Code Segment |
| DS (0-15) | Data Segment |
| FLAGS (0-15) | Flag Register |

Figure 9.7 | Registers available in 8086 microprocessor and their classification

As shown in Figure 9.7, the registers available in 8086 microprocessor are classified as:

+   1. General-purpose registers
+   2. Offset registers
+   3. Segment registers
+   4. Flag register