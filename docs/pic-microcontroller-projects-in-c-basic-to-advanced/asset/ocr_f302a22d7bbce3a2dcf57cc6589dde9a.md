# Interrupt Service Routines

An interrupt service routine is recognized by the keyword interrupt, followed by the name of the routine. An example is given below:

```
void interrupt Myint(void)
{
    Body of the interrupt service routine
}
```

The interrupt priority can be specified after the keyword interrupt. For example,

```
void interrupt low_priority Myint(void)
{
    Body of the interrupt service routine
}
```

If variables are to be accessed between the main program and the interrupt service routine, then it is recommended to declare such variables as volatile.

The statements ei() and di() enable and disable global interrupts, respectively.

# Program Startup

The function main() is the first function executed after Reset. However, after Reset additional code provided by the compiler, known as the startup code, is executed first. The startup code transfers control to function main(). During the startup code, the global variables with assigned values are loaded with these values, and global variables with no assigned values are cleared to zeros. A jump to address 0 (Reset) is included at the end of function main(). Thus, if a return statement is included after the last instruction in main() or if the code execution reaches the final terminating bracket at the end of main(), then the program performs a software reset. It is recommended that a loop should be added to the end of a program so that the program never performs a soft reset at the end.

# MPLAB XC8 Software Library Functions

The MPLAB XC8 compiler includes a large number of software libraries that can be very useful during program development. In this section, we shall be looking at some of the commonly used library functions.

__delay_ms, __delay_us _delay, _delay3

Functions __delay_ms and __delay_us can be used to create small millisecond and microsecond delays in our programs. Before using these functions, the clock frequency should be declared using the definition _XTAL_FREQ. Assuming the clock frequency is 8 MHz, the following code generates a 20-ms delay:

```
#define _XTAL_FREQ 8000000
__delay_ms(20);
```