
```c
LCD_write (0x30, 0);    // call LCD_Write () function...
void LCD_write (char data, unsigned char cmd)
{
    data &= 0xF0;    // clear lower nibble for data
    cmd &= 0x0F;    // clear upper nibble for control
    SST12_Write (data | cmd | BL);    // RS = 0, R/W = 0, E = 0
    SST12_Write (data | cmd | EN | BL);    // RS = 0, R/W = 0, E = 1
    SST12_Write (data | cmd | BL);    // RS = 0, R/W = 0, E = 1
    SST12_Write (data | BL);    // RS = 0, R/W = 0, E = 0
    SST12_Write (BL);    // RS = 0, R/W = 0, BL = 1
}
```

Figure 8.25. A piece of codes to create a simulated E pulse.

transfer them in 8-bit format with the higher 4 bits as DB7–DB4 and the lower 4 bits as RS, E and BL codes.

One point to be noted when transmitting these two-piece codes by using subroutines is that the LCD controller can only accept these instruction/data when it is enabled. Therefore in order to make the LCD controller enabled to accept these instructions/data, we need to simulate an Enable (E) pulse by using the software codes in our subroutines.

For example, to send the Reset Command 1 to the SPLC780, one needs to use the codes shown in Figure 8.25 to send 0x36 with a simulated E pulse.

The codes in lines 6–8 are used to send a combined instruction/command code 0x34 (DB7~DB4 = 0011, BL:E:RS = 100) to the LCD controller. However, in order to allow this code to be accepted by the SPLC780, the bit E must be High. The code in line 7 does this job. The codes in lines 6 and 8 are used to simulate a Low before and after the High pulse of E in line 7. The function SST12_Write( ) is used to send serial data to the SPLC780 via 74VHCT595.

### The LCD Function Setup and Configuration

The LCD function setup and configuration process are equivalent to performing operations in steps 1–6 shown in Table 8.12.

The operational sequence of the LCD function setup and configuration process is shown in Figure 8.26. Similar to the initialization process, each 8-bit code is broken into two pieces (higher 4 bits and lower 4 bits) and transferred to the SPLC780 in two times with the RS, E, and BL code.

For example, to transfer the Function Set Code 0x28 at step 1 in Figure 8.26, this 8-bit code 0x28 is broken into two pieces, 0x2 and 0x8, as shown in coding steps 4 and 5 in Figure 8.26. The higher 4-bit 0x2 is sent first with the RS, E, and BL code 0x7 together to form an 8-bit code 0x27. Then the lower 4-bit 0x8 is transferred with the RS, E, and BL code 0x7 to form an 8-bit code 0x87 in the second time. All of these breaking and combining jobs as well as simulated E pulse are performed by the software codes in a subroutine similar to what shown in Figure 8.25.

Step 2 in Figure 8.26 is used to set the entry mode code, which is 0006 or 0x06. This 8-bit code is also broken into two pieces of 4-bit codes: 0000 and 0110 are sent in two times with the BL, E, and RS signal together to the SPLC780 via the 74VHCT595.

Step 3 is to set up the display mode with the code of 00001111 = 0x0F, and step 4 is to clear the display area with the code of 00000001 = 0x01. These 8-bit codes are also broken into two pieces of 4-bit codes and are sent out two times with the BL, E, and RS signal together.

| Step | Instruction / Data Code | High 4-Bit (DB7–DB4) | Low 4-Bit (DB3–DB0) | Control Bits | RS, E, BL Code |
|------|-------------------------|----------------------|---------------------|--------------|----------------|
| 1 | Function Set Code = 0x28 | 0010 | 1000 | N = 1: 2 Line Display, F = 0: 5×8 dots | 0110 (0x6) |
| 2 | Entry Mode Code = 0x06 | 0000 | 0110 | I/D = 1: Increment by 1 after moving, S = 0: No shift | 0110 (0x6) |
| 3 | Display On/Off = 0x0C | 0000 | 1100 | D = 1: Display On, C = 1, B = 0: Blinking Off | 0110 (0x6) |
| 4 | Clear Display = 0x01 | 0000 | 0001 | — | 0110 (0x6) |

Figure 8.26. Operational sequence of LCD function set and configuration.

## 8.3.5.4 Build the Example LCD Interfacing Project

Now we have enough knowledge and skill to build a practical LCD interfacing project to serially transmit our desired letters or numbers to the LCD to display them on it.

The hardware configuration of this project is shown in Figure 8.18. In the EduBASE ARM® Trainer, it has been configured to use the SSI module 2 to serially transmit instructions and data to LCD Controller SPLC780 via the serial shift register 74VHCT595. The GPIO pins used in this project include:

- PB7: SSI2Tx—Transmit instructions/data to the peripheral 74VHCT595.
- PB4: SSI2Clk—Provide SSI2 with a clock to conduct the serial data transmission.
- PB6: SSI2Rx—Receive serial data from the peripheral (not used in this example).
- PB5: SSI2Fss—Provide the serial data transmit frame format (not used in this example).
- PC6: CS_LCD—Provide the LCD Chip Select signal. Here it works as a trigger clock to start a serial-to-parallel data conversion to convert 8-bit serial data stored in the serial shift register to 8-bit parallel data to be stored in the 8-bit output registers in the 74VHCT595 register.

In our example application, each time after SSI2 transmits 8 bits data to the shift register via DS (SSI2Tx-PB7) pin and clock SHCP (SSI2Clk-PB4) pin, a positive-going edge (Low-to-High signal) should be applied to the STPCP (CS_LCD-PC6) pin to transfer 8-bit serial data in the shift register into the 8-bit parallel output buffer or latches. The OE pin is connected to the ground to enable 8 latched outputs to be directly transferred to the output pins (Figure 8.18).

We try to use the Direct Register Access (DRA) model to build this project. The entire coding process includes the following four sections:

- 1. Initialize and configure SSI2-related GPIO Ports (Ports B and C).
- 2. Initialize or configure SSI2 module and related registers (SSICR, SSICPSR, SSICR0, and SSICR1).
- 3. Build four subroutines to break, combine, and transmit 8-bit instructions/data to the LCD controller to display desired letters and numbers on the LCD panel.
- 4. Build some time delay functions to delay different periods of time to make the LCD data transmissions stable and reliable.

Now let's first create a new LCD project DRALCD.

### 8.3.5.4.1 Create a Direct Register Access LCD Project DRALCD

Perform the following operations to create a new project DRALCD:

- 1. Open the Windows Explorer window to create a new folder named DRALCD under the C:\ARM Class Projects\Chapter 8 folder.
- 2. Open the Keil® ARM-MDK μVision5 and go to Project|New μVision Project menu item to create a new μVision Project. On the opened wizard, browse to our new folder DRALCD that is created in step 1 above. Enter DRALCD into the File name box and click on the Save button to create this project.
- 3. On the next wizard, you need to select the device (MCU) for this project. Expand three icons, Texas Instruments, Tiva C Series, and TM4C123x series, and select the target device TM4C123GH6PM from the list by clicking on it. Click on the OK to close this wizard.
- 4. Next the Software Components wizard is opened, and you need to set up the software development environment for your project with this wizard. Expand two icons, CMSIS and Device, and check the CORE and Startup checkboxes in the Sel. column, and click on the OK button since we need these two components to build our project.

Since this project is a little complex, both a header file and a C file are needed.

### 8.3.5.4.2 Create the Header File DRALCD.h

Create a new header file named DRALCD.h and enter the codes shown in Figure 8.27 into this header file. Let's have a closer look at this header file to see how it works.

- 1. In this project, we used the system header file TM4C123GH6PM.h since we want to use the structure pointers to access related register to make our codes short and simple. This header file is included in line 6.
- 2. The codes in lines 7~9 are used to define three LCD commands as constants. These LCD commands, RS, EN and BL are defined based on their bit values on the output of the serial
