
## Program # 11

Write a program that fills a bar3d using the different fill styles.

### Program

```
//include header files here

char *fname[] = {"EMPTY_FILL", "SOLID_FILL",
"LINE_FILL",
"LTSLASH_FILL", "SLASH_FILL",
"BKSLASH_FILL","LTBKSLASH_FILL",
"HATCH_FILL", "XHATCH_FILL",
"INTERLEAVE_FILL", "WIDE_DOT_FILL",
"CLOSE_DOT_FILL","USER_FILL"};

void main()
{
int gdriver = DETECT, gmode, style, midx, midy;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
//Divide the maximum x coordinates by 2
midx = getmaxx() / 2;
//Divide the maximum y coordinates by 2
midy = getmaxy() / 2;
for (style = EMPTY_FILL; style < USER_FILL; style++)
{
setfillstyle(style, RED);
bar3d(0, 0, midx-10, midy,0,0);
outtextxy(midx, midy, fname[style]); //to display a text
getch();
cleardevice(); //clean the previous screen
}
closegraph(); //close the graphics driver
}
```

## The floodfill Function

This function is used to fill an enclosed area with the current fill style and the current fill color. Following is its general declaration:

```
void far floodfill(int x, int y, int border_color);
```

This function takes three arguments. The first and second arguments (x, y) specify the initial horizontal and vertical boundaries of an enclosed area in pixels respectively. If we want to fill an enclosed area, we must give the inside horizontal and vertical positions of that area to x and y arguments respectively. The third argument border_color specifies the border color of enclosed area.

## Program # 12

Write a program that fills a rectangle with a current fill pattern and current color.

```
#include <graphics.h>
#include <conio.h>
void main()
{
int gdriver = DETECT, gmode;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
setfillstyle(SOLID_FILL, RED); //Fill with red color
rectangle(50, 50, getmaxx() - 50, getmaxy() - 50);
circle(getmaxx() / 2, getmaxy() / 2, 50);
getch(); //press any key to fill rectangle
floodfill(51, 51, getmaxcolor()); //fill rectangle
getch();
closegraph();
}
```

## The getimage Function

This function is used to copy a bit image of the specify region from the screen and saves it into the memory. If we want to save a bit image in memory then first we calculate the rectangular boundary region around that image and then we allocate memory space for the calculated boundary region using any dynamic memory allocation function such as malloc, calloc or other dynamic memory allocation functions. Following is the general declaration of this function:

```
void far getimage(int left, int top, int right, int bottom,
void far *buff);
```

This function takes five arguments. The first four arguments (left, top, right, and bottom) define the rectangular screen area from where the image is to be copied into the memory. The last argument *buff specifies the allocated memory area where the image is to be stored.

## The putimage Function

This function is used to display a bit image previously saved with the getimage function back on the screen. Following is its general declaration:

```
void far putimage(int left, int top, void far *bitmap, int op);
```

This function takes four arguments. The first and the second arguments (left, top) specify the upper left corner of the image, the third argument *bitmap specifies an area in the memory where the bit image is stored, and the last argument op specifies a combination operator that controls how the color for each destination pixel on screen is computed based on the pixel already on screen and the corresponding source pixels in memory. This argument takes one of the following constant values:

| Constant | Value |
| :--- | :--- |
| COPY_PUT | 0 |
| XOR_PUT | 1 |
| OR_PUT | 2 |
| AND_PUT | 3 |
| NOT_PUT | 4 |

## The imagesize Function

This function is used to determine the size of the memory area required to store an image. It calculates the rectangular boundary region around an image we want to store in the memory. To calculate the boundary region around an image we must put the left, top, right, and bottom coordinates of that area where the image is located. This function returns the size of the calculated area in bytes. Following is its general declaration:

```
unsigned far imagesize(int left, int top, int right, int bottom);
```

This function takes four arguments left, top, right, and bottom that specify the rectangular screen area where the image is located.

The following programs are the C++ graphics logical programs that use and demonstrate different graphics functions:

## Program # 13

Write a program that animates a circle on the screen with the help of the arrow keys in such a way that when we press the left arrow key then the circle moves towards the left side of the screen, when we press the right arrow key then the circle moves towards the right side of the screen, when we press the Up arrow key then the circle moves towards the upward direction of the screen, and when we press the Down arrow key then the circle moves towards the down position of the screen.

### Program

```
//include header files
void main()
{
int gdriver = DETECT, gmode, area, maxx, maxy, xpos, ypos;
int i, ch;
char *buff;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
maxx = getmaxx(); //get the maximum x screen coordinates
maxy = getmaxy(); //get the maximum y screen coordinates
rectangle(0, 0, maxx, maxy);
setfillstyle(SOLID_FILL, LIGHTBLUE);
circle(maxx/2, maxy - 60, 12);
floodfill(maxx/2, maxy - 60, WHITE);
//allocate memory for storing the image of the circle
area = imagesize(maxx/2-15, maxy-80, maxx/2 + 12, maxy-30);
buff = (char *) malloc(area);
if(buff == NULL)
{
cout<<"Insufficient memory";
cout<<"Press any key to exit";
getch();
exit(1);
}
//store the image of the ball on allocated memory
getimage(maxx/2-15, maxy-80, maxx/2+12, maxy-30, buff);
//store the current position of the circle
xpos = maxx/2 - 15; //to store the horizontal position
ypos = maxy - 80; //to store the vertical position
while(1)
{
if(kbhit())
{
ch = getch();
switch(ch)
{
case 72: //when press Up arrow key
putimage(xpos, ypos, buff, XOR_PUT);
if(ypos > 10)
{
ypos = ypos - 5;
putimage(xpos, ypos, buff, XOR_PUT);
}
else
{
ypos = maxy - 35;
putimage(xpos, ypos, buff, XOR_PUT);
}
break;
case 75: //when left arrow key is press
putimage(xpos, ypos, buff, XOR_PUT);
if(xpos > 0)
{
xpos = xpos - 5;
putimage(xpos, ypos, buff, XOR_PUT);
}
else
{
xpos = maxx - 30;
putimage(xpos, ypos, buff, XOR_PUT);
}
break;
case 77: //when right arrow key is press
putimage(xpos, ypos, buff, XOR_PUT);
if(xpos < maxx - 30)
{
xpos = xpos + 5;
putimage(xpos, ypos, buff, XOR_PUT);
}
else
{
xpos = 0;
putimage(xpos, ypos, buff, XOR_PUT);
}
break;
case 80: //when down arrow key is press
putimage(xpos, ypos, buff, XOR_PUT);
if(ypos < maxy - 35)
{
ypos = ypos + 5;
putimage(xpos, ypos, buff, XOR_PUT);
}
else
{
ypos = 0;
putimage(xpos, ypos, buff, XOR_PUT);
}
break;
case 27:
exit(0);
} //end of switch
} //end of if kbhit()
} //end of while(1)
free(buff);
closegraph();
}
```

## Program # 14

Write a program that displays a horizontal menu on the graphics screen and operates it using the left, right, and enter keys. When we press the left arrow key then the control moves to the previous item of the menu, when we press the right arrow key then the control moves to the next item of the menu, when we press the escape key then the program terminates or exit and when we press the enter key then the program displays a message on the screen about the selected menu item.

### Program

```
//include header files here
void main()
{
int max_item = 6, hpos = 0, c = 20, i;
int gdriver = DETECT, gmode, ch;
char *hmenu[] = {"File", "Edit", "View", "Tools", "Help",
"Exit"};
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
rectangle(10, 10, getmaxx() - 10, getmaxy() - 10);
while(1)
{
for(i = 0; i <= max_item-1; i++)
{
if(i == hpos)
setcolor(GREEN);
settextstyle(TRIPLEX_FONT, HORIZ_DIR, 2);
outtextxy(c, 20, hmenu[i]);
c = c + textwidth(hmenu[i]) + 20;
setcolor(WHITE);
}
//end of for loop
c = 20;
if(kbhit())
{
ch = getch();
switch(ch)
{
case 75: //for left arrow key
```
