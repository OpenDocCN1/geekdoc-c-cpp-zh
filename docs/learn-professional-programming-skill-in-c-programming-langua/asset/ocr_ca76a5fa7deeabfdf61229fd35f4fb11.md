# Program # 7

Write a program that moves a text on the screen from top to the bottom after one second interval.

# Program

```
#include <graphics.h> //header file for graphics functions
#include<dos.h> //header file for delay function
void main()
{
int gdriver = DETECT, gmode, i, y = 0;
char msg[] = {"Welcome"};
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
for (i = 1; i <= 20; i++) //to repeat text 20 times
{
settextstyle(TRIPLEX_FONT, HORIZ_DIR, 2);
outtextxy(1, y, msg);
y += textheight(msg); //move to next line
delay(1000);
cleardevice();
}
closegraph();
}
```

# The settextjustify Function

This function is used to set the text justification. When we call this function then the output text justify around the current position horizontally and vertically as specified in the arguments of this function. Following is the general declaration of this function:

```
void far settextjustify(int horiz, int vert);
```

This function takes two arguments. The first argument horiz specifies the horizontal position of the text and the second argument vert specifies the vertical position of the text. The default text justification is LEFT_TEXT for horizontal position and TOP_TEXT for vertical position.