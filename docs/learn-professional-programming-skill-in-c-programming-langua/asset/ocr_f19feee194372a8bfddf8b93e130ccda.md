Following is the programming example of the _setcursortype() function:

# Program # 8

```
#include <conio.h>
#include<iostream.h>
void main()
{
cout<<"Press any key to hide the cursor\n";
getch();
_setcursortype(_NOCURSOR);
cout<<"Press any key to display normal cursor\n";
getch();
_setcursortype(_NORMALCURSOR);
cout<<"Press any key to display solid cursor\n";
getch();
_setcursortype(_SOLIDCURSOR);
}
```

# void delline(void)

This function is used to delete a line of text containing the cursor and moves the rest lines of the text to one line up. This function works within the text window. If we want to delete a line of the text then first we have to shift the cursor to that line by using the gotoxy function then we apply the delline() function to delete a line of the text. Following is the programming example of the delline() function:

# Program # 9

```
#include <conio.h>
#include<iostream.h>
void main()
{
cout<<"This is first line press any key to delete it\n";
cout<<"This is second line press any key to delete it\n";
cout<<"This is third line press any key to delete it\n";
gotoxy(1,1); /* Move the cursor to the first line */
```