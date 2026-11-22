The actual physical connection between the LCD and microcontroller I/O ports is defined in file “xlcd.h” and the default settings use PORTB pins in the 4-bit mode where the low 4 bits of the port (RB0–RB3) are connected to the upper data lines (D4–D7) of the LCD (see the manual MPLAB C18 C Compiler Libraries for more information on the default connection).

The default connection between an LCD and the microcontroller is shown below. Note that E and RS are assumed to be connected to RB4 and RB5, respectively. This is the other way round if using the EasyPIC V7 development board. In addition, the RW pin is connected to the ground on the EasyPIC V7 development board.

| LCD Pin | Microcontroller Pin |
| :--- | :--- |
| E | RB4 |
| RS | RB5 |
| RW | RB6 |
| D4 | RB0 |
| D5 | RB1 |
| D6 | RB2 |
| D7 | RB3 |

The connection between an LCD and a microcontroller can be modified by editing the xlcd.h file. It will then be necessary to recompile the xlcd routines and add them to the microcontroller library of the target microcontroller.

# putcXLCD

This function is used to write a byte to the LCD. The byte is passed as an argument to the function. In the following example, character “A” is displayed on the LCD:

```
unsigned char x = 'A';
putcXLCD(x);
```

# putsXLCD

This function writes a string of characters from the data memory to the LCD. The writing stops when a NULL character is detected. An example use of this function is given below:

```
char txt[] = "My text";
putsXLCD(txt);
```

# putrsXLCD

This function writes a string of characters from the program memory to the LCD. The writing stops when a NULL character is detected. An example use of this function is given below:

```
putrsXLCD("My Computer");
```