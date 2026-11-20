
## Program # 30

Using the BIOS functions write a program that checks the status of the Left Shift key, Right Shift key, Ctrl key, Alt key, Caps Lock key, Num Lock key, Scroll Lock key and Insert key either they are ON or OFF.

## Program

```cpp
#include<conio.h>
#include<iostream.h>
#include<dos.h>
void main()
{
    union REGS inreg, outreg;
    inreg.h.ah = 0x02;
    int86(0x16, &inreg, &outreg);
    if(outreg.h.al & 0x01) cout<<"Right Shift key is ON\n";
    if(outreg.h.al & 0x02) cout<<"Left Shift key is ON\n";
    if(outreg.h.al & 0x04) cout<<"Ctrl key is ON\n";
    if(outreg.h.al & 0x08) cout<<"Alt key is ON\n";
    if(outreg.h.al & 0x10) cout<<"Scroll Lock is ON\n";
    if(outreg.h.al & 0x20) cout<<"Num Lock is ON\n";
    if(outreg.h.al & 0x40) cout<<"Caps Lock is ON\n";
    if(outreg.h.al & 0x80) cout<<"Insert is ON\n";
    getch();
}
```

## Keyboard Management using Library Functions

The C++ programming language provides two library functions that are used to handle and manage the keyboard. These functions are declared in the header file BIOS.H. Following is the details of these functions:

- The bioskey() Function
- The _bios_keybrd() Function

These functions use the BIOS interrupt 16h (0x16) and perform various keyboard operations. Following is the general declarations of these functions:

```cpp
int bioskey(int cmd);
unsigned _bios_keybrd(unsigned cmd);
```

The argument cmd determines the exact keyboard operations. This argument takes three constant values that are declared in the BIOS.H header file. Following is the details of these constant values:

| Values | Constant Functions | Descriptions and Return Values |
|---|---|---|
| 0 | _KEYBRD_READ | When cmd uses this constant value then both the functions return the next keystroke. They wait until a next key is pressed at the keyboard. |
| 1 | _KEYBRD_READY | When cmd uses this constant value then both the functions check the keyboard keys availability. When any key is pressed from the keyboard then both the functions return true, otherwise if no key is available then both the functions return 0. |
| 2 | _KEYBRD_SHIFTSTATUS | When cmd uses this constant value then both the functions return the current shift key status either the key is available or not. If the key is not available then the bioskey() function returns 0 and the _bios_keybrd( ) function returns -1. When any shift key is available then they return the available key status in hexadecimal form to the lower-order byte register AL. Usually this constant value returns the status of the following keys: |

| Bit | Return Value | Description |
| --- | --- | --- |
| 0 | 0x01 | When Right shift key is pressed. |
| 1 | 0x02 | When Left shift key is pressed. |
| 2 | 0x04 | When Ctrl key is pressed. |
| 3 | 0x08 | When Alt key is pressed. |
| 4 | 0x10 | When Scroll Lock key is ON. |
| 5 | 0x20 | When Num Lock key is ON. |
| 6 | 0x40 | When Caps Lock key is ON. |
| 7 | 0x80 | When Insert key is ON. |

The cmd argument of the bioskey( ) function uses the numeric values from 0 to 2 while the cmd argument of the _bios_keybrd( ) function uses the constant values.

## Program # 31

Write a program that displays a message on the screen continuously until we press any key from the keyboard.

## Program

```cpp
#include<iostream.h>
#include<bios.h>
#include<dos.h>
void main()
{
while (bioskey(1) == 0)
{
cout<<"Welcome to System Programming\n";
//Display each iteration of the loop after one second
delay(1000);
}
}
```

The above program will display a message "Welcome to System Programming" continuously after each one-second interval until we press any key from the keyboard. When we press any key from the keyboard then the program will be terminated.

## Program # 32

Write a program that checks the status of the Left Shift key, Right Shift key, Ctrl key, Alt key, Caps Lock key, Num Lock key, Scroll Lock key and Insert key either they are ON or OFF.

## Program

```cpp
#include <bios.h>
#include<iostream.h>
#include<conio.h>
void main()
{
int key;
key = bioskey(2);
if(key == 0)
cout<<"All the shift keys are Off";
if(key & 0x01) cout<<"Right Shift key is ON\n";
if(key & 0x02) cout<<"Left Shift key is ON\n";
if(key & 0x04) cout<<"Ctrl key is ON\n";
if(key & 0x08) cout<<"Alt key is ON\n";
if(key & 0x40) cout<<"CAPS Lock is ON\n";
if(key & 0x20) cout<<"Num Lock is ON\n";
if(key & 0x10) cout<<"Scroll Lock is ON\n";
if(key & 0x80) cout<<"Insert is ON";
getch();
}
```

## Accessing the Interrupt Vector Table

The following two functions are used to access the Interrupt Vector Table (IVT) and perform the input and output operations on it:

- The getvect() Function
- The setvect() Function

### The getvect() Function

This function is used to read the value of an interrupt vector from IVT. It reads the far address of a specified interrupt and returns it to an interrupt type function pointer variable. Following is the general declaration of the getvect function:

```cpp
void interrupt (*getvect(int interrupt_number)) ();
```

The argument interrupt_number specifies the interrupt we want to read or return from the IVT. If we want to read or return the value of an interrupt vector then we give the number of that specified interrupt as an input to this function by using its argument interrupt_number. This function returns a function far pointer of an interrupt. Therefore, a function far pointer variable is declared to receive the return value of the getvect() function.

### The setvect() Function

This function is used to set the value of an interrupt vector in IVT. It is usually used to replace the previous value of an interrupt vector with a new value. If we want to replace the previous value of a specified interrupt vector in the IVT with a new value then we give the number of that specified interrupt as an input to this function by using its argument interrupt_number. Following is the general declaration of the setvect() function:

```cpp
void setvect(int interrupt_number, void interrupt (*new_value)())
```

This function takes two arguments. The first argument interrupt_number specifies the interrupt we want to replace its previous value. The second argument void interrupt (*new_value)() is an interrupt type function that specifies the new value of interrupt. The new value must be given in the form of an interrupt type function.

### Interrupt Functions

The Interrupt functions are similar to the simple ordinary functions but the main difference is that the interrupt functions are declared with a keyword interrupt. The interrupt functions are usually used to change the value of a specified interrupt in the Interrupt Vector Table (IVT) with the help of getvect() and setvect() functions but they can also be used as simple ordinary functions. The interrupt functions are also called interrupt handler functions because they are used to handle the interrupt. Following is the general declaration of the interrupt function:

```cpp
<Return_type> interrupt <Function_name>;
```

### Interrupt Function Pointer

An interrupt function pointer is a pointer variable that stores the memory address of an interrupt handler function. It is declared with a keyword interrupt. Following is the general declaration of the interrupt function pointer variable:

```cpp
<Return_type> interrupt (*Variable_name) ();
```

The return type of the interrupt function pointer variable is similar to the return type of the interrupt handler function the address of which we want to store.

## Program # 33

Write a program that replaces the old value of interrupt # 65h in the Interrupt Vector Table (IVT) with a message. By default the interrupt # 65h is empty in the IVT.

## Program

```cpp
#include<conio.h>
#include<dos.h>
char msg[] = {"Welcome$"};
//The prototype of a function with unspecified parameters list
void interrupt new_val65(...);
//Declare an Interrupt function pointer variable
void interrupt (*old_val65) (...);
void main()
{
//Read the previous value of Interrupt # 65h
old_val65 = getvect(0x65);
//Replace the old value of interrupt # 65h with the new value
setvect(0x65, new_val65);
geninterrupt(0x65); //generate interrupt # 65h
getch();
}
void interrupt new_val65(...)
{
union REGS inreg, outreg;
inreg.h.ah = 0x09;
inreg.x.dx = (unsigned int) msg;
int86(0x21, &inreg, &outreg);
}
```

The above program replaces the current value of the interrupt # 65h with a function that displays a message. In the above program we first store the memory address of the interrupt # 65h in the interrupt function pointer variable old_val65 then we place the address of the new function new_val65 in the vector of the interrupt # 65h using the setvect() function. When we place the function new_val65 in the vector of the interrupt # 65h and then we invoke or call the interrupt # 65h then the function new_val65 will be invoked or called instead of the previous value of the interrupt # 65h because we stored the address of the function new_val65 into the vector of the interrupt # 65h. When the function new_val65 is called then it displays a "Welcome" message on the screen. The above program changes the previous value of the interrupt # 65h temporary. When we change the old value of an interrupt in the Interrupt Vector Table using the setvect() function then the changes only effects during the program execution and when the current program terminates then the old value of that interrupt is automatically restored. To make the changes permanent in the Interrupt Vector Table a special
