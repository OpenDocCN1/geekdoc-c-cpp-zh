![](bbox=[0.09, 0.09, 0.82, 0.2])

Figure 4.29. The structure of GPIO Port registers.

Figure 4.30 shows the bit number and bit function for these three registers.

The functions of three registers are as follows: The DATA Register is used to transfer data between the processor and the Port F; the Direction Register is used to define the transferring direction, either input or output, for the data to be transferred in the DATA Register; and the Digital Enable Register is used to enable desired bits in the DATA Register to be transferred.

When using these registers, the following points should be noted:

+   • The GPIO DATA Register is used to store an 8-bit input or an output data. Although this is a 32-bit register, only the lowest 8 bits are used with one bit matching to one pin as shown in Figure 4.30. Each bit (pin) in this register can be operated separately; in other words, each bit

![](bbox=[0.13, 0.47, 0.85, 0.92])

Figure 4.30. Bit number and function of three registers related to PORTF.