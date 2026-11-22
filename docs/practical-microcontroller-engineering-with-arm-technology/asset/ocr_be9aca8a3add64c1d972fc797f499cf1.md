| Instruction / Data Code | After Initialization | | RS & E Code |
|---|---|---|---|
| Function Set Code = 0010 - 02
DB7 DB6 DB5 DB4 = 1000 - 08
1
Function Set Code = 1000 - 08
DB7 DB6 DB5 DB4 = 1000 (High 4-bit)
N = 1: 2 Line Display
F = 0: 5x8 dots | DB7 DB6 DB5 DB4
SD7 SD6 SD5 SD4
0 0 0 0
1 0 0 0
N F - -
0 0 0 0 | X BL E RS SD1 SD0
SD3 SD2 SD1 SD0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0 | RS, E, BL Code = 0110 - 06
SD3 SD2 SD1 SD0 = 0110 |
| Entry Mode Code = 0000 - 00
DB7 DB6 DB5 DB4 = 0000 (High 4-bit)
2
Entry Mode Code = 0110 - 06
I/D = 1: Increment by 1 after moving.
S = 0: No shift.
DB7 DB6 DB5 DB4 = 0000 - 00 | DB7 DB6 DB5 DB4
SD7 SD6 SD5 SD4
0 0 0 0
0 1 1 0
I/D S
0 0 | X BL E RS SD1 SD0
SD3 SD2 SD1 SD0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0 | RS, E, BL Code = 0110 - 06
SD3 SD2 SD1 SD0 = 0110 |
| Display On/Off = 0000 - 00
DB7 DB6 DB5 DB4 = 0000 (High 4-bit)
3
Display On/Off = 1100 - 0C
D = 1: Display On
D = 1: Display On, C = 100 (High 4-bit)
B = 0: Blinking Off.
DB7 DB6 DB5 DB4 = 0000 - 00 | DB7 DB6 DB5 DB4
SD7 SD6 SD5 SD4
0 0 0 0
1 1 0 0
D C B
0 0 0 | X BL E RS SD1 SD0
SD3 SD2 SD1 SD0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0 | RS, E, BL Code = 0110 - 06
SD3 SD2 SD1 SD0 = 0110 |
| Clear Display = 0000 - 00
DB7 DB6 DB5 DB4 = 0000 (High 4-bit)
4
Clear Display = 0001 - 01
DB7 DB6 DB5 DB4 = 0001 (High 4-bit) | DB7 DB6 DB5 DB4
SD7 SD6 SD5 SD4
0 0 0 0
0 0 0 1
0 0 0 0 | X BL E RS SD1 SD0
SD3 SD2 SD1 SD0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0
0 1 1 0 0 0 | RS, E, BL Code = 0110 - 06
SD3 SD2 SD1 SD0 = 0110 |

Figure 8.26. Operational sequence of LCD function set and configuration.

# 8.3.5.4 Build the Example LCD Interfacing Project

Now we have enough knowledge and skill to build a practical LCD interfacing project to serially transmit our desired letters or numbers to the LCD to display them on it.

The hardware configuration of this project is shown in Figure 8.18. In the EduBASE ARM® Trainer, it has been configured to use the SSI module 2 to serially transmit instructions and data to LCD Controller SPLC780 via the serial shift register 74VHCT595. The GPIO pins used in this project include:

+   • PB7: SSI2Tx—Transmit instructions/data to the peripheral 74VHCT595.
+   • PB4: SSI2Clk—Provide SSI2 with a clock to conduct the serial data transmission.
+   • PB6: SSI2Rx—Receive serial data from the peripheral (not used in this example).
+   • PB5: SSI2Fss—Provide the serial data transmit frame format (not used in this example).