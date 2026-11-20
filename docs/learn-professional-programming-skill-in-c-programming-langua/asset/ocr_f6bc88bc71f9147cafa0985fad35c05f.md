```
r.x.ax = 0x00;
if(int86(0x33, &r, &r) == 0)
{
perror("Error: Mouse not loaded");
exit(1);
}
r.x.ax = 0x01;
int86(0x33, &r, &r); //display the mouse pointer on the screen
r.x.ax = 0x07; //to restrict the horizontal motion of mouse
r.x.cx = 100; //initial value of horizontal position
r.x.dx = getmaxx() - 100; //final value of horizontal position
int86(0x33, &r, &r);
r.x.ax = 0x08; //to restrict the vertical motion of mouse
r.x.cx = 100; //initial value of vertical position
r.x.dx = getmaxy() - 100; //final value of vertical position
int86(0x33, &r, &r);
}
```

# Program # 7

Write a program that displays the mouse pointer on the start of the screen i.e. on (0 row and 0 column) using the Pseudo variables and geninterrupt function.

# Program

```
//include header files here
void main()
{
int gd = DETECT, gm, ret;
initgraph(&gd, &gm, "C:\\tc\\bgi");
_AX = 0x01; //service number to load the mouse pointer
geninterrupt(0x33); //generate interrupt to display mouse
//pointer
_AX = 0x04; //service number to set the mouse pointer
_CX = 0; //set the horizontal position of mouse
_DX = 0; //set the vertical position of mouse
geninterrupt(0x33); //set the mouse pointer on position (0, 0)
getch();
}
```