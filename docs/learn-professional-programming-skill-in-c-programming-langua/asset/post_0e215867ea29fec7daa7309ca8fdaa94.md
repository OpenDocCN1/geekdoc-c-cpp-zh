
## Program # 15

Write a program that displays a vertical menu on the graphics screen and operates it using the Up, Down, and enter keys. When we press the Up arrow key then the control moves to the previous item of the menu, when we press the Down arrow key then the control moves to the next item of the menu, when we press the escape key then the program terminates or exit and when we press the enter key then the program displays a message on the screen about the selected menu item.

## Program

```
hpos = (hpos > 0) ? -hpos : max_item-1;
break;
case 77: //for right arrow key
hpos = (hpos < max_item-1) ? ++hpos : 0;
break;
case 27: //for escape
exit(0);
break;
case 13: //for enter key
gotoxy(5,12);
cout<<"You have selected "<<hmenu[hpos]<<" option";
break;
} //end of switch
} //end of if
} //end of while(1)
} //end of main
```

```
//include header files here
void main()
{
int max_item = 6, vpos = 0, row = 30, i;
int gdriver = DETECT, gmode, ch;
char *vmenu[] = {"Open", "Save", "Save As", "Print Preview",
"Print", "Exit"};
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
rectangle(10, 10, getmaxx() - 10, getmaxy() - 10);
while(1)
{
rectangle(20,20,170,200); //Draw rectangle around menu items
rectangle(24,24,166,195); //Draw second rectangle around
//menu items
for(i = 0; i <= max_item-1; i++)
{
if(i == vpos)
{
setcolor(GREEN);
settextstyle(TRIPLEX_FONT, HORIZ_DIR, 1);
outtextxy(30, row, vmenu[i]);
row = row + textheight(vmenu[i]) + 10 ;
setcolor(WHITE);
}
//end of for loop
row = 30;
if(kbhit( ))
{
ch = getch();
switch(ch)
{
case 72: //for up arrow key
vpos = (vpos > 0) ? --vpos : max_item-1;
break;
case 80: //for down arrow key
vpos = (vpos < max_item-1) ? ++vpos : 0;
break;
case 13:
//this code is for to clear the previous message
for(i = 20; i <= 60; i++)
{
gotoxy(i, 15);
cout<<" ";
}
gotoxy(20,15); //Now display new message
cout<<"You have selected "<<vmenu[vpos]<<" option";
break;
case 27: //for escape
exit(0);
}
} //end of switch
} //end of if
} //end of while(1)
} //end of main
```

## Program # 16

Write a program that reads a single key from the keyboard and
returns its scan code.

## Program

```
#include<iostream.h>
#include<conio.h>
#include<stdlib.h>
void main()
{
int ch;
clrscr();
cout<<"Press any key\n";
cout<<"Press Escape button twice to exit program";
_setcursortype(_NOCURSOR); //hide the mouse pointer
while(1)
{
if(kbhit())
{
ch = getch();
gotoxy(32, 11);
cout<<"scan code = ";
gotoxy(44, 11);
clreol(); //clear the end of line
cout<<ch;
switch(ch)
{
case 27: //press escape button to exit
getch();
exit(0);
} //end of switch
} //end of if
} //end of while
} //end of main function
```

## Program # 17

Develop a puzzle game that contains 15 integer numbers. These numbers are displayed in a two-dimensional table as shown below:

| 1 | 4 | 15 | 7 |
|---|---|---|---|
| 8 | 10 | 2 | 11 |
| 14 | 3 | 6 | 13 |
| 12 | 9 | 5 | |

The table contains total 16 cells. In 15 cells the integer numbers are displayed and one cell is a blank. Allow users to strike the arrow keys (Up, Down, Left, and Right) to move the values of the table from one cell to another cell using the blank space. This game works on the following procedure:

- 1. If a user strikes the right arrow key then 5 moves to the blank cell and the blank cell moves to the left i.e. to the position of value 5.
- 2. If a user strikes the down arrow key then 13 moves to the blank cell and the blank cell moves to the position of 13.
- 3. If a user strikes the left arrow key or up arrow key then no action is performed.
- 4. The user would continue striking the arrow keys until the table become sort in ascending order.
- 5. Use a counter variable to count the number of moves.
- 6. The total time for this game is 30 minutes. Use a variable to count the number of minutes. When a user successfully completed the sorting process within 30 minutes then the user will win the game, otherwise the user will be considered fail.
- 7. If a user successfully completed the sorting process within a minimum time and minimum number of moves then that user will be considered outstanding user, the second user will be considered excellent user and so on.

## Program

```
#include<iostream.h>
#include<conio.h>
#include<graphics.h>
#include<string.h>
#include<stdlib.h>
#include<dos.h>
//Define functions prototypes
void interface(void);
void author_info(void);
void calculate_time();
void warning_msg(void);
void clear_screen(void);
//Define global variables
int ms = 0, m = 0, ch, moves = 0, check = 0;
void main()
{
//call function author_info to print information about author
if(check == 0)
author_info(); //if check = 0 then call author_info
int gd = DETECT, gm, row = 0, col = 10;
int r = 3, c = 3;
char *temp;
char *game[4][4] = {{"1", "4", "15", "7"},{"8","10","2","11"},
{"14","3","6","13"},{"12","9","5",""}};
//initialize graphics driver and graphics mode
initgraph(&gd, &gm, "C:\\tc\\bgi");
//call function interface() to create the boundary region of the
//game
interface();
while(1)
{
gotoxy(73,2);
cout<<moves; //display number of moves
//call function calculate_time() to calculate the running time
calculate_time();
//create a viewport and boxes to display array
setviewport(180,150,380,280,1);
rectangle(0,0,185,120);
line(0, 27, 185, 27); //to draw the first row line
line(0, 57, 185, 57); //to draw the second row line
line(0, 90, 185, 90); //to draw the third row line
line(45, 0, 45, 120);
line(90, 0, 90, 120);
line(140, 0, 140, 120);
for(int i = 0; i <= 3; i++)
{
for(int j = 0; j <= 3; j++)
{
setcolor(WHITE);
settextstyle(TRIPLEX_FONT, HORIZ_DIR, 1);
outtextxy(col, row, game[i][j]);
col = col + 50;
} //end of for loop
row = row + 30;
col = 10; //restore the initial column
row = row + 1;
}
row = 0; //restore the initial row
col = 10; //restore the initial column
if(kbhit()) //check if a key is pressed
{
ch = getch();
switch(ch)
{
//When space bar is pressed then the game will be refreshed
case 32:
ms = 0; //refresh ms variable for new game
m = 0; //Refresh m variable for new game
moves = 0;
check = 1;
closegraph(); //close the graphics driver and mode
main(); //call main function to start the game again
case 27: //When Escape button is pressed
closegraph(); //close the graphics driver and mode
exit(0); //Exit the game
case 72: //When Up Arrow Key is pressed
if(r < 3)
if(strcmp(game[r][c], " ") == 0)
{
temp = game[r][c];
game[r][c] = game[r + 1][c];
game[r + 1][c] = temp;
moves++; //calculate number of moves
r = r + 1;
clearviewport(); //clear the previous contents
}
break;
case 80: //When Down Arrow Key is pressed
if(r > 0)
if(strcmp(game[r][c], " ") == 0)
{
temp = game[r][c];
game[r][c] = game[r - 1][c];
game[r - 1][c] = temp;
moves++; //calculate number of moves
r = r - 1;
clearviewport(); //clear the previous contents
}
break;
case 75: //When Left Arrow Key is pressed
if(c < 3)
if(strcmp(game[r][c], " ") == 0)
{
temp = game[r][c];
game[r][c] = game[r][c + 1];
game[r][c + 1] = temp;
moves++; //calculate number of moves
c = c + 1;
clearviewport(); //clear the previous contents
}
break;
case 77: //When Right Arrow Key is pressed
if(c > 0)
if(strcmp(game[r][c]," ")== 0)
{
temp = game[r][c];
game[r][c] = game[r][c - 1];
game[r][c - 1] = temp;
moves++; //Calculate number of moves
c = c - 1;
clearviewport(); //Clear the previous contents
}
break;
} //end of switch
} //end of if
} //end of while
} //end of main()

//A function to create the boundaries and task bars
void interface()
{
//Draw the border around the screen using rectangles
setcolor(getmaxcolor()); //set the color for upper outer rectangle
//Draw outer rectangle
rectangle(0, 0, getmaxx(), getmaxy());
setcolor(LIGHTBLUE);
rectangle(1, 1, getmaxx() - 1, getmaxy() - 1); //draw inner
//rectangle
rectangle(2, 2, getmaxx() - 2, getmaxy() - 2); //draw inner
//rectangle
rectangle(3, 3, getmaxx() - 3, getmaxy() - 3); //draw inner
//rectangle
rectangle(4, 4, getmaxx() - 4, getmaxy() - 4); //draw inner
//rectangle
rectangle(5, 5, getmaxx() - 5, getmaxy() - 5); //draw inner
//rectangle
rectangle(6, 6, getmaxx() - 6, getmaxy() - 6); //draw inner
//rectangle
rectangle(7, 7, getmaxx() - 7, getmaxy() - 7); //draw inner
//rectangle
}
```
