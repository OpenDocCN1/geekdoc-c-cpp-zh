```
```c
LCD_write (0x30, 0);    // call LCD_Write () function...
void LCD_write (char data, unsigned char cmd)
{
    data & = 0xF0;    // clear lower nibble for data
    cmd & = 0x0F;    // clear upper nibble for control
    SST12_Write (data | cmd | BL);    // RS = 0, R/W = 0, E = 0
    SST12_Write (data | cmd | EN | BL);    // RS = 0, R/W = 0, E = 1
    SST12_Write (data | cmd | BL);    // RS = 0, R/W = 0, E = 1
    SST12_Write (data | BL);    // RS = 0, R/W = 0, E = 0
    SST12_Write (BL);    // RS = 0, R/W = 0, BL = 1
}
```
```

Figure 8.25. A piece of codes to create a simulated E pulse.

transfer them in 8-bit format with the higher 4 bits as DB7–DB4 and the lower 4 bits as RS, E and BL codes.

One point to be noted when transmitting these two-piece codes by using subroutines is that the LCD controller can only accept these instruction/data when it is enabled. Therefore in order to make the LCD controller enabled to accept these instructions/data, we need to simulate an Enable (E) pulse by using the software codes in our subroutines.

For example, to send the Reset Command 1 to the SPLC780, one needs to use the codes shown in Figure 8.25 to send 0x36 with a simulated E pulse.

The codes in lines 6–8 are used to send a combined instruction/command code 0x34 (DB7~DB4 = 0011, BL:E:RS = 100) to the LCD controller. However, in order to allow this code to be accepted by the SPLC780, the bit E must be High. The code in line 7 does this job. The codes in lines 6 and 8 are used to simulate a Low before and after the High pulse of E in line 7. The function SST12_Write( ) is used to send serial data to the SPLC780 via 74VHCT595.

The LCD Function Setup and Configuration The LCD function setup and configuration process are equivalent to performing operations in steps 1–6 shown in Table 8.12.

The operational sequence of the LCD function setup and configuration process is shown in Figure 8.26. Similar to the initialization process, each 8-bit code is broken into two pieces (higher 4 bits and lower 4 bits) and transferred to the SPLC780 in two times with the RS, E, and BL code.

For example, to transfer the Function Set Code 0x28 at step 1 in Figure 8.26, this 8-bit code 0x28 is broken into two pieces, 0x2 and 0x8, as shown in coding steps 4 and 5 in Figure 8.25. The higher 4-bit 0x2 is sent first with the RS , E, and BL code 07 together to form an 8-bit code 0x27. Then the lower 4-bit 0x8 is transferred with the RS , E, and BL code 0x7 to form an 8-bit code 0x87 in the second time. All of these breaking and combining jobs as well as simulated E pulse are performed by the software codes in a subroutine similar to what shown in Figure 8.25.

Step 2 in Figure 8.26 is used to set the entry mode code, which is 0006 or 0x06. This 8-bit code is also broken into two pieces of 4-bit codes: 0000 and 0110 are sent in two times with the BL , E, and RS signal together to the SPLC780 via the 74VHCT595.

Step 3 is to set up the display mode with the code of 00001111 = 0x0F, E, and step 4 is to clear the display area with the code of 00000001 = 0x01. These 8-bit codes are also broken into two pieces of 4-bit codes and are sent out two times with the BL , E, and RS signal together.