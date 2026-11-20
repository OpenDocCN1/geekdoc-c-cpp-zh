```
```cpp
//Press Enter key to clean the information screen
getch();
//Call function clear_screen() to clear the screen
clear_screen(); //function call
closegraph();
} //end of function author_info

//A function to calculate the running time
void calculate_time()
{
ms++;
if(ms == 10000)
m++;
if(m > 30)
{
//call function to display warning message when time over
warning_msg();
}
gotoxy(44,2);
cout<<<m;
if(ms == 10000)
ms = 0;
} //end of function calculate_time

//A function to display warning message when time over
void warning_msg()
{
//clear the previous graphics screen
restorecrtmode(); //switch graphics mode into text mode
//restore the graphics mode again
setgraphmode(getgraphmode());
settextstyle(SMALL_FONT, HORIZ_DIR,8);
outtextxy(200, 200, "The time is over");
//call function interface to stay the interface of game
interface(); //function call
while(1)
{
```
```