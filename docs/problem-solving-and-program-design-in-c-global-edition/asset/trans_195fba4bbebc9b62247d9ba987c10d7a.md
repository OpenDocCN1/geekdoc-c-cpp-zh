

## 表 3.3 填充模式常量

| 常量 | 值 | 填充模式 | 常量 | 值 | 填充模式 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EMPTY_FILL | 0 | 背景颜色 | LTBKSLASH_FILL | 6 | \\ \\（浅） |
| SOLID_FILL | 1 | 实色 | HATCH_FILL | 7 | 斜线填充（浅） |
| LINE_FILL | 2 | 线条 | XHATCH_FILL | 8 | 交叉斜线填充 |
| LTSLASH_FILL | 3 | // //（浅） | INTERLEAVE_FILL | 9 | 交错线 |
| SLASH_FILL | 4 | // //（重） | WIDE_DOT_FILL | 10 | 点（浅） |
| BKSLASH_FILL | 5 | \\ \\（重） | CLOSE_DOT_FILL | 11 | 点（重） |

使用当前填充模式填充屏幕上包含点 (x, y) 且由白线界定的区域。如果点 (x, y) 位于由白线界定的区域之外，则填充界定图形的外部。

floodfill 函数有时会产生意外结果，且效率稍低。作为绘制矩形然后填充的替代方案，bar 函数用于绘制填充矩形。函数调用语句

```
setfillstyle(SOLID_FILL, GREEN);
bar(x1, y1, x2, y2);
```

绘制一条对角线端点为 (x1, y1) 和 (x2, y2) 的绿色矩形。

## 示例 3.9

我们可以将以下程序片段插入到图 3.29 程序的末尾，以绘制房屋（图 3.33）。

```
/* Paint the house */
setfillstyle(HATCH_FILL, LIGHTGRAY);
floodfill(x2, y2 + 10, WHITE); /* Paint the roof */
setfillstyle(LINE_FILL, WHITE);
floodfill(x2, y1 + 10, WHITE); /* Paint the house front */
floodfill(x2, y1 + 10, WHITE);
```

在两次 floodfill 调用中，我们使用 X 方向的中点 x2 作为第一个参数。第二个参数（Y 坐标）决定填充哪个部分（屋顶或房屋正面）。房屋的所有边界线都是白色（默认前景色），因此第三个参数是白色。屋顶采用灰色斜线图案绘制，房屋本身采用白色线条图案绘制。

下面对 bar 函数的调用将门涂成蓝色。它使用相同的参数替换了先前对 rectangle 函数的调用。图 3.34 显示了完整的程序。

```
setfillstyle(SOLID_FILL, BLUE);
bar(x5, y5, x6, y6); /* Draw blue door */
```

## 图 3.33
已绘制的房屋
绘制自
paintedhouse.c

![](img/e2e5ec857f54673e4aa2136a3f11f564_177_0.png)

## 图 3.34 绘制房屋的程序

```
/* Paints a house */

#include <graphics.h>

int
main(void)
{
    /* Define corners of house */
    int x1 = 100; int y1 = 200;    /* top-left corner */
    int x2 = 300; int y2 = 100;    /* roof peak */
    int x3 = 500; int y3 = 200;    /* top-right corner */
    int x4 = 500; int y4 = 400;    /* bottom-right corner */
    int x5 = 325; int y5 = 400;    /* bottom-right corner of door */
    int x6 = 275; int y6 = 325;    /* top-left corner of door */
16. initwindow(640, 500,
17. "Painted house – press a key to close", 100, 50);
18.
19. /* Draw roof */
20. line(x1, y1, x2, y2);
21. line(x2, y2, x3, y3);
22.
23. /* Draw rest of house */
24. rectangle(x1, y1, x4, y4);
25.
26. /* Paint the house */
27. setfillstyle(HATCH_FILL, LIGHTGRAY);
28. floodfill(x2, y2 + 10, WHITE); /* Paint the roof */
29. setfillstyle(LINE_FILL, WHITE);
30. floodfill(x2, y1 + 10, WHITE); /* Paint the house */
31.
32. setfillstyle(SOLID_FILL, BLUE);
33. bar(x5, y5, x6, y6); /* Draw blue door */
34.
35. getch();
36. closegraph();
37.
38. return(0);
39. }
```

## 程序陷阱 函数调用顺序错误会覆盖先前的结果

语句执行顺序在所有程序中都至关重要，但顺序错误可能会在图形程序中导致奇怪的结果。如果在调用 floodfill 绘制房屋正面之前调用 bar 函数将门涂成蓝色，floodfill 会将门中的像素颜色改为白色，因此门将不会出现在窗口中。

## 饼状切片和填充椭圆

pieslice 函数绘制一个填充的饼状切片（圆的一部分），fillellipse 函数绘制一个填充的椭圆或圆。在图 3.31 的末尾插入以下语句，将笑脸的笑容改为皱眉（替换对 arc 函数的原始调用）。

下面的最后一条语句调用 pieslice 在海盗的右眼上绘制一个眼罩（图 3.35）。

```
arc(midX, midY + headRadius, 65, 115, smileRadius / 2);
/* Draw frown */
setfillstyle(CLOSE_DOT_FILL, WHITE);
pieslice(midX, midY, 10, 60, smileRadius);
/* Draw eye patch */
```

眼罩是一个以点 (midX, midY) 为中心、半径为 smileRadius 的饼状切片。该饼状切片从 10 度延伸到 60 度。最终程序如图 3.36 所示。

您可以使用 pieslice 和 bar 函数绘制饼图和条形图（参见章末的编程项目 16 和 17）。接下来，我们将描述如何显示笑脸下方的消息。

## 图 3.35 由 pirate.c 绘制的海盗

![](img/e2e5ec857f54673e4aa2136a3f11f564_179_0.png)

## 图 3.36 绘制海盗的程序

```
/* Draws a pirate */

#include <graphics.h>

int
main(void)
{
    int midX, midY; /* coordinates of center point */
    int leftEyeX, rightEyeX, eyeY; /* eye center points */
    int noseX, noseY; /* nose center point */
    int headRadius; /* head radius */
    int eyeNoseRadius; /* eye/nose radius */
    int smileRadius; /* smile radius */
    int stepX, stepY; /* x and y increments */

    initwindow(500, 400,
               "Pirate – press key to close", 200, 150);

    /* Draw head. */
    midX = getmaxx() / 2; /* center head in x-direction. */
    midY = getmaxy() / 2; /* center head in y-direction. */
    headRadius = getmaxy() / 4;
    circle(midX, midY, headRadius); /* draw head. */

    /* Draw eyes. */
    stepX = headRadius / 4; /* x-offset for eyes */
    stepY = stepX; /* y-offset for eyes and nose */
    leftEyeX = midX - stepX; /* x-coordinate for left eye */
    rightEyeX = midX + stepX; /* x-coordinate for right eye */
    eyeY = midY - stepY; /* y-coordinate for both eyes */
    eyeNoseRadius = headRadius / 10;
    circle(leftEyeX, eyeY, eyeNoseRadius); /* draw left eye. */
    circle(rightEyeX, eyeY, eyeNoseRadius); /* draw right eye. */

    /* Draw nose. */
    noseX = midX; /* nose is centered in x direction. */
    noseY = midY + stepY;
    circle(noseX, noseY, eyeNoseRadius);

    /* Draw smile -- use 3/4 of head radius. */
    smileRadius = (int)(0.75 * headRadius + 0.5);
/* Draw frown */
arc(midX, midY + headRadius, 65, 115, smileRadius / 2);

setfillstyle(CLOSE_DOT_FILL, WHITE);
pieslice(midX, midY, 10, 60, smileRadius); /* Draw eye patch */

outtextxy(getmaxx() / 3, getmaxy() - 20,
    "PIRATE WITH AN EYE PATCH");

getch();
closegraph();

return(0);
}
```

## 向图画添加文本

在图形模式下，不能使用 printf 显示字符，而必须像绘制其他形状一样绘制字符。幸运的是，图形库提供了一个执行此操作的函数。函数调用语句

```
outtextxy(getmaxx() / 3, getmaxy() - 20,
    "PIRATE WITH AN EYE PATCH");
```

从由前两个参数指定的 X-Y 坐标的像素开始，绘制字符串（其第三个参数）中的每个字符（参见图 3.35）。程序编译期间可能会出现与 outtextxy 相关的警告消息，但可以忽略。

表 3.4 显示了图形库中的函数。除了 init 中的 label 和 outtextxy 中的 textString 之外，所有参数都是 int 类型。我们将传递字符串常量作为对应于 label 和 textString 的参数。

## 表 3.4 图形库中的函数

| 函数 | 效果 |
| :--- | :--- |
| `arc(x, y, stAng, endAng, r)` | 绘制以 (x, y) 为中心、半径为 r、从 stAng 到 endAng 的圆弧 |
| `bar(x1, y1, x2, y2)` | 绘制一条对角线通过点 (x1, y1) 和 (x2, y2) 的填充矩形 |
| circle(x, y, r) | 绘制以 (x, y) 为中心、半径为 r 的圆 |
| closegraph() | 关闭图形模式 |
| ellipse(x, y, stAng, endAng, xRad, yRad) | 绘制以 (x, y) 为中心、从 stAng 到 endAng、xRad 作为水平半径、yRad 作为垂直半径的椭圆 |
| fillellipse(x, y, xRad, yRad) | 绘制以 (x, y) 为中心、xRad 作为水平半径、yRad 作为垂直半径的填充椭圆 |
| floodfill(x, y, border) | 使用当前填充模式填充包含点 (x, y) 且由颜色为 border 的线条界定的图形 |
| getch() | 暂停程序，直到用户输入一个字符 |
| getmaxheight() | 返回屏幕上 y 方向的最后一个像素的位置 |
| getmaxwidth() | 返回屏幕上 x 方向的最后一个像素的位置 |
| getmaxx() | 返回窗口宽度（像素） |
| getmaxy() | 返回窗口高度（像素） |
| initgraph(x, y, label) | 显示一个宽 x 像素、高 y 像素、带有给定标签且左上角位于 (0, 0) 的窗口 |
| initgraph(x, y, label, x0, y0) | 显示一个宽 x 像素、高 y 像素、带有给定标签且左上角位于 (x0, y0) 的窗口 |
| line(x1, y1, x2, y2) | 绘制端点为 (x1, y1) 和 (x2, y2) 的线段 |
| outtextxy(x, y, textString) | 从点 (x, y) 开始绘制 textString 的字符 |
| pieslice(x, y, stAng, endAng, r) | 绘制以 (x, y) 为中心、半径为 r、从 stAng 到 endAng 的填充饼状切片 |
| rectangle(x1, y1, x2, y2) | 绘制一条对角线通过点 (x1, y1) 和 (x2, y2) 的矩形 |
| setbkcolor(backColor) | 将背景色设置为 backColor |
| setcolor(foreColor) | 将前景色设置为 foreColor |
| setfillstyle(filPat, filCol) | 将填充模式设置为 filPat，填充颜色设置为 filCol |

## 第 3.6 节练习

## 自查

- 1. 在图 3.36 中，为什么将头部半径基于 getmaxy 而不是 getmaxx？
- 2. 描述或显示以下片段生成的图形。假设窗口大小为 640 x 480。

```
  circle(200, 50, 25);
  line(200, 75, 100, 100);
```

