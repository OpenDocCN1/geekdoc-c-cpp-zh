
和伪代码。其他几位成员应准备用于测试程序的场景和数据集，以及预期结果。你可能希望为下次会议选定一个团队，并指定一名经理来检查每个人的进度。

- 3. 在第二次会议上，尝试在准备好的数据集上运行程序。验证产生的结果是否正确。讨论数据集是否测试了所有边界条件，并在需要时创建额外的测试用例。始终为数据集预测正确结果。让设计测试数据的那对成员开始实现伪代码：敲码的人是“驾驶员”，观察者是“领航员”，负责留意拼写错误、逻辑错误和可读性缺陷。两人应频繁切换角色。这种“结对编程”技术已被证明比单独编程能产生更可靠、更易读的代码。此外，让非主要设计人员进行初始实现，能为设计带来新鲜（且持怀疑态度）的视角，帮助防范人类倾向于认为我们的设计确实如我们所预期那样运作的自然心理。如果项目自然划分为多个部分，你的团队可以有多对成员同时进行编码。尽快对已完成的代码部分运行小型测试。

- 4. 当你的程序似乎即将完成时，运行上面准备的所有数据集，并验证产生的结果是否正确。然后作为一个团队，尝试用一些不合理的数据测试代码，并讨论你是否已拥有足够的编程工具，使代码足够健壮以捕获这些数据并提供错误消息，而不是允许程序以系统错误消息中止，或以错误结果运行完成。为你的教师撰写每种场景的摘要，以及你允许程序以这种方式处理它们的原因。

你的团队不太可能由编程和沟通技能一致的成员组成。与团队合作可以使软件开发更有趣，但起初学生可能会发现与他人合作既耗时又令人沮丧。如果你是团队中编程经验或天赋比其他成员更多的学生，我们鼓励你认识到，新手可以帮助你发现自己可能形成了难以让他人阅读的风格，或倾向于在不考虑设计选项的情况下仓促进入编码的领域。花时间互相清楚解释为什么你觉得某些设计选择比其他选择更好，确实值得每个人投入时间。如果你发现有一两名学生感到被排除在编程过程之外，问问他们有什么感受；重要的是要敢于发言，并坚持让团队成员讨论他们的理由，直到团队达成共识，认为已创建出最佳的设计/代码/测试计划。随着你们共同工作，你将能够认识到每个人的优势，并在未来的项目中更好地利用这些优势。

## 5.11 图形程序中的循环（可选）

你可以在图形程序中使用循环反复绘制相似的形状，从而在屏幕上形成许多有趣的几何图案。每个形状可以具有不同的大小、颜色、填充模式和位置。使用循环，你还可以绘制一系列帧，将对象移动到屏幕上。

### 示例 5.11

图 5.22 中的程序绘制一个由嵌套填充矩形组成的“被子”（参见图 5.21）。它首先绘制一个填满输出窗口的大黑色条。随后的每个条都居中于前一个条内部，用新颜色覆盖其像素，因此屏幕上仅保留前一个矩形的边框。

在切换到图形模式之前，程序提示用户指定条的数量。语句

```
stepX = width / (2 * numBars);    // * x increment */
stepY = height / (2 * numBars);   // * y increment */
```

定义每个条的角点 x 和 y 值的变化量，以便有足够空间显示所有条。

在 for 循环中，语句

```
foreColor = i % 16;               /* 0 <= foreColor <= 15 */
setcolor(foreColor);
setfillstyle(i % 12, foreColor);  /* set fill style. */
bar(x1, y1, x2, y2);              /* draw a bar. */
```

### 图 5.21 被子图案的嵌套矩形

![](img/e2e5ec857f54673e4aa2136a3f11f564_312_0.png)

### 图 5.22 绘制被子的程序

```
/*
 * Display a pattern for a quilt -- a set of nested rectangles
 */
#include <graphics.h>
#include <stdio.h>

int
main(void)
{
   int x1, y1, x2, y2;   /* coordinates of corner points */
   int stepX, stepY;     /* change in coordinate values */
   int foreColor;        /* foreground color */
   int numBars;          /* number of bars */
   int width, height;    /* screen width and height */

   printf("Enter number of bars: ");
   scanf("%d", &numBars);

   width = getmaxwidth();
   height = getmaxheight();

   initwindow(width, height, "Quilt");

   /* set corner points of outermost bar
      and increments for inner bars */
   x1 = 0;   y1 = 0;     /* top left corner */
   x2 = width; y2 = height;   /* bottom right corner */
   stepX = width / (2 * numBars);   /* x increment */
   stepY = height / (2 * numBars);  /* y increment */

   for (int i = 1; i <= numBars; ++i)
   {
      foreColor = i % 16;   /* 0 <= foreColor <= 15 */
      setcolor(foreColor);
      setfillstyle(i % 12, foreColor);   /* Set fill style */
      bar(x1, y1, x2, y2);   /* Draw a bar */
      x1 = x1 + stepX; y1 = y1 + stepY;   /* Draw top left corner */
      x2 = x2 - stepX; y2 = y2 - stepY;   /* Change bottom right */
   }

   getch();   /* pause for user */
   closegraph();
   return (0);
}
```

根据循环控制变量 i 的值将前景色设置为 16 种颜色之一。同样，函数 setfillstyle 将填充模式设置为 12 种可能模式之一。绘制每个条后，语句

```
x1 = x1 + stepX; y1 = y1 + stepY; /* change top left */
x2 = x2 - stepX; y2 = y2 - stepY; /* change bottom right */
```

更改下一个条的左上角（点 x1, y1）和右下角（点 x2, y2），使它们彼此靠近。为了获得有趣的效果，尝试为 stepX 和 stepY 赋予不同的值来运行此程序。

### 动画

图形动画是通过显示一系列帧来实现运动，对象在相邻帧中的位置略有不同。

循环用于在图形程序中创建动画。在图形动画中，通过显示一系列帧来实现运动，对象在相邻帧中的位置略有不同，因此看起来对象在移动。每帧显示几毫秒。这类似于你可能见过的翻页书，书中每页的对象都画在略有不同的位置。当你翻动书页时，对象就会移动。

图 5.23 中的程序绘制一个在屏幕上移动的球，类似于乒乓球游戏中的球。它开始向下并向右移动，直到到达

### 图 5.23 绘制移动球的程序

```
/*
 * Draw a ball that moves around the screen
 */
#include <graphics.h>
#define TRUE 1

int
main(void)
{
   const int PAUSE = 20;      /* delay between frames */
   const int DELTA = 5;       /* change in x or y value */
   const int RADIUS = 30;     /* ball radius */
   const int COLOR = RED;

   int width;                 /* width of screen */
   int height;                /* height of screen */
   int x; int y;              /* center of ball */
   int stepX;                 /* increment for x */
   int stepY;                 /* increment for y */

/* Open a full-screen window with double buffering */
width = getmaxwidth();
height = getmaxheight();
initwindow(width, height,
"Pong – close window to quit", 0, 0, TRUE);
x = RADIUS; y = RADIUS; /* Start ball at top-left corner */
stepX = DELTA; stepY = DELTA; /* Move down and to the right */

/* Draw the moving ball */
while (TRUE) /* Repeat forever */
{
/* Clear the old frame and draw the new one. */
clearviewport();
setfillstyle(SOLID_FILL, COLOR);
fillellipse(x, y, RADIUS, RADIUS); /* Draw the ball */

/* After drawing the frame, swap the buffers */
swapbuffers();
delay(PAUSE);

/* If ball is too close to window edge, change direction */
if (x <= RADIUS) /* Is ball too close to left edge? */
stepX = DELTA; /* Move right */
else if (x >= width - RADIUS) /* Is ball too close to right edge? */
stepX = -DELTA; /* Move left */

if (y <= RADIUS) /* Is ball too close to top? */
stepY = DELTA; /* Move down */
else if (y >= height - RADIUS) /* Is ball too close to bottom? */
stepY = -DELTA; /* Move up */

/* Move the ball */
x = x + stepX;
y = y + stepY;
}

closegraph();
return (0);
}
```
