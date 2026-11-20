interrupt type function that specifies the new value of interrupt. The new value must be given in the form of an interrupt type function.

# Interrupt Functions

The Interrupt functions are similar to the simple ordinary functions but the main difference is that the interrupt functions are declared with a keyword interrupt. The interrupt functions are usually used to change the value of a specified interrupt in the Interrupt Vector Table (IVT) with the help of getvect() and setvect() functions but they can also be used as simple ordinary functions. The interrupt functions are also called interrupt handler functions because they are used to handle the interrupt. Following is the general declaration of the interrupt function:

```
<Return_type> interrupt <Function_name>;
```

# Interrupt Function Pointer

An interrupt function pointer is a pointer variable that stores the memory address of an interrupt handler function. It is declared with a keyword interrupt. Following is the general declaration of the interrupt function pointer variable:

```
<Return_type> interrupt (*Variable_name) ();
```

The return type of the interrupt function pointer variable is similar to the return type of the interrupt handler function the address of which we want to store.

# Program # 33

Write a program that replaces the old value of interrupt # 65h in the Interrupt Vector Table (IVT) with a message. By default the interrupt # 65h is empty in the IVT.

# Program

```
#include<conio.h>
#include<dos.h>
char msg[] = {"Welcome$"};
//The prototype of a function with unspecified parameters list
void interrupt new_val65(...);
```