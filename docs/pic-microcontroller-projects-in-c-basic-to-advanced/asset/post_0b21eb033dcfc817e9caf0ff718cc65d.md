
the MPLAB XC8 compilers. The fully tested and working code will be given for both compilers. All the projects given in this chapter can easily be built on a simple breadboard, but we will be using the low-cost and highly popular development board EasyPIC V7. The required board jumper settings will be given where necessary. We will start with very simple projects and then proceed to more complex ones. It is recommended that the reader moves through the projects in the given order to benefit the most.

The following are provided for each project:

- Project name,
- Description of the project,
- Block diagram of the project (where necessary),
- Circuit diagram of the project,
- Description of the hardware,
- Algorithm description (in PDL),
- Program listing (mikroC pro for PIC and MPLAB XC8),
- Suggestions for further development.

## Project 5.1—Chasing LEDs

### Project Description

In this project, eight LEDs are connected to PORTC of a PIC18F45K22-type microcontroller, and the microcontroller is operated from an 8-MHz crystal. When the power is applied to the microcontroller (or when the microcontroller is reset), the LEDs turn ON alternately in an anticlockwise manner where only one LED is ON at any time. A 1-s delay is used between each output so that the LEDs can be seen turning ON and OFF.

An LED can be connected to a microcontroller output port in two different modes: the current-sinking mode and the current-sourcing mode.

### Current Sinking

As shown in Figure 5.1, in the current-sinking mode, the anode leg of the LED is connected to the +5-V supply, and the cathode leg is connected to the microcontroller output port through a current limiting resistor.

The voltage drop across an LED varies between 1.4 and 2.5 V, with a typical value of 2 V. The brightness of the LED depends on the current through the LED, and this current can vary between 8 and 16 mA, with a typical value of 10 mA.

![](img/1211a917271e756b4192a7e17be95088_73_0.png)

Figure 5.1: LED Connected in the Current-Sinking Mode.

The LED is turned ON when the output of the microcontroller is at logic 0 so that current flows through the LED. Assuming that the microcontroller output voltage is about 0.4 V when the output is low, we can calculate the value of the required resistor as follows:

\( R = \frac{V_S - V_{LED} - V_L}{I_{LED}}, \) (5.1)

- where
  - V_S is the supply voltage (5 V),
  - V_LED is the voltage drop across the LED (2 V),
  - V_L is the maximum output voltage when the output port is low (0.4 V),
  - I_LED is the current through the LED (10 mA).

By substituting the values into Eqn (5.1), we get \( R = \frac{5 - 2 - 0.4}{10} = 260 \, \Omega \). The nearest physical resistor is 270 \(\Omega\).

### Current Sourcing

As shown in Figure 5.2, in the current-sourcing mode, the anode leg of the LED is connected to the microcontroller output port, and the cathode leg is connected to the ground through a current limiting resistor.

![](img/1211a917271e756b4192a7e17be95088_73_1.png)

Figure 5.2: LED Connected in the Current-Sourcing Mode.

In this mode, the LED is turned ON when the microcontroller output port is at logic 1, that is, +5 V. In practice, the output voltage is about 4.85 V, and the value of the resistor can be determined as follows:

$$R = \frac{V_O - V_{LED}}{I_{LED}},$$ (5.2)

where

$V_O$ is the output voltage of the microcontroller port when at logic 1 (+4.85 V).

Thus, the value of the required resistor is $R = \frac{4.85 - 2}{10} = 285 \Omega$. The nearest physical resistor is 290 $\Omega$.

### Project Hardware

The circuit diagram of the project is shown in Figure 5.3. LEDs are connected to PORTC in the current-sourcing mode with eight 290-$\Omega$ resistors. An 8-MHz crystal is connected between the OSC1 and OSC2 pins of the microcontroller. Also, an external reset push button is connected to the Master Clear (MCLR) input to reset the microcontroller when required.

![](img/1211a917271e756b4192a7e17be95088_74_0.png)

Figure 5.3: Circuit Diagram of the Project.

If you are using the EasyPIC V7 development board, then make sure that the following jumper is configured:

- DIP switch SW3: PORTC ON

### Project PDL

The PDL of this project is very simple and is given in Figure 5.4.

```
BEGIN
  Configure PORTC pins as digital output
  Initialize J = 1
DO FOREVER
  Set PORTC = J
  Shift left J by 1 digit
  IF J = 0 THEN
    J = 1
  ENDIF
  Wait 1 s
ENDDO
END
```

Figure 5.4: PDL of the Project.

### Project Program

#### mikroC Pro for PIC

The mikroC Pro for PIC program is named MIKROC-LED1.C, and the program listing is given in Figure 5.5. At the beginning of the program, PORTC pins are configured as outputs by setting TRISC = 0. Then, an endless for loop is formed, and the LEDs are turned ON alternately in an anticlockwise manner to give the chasing effect. The program checks continuously so that when LED 7 is turned ON the next LED to be turned ON is LED 0.

The program is compiled using the mikroC compiler. Project settings should be configured to an 8-MHz clock, XT crystal mode, and WDT OFF. The HEX file (MIKROC-LED1.HEX) should be loaded to the PIC18F45K22 microcontroller using an in-circuit debugger, a programming device, or the EasyPIC V7 development board.

When using the mikroC Pro for PIC compiler, the configuration fuses can be modified from the Edit Project window that is entered by clicking Project → Edit Project.

### CHASING LEDS

In this project 8 LEDs are connected to PORTC of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal.

The program turns ON the LEDs in an anticlockwise manner with 1 s delay between each output. The net result is that LEDs seem to be chasing each other.

```
Author:      Dogan Ibrahim
Date:        August 2013
File:        MIKROC-LED1.C
******************************************************************/
void main()
{
  unsigned char j = 1;
  ANSELC = 0;       // Configure PORTC as digital
  TRISC = 0;        // Configure PORTC as output
  for(;;)           // Endless loop
  {
    PORTC = j;      // Send j to PORTC
    Delay_ms(1000); // Delay 1 s
    j = j << 1;     // Shift left j
    if(j == 0) j = 1; // If last LED, move to first one
  }
}
```

Figure 5.5: mikroC Pro for PIC Program Listing.

#### MPLAB XC8

The MPLAB XC8 program is named XC8-LED1.C, and the program listing is given in Figure 5.6. The program is basically the same as in Figure 5.5, except that here a 1-s delay is created using the basic XC8 __delay_ms function in a loop as it is not possible to create large delays using the __delay_ms function. Function Delay_Seconds creates delay in seconds where the amount of delay is specified by the argument of the function. Note also that the header file <xc.h> must be included at the beginning of the program. Also, the MPLAB IDE must be configured for the PIC18F45K22 type microcontroller and In-Circuit Debugger (ICD) 3 device (hardware tool). The ICD 3 device should be connected to the ICD socket on the EasyPIC V7 development board (top middle part, labeled as EXT ICD). The generated code can then be loaded to the target microcontroller using the MPLAB IDE (see Chapter 5 for more details).

When using the MPLAB XC8 compiler, the configuration fuses can be modified by specifying the "#pragma config" statements at the beginning of the program. It is important to note that different PIC microcontrollers have different sets of configuration fuses. Appendix A gives a list of the valid configuration fuses for the PIC18F45K22 microcontroller.

### CHASING LEDS

In this project 8 LEDs are connected to PORTC of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal.

The program turns ON the LEDs in an anticlockwise manner with 2 s delay between each output. The net result is that LEDs seem to be chasing each other.

Author: Dogan Ibrahim
Date: August 2013
File: XC8-LED1.C

```c
#include <xc.h>

/* *********************************************************** */
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define XTAL_FREQ 8000000

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;

    for(j = 0; j < s; j++)
    {
        for(i = 0; i < 100; i++)__delay_ms(10);
    }
}

void main()
{
    unsigned char J = 1;

    ANSELC = 0;       // Configure PORTC as digital
    TRISC = 0;        // Configure PORTC as output

    for(;;)           // Endless loop
    {
        PORTC = J;    // Send J to PORTC
        Delay_Seconds(1); // Delay 1 s
        J = J << 1;   // Shift left J
        if(J == 0) J = 1; // If last LED, move to first one
    }
}
```

Figure 5.6: MPLAB XC8 Program Listing.
