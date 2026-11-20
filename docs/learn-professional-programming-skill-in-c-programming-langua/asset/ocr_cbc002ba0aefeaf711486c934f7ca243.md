# void clreol(void)

The clreol means clear end of line. This function clears all characters from the cursor position to the end of the line within the current text window without moving the cursor from its current position. Following is the programming example of clreol function:

```
Program # 2

#include <conio.h>
#include<iostream.h>
void main()
{
cout<<"This is the first line\n";
cout<<"This is the second line\n";
cout<<"This is the third line\n";
cout<<"This is the fourth line\n";
cout<<"This is the fifth line\n\n";
cout<<"Press any key to clear the characters from 5 column
and 3 row\n";
gotoxy(5, 3);
getch();
clreol();
getch();
}
```

# int getch(void)

This function is used to read a character from the keyboard with echo off. The echo off means when we enter a character from the keyboard then the entered character is not seen or not printed on the console screen. This function takes a character from the keyboard without pressing the enter key. When a character is entered from the keyboard then this function returns the ASCII code of the entered character. The ASCII code of a character is an integer value.

# int getche(void)

This function is used to read a character from the keyboard with echo on i.e. the entered character is seen on the console screen. When we enter a character to the getche() function then the entered