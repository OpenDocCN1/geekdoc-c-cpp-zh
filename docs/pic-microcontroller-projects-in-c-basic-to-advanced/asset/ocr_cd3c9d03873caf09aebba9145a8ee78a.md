An XC8 program has the following structure:

```
Program description
#include <xc.h>
Configuration bits
Oscillator frequency
Global variables
Functions
Main program
```

A single header <xc.h> must be declared at the beginning of a program to declare all compiler and device-specific types and SFRs.

# Variables Types

XC8 supports the variable types shown in Table 3.1. Notice that variable type char on its own is same as unsigned char.

In addition, XC8 compiler supports 24- or 32-bit floating point variables, declared using keywords double and float.

# Constants

Constant objects are read only, and they are stored in the program memory of the microcontroller. Objects that do not change their values in a program should be stored as constants to save the limited random access memory space.

| Type | Size (Bits) |
| :--- | :--- |
| Bit | 1 |
| Unsigned char | 8 |
| Signed char | 8 |
| Unsigned short | 16 |
| Signed short | 16 |
| Unsigned int | 16 |
| Signed int | 16 |
| Unsigned short long | 24 |
| Signed short long | 24 |
| Unsigned long | 32 |
| Signed long | 32 |
| Unsigned long long | 32 |
| Signed long long | 32 |