+   - Using the BIOS Functions
+   - Using the C++ Built-in Functions

# Using the BIOS Functions

The intdos() function is used to handle and perform different operations on the files and folders. The intdos() function executes the DOS internal commands using the DOS interrupts. This function takes two arguments inregs and outregs. The inregs specifies the input register values and the outregs specifies the output of the register values. The following programming examples demonstrate this function in details:

| Program # 16 |
| Write a program that creates a directory (folder) on the disk |

# Program

```
#include<dos.h>
#include<conio.h>
#include<iostream.h>
#include<stdio.h>
void main()
{
union REGS inregs, outregs;
char *dir_name;
inregs.h.ah = 57; //service number
clrscr();
cout<<"Enter Name for directory = ";
gets(dir_name);
inregs.x.dx = (unsigned int) dir_name;
intdos(&inregs, &outregs);
if(outregs.x.cflag == 0)
cout<<"Directory created";
getch();
}
```