() function returns the current column and the wherey() function returns the current row where the cursor is located. Following is the programming example of the wherex() and wherey() functions:

# Program # 12

```
#include <conio.h>
#include<iostream.h>
void main(void)
{
clrscr();
gotoxy(25,11);
cout<<"<Column ="<<wherex()<<"< Row ="<<wherey();
getch();
}
```

# void window(int, int, int, int)

This function is used to define a text window on the screen. It takes four integer arguments that indicate the left, top, right, and bottom of the text window respectively. The left and top arguments define the x, y upper left corner of the text window while the right and bottom arguments define the x, y lower right corner of the text window. The following program demonstrates it in details:

# Program # 13

```
#include <conio.h>
void main(void)
{
window(10,10,40,11);
textcolor(RED);
textbackground(GREEN);
cprintf("This is a Window\n");
getch();
}
```

# char cgets(char *str)

This function is used to read a string of characters from the console continuously until we press the enter key from the keyboard.