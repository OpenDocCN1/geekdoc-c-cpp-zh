the _dos_freemem( ) function deallocates the allocated memory space of the _dos_allocmem( ) function. Following are the general declarations of these functions:

```
int freemem(unsigned seg);
unsigned _dos_freemem(unsigned seg);
```

When these functions successfully deallocate the allocated memory block then they return 0 otherwise the freemem( ) function returns -1 and sets the error number while the _dos_freemem( ) function returns the DOS error code and sets the error number.

# Program # 2

Write a program that allocates 1KB space in the memory.

# Program

```
#include<iostream.h>
#include<conio.h>
#include <dos.h>
void main()
{
unsigned int size, segp;
int stat;
//Allocate (64 x 16) = 1024 bytes (1KB) memory space
size = 64;
stat = allocmem(size, &segp);
if (stat == -1) //if memory space is successfully allocated
cout<<"Allocated memory at segment = "<<segp;
else
cout<<"Failed: maximum number of paragraphs available is = "<<stat;
freemem(segp); //Deallocate the allocated memory block segp
//Press any key to exit program
getch();
}
```

The above program # 2 is tested and executed using the Turbo C++ compiler.