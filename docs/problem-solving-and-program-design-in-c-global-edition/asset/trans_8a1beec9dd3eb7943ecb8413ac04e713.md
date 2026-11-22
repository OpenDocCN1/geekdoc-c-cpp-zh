

在一行中，接下来检查所有列，然后检查两条对角线。该函数应返回枚举类型 { no_winner, x_wins, o_wins } 中的一个值。

## 7.10 带数组的图形程序（可选）

在本节中，我们在图形程序中使用数组来绘制多边形，也可以绘制网格或二维表格。我们先从绘制多边形开始。

### 绘制多边形

矩形和正方形有四条边，但有时你想绘制三角形（三条边）或多于四条边的封闭图形。graphics.h 库有两个函数可以实现这一点：drawpoly 和 fillpoly。这两个函数都需要一个数组参数来存储要显示的点。每个点的坐标存储在数组的连续元素中。对于 drawpoly，多边形必须是封闭的；也就是说，第一个点应重复作为最后一个点。

### 示例 7.17

在图 3.30 中，一栋房子被绘制为正方形上的矩形。我们可以使用以下语句将房子的轮廓绘制为多边形。

```c
/* (x, y) */
int poly[12] = { 100, 200, /* top-left corner */
                 300, 100, /* roof peak */
                 500, 200, /* top-right corner */
                 500, 400, /* bottom-right corner */
                 100, 400, /* bottom-left corner */
                 100, 200 }; /* top-left corner */
drawpoly(6, poly);
```

drawpoly 的第一个参数是要绘制的点数。数组大小为 12，因为每个点有两个元素。例如，poly[0]、poly[1] 是第一个点的 x、y 坐标。

图 7.27 中的程序通过调用 fillpoly 而不是 drawpoly 来绘制一栋涂色的房子。每次用户按下键时，填充模式和颜色都会改变。图 7.28 显示了一个示例。

哨兵控制的 while 循环会重复，直到用户输入 q 或 Q。图案和颜色是随机选择的。接下来我们将解释 rand 和 srand 函数的作用。

### 图 7.27 绘制并填充多边形

```c
/* Draw and fill a polygon that is shaped like a house.
 * The color and fill pattern are selected randomly.
 */
#include <graphics.h>
#include <stdlib.h>
#include <time.h>

int main()
{
  /* (x , y) */
  int poly[12] = { 100, 200, /* top-left corner */
                  300, 100, /* roof peak */
                  500, 200, /* top-right corner */
                  500, 400, /* bottom-right corner */
                  100, 400, /* bottom-left corner */
                  100, 200 }; /* top-left corner */

  char ch;
  int color; /* color of house */
  int fill; /* fill pattern of house */
  char message[] =
    "Press a key to repaint house - press Q to quit";
  initwindow(640, 500, "House");
  outtextxy(100, 450, message);

  srand(time(NULL));
  ch = '*';
  while ((ch != 'q' && ch != 'Q')) {
    color = rand() % 16;
    fill = rand() % 12;
    setfillstyle(fill, color);
    fillpoly(6, poly);
    ch = getch();
  }

  closegraph(); /* close the window */
}
```

### 图 7.28
一栋涂色的房子

![](img/e2e5ec857f54673e4aa2136a3f11f564_452_0.png)

### 使用字符数组存储提示的程序风格

图形库中的 outtextxy 方法期望其第三个参数为字符数组。这就是为什么当你使用字符串常量作为第三个参数时，可能会看到警告消息：弃用从字符串常量到 char* 的转换。如果你将字符串常量存储在字符数组中，然后将该数组的名称作为参数传递给 outtextxy，就可以避免此警告。

```c
char message[] =
   "Press a key to repaint house - press Q to quit";
outtextxy(100, 450, message);
```

### 生成随机数

库 stdlib 提供了一个名为 rand 的函数，用于生成伪随机整数。（它们被称为伪随机数，因为生成的数字序列最终会重复，但对于我们的目的来说，它们当然足够随机。）

在下面的语句中，函数 `rand` 生成一个随机整数，`%` 运算符生成 0 到 15 之间的随机值。

```c
color = rand() % 16;
```

### 为随机数生成器设置种子

生成的数字序列取决于一个整数值，该值为随机数生成器**设置种子**，或为随机数的计算提供一个起始值。如果程序员未提供起始值，则使用一个常量默认值，因此程序每次运行时数字序列都相同。要使随机数生成器每次使用不同的起始值，你的程序应执行以下语句

```c
srand(time(NULL));
```

在第一次调用函数 `rand` 之前，其中函数 `time`（定义在库 `time.h` 中）返回表示系统时钟的整数值。（预定义值 `NULL` 在第 13.2 节中讨论。）由于系统时钟始终在变化，随机数生成器每次运行程序时都会使用不同的起始值，从而生成不同的随机数序列。在图 7.27 中，对 `srand` 的调用应放在 main 函数的 `while` 循环之前。

### 绘制网格

在游戏程序中，我们通常需要绘制二维网格图案以显示游戏的当前状态并记录新移动的位置。图 7.29 是一个绘制图 7.30 所示网格的程序。可以更改程序常数以允许不同大小的网格和单元格。在 main 函数中，二维数组 `gridArray` 存储要在每个单元格中显示的颜色值，从第 0 行开始（该行碰巧全是黑色单元格，颜色值为 0）。该数组被传递给函数 `drawGrid`。

函数 `drawGrid` 的主体包含一对嵌套循环以访问 `gridArray` 的每个元素。对于元素 `gridArray[r][c]`，以下语句

```c
color = gridArray[r][c] % 16;    /* cell color */
setfillstyle(SOLID_FILL, color);
bar(c*CELL_SIZE, r*CELL_SIZE,     /* top-left corner   */
    c*CELL_SIZE + CELL_SIZE,     /* bottom-right      */
    r*CELL_SIZE + CELL_SIZE);    /* corner            */
```

在数组的第 `r` 行、第 `c` 列绘制一个（填充的）矩形。矩形边上的像素的 x 坐标取决于 `c` 的值——`c` 越大，矩形位置越靠右。将 `CELL_SIZE` 加到左侧的 x 坐标上，即可得到矩形右侧的 x 坐标。矩形的 y 坐标值取决于 `r` 的值，并以类似方式计算

### 图 7.29 绘制二维网格的程序

```c
/* Draws a grid and displays the row, column
 * of a selected cell
 */
#include <graphics.h>
#include <stdio.h>

#define NUM_ROWS 5
#define NUM_COLS 6
#define CELL_SIZE 50 /* dimensions of a square cell */

void drawGrid(int gridArray[][NUM_COLS]);
void reportResult(int *row, int *column, int *color);
void recolor(int r, int c, int color, int pattern);

int main(void)
{
  int gridArray[NUM_ROWS][NUM_COLS] =
    { {0, 0, 0, 0, 0, 0},
      {2, 4, 2, 4, 2, 4},
      {1, 2, 3, 4, 5, 6},
      {2, 3, 4, 15, 6, 7},
      {5, 5, 5, 5, 5, 5}
    };

  int width = CELL_SIZE * NUM_COLS;
  int height = CELL_SIZE * NUM_ROWS + 100;
  int row, column; /* row, column of cell clicked */
  int color; /* color of cell clicked */
  char message[100] = "Select a cell by clicking it";

  initwindow(width, height, "Grid");
  outtextxy(100, height - 50, message);

  drawGrid(gridArray); /* Draw and color the grid */

  /* Get position and color of cell clicked */
  reportResult(&row, &column, &color);
  printf("You clicked the cell in row %d, column %d\n",
    (row + 1), (column + 1));

  /* Draw hatch pattern in cell clicked */
  /* recolor(row, column, color, HATCH_FILL); */

  getch();
  closegraph();
}

/* Draw the grid corresponding to the color values in gridArray
 * Pre:  A gridArray is defined
 * Post: A two-dimensional grid is drawn with the same number
 *       rows and columns as gridArray. The cell at row r,
 *       column c has the color value gridArray[r][c].
 */
void drawGrid(int gridArray[][NUM_COLS])
{
    int color;        /* color of cell */
    int r, c;         /* row and column element subscripts */

    /* Draw a grid cell for each array element */
    for (r = 0; r < NUM_ROWS; ++r) {
        for (c = 0; c < NUM_COLS; ++c) {
            /* Fill the cell */
            color = gridArray[r][c] % 16;   /* cell color */
            setfillstyle(SOLID_FILL, color);
            bar(c*CELL_SIZE, r*CELL_SIZE,   /* top-left corner */
                c*CELL_SIZE + CELL_SIZE,    /* bottom-right */
                r*CELL_SIZE + CELL_SIZE);   /* corner */

            /* Draw cell border */
            setcolor(WHITE);                /* border color */
            rectangle(c*CELL_SIZE, r*CELL_SIZE,   /* top-left corner */
                c*CELL_SIZE + CELL_SIZE,    /* bottom-right */
                r*CELL_SIZE + CELL_SIZE);   /* corner */
        }
    }
}

/* Report the results of a mouse click by the user.
 * Pre:  The grid is displayed
```

