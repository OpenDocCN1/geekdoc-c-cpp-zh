# Further Development

The project can modified such that the LEDs chase each other in both directions. For example, while moving in an anticlockwise direction, when LED RB7 is ON, the direction can be changed so that the next LED to turn ON is RB6, RB5, and so on.

# Project 5.2—Complex Flashing LED

# Project Description

In this project, one LED is connected to port pin RC0 (PORTC bit 0) of a PIC18F45K22-type microcontroller, and the microcontroller is operated from an 8-MHz crystal. The LED flashes continuously with the following pattern:

+   - 3 flashes with 200 ms delay between each flash
+   - 2 s delay

# Project Hardware

The circuit diagram of the project is shown in Figure 5.7. An LED is connected to port pin RC0 in the current-sourcing mode with eight 290-Ω resistors. An 8-MHz crystal is connected between the OSC1 and OSC2 pins of the microcontroller. Also, an external reset push button is connected to the MCLR input to reset the microcontroller when required.

If you are using the EasyPIC V7 development board, then make sure that the following jumper is configured:

+   - DIP switch SW3: PORTC ON

# Project PDL

The PDL of this project is very simple and is given in Figure 5.8.

# Project Program

# mikroC Pro for PIC

The mikroC Pro for PIC program is named MIKROC-LED2.C, and the program listing is given in Figure 5.9. Using a for loop, the LED is flashed three times with a 200-ms delay between each flash. Then, this process is repeated after 2 s of delay.

# MPLAB XC8

The MPLAB XC8 program is named XC8-LED2.C, and the program listing is given in Figure 5.10. The program uses a function called DelayMs to create milliseconds of delay