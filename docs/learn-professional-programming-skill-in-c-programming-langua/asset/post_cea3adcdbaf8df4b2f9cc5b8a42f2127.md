
```cpp
rectangle(8, 8, getmaxx() - 8, getmaxy() - 8); //draw inner
//rectangle
rectangle(9, 9, getmaxx() - 9, getmaxy() - 9); //draw inner
//rectangle
rectangle(10, 10, getmaxx() - 10, getmaxy() - 10); //draw inner
//rectangle
setcolor(getmaxcolor()); //set color for lower outer rectangle
//Draw the outer rectangle
rectangle(11, 11, getmaxx() - 11, getmaxy() - 11);
//create the top task bar
setfillstyle(SOLID_FILL, getmaxcolor());
rectangle(13, 13, 626, 30);
floodfill(14, 14, getmaxcolor());
//Write text on the top task bar
settextstyle(DEFAULT_FONT, HORIZ_DIR, 1);
setcolor(BLACK); //the text color will Black
outtextxy(15, 17, "Total time 30 Minutes");
outtextxy(245, 17, "Running Time");
outtextxy(362, 17, "Minutes");
outtextxy(455, 17, "Number of Moves");
//create the bottom task bar
setcolor(getmaxcolor()); //restore the White color
setfillstyle(SOLID_FILL, getmaxcolor());
rectangle(13,450, getmaxx()-13,466);
floodfill(15,461, WHITE);
settextstyle(DEFAULT_FONT, HORIZ_DIR, 1);
//Write text on the bottom task bar
setcolor(BLACK); //the text color will Black
outtextxy(15, 455, "Escape = Exit Game");
outtextxy(190, 455, "Space = Restart Game");
}
//A function that prints the information about programmer
void author_info()
{
int gd = DETECT, gm, i = 0;
initgraph(&gd,&gm, "c:\\tc\\bgi");
setcolor(LIGHTGRAY);
//draws two rectangles for border
rectangle(0, 0, getmaxx(), getmaxy());
setfillstyle(SOLID_FILL, MAGENTA);
rectangle(20, 20, getmaxx() - 20, getmaxy() - 20);
floodfill(10,10, LIGHTGRAY);
settextstyle(SANS_SERIF_FONT, HORIZ_DIR,1);
outtextxy(190, 455, "Press Enter Key To Continue");
setcolor(RED);
line(110, 100, 535, 100);
line(110, 105, 535, 105);
settextstyle(SMALL_FONT, HORIZ_DIR, 7);
setcolor(LIGHTRED);
outtextxy(26, 190, "Adalat Khan BCS From CECOS University Peshawar");
outtextxy(75, 220,"Master of Information Technology (MIT) From");
outtextxy(135, 250,"Gomal University Dera Ismail Khan");
outtextxy(180, 280,"E-Mail: adalatkn@gmail.com");
outtextxy(225, 310,"Cell#: 03339506113");
outtextxy(232, 340,"Dated: 29/07/2013");
while(!kbhit())
{
setcolor(i);
moveto(120,60);
settextstyle(TRIPLEX_FONT, HORIZ_DIR,4);
outtext("D"); delay(80); outtext("e"); delay(80);
outtext("s"); delay(80); outtext("i"); delay(80);
outtext("g"); delay(80); outtext("n"); delay(80);
outtext(" "); delay(80); outtext("A"); delay(80);
outtext("n"); delay(80); outtext("d"); delay(80);
outtext(" "); delay(80); outtext("P"); delay(80);
outtext("r"); delay(80); outtext("o"); delay(80);
outtext("g"); delay(80); outtext("r"); delay(80);
outtext("a"); delay(80); outtext("m"); delay(80);
outtext("e"); delay(80); outtext("d"); delay(80);
outtext(" "); delay(80); outtext("B"); delay(80);
outtext("y"); delay(80);
i++;
}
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
cout<<m;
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
if(kbhit())       //if any key is pressed
{
  ch = getch();
  switch(ch)
  {
  case 27:   //When Escape button is pressed
  closegraph();
  exit(0);
  case 32:   //when space bar is pressed
  ms = 0;    //refresh ms variable for new game
  m = 0;     //refresh m variable for new game
  moves = 0;
  check = 1;
  closegraph();   //close the graphics driver and mode
  main();     //call main function to start game again
  }   //end of switch
  }   //end of if
  }   //end of while
}   //end of function warning_msg()

//A function to clear the screen
void clear_screen()
{
  for(int i = 0; i <= 24; i++)
  {
    gotoxy(1, i);
    clreol();
    textbackground(BLACK);
  }   //end of for loop
}   //end of function clear_screen
```

## EXERCISE

### Program # 1:

Design a Game that displays zeros on the screen in the form of a two-dimensional array as shown in the following table:

| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

This game is operated by using the following procedures:

- 1) Allow users to hit the arrow keys.
- 2) When a user presses any arrow key then it will move the cursor from the plus sign of the table towards that position and will draw a line from the current cursor position until the user release the arrow key.
- 3) Computer randomly select one zero at a time and will change its color.
- 4) When computer select a zero then the user will move the cursor towards that selected zero and will touch it using the arrow keys.
- 5) After touching the selected zero, computer will select another zero and user will move the cursor towards that zero from the previous selected zero and will draw a line from the previous selected zero to the new selected zero.
- 6) This process continues until the user touches the entire zeros of the table.
- 7) During moving the cursor the user is not allow to touch another zero (previous selected zero or non selected zero) or any of the previous line or any border of the Game.
- 8) During moving the cursor if a user touches another zero, any previous line, or any border of the game then one life of the user will lose.
- 9) The user is allowed only to touch another zero, any previous line or any border of the Game two times.
- 10) If a user touches any other zero, any previous line, or any border of the Game at the third times then the Game will be terminated and the current user will loss the Game.
- 11) If a user don't touch any other zero or any of the previous line or any border of the Game and touched the entire zeros according to the computer instructions then the user will win the Game.
- 12) When a user wins the Game then the computer will ask name of the current user and stores it in the memory.
- 13) During each entry sort the user names according to the obtained numbers of the users.
- 14) When a user win the Game in very less time then the name of that user will appear at the top of the users list.

### Program # 2:

Write a program that displays the diagram of OR Gate, show its functionality by graphical representation, and draw its truth table. Design the program in such a way that it automatically generates the truth table.

### Program # 3:

Write a program that displays the diagram of AND Gate, show its functionality by graphical representation, and draw its truth table. Design the program in such a way that it automatically generates the truth table.

### Program # 4:

Write a program that displays the diagram of RS Flip Flops, show its function by graphical representation, and draw its truth table.

### Program # 5:

Develop a screen saver in C++ Graphics. Following are the details of the screen saver:

Display the system time, makes it regular watch, and after each 10 seconds changes the location of the watch randomly on the screen.

Repeat this process continuously until we press any key from the keyboard.

### Program # 6:

Write a program that displays a single circle on the screen and moves it from left side to the right side on the screen, display a second circle on the screen and moves it from right to the left. When these circles collide with each other then change their directions and move them in reverse directions. Now display a third circle and move it from bottom to the top. When the third circle collides with the previous two circles then disappear the entire circles. The program should be designed in such a way that it will repeat the above process continuously until we press the escape button.
