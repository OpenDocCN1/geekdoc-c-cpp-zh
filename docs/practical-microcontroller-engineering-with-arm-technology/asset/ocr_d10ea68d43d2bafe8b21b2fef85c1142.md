Now you can compile your program by going to Project|Build target menu item. However, before you can download your program into the flash ROM in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

+   - Go to Project|Options for Target 'Target 1' menu item to open the Options wizard.
+   - On the opened Options wizard, click on the Debug tab.
+   - Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

# 4.2.6 Demonstrate Your Project

Perform the following operations to run your program and check the running results:

+   - Go to Flash|Download menu item to download your program into the flash ROM.
+   - Go to Debug|Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.
+   - Then go to Debug|Run menu item to run your program.

As the project runs, the LED PB0 will be flashing when you slide the DIP-SW1 to the ON position, and stop flashing when you slide the DIP-SW1 back to OFF position.

Based on these results, try to answer the following questions:

+   - Can you modify your codes to control any other LED, such as PB1 – PB3, by checking the other DIP switches, such as DIP-SW2 – DIP-SW4 in the EduBASE Trainer?
+   - What did you learn from this project?

# 4.3 Lab 4.3

# 4.3.1 Goal

This project is to build a C code program to access and control a single LED with one position or a DIP switch combined with a sound output driven by the speaker in the EduBASE Trainer. Refer to Figure 4.39 to get more details about the hardware configuration for some popular peripherals installed in the EduBASE Trainer. In this lab, we try to use the position switch SW2 or switch 1 in the DIP-SW1 switch to control the LED PB0 and send the speaker in the EduBASE Trainer with a 400-Hz frequency with a combined programming model.

# 4.3.2 Data Assignment

It can be found from Figure 4.39 that the DIP switch 1 is connected to the PD3 pin and the LED PB0 is connected to the PB0 pin of the GPIO Ports in the TM4C123GXL EVB. Also the PC4 pin is connected to a speaker via pin 4 in the J4 in the TM4C123GXL EVB. To enable and set the clock for these three GPIO Ports (Ports B~D), the following data and registers should be used:

+   - Bits 1, 2, and 3 in the RCGC2 register should be set to 1 to enable Port B, Port C, and Port D (refer to Figure 4.28).
+   - Bit 3 in the Port D Direction register should be reset to 0 to enable PD3 to work as an input pin, and bit 0 in the Port B Direction register should be set to 1 to enable PB0 to work as an output pin.
+   - Bit 4 in the Port C Direction register should be set to 1 to enable PC4 to work as an output pin.