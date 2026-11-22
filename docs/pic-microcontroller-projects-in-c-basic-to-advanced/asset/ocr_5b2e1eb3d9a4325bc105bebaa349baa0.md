![](bbox=[0.35, 0.08, 0.65, 0.2])

Figure 5.65: Block Diagram of the Project.

In this book, we shall be connecting the LCD to our microcontroller as in the following table:

| LCD Pin | Microcontroller Pin |
|---|---|
| D4 | RB0 |
| D5 | RB1 |
| D6 | RB2 |
| D7 | RB3 |
| R/S | RB4 |
| E | RB5 |

# Project Hardware

Figure 5.65 shows the block diagram of the project. The microcontroller reads the analog voltage, converts into digital, formats it, and then displays on the LCD.

The circuit diagram of the project is shown in Figure 5.66. The voltage to be measured (between 0 and 5 V) is applied to port AN0 where this port is configured as an analog input in software. The LCD is connected to PORTB of the microcontroller as described earlier. A potentiometer is used to adjust the contrast of the LCD display.

# Project PDL

The PDL of the project is shown in Figure 5.67. At the beginning of the program, PORTB is configured as the output, and PORTA is configured as the input. Then the LCD and the A/D converter are configured. The program then enters an endless loop where analog input voltage are converted into digital and displayed on the LCD. This process is repeated every second.

# Project Program

mikroC Pro for PIC

The mikroC Pro for PIC program listing (MIKROC-LCD1.C) is given in Figure 5.68. At the beginning of the program, the connections between the LCD and the microcontroller are defined using a number of *sbit* statements. PORTB is defined as the output and PORTA as the input. Then, the LCD is configured, and the text “VOLTMETER” is displayed on