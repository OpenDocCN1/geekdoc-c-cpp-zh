
## Program # 8

Write a program that draws a circle on the center of the screen and increases its radius continuously after each one second interval until we press any key from the keyboard.

### Program

```cpp
#include <graphics.h> //for graphics functions
#include <iostream.h> //for cin and cout functions
#include <conio.h>
void main(void)
{
int gdriver = DETECT, gmode, midx, midy;
int radius = 1;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
midx = getmaxx() / 2;
midy = getmaxy() / 2;
while(!kbhit())
{
//Draw a circle on the center of the screen
circle(midx, midy, radius);
radius++;
//increase the radius of the circle
 gotoxy(30,1);
cout<<"Radius = "<<radius; //print the radius on the screen
delay(1000); //wait for one second
cleardevice(); //to clean the previous screen
}
closegraph(); //close the graphics driver
}
```

## The rectangle Function

This function is used to draw a rectangle on a specified position of the screen. Following is its general declaration:

```cpp
void far rectangle(int left, int top, int right, int bottom);
```

This function takes four arguments. The first and second arguments (left, top) specify the upper left corner of the rectangle while the third and fourth arguments (right, bottom) specify the lower right corner of the rectangle.

## The setlinestyle Function

This function is used to set the style, width, and thickness of a line. It sets the style of all the lines draw by the line, lineto, and rectangle functions etc. Following is its general declaration:

```cpp
void far setlinestyle(int linestyle, unsigned pattern, int thickness);
```

This function takes three arguments. The first argument linestyle specifies the style of the lines. There are five line style constant values that are defined in the compiler. Following is the list of line style constants:

| Line Style Constant | Value | Description |
|---|---|---|
| SOLID_LINE | 0 | Solid line |
| DOTTED_LINE | 1 | Dotted line |
| CENTER_LINE | 2 | Center line |
| DASHED_LINE | 3 | Dashed line |
| USERBIT_LINE | 4 | User defined line style |

The first argument of the setlinestyle function takes one of the above line style constants or its integer value at a time. The second argument pattern specifies a user-defined pattern, and the third argument thickness specifies the thickness of the line.

## Program # 9

Write a program that draws five lines of different styles.

### Program

```cpp
//include header files here
void main()
{
int gdriver = DETECT, gmode, userpat = 1, thickness = 1;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
setlinestyle(SOLID_LINE, userpat, thickness);
line(100, 100, 500, 100);
outtextxy(0, 95, "Solid Line");
setlinestyle(DOTTED_LINE, userpat, thickness);
line(100, 130, 500, 130);
outtextxy(0, 125, "Dotted Line");
setlinestyle(CENTER_LINE, userpat, thickness);
line(100, 160, 500, 160);
outtextxy(0, 155, "Center Line");
setlinestyle(DASHED_LINE, userpat, thickness);
line(100, 190, 500, 190);
outtextxy(0, 185, "Dashed Line");
setlinestyle(USERBIT_LINE, userpat, thickness);
line(100, 220, 500, 220);
outtextxy(0, 215, "Userbit Line");
closegraph();
}
```

## The setviewport Function

This function is used to create a viewport on the graphics screen. A viewport is a separate window in which we can display text, graphics animations, and images etc. We can create one or more viewports on the specified locations of the screen. The initial x and y coordinates of each viewport is (0,0). Following is its general declaration:

```cpp
void far setviewport(int left, int top, int right, int bottom, int clip);
```

The first and second arguments (left, top) specify the upper left corner while the third and fourth arguments (right, bottom) specify the lower right corner of the viewport. The last argument clip determines whether drawings are clipped (truncated) at the current viewport boundaries. If clip is non-zero then all the drawing will be clipped to the current viewport.

## The clearviewport Function

This function is used to erase or clear the current viewport and move the current position to the home window (0, 0) position. Following is its general declaration:

```cpp
void far clearviewport(void);
```

## Program # 10

Write a program that displays and blinks any text on a viewport.

### Program

```cpp
//include header files here
void main()
{
int gdriver = DETECT, gmode;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
outtextxy(200, 0, "I am outside from viewport");
while(!kbhit()) //press any key to exit program
{
setviewport(50, 50, 250, 60, 1); //create a viewport
outtextxy(0, 0, "I am within viewport"); //message on viewport
delay(1000);
clearviewport(); //clear the current viewport
delay(500);
}
closegraph(); //close the graphics driver
}
```

## The arc Function

This function is used to draw a circular arc on graphics screen. Following is its general declaration:

```cpp
void far arc(int x, int y, int start_angle, int end_angle, int radius);
```

This function takes five arguments. The first and second arguments x and y specify the horizontal and vertical positions of the arc, the third argument start_angle specifies the start angle, the fourth argument end_angle specifies the end angle, and the last argument radius specifies the radius of the arc.

## The ellipse Function

This function is used to draw an elliptical arc on graphics screen. Following is its general declaration:

```cpp
void far ellipse(int x, int y, int std_angle, int end_angle, int xradius,
int yradius);
```

This function takes six arguments. The first two arguments (x and y) specify the center of ellipse (position on the screen), the arguments std_angle and end_angle specify the starting and ending angles of the ellipse respectively, and the last two arguments xradius and yradius specify the horizontal and vertical axis of the ellipse respectively.

## The bar and bar3d Functions

These functions are used to draw 2-dimensional and 3-dimensional rectangular bars respectively. Following are the general declarations of these functions:

```cpp
void far bar(int left, int top, int right, int bottom);
void far bar3d(int left, int top, int right, int bottom, int depth,
int topflag);
```

The first and second arguments (left, top) specify the upper left corner, the third and fourth arguments (right, bottom) specify the lower right corner of the bar and bar3d functions, the fifth argument depth of bar3d function specifies the depth of the bar and the sixth argument topflag of bar3d specifies whether a 3-dimensional top is put on the bar or not.

## The setcolor Function

This function is used to set the current drawing color. There are different types of colors available in C++ programming language. Each color is assigned a unique integer value starts from 0 to 15. To set the drawing color, we give either the color name in capital letters or its integer value to the setcolor function as an argument. Following is its general declaration:

```cpp
void far setcolor(int color_name);
```

This function takes one argument color_name that specifies the name of the drawing color. Following is the list of the colors and their integer values:

| Color Name | Number | Color Name | Number |
|---|---|---|---|
| BLACK | 0 | LIGHTBLUE | 9 |
| BLUE | 1 | LIGHTGREEN | 10 |
| GREEN | 2 | LIGHTCYAN | 11 |
| CYAN | 3 | LIGHTRED | 12 |
| RED | 4 | LIGHTMAGENTA | 13 |
| MAGENTA | 5 | YELLOW | 14 |
| BROWN | 6 | WHITE | 15 |
| LIGHTGRAY | 7 | | |
| DARKGRAY | 8 | | |

## The getmaxcolor Function

This function returns the maximum color value that can be passed to the setcolor function for the current graphics driver and mode. It always returns 15, which is the number of white color. Following is its general declaration:

```cpp
int far getmaxcolor(void);
```

## The setbkcolor Function

This function is used to set the current background color. It takes the name of a color or its integer value as an argument and set the background color. Following is its general declaration:

```cpp
void far setbkcolor(int color_name);
```

## The setfillstyle Function

This function is used to set the current fill pattern and fill color. Following is its general declaration:

```cpp
void far setfillstyle(int pattern, int color);
```

This function takes two arguments. The first argument pattern specifies the fill style and the second argument color specifies the fill color name. The different types of fill styles are defined in the C++ compiler in “graphics.h” header file. These fill styles are shown in the following program.
