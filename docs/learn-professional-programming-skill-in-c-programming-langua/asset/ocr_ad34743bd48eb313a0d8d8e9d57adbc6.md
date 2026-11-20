and restores that current graphics mode. Following is the general declaration of the setgraphmode function:

```
void far setgraphmode(int graphics_mode);
```

The setgraphmode function takes one argument graphics_mode that specifies the current graphics mode returned by the getgraphmode function.

# Program # 2

Write a program that loads the graphics driver, switch the system from graphics mode to the text mode, and then switch from text mode to the graphics mode again.

# Program

```
#include <graphics.h> //for graphics functions
#include <iostream.h> //for cin and cout functions
#include <stdlib.h> //for exit(1) function
#include <conio.h> //for getch function
void main(void)
{
int gdriver = DETECT, gmode, errorcode;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
errorcode = graphresult();
if (errorcode != 0) //an error occurred
{
cout<<"Graphics error:"<<grapherromsg(errorcode);
cout<<"Press any key to halt:";
getch();
exit(1); //terminate with an error code
}
cout<<"We are in Graphics Mode\\n";
cout<<"Press any key to switch the system to the text mode\\n";
getch();
restorecrtmode(); //switch the system to text mode
cout<<"Now we are in text mode\\n";
cout<<"Press any key to return the system back to graphics
mode\\n";
```