
56 closegraph();
57 return 0;
58 }

## Screenshot

![](img/3d14756609e8eafda95ec23c7624d706_739_0.png)

Program E-6 | A program that illustrates n-gon drawing

## E.5.1 Drawing Rosettes

A rosette is an n-gon with each vertex joined to every other vertex. Rosettes can be easily drawn by drawing n n-gons and connecting each vertex to every other vertex. Program E.7 presents rosette drawing.

| Line | Prog E.7.c | Output window |
|---|---|---|
| 1 | //Drawing rosettes | |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<math.h> | |
| 5 | #include<graphics.h> | |
| 6 | #define PI 3.14159265 | |
| 7 | struct point | |
| 8 | { | |
| 9 | int x; | |
| 10 | int y; | |
| 11 | }; | |
| 12 | typedef struct point POINT; | |
| 13 | rosette(int R, int n, int xc, int yc) | |
| 14 | { | |
| 15 | POINT pts[30]; | |
| 16 | int i, j; | |
| 17 | for(i=0;i<n;++i) | |
| 18 | { pts[i].x=R*cos(2*PI*i/n)+xc; | |
| 19 | pts[i].y=R*sin(2*PI*i/n)+yc; | |
| 20 | } | |
| 21 | for(i=0;i<n;++i) | |
| 22 | for(j=i+1; j<n; j++) | |
| 23 | { | |
| 24 | moveto(pts[i].x, pts[i].y); | |
| 25 | | |
| 26 | lineto(pts[j].x, pts[j].y); | |
| 27 | } | |
| 28 | } | |
| 29 | main() | |
| 30 | { | |
| 31 | int gdriver=DETECT, gmode, errcode; | |
| 32 | initgraph(&gdriver, &gmode, "d:\\tc\\bgi"); | |
| 33 | errcode=graphresult(); | |
| 34 | if(errcode!=0) | |
| 35 | { | |
| 36 | printf("Graphics error: %s\n", grapherrormsg(errcode)); | |
| 37 | printf("Cannot continue. Press any key to terminate"); | |
| 38 | getch(); | |
| 39 | exit(1); | |
| 40 | } | |
| 41 | settextstyle(DEFAULT_FONT, 0, 0); | |
| 42 | rosette(40, 5, 100, 200); | |
| 43 | outtextxy(30, 250, "5-Rosette: size 40"); | |
| 44 | rosette(60, 11, 250, 200); | |
| 45 | outtextxy(180, 270, "11-Rosette: size 60"); | |
| 46 | rosette(120, 21, 480, 200); | |
| 47 | outtextxy(420, 330, "21-Rosette: size 120"); | |
| 48 | getch(); | |
| 49 | closegraph(); | |
| 50 | return 0; | |
| 51 | } | |
| | Screenshot | |

![](img/3d14756609e8eafda95ec23c7624d706_740_0.png)

Program E.7 | A program that illustrates rosette drawing

## E.5.2 Swirling Polygons

Interesting patterns can be drawn by swirling polygons. Program E.8 illustrates pattern generation by polygon swirling.

| Line | Prog E.8.c | Output window |
|---|---|---|
| 1 | //Swirling polygons | |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<math.h> | |
| 5 | #include<graphics.h> | |
| 6 | #define PI 3.14159265 | |
| 7 | swirlingpoly(int n, float xc, float yc, float R, float range) | |
| 8 | { | |
| 9 | double angle=range*PI/180; | |
| 10 | double angleinc=2*PI/n; | |
| 11 | int i; | |
| 12 | moveto(R*cos(angle)+xc, R*sin(angle)+yc); | |
| 13 | for(i=0; i<=n; ++i) | |
| 14 | { | |
| 15 | angle+=angleinc; | |
| 16 | lineto(R*cos(angle)+xc, R*sin(angle)+yc); | |
| 17 | } | |
| 18 | } | |
| 19 | main() | |
| 20 | { | |
| 21 | int gdriver=DETECT, gmode, errcode; | |
| 22 | int i; | |
| 23 | initgraph(&gdriver, &gmode, "d:\\tc\\bgi"); | |
| 24 | errcode=graphresult(); | |
| 25 | if(errcode!=0) | |
| 26 | { | |
| 27 | printf("Graphics error: %s\n", grapherrormsg(errcode)); | |
| 28 | printf("Cannot continue. Press any key to terminate"); | |
| 29 | getch(); | |
| 30 | exit(1); | |
| 31 | } | |
| 32 | for(i=0; i<=50; i++) | |
| 33 | swirlingpoly(6,180,200,3*i,3*i*2); | |
| 34 | outtextxy(100, 360, "Swirling Hexagon"); | |
| 35 | for(i=0;i<=50; i++) | |
| 36 | swirlingpoly(8,480,200, i,3*i*2); | |
| 37 | outtextxy(410, 360, "Swirling Octagon"); | |
| 38 | getch(); | |
| 39 | closegraph(); | |
| 40 | return 0; | |
| 41 | } | |

## E.6 Motif and Tiling

Laying copies of the same pattern side by side to cover the region is called tiling. The pattern that is replicated and copied at different positions is known as a motif. Program E.9 illustrates tiling.

| Line | Prog E.9.c | Output window |
| :--- | :--- | :--- |
| 1 | //Motif and Tiling | |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<graphics.h> | |
| 5 | motif(int x,int y,int size) | |
| 6 | { | |
| 7 | rectangle(x,y,x+size,y+size); | |
| 8 | arc(x, y, 0, 90, size); | |
| 9 | arc(x+size, y+size, 90, 180, size); | |
| 10 | arc(x+size, y+size, 180, 270, size); | |
| 11 | arc(x, y, 270, 360, size); | |
| 12 | } | |
| 13 | main() | |
| 14 | { | |
| 15 | int gdriver=DETECT, gmode, errcode; | |
| 16 | int i, j, initial=150, yinitial=150; | |
| 17 | int rows=3, cols=5, size=60; | |
| 18 | initgraph(&gdriver, &gmode, "d:\\tc\\bgi"); | |
| 19 | errcode=graphresult(); | |
| 20 | if(errcode!=0) | |
| 21 | { | |
| 22 | printf("Graphics error: %s\n", grapherrormsg(errcode)); | |
| 23 | printf("Cannot continue. Press any key to terminate"); | |
| 24 | getch(); | |
| 25 | exit(0); | |
| 26 | } | |
| 27 | } | |
| 28 | motif(30,30,50); | |
| 29 | outtextxy(35,65, "Motif"); | |
| 30 | /* Tiling | |
| 31 | for(i=0;i<rows;i++) | |
| 32 | { | |
| 33 | xinitial=200; | |
| 34 | for(j=0;j<cols;j++) | |
| 35 | { | |
| 36 | motif(xinitial+size,yinitial+size); | |
| 37 | xinitial=xinitial+size; | |
| 38 | } | |
| 39 | yinitial=yinitial+size; | |
| 40 | } | |
| 41 | outtextxy(320,335, "Tiling"); | |
| 42 | getch(); | |
| 43 | closegraph(); | |
| 44 | return 0; | |
| 45 | } | |

## Screenshot

![](img/3d14756609e8eafda95ec23c7624d706_743_0.png)

## E.7 Viewport and clipping

A viewport specifies a rectangular area on a display device for graphical output. The viewport can be set by using the function setviewport. The prototype of the function setviewport is void setviewport(int left, int top, int right, int bottom, int clip). The important points about the function setviewport are as follows:

- 1. The function setviewport establishes a new viewport for the graphical output.
- 2. The viewport’s coordinates are given in absolute screen coordinates by (left, top) and (right, bottom).
- 3. The function setviewport sets the CP to (0,0) in the viewport.
- 4. The parameter clip determines whether the drawings are clipped at the current viewport boundaries. If it is a non-zero value, all the drawings will be clipped against the current viewport boundaries.
- 5. If the function setviewport is not used to change the view settings, the entire screen area is the default viewport.
- 6. If invalid input is passed to the function setviewport, the function graphresult returns -11 and the current view settings remain unchanged.

Program E.10 illustrates the use of the function setviewport for viewport setting.

| Line | Prog E.10.c | Output window |
| :--- | :--- | :--- |
| 1 | //Setting viewport | |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<math.h> | |
| 5 | #include<graphics.h> | |
| 6 | #define PI 3.14159265 | |
| 7 | #define CLIP_ON 1 | |
| 8 | swirlingpoly(int n, float xc, float yc, float R, float angle) | |
| 9 | { | |
| 10 | double angle_radian = PI/180; | |
| 11 | double angle2=2*PI/n; | |
| 12 | int t; | |
| 13 | moveto(R*cos(angle)+xc, R*sin(angle)+yc); | |
| 14 | for(t=0; t<=n; t++) | |
| 15 | { | |
| 16 | angle+=angle2; | |
| 17 | lineto(R*cos(angle)+xc, R*sin(angle)+yc); | |
| 18 | } | |
| 19 | } | |
| 20 | main() | |
| 21 | { | |
| 22 | int gdriver=DETECT, gmode, errcode; | |
| 23 | int t; | |
| 24 | initgraph(&gdriver, &gmode, "d:\\tc\\bgi"); | |
| 25 | errcode=graphresult(); | |
| 26 | if(errcode!=0) | |
| 27 | { | |
| 28 | printf("Graphics error: %s\n", grapherrormsg(errcode)); | |
| 29 | printf("Cannot continue. Press any key to terminate"); | |
| 30 | getch(); | |
| 31 | exit(0); | |
| 32 | } | |
| 33 | setviewport(200, 100, 400, 300, CLIP_ON); | |
| 34 | for(i=1; i<=100; i++) | |
| 35 | { | |
| 36 | swirlingpoly(9, 100, 100, i*2, i*5); | |
| 37 | getch(); | |
| 38 | } | |
| 39 | closegraph(); | |
| 40 | return 0; | |
| 41 | } | |

![](img/3d14756609e8eafda95ec23c7624d706_745_0.png)

Program E.10 | A program that illustrates the use of the function setviewport for making viewport settings

## Appendix F

### ANSWERS TO TEST YOURSELF QUESTIONS

### Chapter 1: Data Types, Variables and Constants

- 1. a. Dennis Ritchie; b. letter or an underscore; c. data type; d. definition; e. l-value; f. modifiable l (ell); g. const; h. escape sequences; i. string; j. double; k. functions; l. semicolon; m. format specifiers, format string; n. sizeof; o. l-value.

- 2. a. True.
- b. True.
- c. True.
- d. False. Comments are to increase the readability of the program. They are not processed by the compiler.
- e. True.
- f. False. It is an example of shorthand declaration.
- g. False. Type modifier modifies the base type to yield a new type.
- h. False. Constants do not have a modifiable l-value. In general, we say that constants do not have an l-value and have only r-value.
- i. True. A character constant can have two characters enclosed within single quotes e.g. '\n', '\t', etc.
- j. False. The function scanf can read more than one value at a time.

- 3. a. Valid; b. Valid; c. Valid; d. Valid; e. Invalid. + is a special character and cannot be a part of an identifier.; f. Valid; g. Invalid. An identifier name cannot start with a digit.; h. Valid; i. Invalid. && is a special character and cannot be a part of an identifier.; j. Valid; k. Invalid.
