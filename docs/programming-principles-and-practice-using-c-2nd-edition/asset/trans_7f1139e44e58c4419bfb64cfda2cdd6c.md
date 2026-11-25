

| Graphics interface classes (continued) | |
| --- | --- |
| Line | 屏幕上看到的一条线段，由其两个端点 Points 定义 |
| Open_polyline | 由一系列 Points 定义的一组连接的线段 |
| Closed_polyline | 类似于 Open_polyline，但有一条线段将最后一个 Point 连接到第一个 Point |
| Polygon | 任意两条线段都不相交的 Closed_polyline |
| Text | 一串字符 |
| Lines | 由 Point 对定义的一组线段 |
| Rectangle | 为快速便捷显示而优化的常见形状 |
| Circle | 由一个中心和一个半径定义的圆 |
| Ellipse | 由一个中心和两个轴定义的椭圆 |
| Function | 在一个范围内绘图的单变量函数 |
| Axis | 带标签的轴 |
| Mark | 由一个字符（如 x 或 o）标记的点 |
| Marks | 由标记（如 x 和 o）指示的一系列点 |
| Marked_polyline | 其点由标记指示的 Open_polyline |
| Image | 图像文件的内容 |

Chapter 15 examines Function and Axis. Chapter 16 presents the main GUI interface classes:

| GUI interface classes | |
| --- | --- |
| Window | 我们在其中显示图形对象的屏幕区域 |
| Simple_window | 带有“Next”按钮的窗口 |
| Button | 窗口中通常带标签的矩形，我们可以按下它来运行我们的函数之一 |
| In_box | 窗口中通常带标签的框，用户可以在其中键入字符串 |
| Out_box | 窗口中通常带标签的框，我们的程序可以在其中写入字符串 |
| Menu | Button 的向量 |

The source code is organized into files like this:

| Graphics interface source files | |
| --- | --- |
| Point.h | Point |
| Graph.h | 所有其他图形界面类 |
| Window.h | Window |
| Simple_window.h | Simple_window |
| GUI.h | Button 和其他 GUI 类 |
| Graph.cpp | Graph.h 中函数的定义 |
| Window.cpp | Window.h 中函数的定义 |
| GUI.cpp | GUI.h 中函数的定义 |

In addition to the graphics classes, we present a class that happens to be useful for holding collections of Shapes or Widgets:

| A container of Shapes or Widgets | |
| --- | --- |
| Vector_ref | 一个具有使保存无名元素变得方便的接口的向量 |

When you read the following sections, please don't move too fast. There is little that isn't pretty obvious, but the purpose of this chapter isn't just to show you some pretty pictures – you see prettier pictures on your computer screen or television every day. The main points of this chapter are

- To show the correspondence between code and the pictures produced.
- To get you used to reading code and thinking about how it works.
- To get you to think about the design of code – in particular to think about how to represent concepts as classes in code. Why do those classes look the way they do? How else could they have looked? We made many, many design decisions, most of which could reasonably have been made differently, in some cases radically differently.

So please don't rush. If you do, you'll miss something important and you might then find the exercises unnecessarily hard.

## 13.2 Point 和 Line

The most basic part of any graphics system is the point. To define *point* is to define how we organize our geometric space. Here, we use a conventional, computer-oriented layout of two-dimensional points defined by (x,y) integer coordinates. As described in §12.5, x coordinates go from 0 (representing the left-hand side of the screen) to x_max() (representing the right-hand side of the screen); y coordinates go from 0 (representing the top of the screen) to y_max() (representing the bottom of the screen).

As defined in Point.h, Point is simply a pair of ints (the coordinates):

```
struct Point {
 int x, y;
 };
```

```
bool operator==(Point a, Point b) { return a.x==b.x && a.y==b.y; }
bool operator!=(Point a, Point b) { return !(a==b); }
```

In Graph.h, we find Shape, which we describe in detail in Chapter 14, and Line:

```
struct Line : Shape { // a Line is a Shape defined by two Points
 Line(Point p1, Point p2); // construct a Line from two Points
 };
```

A Line is a kind of Shape. That's what : Shape means. Shape is called a base class for Line or simply a base of Line. Basically, Shape provides the facilities needed to make the definition of Line simple. Once we have a feel for the particular shapes, such as Line and Open_polyline, we'll explain what that implies (Chapter 14).

A Line is defined by two Points. Leaving out the "scaffolding" (#includes, etc. as described in §12.3), we can create lines and cause them to be drawn like this:

```
// draw two lines
 constexpr Point x (100,100);
 Simple_window win1 (x,600,400,"two lines");
 Line horizontal (x,Point(200,100)); // make a horizontal line
 Line vertical (Point(150,50),Point(150,150)); // make a vertical line
 win1.attach(horizontal); // attach the lines to the window
 win1.attach(vertical);
 win1.wait_for_button(); // display!
```

Executing that, we get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_479_0.png)

As a user interface designed for simplicity, Line works quite well. You don't need to be Einstein to guess that

```
Line vertical (Point(150,50),Point(150,150));
```

creates a (vertical) line from (150,50) to (150,150). There are, of course, implementation details, but you don't have to know those to make lines. The implementation of Line's constructor is correspondingly simple:

```
Line::Line(Point p1, Point p2)    // construct a line from two points
{
    add(p1);    // add p1 to this shape
    add(p2);    // add p2 to this shape
}
```

That is, it simply "adds" two points. Adds to what? And how does a Line get drawn in a window? The answer lies in the Shape class. As we'll describe in Chapter 14, Shape can hold points defining lines, knows how to draw lines defined by pairs of Points, and provides a function add() that allows an object to add a Point to its Shape. The key point (sic) here is that defining Line is trivial. Most of the implementation work is done by "the system" so that we can concentrate on writing simple classes that are easy to use.

From now on we’ll leave out the definition of the Simple_window and the calls of attach(). Those are just more “scaffolding” that we need for a complete program but that adds little to the discussion of specific Shapes.

## 13.3 Lines

As it turns out, we rarely draw just one line. We tend to think in terms of objects consisting of many lines, such as triangles, polygons, paths, mazes, grids, bar graphs, mathematical functions, graphs of data, etc. One of the simplest such “composite graphical object classes” is Lines:

```
struct Lines : Shape {
    Lines() {}          // related lines
    Lines(initializer_list<pair<Point,Point>> lst); // empty
    void draw_lines() const; // initialize from a list
    void add(Point p1, Point p2); // add a line defined by two points
};
```

A Lines object is simply a collection of lines, each defined by a pair of Points. For example, had we considered the two lines from the Line example in §13.2 as part of a single graphical object, we could have defined them like this:

```
Lines x;
x.add(Point(100,100), Point(200,100)); // first line: horizontal
x.add(Point(150,50), Point(150,150)); // second line: vertical
```

This gives output that is indistinguishable (to the last pixel) from the Line version:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_480_0.png)

The only way we can tell that this is a different window is that we labeled them differently.

The difference between a set of Line objects and a set of lines in a Lines object is completely one of our view of what's going on. By using Lines, we have expressed our opinion that the two lines belong together and should be manipulated together. For example, we can change the color of all lines that are part of a Lines object with a single command. On the other hand, we can give lines that are individual Line objects different colors. As a more realistic example, consider how to define a grid. A grid consists of a number of evenly spaced horizontal and vertical lines. However, we think of a grid as one "thing," so we define those lines as part of a Lines object, which we call grid:

```
int x_size = win3.x_max();
int y_size = win3.y_max();
int x_grid = 80;
int y_grid = 40;
```

```
Lines grid;
for (int x=x_grid; x<x_size; x+=x_grid)
    grid.add(Point(x,0),Point(x,y_size)); // vertical line
for (int y = y_grid; y<y_size; y+=y_grid)
    grid.add(Point(0,y),Point(x_size,y)); // horizontal line
```

Note how we get the dimension of our window using x_max() and y_max(). This is also the first example where we are writing code that computes which objects we want to display. It would have been unbearably tedious to define this grid by defining one named variable for each grid line. From that code, we get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_481_0.png)

