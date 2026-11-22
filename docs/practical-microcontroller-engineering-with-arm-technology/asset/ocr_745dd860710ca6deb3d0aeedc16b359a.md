![](bbox=[0.105, 0.085, 0.775, 0.445])

Figure 8.24. The coding process for the LCD initialization operation.

The LCD Initialization Process The operational sequence of the LCD manual initialization process is shown in Figure 8.24.

Since we are using 4-bit data transfer mode to interface to SPLC780 LCD Controller via serial shift register 74VHCT595, only 4 data bits DB7~DB4 are used. However, the data transfer between the 74HCT595 and the SPLC780 is 8-bit mode via Q7~Q0 (refer to Figure 8.18), which means that besides the 4 data bits transferred in DB7~DB4, three control signals E, RS, and BL, are also transferred via Q2~Q0, respectively. Therefore we divide each instruction into two pieces. The upper 4 bits are instructions to be transferred and the lower 3 bits are RS, E, and BL commands to be transferred, as shown in Figure 8.24.

Two reset codes are used for this LCD initialization process. Reset Code 1 is sent to the SPLC780 two times (called rewritten for steps 1&E2 in Figure 8.24). The combined single 8-bit code is 0x36 (DB7~DB4 = 0011, BL1:E:RS = 0110). Some time delays are needed between these two reset codes to be transferred to the SPLC780. The SD7~SD0 is 8-bit data sent by SSI2.

Similarly, if we combine Reset Code 2 together to form a single reset code, it is 0x36 (step 3 in Figure 8.24). After these reset codes are sent and executed by the SPLC780, the LCD should be initialized properly and can be configured to perform our desired data display process.

Step 4 in Figure 8.24 is to set the data mode for the LCD module. The higher 4 bits are 0010 and the lower 4 bits are 0110. Combining these two pieces of nibbles together, we can get 0x26.

The reason we combine these two codes together to get a single 8-bit code is that we will use this kind of 8-bit code to do the LCD initialization in our program. With the help of some subroutines, we can decompose these combinations into two separate 4-bit codes and