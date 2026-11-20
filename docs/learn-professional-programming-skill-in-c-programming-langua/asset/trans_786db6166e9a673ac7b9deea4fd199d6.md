

## 程序 # 8

编写一个程序，在屏幕中心绘制一个圆，并在每隔一秒钟后持续增加其半径，直到我们从键盘按下任意键。

### 程序

```cpp
#include <graphics.h> //for graphics functions
#include <iostream.h> //for cin and cout functions
#include <conio.h>
void main(void)
{
int gdriver = DETECT, gmode, midx, midy;
int radius = 1;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
midx = getmaxx() / 2;
midy = getmaxy() / 2;
while(!kbhit())
{
//Draw a circle on the center of the screen
circle(midx, midy, radius);
radius++;
//increase the radius of the circle
 gotoxy(30,1);
cout<<"Radius = "<<radius; //print the radius on the screen
delay(1000); //wait for one second
cleardevice(); //to clean the previous screen
}
closegraph(); //close the graphics driver
}
```

## rectangle 函数

该函数用于在屏幕的指定位置绘制矩形。其一般声明如下：

```cpp
void far rectangle(int left, int top, int right, int bottom);
```

该函数接受四个参数。第一个和第二个参数（left, top）指定矩形的左上角，而第三个和第四个参数（right, bottom）指定矩形的右下角。

## setlinestyle 函数

该函数用于设置线条的样式、宽度和粗细。它设置由 line、lineto 和 rectangle 等函数绘制的所有线条的样式。其一般声明如下：

```cpp
void far setlinestyle(int linestyle, unsigned pattern, int thickness);
```

该函数接受三个参数。第一个参数 linestyle 指定线条的样式。编译器中定义了五种线条样式常量值。线条样式常量列表如下：

| 线条样式常量 | 值 | 描述 |
|---|---|---|
| SOLID_LINE | 0 | 实线 |
| DOTTED_LINE | 1 | 点线 |
| CENTER_LINE | 2 | 中心线 |
| DASHED_LINE | 3 | 虚线 |
| USERBIT_LINE | 4 | 用户定义的线条样式 |

setlinestyle 函数的第一个参数每次只能采用上述线条样式常量之一或其整数值。第二个参数 pattern 指定用户定义的模式，第三个参数 thickness 指定线条的粗细。

## 程序 # 9

编写一个程序，绘制五种不同样式的线条。

### 程序

```cpp
//include header files here
void main()
{
int gdriver = DETECT, gmode, userpat = 1, thickness = 1;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
setlinestyle(SOLID_LINE, userpat, thickness);
line(100, 100, 500, 100);
outtextxy(0, 95, "Solid Line");
setlinestyle(DOTTED_LINE, userpat, thickness);
line(100, 130, 500, 130);
outtextxy(0, 125, "Dotted Line");
setlinestyle(CENTER_LINE, userpat, thickness);
line(100, 160, 500, 160);
outtextxy(0, 155, "Center Line");
setlinestyle(DASHED_LINE, userpat, thickness);
line(100, 190, 500, 190);
outtextxy(0, 185, "Dashed Line");
setlinestyle(USERBIT_LINE, userpat, thickness);
line(100, 220, 500, 220);
outtextxy(0, 215, "Userbit Line");
closegraph();
}
```

## setviewport 函数

该函数用于在图形屏幕上创建视口。视口是一个独立的窗口，我们可以在其中显示文本、图形动画和图像等。我们可以在屏幕的指定位置创建一个或多个视口。每个视口的初始 x 和 y 坐标为 (0,0)。其一般声明如下：

```cpp
void far setviewport(int left, int top, int right, int bottom, int clip);
```

第一个和第二个参数（left, top）指定左上角，而第三个和第四个参数（right, bottom）指定视口的右下角。最后一个参数 clip 确定绘图是否在当前视口边界处被裁剪（截断）。如果 clip 为非零，则所有绘图都将被裁剪到当前视口。

## clearviewport 函数

该函数用于擦除或清除当前视口，并将当前位置移动到主窗口 (0, 0) 位置。其一般声明如下：

```cpp
void far clearviewport(void);
```

## 程序 # 10

编写一个程序，在视口上显示并闪烁任何文本。

### 程序

```cpp
//include header files here
void main()
{
int gdriver = DETECT, gmode;
initgraph(&gdriver, &gmode, "C:\\tc\\bgi");
outtextxy(200, 0, "I am outside from viewport");
while(!kbhit()) //press any key to exit program
{
setviewport(50, 50, 250, 60, 1); //create a viewport
outtextxy(0, 0, "I am within viewport"); //message on viewport
delay(1000);
clearviewport(); //clear the current viewport
delay(500);
}
closegraph(); //close the graphics driver
}
```

## arc 函数

该函数用于在图形屏幕上绘制圆弧。其一般声明如下：

```cpp
void far arc(int x, int y, int start_angle, int end_angle, int radius);
```

该函数接受五个参数。第一个和第二个参数 x 和 y 指定圆弧的水平和垂直位置，第三个参数 start_angle 指定起始角度，第四个参数 end_angle 指定结束角度，最后一个参数 radius 指定圆弧的半径。

## ellipse 函数

该函数用于在图形屏幕上绘制椭圆弧。其一般声明如下：

```cpp
void far ellipse(int x, int y, int std_angle, int end_angle, int xradius,
int yradius);
```

该函数接受六个参数。前两个参数（x 和 y）指定椭圆的中心（屏幕上的位置），参数 std_angle 和 end_angle 分别指定椭圆的起始角度和结束角度，最后两个参数 xradius 和 yradius 分别指定椭圆的水平轴和垂直轴。

## bar 和 bar3d 函数

这些函数分别用于绘制二维和三维矩形条。这些函数的一般声明如下：

```cpp
void far bar(int left, int top, int right, int bottom);
void far bar3d(int left, int top, int right, int bottom, int depth,
int topflag);
```

第一个和第二个参数（left, top）指定左上角，第三个和第四个参数（right, bottom）指定 bar 和 bar3d 函数的右下角，bar3d 函数的第五个参数 depth 指定条的深度，bar3d 的第六个参数 topflag 指定是否在条上放置三维顶部。

## setcolor 函数

该函数用于设置当前绘图颜色。C++ 编程语言中有多种颜色可用。每种颜色都分配了一个从 0 到 15 的唯一整数值。要设置绘图颜色，我们可以将颜色名称（大写）或其整数值作为参数传递给 setcolor 函数。其一般声明如下：

```cpp
void far setcolor(int color_name);
```

该函数接受一个参数 color_name，用于指定绘图颜色的名称。颜色及其整数值列表如下：

| 颜色名称 | 数值 | 颜色名称 | 数值 |
|---|---|---|---|
| BLACK | 0 | LIGHTBLUE | 9 |
| BLUE | 1 | LIGHTGREEN | 10 |
| GREEN | 2 | LIGHTCYAN | 11 |
| CYAN | 3 | LIGHTRED | 12 |
| RED | 4 | LIGHTMAGENTA | 13 |
| MAGENTA | 5 | YELLOW | 14 |
| BROWN | 6 | WHITE | 15 |
| LIGHTGRAY | 7 | | |
| DARKGRAY | 8 | | |

## getmaxcolor 函数

该函数返回当前图形驱动程序和模式下可以传递给 setcolor 函数的最大颜色值。它始终返回 15，即白色颜色的编号。其一般声明如下：

```cpp
int far getmaxcolor(void);
```

## setbkcolor 函数

该函数用于设置当前背景颜色。它以颜色名称或其整数值作为参数并设置背景颜色。其一般声明如下：

```cpp
void far setbkcolor(int color_name);
```

## setfillstyle 函数

该函数用于设置当前填充模式和填充颜色。其一般声明如下：

```cpp
void far setfillstyle(int pattern, int color);
```

该函数接受两个参数。第一个参数 pattern 指定填充样式，第二个参数 color 指定填充颜色名称。不同类型的填充样式在 C++ 编译器的“graphics.h”头文件中定义。这些填充样式在以下程序中显示。

