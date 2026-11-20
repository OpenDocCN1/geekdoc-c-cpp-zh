```
getch();
delline();        // To delete first line
getch();
delline();        // To delete second line
getch();
delline();        // To delete third line
cout<<"Press any key to exit program";
getch();
}
```

# void insline(void)

This function is used to insert a blank line in the text window at the cursor position using the current background color of the text. The blank line is inserted by shifting the bellow lines to one line down position. If we want to insert a new blank line at a specified position of the text windows then first we shift the cursor position to that specified position of the text windows by using the gotoxy function and then use the insline() function and insert new blank line. Following is the programming example of the insline() function:

# Program # 10

```
#include <conio.h>
#include<iostream.h>
void main()
{
clrscr();
cout<<"This is the first line\n";
cout<<"This is the second line\n";
cout<<"This is the third line\n";
cout<<"This is the fourth line\n";
cout<<"This is the fifth line\n\n";
cout<<"Press any key to insert the blank line\n";
gotoxy(1, 3);
getch();
insline();
getch();
}
```