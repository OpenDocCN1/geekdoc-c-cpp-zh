| setcursortype | lowvideo | highvideo | normvideo | delline |
|---|---|---|---|---|
| kbhit | wherey | wherex | window | insline |
| clreol | clrscr | cgets | cputs | gotoxy |

# void gotoxy(int, int)

This function is used to move the cursor from current position of the screen to a given specified position on the current screen. When we run a C++ program then it always starts printing output of the program from the first row and first column of the screen. If we want to print the output of a program on a specified position or location of the screen then we use the gotoxy function. The gotoxy function takes two integer arguments or parameters. The first argument specifies the column position and the second argument specifies the row position. Following is the general declaration of this function:

```
void gotoxy(int column, int row);
```

The gotoxy function takes the column and row position as arguments and move the cursor from current position of the screen to a specified position of the current screen specified in the arguments of the gotoxy function.

# Program # 1

Write a program that displays a name on the center of the screen.

# Program

```
#include<iostream.h>
#include<conio.h>
void main()
{
gotoxy(32,12);
cout<<"Adalat Khan";
}
```