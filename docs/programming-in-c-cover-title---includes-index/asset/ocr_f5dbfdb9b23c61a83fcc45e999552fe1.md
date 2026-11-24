| Line | Prog E.7.c | Output window |
|---|---|---|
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

![](bbox=[0.07, 0.58, 0.93, 0.88])

Program E.7 | A program that illustrates rosette drawing