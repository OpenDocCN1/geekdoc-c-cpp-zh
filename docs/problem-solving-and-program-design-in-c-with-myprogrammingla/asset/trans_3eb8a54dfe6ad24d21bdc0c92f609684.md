

## 背景色和前景色

在图形模式下，计算机会连续用 16 种颜色之一显示所有像素。显示像素时使用的默认颜色称为背景色。因此，您的初始显示窗口看起来是空的，因为所有像素都以**背景色**显示。当您绘制线条或图形时，其中的像素会凸显出来，因为它们被更改为**前景色**。黑色和白色分别是背景色和前景色的默认值。语句

```
setbkcolor(GREEN); /* GREEN is the background color. */
setcolor(RED); /* RED is the foreground color. */
```

将背景色重置为 GREEN，前景色重置为 RED，其中 GREEN 和 RED 是在 graphics.h 中定义的颜色常量。您可以从表 3.2 所示列表中选择一个颜色常量，使用常量名称或其数值作为参数（例如，RED 或 4）。一旦更改前景色或背景色，它将保留新值，直到您再次更改它。

| 术语 | 定义 |
| :--- | :--- |
| background color | 显示窗口中所有像素的默认颜色 |
| foreground color | 显示窗口中属于图形对象的像素的新颜色 |

## 绘制矩形

我们使用函数 rectangle 在窗口中绘制矩形。语句 rectangle(x1, y1, x2, y2); 绘制一个矩形，其一条对角线的端点为 (x1, y1) 和 (x2, y2)。

### 示例 3.7

图 3.29 中的程序绘制了一栋房子（图 3.30）。程序首先定义房子的角点，屋顶是一对在点 (x2, y2) 处相交的直线。第一次调用 rectangle 绘制房子的其余部分，第二次调用 rectangle 绘制门。我们在大小为 640 × 500 的窗口中绘制了房子，窗口左上角位于屏幕上的点 (100, 50)。

图 3.29 绘制房屋

```
/* Draws a house */

#include <graphics.h>

int
main(void)
{
    initwindow(640, 500,
               "House - press a key to close", 100, 50);

/* Define corners of house */
    int x1 = 100; int y1 = 200;        /* top-left corner */
    int x2 = 300; int y2 = 100;        /* roof peak */
    int x3 = 500; int y3 = 200;        /* top-right corner */
    int x4 = 500; int y4 = 400;        /* bottom-right corner */
    int x5 = 325; int y5 = 400; /* bottom-right corner of door */
    int x6 = 275; int y6 = 325; /* top-left corner of door */

/* Draw roof. */
    line(x1, y1, x2, y2); /* Draw line from (x1, y1) to (x2, y2) */
    line(x2, y2, x3, y3); /* Draw line from (x2, y2) to (x3, y3) */

/* Draw rest of house. */
    rectangle(x1, y1, x4, y4);

/* Draw door. */
    rectangle(x5, y5, x6, y6);

    getch();        /* pause until user presses a key */
    closegraph();   /* close the window */

    return(0);
}
```

表 3.2 颜色常量

| 常量 | 值 | 常量 | 值 |
| :--- | :--- | :--- | :--- |
| BLACK | 0 | DARKGRAY | 8 |
| BLUE | 1 | LIGHTBLUE | 9 |
| GREEN | 2 | LIGHTGREEN | 10 |
| CYAN | 3 | LIGHTCYAN | 11 |
| RED | 4 | LIGHTRED | 12 |
| MAGENTA | 5 | LIGHTMAGENTA | 13 |
| BROWN | 6 | YELLOW | 14 |
| LIGHTGRAY | 7 | WHITE | 15 |

图 3.30 由 house.c 绘制的房屋

![](img/944e01ebbdc28f505e9d5f582696b394_172_0.png)

## 绘制圆形、椭圆和弧

我们使用函数 circle 绘制圆形。函数调用语句

```
circle(x, y, radius);
```

绘制一个圆，其中心位于 (x, y)。第三个参数是圆的半径。

函数 arc 绘制一段弧，即圆的一部分。要绘制弧，必须以度数指定其起始角度和结束角度。语句

```
arc(x, y, 0, 180, radius);
```

绘制中心位于 (x, y) 的圆的上半部分。如果您在屏幕上想象一个时钟，0 度位于 3 点钟方向（水平方向），30 度位于 2 点钟方向，60 度位于 1 点钟方向，90 度位于 12 点钟方向（垂直方向），函数 ellipse 绘制椭圆或椭圆的一部分：第三个参数是起始角度，第四个参数是结束角度，第五个参数是水平半径，第六个参数是垂直半径。语句

```
ellipse(x, y, 0, 360, radius, 2 * radius);
```

绘制一个完整的椭圆，其高度是宽度的两倍。

### 示例 3.8

图 3.31 中的程序绘制了一个笑脸（图 3.32）。它首先完成一个外圆（半径 headRadius），然后绘制三个较小的圆（半径 eyeNoseRadius），代表眼睛和鼻子。最后，它将笑脸绘制为从 210 度（8 点钟方向）到 330 度（4 点钟方向）的一段弧。该弧与外圆具有相同的中心，但其半径是外圆的 75%：

```
smileRadius = (int)(0.75 * headRadius + 0.5);
/* 3/4 of head radius */
arc(midX, midY, 210, 330, smileRadius);
```

图 3.31 绘制笑脸的程序

```
1. /* Draws a happy face */
2.
3. #include <graphics.h>
4.
5. int
6. main(void)
7. {
8. int midX, midY, /* coordinates of center point */
9. leftEyeX, rightEyeX, eyeY, /* eye center points */
10. noseX, noseY, /* nose center point */
11. headRadius, /* head radius */
12. eyeNoseRadius, /* eye/nose radius */
13. smileRadius, /* smile radius */
14. stepX, stepY; /* x and y increments */
15.
16. initwindow(500, 400,
17. "Happy Face - press key to close", 200, 150);
18.
19. /* draw head */
20. midX = getmaxx() / 2; /* center head in x-direction */
21. midY = getmaxy() / 2; /* center head in y-direction */
22. headRadius = getmaxy() / 4; /* head will fill half the window */
23. circle(midX, midY, headRadius); /* draw head */
24.
25. /* draw eyes */
26. stepX = headRadius / 4; /* x-offset for eyes */
27. stepY = stepX; /* y-offset for eyes and nose */
28. leftEyeX = midX - stepX; /* x-coordinate for right eye */
29. eyeY = midY - stepY; /* y-coordinate for both eyes */
30. eyeNoseRadius = headRadius / 10;
31. circle(leftEyeX, eyeY, eyeNoseRadius); /* draw left eye. */
32. circle(rightEyeX, eyeY, eyeNoseRadius); /* draw right eye. */
33.
```

图 3.31（续）

```
34. /* draw nose */
35. noseX = midX; /* nose is centered in x direction. */
36. noseY = midY + stepY;
37. circle(noseX, noseY, eyeNoseRadius);
38.
39. /* draw smile */
40. smileRadius = (int)(0.75 * headRadius + 0.5);
41. arc(midX, midY, 210, 330, smileRadius);
42.
43. getch();
44. closegraph();
45.
46. return(0);
47. }
```

图 3.32 由 happyFace.c 绘制的笑脸

![](img/944e01ebbdc28f505e9d5f582696b394_174_0.png)

请注意，此程序使用函数 getmaxx 和 getmaxy 来确定绘图窗口的宽度和高度，而不是 getmaxwidth 和 getmaxheight，后者返回屏幕宽度和高度。语句

```
midX = getmaxx() / 2;    /* center head in x-direction */
midY = getmaxy() / 2;    /* center head in y-direction */
```

使用这些函数来查找窗口中心的坐标。

## 程序风格：编写通用图形程序

图 3.31 中的程序是通用的，它根据 getmaxx 和 getmaxy 确定的窗口尺寸来设定笑脸的位置和尺寸。如果您更改窗口尺寸，笑脸会扩大或缩小以适应。反之，图 3.29 中程序绘制的房子尺寸固定，与窗口大小无关。如果窗口太小，房子的一部分可能会丢失。通常，绘制固定尺寸的图形更容易；但是，经过一点练习，您应该能够绘制通用图形。要将图 3.29 中的程序通用化，您可以按照以下方式将房子角点的坐标基于窗口尺寸（参见自检练习 4）：

```
x1 = getmaxx() / 4; y1 = getmaxy() / 2; /* top-left corner */
x2 = getmaxx() / 2; y2 = getmaxy() / 4; /* roof peak */
```

## 绘制填充图形

要填充屏幕的各个部分，我们迄今绘制的所有图形都是线条图。要使用不同颜色和图案填充屏幕的各个部分，您将使用函数 setfillstyle 来指定图案和颜色。函数调用语句

```
setfillstyle(SLASH_FILL, RED);
```

将填充图案设置为红色斜线，直到您通过另一次 setfillstyle 调用将其更改为止。表 3.3 显示了 setfillstyle 调用中第一个参数的选项。使用常量名称或其值（例如，SLASH_FILL 或 4）以及表 3.2 中的任何颜色常量作为第二个参数。

使用函数 floodfill 实际填充图表的一部分。函数调用语句

```
floodfill(x, y, WHITE);
```

