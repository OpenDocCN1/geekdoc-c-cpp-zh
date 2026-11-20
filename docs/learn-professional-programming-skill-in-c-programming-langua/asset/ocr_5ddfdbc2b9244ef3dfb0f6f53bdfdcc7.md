The above program inserts a blank line after the two lines and moves the third line to one line down position.

# int kbhit(void)

This function is used to check the keyboard keys availability. When we press any key from the keyboard then this function returns a non-zero integer value otherwise, it returns zero. This function is usually used in the while loop and in do-while loop as a condition that execute a statements or set of statements until any key from the keyboard is pressed. Following is the programming example of the kbhit() function:

# Program # 11

Write a program that prints a message on the screen continuously until we press any key from the keyboard.

# Program

```
#include <conio.h>
#include<iostream.h>
#include<dos.h>
void main(void)
{
int i;
while (!kbhit())
{
cout<<"Welcome to C++\n";
delay(1500);
}
}
```

The above program will print “Welcome to C++” on the screen repeatedly after each 1500 microseconds until we press any key from the keyboard. When we press any key from the keyboard then the while loop will be terminated.

# wherex() and wherey() Functions

These functions are used to determine the current horizontal and current vertical positions of the cursor respectively. The wherex