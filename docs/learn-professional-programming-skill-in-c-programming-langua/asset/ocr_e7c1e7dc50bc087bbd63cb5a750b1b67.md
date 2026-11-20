# The graphics.h Header File

This header file contains various types of built-in functions that are used to develop the DOS based applications or programs. Following is the details of the important and most useful functions of the graphics.h header file:

| initgraph | graphresult | grapherrormsg | closegraph |
|---|---|---|---|
| restoretcrtmode | getgraphmode | setgraphmode | getmodename |
| cleardevice | getmaxx | getmaxy | getx |
| gety | moveto | outtext | outtextxy |
| settextstyle | textheight | textwidth | settextjustify |
| line | lineto | circle | rectangle |
| setlinestyle | setviewport | clearviewport | arc |
| ellipse | bar | bar3d | setcolor |
| getmaxcolor | setbkcolor | setfillstyle | floodfill |
| getimage | putimage | imagesize | |

# The initgraph Function

This function is used to initialize the graphics driver and switch the system from current text mode to the graphics mode because each C++ DOS based graphics program requires a driver and graphics mode. The C++ DOS based graphics programs always start from this function to initializes the graphics driver and switches the screen from text mode to the graphics mode. Following is the general declaration of this function:

```
void far initgraph(int far *Gdriver, int far *Gmode, char far *Gdriver_path);
```

This function takes three arguments Gdriver, Gmode, and Gdriver_path. Following is the details of these arguments:

# Gdriver

This argument specifies the address of the graphics driver. It takes 11 constant values that are defined already in the compiler. These constant values are DETECT, CGA, MCGA, EGA, EGA64,