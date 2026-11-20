# Program # 28

Write a program that prints a character on the paper.

# Program

```
#include<iostream.h>
#include<conio.h>
#include<dos.h>
void main()
{
union REGS in, out;
in.h.ah = 1; //initialize the printer
in.x.dx = 0; //printer port LPT1
int86(0x17, &in, &out);
in.h.ah = 2; //check the printer status
in.x.dx = 0; //printer port LPT1
int86(0x17, &in, &out);
if(((out.h.ah & 0x20) != 0x20) || ((out.h.ah & 0x80) != 0x80))
cout<<"The printer is busy or out of papers";
else
{
cout<<"The printing is progress";
in.h.ah = 0; //print a character
in.h.al = '*'; //print an asterisk
int86(0x17, &in, &out);
}
getch();
}
```

# Keyboard Management

The keyboard can be handled using the following two methods:

+   * Keyboard Management using BIOS Functions
+   * Keyboard Management using Library Functions

# Keyboard Management using BIOS Functions

The interrupt 16h (0x16) is used to manage the keyboard. It invokes the standard keyboard services in BIOS. This interrupt provides