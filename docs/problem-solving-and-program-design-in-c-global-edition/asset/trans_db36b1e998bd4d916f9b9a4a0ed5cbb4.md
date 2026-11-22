

## 背景色和前景色

在图形模式下，计算机会以 16 种颜色之一连续显示所有像素。显示像素时使用的默认颜色称为背景色。因此，你的初始显示窗口看起来是空的，因为所有像素都使用背景色显示。当你绘制一条线或一个图形时，其包含的像素会显得格外突出，因为它们已更改为前景色。

- **背景色**：显示窗口中所有像素的默认颜色
- **前景色**：显示窗口中属于图形对象的像素的新颜色

黑色和白色分别是背景色和前景色的默认值。下面的语句

```
setbkcolor(GREEN); /* GREEN is the background color. */
setcolor(RED); /* RED is the foreground color. */
```

将背景色重置为 GREEN，将前景色重置为 RED，其中 GREEN 和 RED 是在 graphics.h 中定义的颜色常量。你可以从表 3.2 所示的列表中选择一个颜色常量，使用常量名称或其数值作为参数（例如，RED 或 4）。一旦你更改了前景色或背景色，它将保留新值，直到你再次更改它。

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

## 绘制矩形

我们使用函数 rectangle 在窗口中绘制一个矩形。语句 rectangle(x1, y1, x2, y2); 绘制一个矩形，其一条对角线的端点为 (x1, y1) 和 (x2, y2)。

### 示例 3.7

图 3.29 中的程序绘制了一栋房子（图 3.30）。程序首先定义房子的角点，其中屋顶是一对在点 (x2, y2) 处相交的直线。第一次调用 rectangle 绘制房子的其余部分，第二次调用 rectangle 绘制门。我们在大小为 640 × 500 的窗口中绘制了房子，窗口左上角位于屏幕上的点 (100, 50)。

### 图 3.29 绘制房子

```
/* Draws a house */
#include <graphics.h>
int
main(void)
{
    initwindow(640, 500,
               "House - press a key to close", 100, 50);
/* Define corners of house */
int x1 = 100; int y1 = 200;    /* top-left corner */
int x2 = 300; int y2 = 100;    /* roof peak */
int x3 = 500; int y3 = 200;    /* top-right corner */
int x4 = 500; int y4 = 400;    /* bottom-right corner */
int x5 = 325; int y5 = 400;    /* bottom-right corner of door */
int x6 = 275; int y6 = 325;    /* top-left corner of door */
/* Draw roof. */
line(x1, y1, x2, y2); /* Draw line from (x1, y1) to (x2, y2) */
line(x2, y2, x3, y3); /* Draw line from (x2, y2) to (x3, y3) */
/* Draw rest of house. */
rectangle(x1, y1, x4, y4);
/* Draw door. */
rectangle(x5, y5, x6, y6);
getch();    /* pause until user presses a key */
closegraph(); /* close the window */
return(0);
}
```

### 图 3.30 由 house.c 绘制的房子

![](img/e2e5ec857f54673e4aa2136a3f11f564_172_0.png)

## 绘制圆形、椭圆和弧

我们使用函数 circle 绘制一个圆。函数调用语句

```
circle(x, y, radius);
```

绘制一个圆，其中心位于 (x, y)。第三个参数是圆的半径。

函数 arc 绘制一段弧，即圆的一部分。要绘制弧，你必须以度数指定其起始角度和结束角度。语句

```
arc(x, y, 0, 180, radius);
```

绘制中心位于 (x, y) 的圆的上半部分。如果你在屏幕上想象一个时钟，0 度位于 3 点钟方向（水平方向），30 度位于 2 点钟方向，60 度位于 1 点钟方向，90 度位于 12 点钟方向（垂直方向），函数 ellipse 绘制一个椭圆或椭圆的一部分：第三个参数是起始角度，第四个参数是结束角度，第五个参数是水平半径，第六个参数是垂直半径。语句

```
ellipse(x, y, 0, 360, radius, 2 * radius);
```

绘制一个完整的椭圆，其高度是宽度的两倍。

### 示例 3.8

图 3.31 中的程序绘制了一张笑脸（图 3.32）。它首先完成一个外圆（半径 headRadius），然后绘制三个较小的圆（半径 eyeNoseRadius），代表眼睛和鼻子。最后，它将笑容绘制为从 210 度（8 点钟方向）到 330 度（4 点钟方向）的一段弧。该弧与外圆具有相同的中心，但其半径是外圆的 75%：

```
smileRadius = (int)(0.75 * headRadius + 0.5);
/* 3/4 of head radius */
arc(midX, midY, 210, 330, smileRadius);
```

### 图 3.31 绘制笑脸的程序

```
/* Draws a happy face */

#include <graphics.h>

int
main(void)
{
    int midX, midY,              /* coordinates of center point */
        leftEyeX, rightEyeX, eyeY,   /* eye center points */
        noseX, noseY,            /* nose center point */
        headRadius,              /* head radius */
        eyeNoseRadius,           /* eye/nose radius */
        smileRadius,             /* smile radius */
        stepX, stepY;            /* x and y increments */

    initwindow(500, 400,
        "Happy Face - press key to close", 200, 150);

    /* draw head */
    midX = getmaxx() / 2;        /* center head in x-direction */
    midY = getmaxy() / 2;        /* center head in y-direction */
    headRadius = getmaxy() / 4;  /* head will fill half the window */
    circle(midX, midY, headRadius); /* draw head */

    /* draw eyes */
    stepX = headRadius / 4;      /* x-offset for eyes */
    stepY = stepX;               /* y-offset for eyes and nose */
    leftEyeX = midX - stepX;     /* x-coordinate for right eye */
    eyeY = midY - stepY;           /* y-coordinate for both eyes */
    eyeNoseRadius = headRadius / 10;
    circle(leftEyeX, eyeY, eyeNoseRadius); /* draw left eye. */
    circle(rightEyeX, eyeY, eyeNoseRadius); /* draw right eye. */

    /* draw nose */
    noseX = midX;   /* nose is centered in x direction. */
    noseY = midY + stepY;
    circle(noseX, noseY, eyeNoseRadius);

    /* draw smile */
    smileRadius = (int)(0.75 * headRadius + 0.5);
    arc(midX, midY, 210, 330, smileRadius);

    getch();
    closegraph();

    return(0);
}
```

### 图 3.32

由 happyFace.c 绘制的笑脸。

![](img/e2e5ec857f54673e4aa2136a3f11f564_174_0.png)

请注意，此程序使用函数 getmaxx 和 getmaxy 来确定绘图窗口的宽度和高度，而不是 getmaxwidth 和 getmaxheight，后者返回屏幕宽度和高度。下面的语句

```
midX = getmaxx() / 2;    /* center head in x-direction */
midY = getmaxy() / 2;    /* center head in y-direction */
```

使用这些函数来查找窗口中心的坐标。

## 程序风格

图 3.31 中的程序是通用的，它根据 getmaxx 和 getmaxy 确定的窗口尺寸来设置笑脸的位置和尺寸。如果你更改窗口尺寸，笑脸会扩大或缩小以适应。反之，图 3.29 中程序绘制的房子尺寸是固定的，与窗口大小无关。如果窗口太小，房子的一部分可能会丢失。通常，绘制固定尺寸的图形更容易；但是，经过一点练习，你应该能够绘制通用的图形。要将图 3.29 中的程序通用化，你可以如下将房子角点的坐标基于窗口尺寸（参见自我检查练习 4）。

```
x1 = getmaxx() / 4; y1 = getmaxy() / 2; /* top-left corner */
x2 = getmaxx() / 2; y2 = getmaxy() / 4; /* roof peak */
```

## 绘制填充图形

到目前为止，我们所有的图形都是线条图。要使用不同颜色和图案填充屏幕的各个部分，你将使用函数 setfillstyle 来指定图案和颜色。函数调用语句

```
setfillstyle(SLASH_FILL, RED);
```

将填充图案设置为红色斜线，直到你通过另一次 setfillstyle 调用将其更改为止。表 3.3 显示了对 setfillstyle 调用的第一个参数的选项。使用常量名称或其值（例如，SLASH_FILL 或 4）以及表 3.2 中的任何颜色常量作为第二个参数。

使用函数 floodfill 实际填充图表的一部分。函数调用语句

```
floodfill(x, y, WHITE);
```

