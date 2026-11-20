In the above program we declared two variables inreg and outreg of type union REGS. The variable inreg is used as an input variable that passes the offset address of the string to the int86() function for processing and the second variable outreg is used as an output variable that stores the output when the int86() function successfully executed the interrupt.

Note: In case of Interrupt Service Routines (ISR) a string must be terminated with a dollar sign $. The global variables are normally stored in the data segment (DS) register and Interrupt service numbers are stored in the higher 8 bits register AH of the Accumulator Register.

# Program # 2

Write a program that displays a string on the screen using the geninterrupt function.

# Program

```
//include header files here
char str[] = {"Welcome to system programming$"};
void main()
{
_DX = (unsigned int) str; //Offset address of string
_AH = 0x09; //Service number as segment address
geninterrupt(0x21); //Execute interrupt number 21h
getch();
}
```

# Mouse Handling Programming

There are many ways to access and control the mouse device either, using a tool that is already equipped with the mouse routine or communicating with the mouse driver or programming directly with the mouse. The interrupt number 0x33 is used to handle and control the mouse device. The interrupt 0x33 provides various types of services that are used to perform different operations on the mouse for example, to check the availability of mouse device, load the mouse pointer on the screen, get the mouse pointer position on the screen, hide the mouse pointer from the screen, create a boundary