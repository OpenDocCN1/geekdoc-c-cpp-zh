

## Select Project Name and Folder

Project Name: BUTTON-LED
Project Location: C:\Users\Dogan\MPLABXProjects
Project Folder: C:\Users\Dogan\MPLABXProjects\BUTTON-LED.X
[ ] Overwrite existing project.
[ ] Also delete sources.
[x] Set as main project
[ ] Use project location as the project folder
Encoding: ISO-8859-1

Figure 3.8: Give the Project a Name.

## Name and Location

File Name: NEWMAIN
Extension: c
[ ] Set this Extension as Default
Project: BUTTON-LED
Folder:
Created File: C:\Users\Dogan\MPLABXProjects\BUTTON-LED.X\NEWMAIN.c

Figure 3.9: Create the New Source File.

```
/*
 * File:   NEWMAIN.c
 * Author: Dogan
 *
 * Created on 03 August 2013, 13:54
 */
#include <stdio.h>
#include <stdlib.h>
/*
 *
 */
int main(int argc, char** argv) {
    return (EXIT_SUCCESS);
}
```

Figure 3.10: Template C File.

Step 10. Modify the file by inserting the following lines for our program. The program turns on the LED connected to port pin RD0 whenever push-button switch S1 (connected to port pin RB0) is pressed. See Figure 3.11 for part of the program listing in MPLAB X IDE:

```
/********************************************************************
 *  File:   NEWMAIN.c
 *  Author: Dogan
 *  Date:   August, 2013
 *
 *  This program uses the PICDEM PIC18 EXPLORER DEVELOPMENT BOARD.
 *  The program turns on an LED when a push-button switch is pressed.
 *
 *  The LED is connected to port pin RD0, and the switch is connected to
 *  port pin RB0 of the microcontroller.
 *
 ********************************************************************/
#include <xc.h>
// Configuration: Ext reset, Watchdog OFF, HS oscillator
// #pragma config MCLRE = ON, WDT = OFF, OSC = HS
// Define switch and LED connections
#define S1 PORTBbits.RB0
#define LED PORTDbits.RD0
// Define clock frequency
#define _XTAL_FREQ 10000000
//
```

```
// Start of main program
//
int main()
{
    TRISBbits.TRISB0 = 1;    // Configure RB0 as input
    TRISBbits.TRISB0 = 0;    // Configure PORTD as outputs
    MEMCONbits.EBDIS = 1;    // Enable PORTD I/O functions
    for(;;)
    { // DO FOREVER
        if(S1 == 0)LED = 1; else LED = 0;
    }
}
```

The description of the program is as follows:

- The #include <xc.h> statement at the beginning of the program identifies the microcontroller in use and calls the appropriate header files to include the processor specific definitions at the beginning of the program (notice that the mikroC Pro for the PIC compiler does not require a header file).
- The configuration statement #pragma config MCLRE = ON, WDT = OFF, OSC = HS defines the processor configuration. Here, master clear (reset) is enabled, watchdog timer is turned off, and the external high-speed crystal is selected as the clock source. The file pic18_chipinfo.html in the docs directory of the XC8 compiler installation (usually the folder: C:/Program Files (x86)/Microchip/xc8/v1.20/docs/pic18_chipinfo.html) contains a list of all the processors and a list of all possible configuration options for each processor.
- The statement #define S1 PORTBbits.RB0 defines symbol S1 as port pin RB0. Similarly, the statement #define LED PORTDbits.RD0 defines symbol LED as port pin RD0 of the microcontroller.
- The microcontroller clock frequency is then defined as 10 MHz.
- At the beginning of the main program, port pin RB0 is configured as an input port. Similarly, RD0 is configured as an output port.

![](img/1211a917271e756b4192a7e17be95088_37_0.png)

Figure 3.11: The Program Listing.

![](img/1211a917271e756b4192a7e17be95088_38_0.png)

- PORTD I/O functions are enabled by setting MEMCON bit EBDIS (see the PIC18F8722 data sheet).
- The program then enters an infinite loop where switch S1 is checked. Whenever the switch is pressed (i.e. when S1 becomes 0), the LED is turned on.
Step 11. Compile the program by clicking the Build Main Project button (shown as a hammer). The program should compile successfully and Loading completed message should be displayed.
Step 12. Connect the PICkit 3 programmer/debugger to the Explorer board. Click Make and Program Device Main Project button to load the program to the target microcontroller on the Explorer board. You should get the messages Programming and then Programming/Verify complete when the target microcontroller is programmed.
Step 13. The LED connected to RD0 should now turn on when push-button S1 is pressed (Figure 3.12).

## Example 3.2 Flashing the LEDs

In this simple example, we will write a program to flash all the LEDs on the Explorer board with a 1-s interval.

## Solution 3.2

The required program is called FLASH.C, and its listing is shown in Figure 3.13. Notice in this program that a 1-s delay is created using the built-in function Delay10KTCYx(n). This function creates a 10,000*n instruction cycle cycle. With a 10-MHz clock the instruction cycle is 10/4 = 2.5 MHz, which has the period of 0.4 µs. Thus, each unit of Delay10KTCYx

```
/*********************************************************************/
* File:   FLASH.c
* Author: Dogan
* Date:   August, 2013
*
* This program uses the PICDEM PIC18 EXPLORER DEVELOPMENT BOARD.
* The program flashes all the LEDs on the board with 1 s interval
*
* The LEDs are connected to PORTD of the microcontroller
*
*********************************************************************/
#include <xc.h>

// Configuration: Ext reset, Watchdog OFF, HS oscillator
// #pragma config MCLRE = ON, WDT = OFF, OSC = HS
//

// Define LED connections
#define LEDS PORTD

// Define clock frequency
#define _XTAL_FREQ 10000000

//

// Start of main program
//

void main()
{
    TRISD = 0;          // Configure PORTD as outputs
    MEMCONbits.EBDIS = 1; // Enable PORTD I/O functions

    for(;;)             // Do FOREVER
    {
        LEDS = 0;       // LEDs OFF
        Delay10KTCYx(250); // 1 s delay
        LEDS = 0xFF;    // LEDs ON
        Delay10KTCYx(250); // 1 s delay
    }
}
```

Figure 3.13: Flashing all the LEDs.

corresponds to 0.4 µs x 10,000 = 4 ms. To generate a 1-s delay, the argument should be 1000/4 = 250.

## Example 3.3—Running in the Debug Mode

In this section, we will see how to debug the program developed in Example 3.2. The steps for debugging the program are given below:

- Compile the program for debugging by clicking Build for Debugging Main Project (Figure 3.14).

![](img/1211a917271e756b4192a7e17be95088_40_0.png)

![](img/1211a917271e756b4192a7e17be95088_40_1.png)

![](img/1211a917271e756b4192a7e17be95088_40_2.png)

- Load the target microcontroller by clicking Program Device for Debugging Main Project (Figure 3.15).
- Start the debugger by clicking Debug → Discrete Debugger Operation → Launch Debugger Main Project (Figure 3.16). You should see the message Target reset debugged.
- Single step through the program by pressing F7. Step over the delay functions by pressing F8. As you single step through the program, you should see the LEDs turning on and off.

You can set breakpoints in the program by clicking the mouse on the numbers at the left-hand column of the program. Alternatively, breakpoints can be set by clicking Debug → New Breakpoint.

The program memory, Special Function Register (SFR), configuration bits and EE data can be observed by clicking Window → PIC Memory Views and then selecting the required display. Figure 3.17 shows a list of the SFR.

![](img/1211a917271e756b4192a7e17be95088_41_0.png)

Figure 3.17: Displaying the SFR.

The program variables, breakpoints, call stack, etc. can be watched by clicking Window -> Debugging and selecting the required feature.

### 3.3.1 Programming Other Boards Using the MPLAB X

In some applications, a program may be developed using the MPLAB XC8 compiler, but the development board we are using may not be a Microchip board. Under these circumstances, we can compile the program using the MPLAB XC8 and generate the hex code. An external programming device or a development board with an on-board programmer can then be used to load the program (hex code) to the target microcontroller.

An example is given here where the program developed in Example 3.2 is loaded to the microcontroller on the popular EasyPIC V7 development board (www.mikroe.com). This board includes an ICD 3 compatible socket for programming/debugging using Microchip programming/debugging hardware tools. In this example, the ICD 3 debugger/programmer device is used to program the EasyPIC V7. We shall be using the EasyPIC V7 development board together with mikroC Pro for PIC and MPLAB XC8 compilers in the project sections of this book.

## Example 3.4

In this example, we will modify the program in Example 3.2 to flash the PORTD LEDs on the EasyPIC V7 development board. This board is equipped with a PIC18F45K22 microcontroller running with an 8-MHz crystal.

## Solution 3.4

Create a project as described in Example 3.1. Select the microcontroller device as PIC18F45K22 and the hardware tool as ICD 3. The required program listing is shown in Figure 3.18. Note that there are some differences in the code since a different microcontroller is used here.

