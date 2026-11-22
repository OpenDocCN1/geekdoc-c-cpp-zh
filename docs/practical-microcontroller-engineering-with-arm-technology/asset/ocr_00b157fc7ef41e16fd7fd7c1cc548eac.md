# Table 8.14. The codes sent to the second 74VHCT595 and the selected LED digits.

| LED DIGITS \ Qn CODE | Q7 | Q6 | Q5 | Q4 | Q3 | Q2 | Q1 | Q0 | HEX CODE |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DIGIT0 | X | X | X | X | 1 | 1 | 1 | 0 | $FE |
| DIGIT1 | X | X | X | X | 1 | 1 | 0 | 1 | $FD |
| DIGIT2 | X | X | X | X | 1 | 0 | 1 | 1 | $FB |
| DIGIT3 | X | X | X | X | 0 | 1 | 1 | 1 | $F7 |

+   • A 0xFE or 11111110B should be sent to the first 74VHCT595 to make Q3~Q0 = 1110. This will make the cathode of the Digit0 to Low to select this digit (the higher 4-bit can be any values. The key is to send a Low or 0 to the cathode of the selected LED digit to enable it to be ON to display it.

Now let's build an example project to access and interface these 7-segment LEDs.

# 8.3.6.3 Build the Example LED Interfacing Project

Now we have enough knowledge and skill to build a practical LED interfacing project to serially transmit our desired letters or numbers to the LED to display them on it. The hardware configuration of this project is shown in Figure 8.32. In the EduBASE ARM® Trainer, it has been configured to use the SSI module 2 to serially transmit instructions and data to LEDs via two cascaded serial shift registers 74VHCT595. The GPIO pins used in this project include:

+   • PB7: SSI2Tx—Transmit instructions/data to the peripheral 74VHCT595.
+   • PB4: SSI2Clk—Provide SSI2 with a clock to conduct the serial data transmission.
+   • PB6: SSI2Rx—Receive serial data from the peripheral (not used in this example).
+   • PB5: SSI2Fss—Provide the serial data transmit frame format (not used in this example).
+   • PC7: C7_LED—Provide the LED Chip Select signal. Here it works as a trigger clock to start a serial-to-parallel data conversion to convert 8-bit serial data stored in the serial shift register to 8-bit parallel data to be stored in the 8-bit output registers in the 74VHCT595 register.

In our example application, each time after SSI2 transmits 8 bits of data to the shift register via the DS (SSI2Tx-PB7) pin and the clock SHCP (SSI2Clk-PB4) pin, a positive-going-edge (Low-to-High) signal should be applied to the STPC (CS_7_LED-PC7) pin to transfer 8-bit serial data in the shift register into the 8-bit parallel output buffer or latches. The OE pin is connected to the ground to enable 8 latched outputs to be directly transferred to the output pins (Figure 8.32).

We try to use the Direct Register Access (DRA) model to build this project. The entire coding process includes the following four sections:

+   1. Initialize and configure SSI2-related GPIO Ports (Ports B and C).
+   2. Initialize and configure SSI2 module and related registers (SSICR, SSICPSR, SSICR0, and SSICR1).