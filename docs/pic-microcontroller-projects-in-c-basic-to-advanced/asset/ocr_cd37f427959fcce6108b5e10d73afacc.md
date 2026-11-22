```
{
if(Switch == Pressed)
{
// is switch pressed ?
J = Number(6,seed); // Generate first dice number
L = DICE[J]; // Get LED pattern
J = Number(6,seed); // Generate second dice number
U = DICE[J]; // Get LED pattern
R = 16 + L; // Bit pattern to send to PORTC
PORTC = R; // Turn ON LEDs for both dice
Delay_ms(3000); // Delay 3 s
PORTC = 0; // Turn OFF all LEDs
}
}
```

Figure 5.36
cont'd

PORTC. As before, the program displays the dice numbers for 3 s and then turns OFF all LEDs to indicate that it is ready.

The MPLAB XC8 version of the modified program is shown in Figure 5.39 (XC8-LED7-1.C).

# Project 5.8—7-Segment LED Counter

# Project Description

This project describes the design of a 7-segment LED based counter that counts from 0 to 9 continuously with a 1-s delay between each count. The project shows how a 7-segment LED can be interfaced and used in a PIC microcontroller project.

Seven-segment displays are used frequently in electronic circuits to show numeric or alphanumeric values. As shown in Figure 5.40, a 7-segment display basically consists of seven LEDs connected such that numbers from 0 to 9 and some letters can be displayed. Segments are identified by letters from a to g, and Figure 5.41 shows the segment names of a typical 7-segment display.

Figure 5.42 shows how numbers from 0 to 9 can be obtained by turning ON different segments of the display.

Seven-segment displays are available in two different configurations: common cathode and common anode. As shown in Figure 5.43, in common-cathode configuration, all the cathodes of all segment LEDs are connected together to the ground. The segments are turned ON by applying a logic 1 to the required segment LED via current limiting resistors. In the common-cathode configuration, the 7-segment LED is connected to the microcontroller in the current-sourcing mode.