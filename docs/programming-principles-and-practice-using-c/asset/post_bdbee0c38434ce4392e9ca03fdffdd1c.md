
| Graphics interface classes (continued) |
| :--- | :--- |
| Line | a line segment as we see it on the screen, defined by its two end Points |
| Open_polyline | a sequence of connected line segments defined by a sequence of Points |
| Closed_polyline | like an Open_polyline, except that a line segment connects the last Point to the first |
| Polygon | a Closed_polyline where no two line segments intersect |
| Text | a string of characters |
| Lines | a set of line segments defined by pairs of Points |
| Rectangle | a common shape optimized for quick and convenient display |
| Circle | a circle defined by a center and a radius |
| Ellipse | an ellipse defined by a center and two axes |
| Function | a function of one variable graphed in a range |
| Axis | a labeled axis |
| Mark | a point marked by a character (such as x or o) |
| Marks | a sequence of points indicated by marks (such as x and o) |
| Marked_polyline | an Open_polyline with its points indicated by marks |
| Image | the contents of an image file |

Chapter 15 examines Function and Axis. Chapter 16 presents the main GUI interface classes:

| GUI interface classes |
| :--- | :--- |
| Window | an area of the screen in which we display our graphics objects |
| Simple_window | a window with a "Next" button |
| Button | a rectangle, usually labeled, in a window that we can press to run one of our functions |
| In_box | a box, usually labeled, in a window into which a user can type a string |
| Out_box | a box, usually labeled, in a window into which our program can write a string |
| Menu | a vector of Buttons |

The source code is organized into files like this:

| Graphics interface source files |
| :--- | :--- |
| Point.h | Point |
| Graph.h | all other graphics interface classes |
| Window.h | Window |
| Simple_window.h | Simple_window |
| GUI.h | Button and the other GUI classes |
| Graph.cpp | definitions of functions from Graph.h |
| Window.cpp | definitions of functions from Window.h |
| GUI.cpp | definitions of functions from GUI.h |

In addition to the graphics classes, we present a class that happens to be useful for holding collections for Shapes or Widgets:

| A container of Shapes or Widgets |
| :--- | :--- |
| Vector_ref | a vector with an interface that makes it convenient for holding unnamed elements |

When you read the following sections, please don’t move too fast. There is little that isn’t pretty obvious, but the purpose of this chapter isn’t just to show you some pretty pictures – you see prettier pictures on your computer screen or television every day. The main points of this chapter are

- To show the correspondence between code and the pictures produced.
- To get you used to reading code and thinking about how it works.
- To get you to think about the design of code – in particular to think about how to represent concepts as classes in code. Why do those classes look the way they do? How else could they have looked? We made many, many design decisions, most of which could reasonably have been made differently; in some cases radically differently.

So please don’t rush. If you do, you’ll miss something important and you might then find the exercises unnecessarily hard.

## 13.2 Point and Line

The most basic part of any graphic system is the point. To define _point_ is to define how we organize our geometric space. Here, we use a conventional, computer-oriented layout of two-dimensional points defined by (x,y) integer coordinates. As described in §12.5, x coordinates go from 0 (representing the left-hand side of the screen) to max_x() (representing the right-hand side of the screen); y coordinates go from 0 (representing the top of the screen) to max_y() (representing the bottom of the screen).

As defined in Point.h, Point is simply a pair of ints (the coordinates):

```
struct Point {
    int x, y;
    Point(int xx, int yy) : x(xx), y(yy) { }
    Point() :x(0), y(0) { }
};

bool operator==(Point a, Point b) { return a.x==b.x && a.y==b.y; }
bool operator!=(Point a, Point b) { return !(a==b); }
```

In Graph.h, we find Shape, which we describe in detail in Chapter 14, and Line:

```
struct Line : Shape {    // a Line is a Shape defined by two Points
    Line(Point p1, Point p2);  // construct a Line from two Points
};
```

A Line is a kind of Shape. That's what " : Shape" means. Shape is called a base class for Line or simply a base of Line. Basically, Shape provides the facilities needed to make the definition of Line simple. Once we have a feel for the particular shapes, such as Line and Open_polyline, we'll explain what that implies (Chapter 14).

A Line is defined by two Points. Leaving out the "scaffolding" (#includes, etc. as described in §12.3), we can create lines and cause them to be drawn like this:

```
// draw two lines
Simple_window win1(Point(100,100),600,400,"two lines");
Line horizontal(Point(100,100),Point(200,100));  // make a horizontal line
Line vertical(Point(150,50),Point(150,150));     // make a vertical line
win1.attach(horizontal);   // attach the lines to the window
win1.attach(vertical);
win1.wait_for_button();    // display!
```

Executing that, we get

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_471_0.png)

As a user interface designed for simplicity, Line works quite well. You don't need to be Einstein to guess that

```
Line vertical(Point(150,50),Point(150,150));
```

creates a (vertical) line from (150,50) to (150,150). There are, of course, implementation details, but you don't have to know those to make Lines. The implementation of Line's constructor is correspondingly simple:

```
Line::Line(Point p1, Point p2) // construct a line from two points
{
    add(p1); // add p1 to this shape
    add(p2); // add p2 to this shape
}
```

That is, it simply “adds” two points. Adds to what? And how does a Line get drawn in a window? The answer lies in the Shape class. As we’ll describe in Chapter 14, Shape can hold points defining lines, knows how to draw lines defined by pairs of Points, and provides a function add() that allows an object to add to its Shape. The key point (sic!) here is that defining Line is trivial. Most of the implementation work is done by “the system” so that we can concentrate on writing simple classes that are easy to use.

From now on we'll leave out the definition of the Simple_window and the calls of attach(). Those are just more “scaffolding” that we need for a complete program but that adds little to the discussion of specific Shapes.

## 13.3 Lines

As it turns out, we rarely draw just one line. We tend to think in terms of objects consisting of many lines, such as triangles, polygons, paths, mazes, grids, bar graphs, mathematical functions, graphs of data, etc. One of the simplest such “composite graphical object classes” is Lines:

```
struct Lines : Shape { // related lines
  void draw_lines() const;
  void add(Point p1, Point p2); // add a line defined by two points
};
```

A Lines object is simply a collection of lines, each defined by a pair of Points. For example, had we considered the two lines from the Line example in §13.2 as part of a single graphical object, we could have defined them like this:

```
Lines yx;
yx.add(Point(100, 100), Point(200,100)); // first line: horizontal
yx.add(Point(150,50), Point(150,150)); // second line: vertical
```

This gives output that is indistinguishable (to the last pixel) from the Line version:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_472_0.png)

The only way we can tell that this is a different window is that we labeled them differently.

The difference between a set of Line objects and a set of lines in a Lines object is completely one of our view of what’s going on. By using Lines, we have expressed our opinion that the two lines belong together and should be manipulated together. For example, we can change the color of all lines that are part of a Lines object for a single command. On the other hand, we can give lines that are individual Line objects different colors. As a more realistic example, consider how to define a grid. A grid consists of a number of evenly spaced horizontal and vertical lines. However, we think of a grid as one “thing,” so we define those lines as part of a Lines object, which we call grid:

```
int x_size = win3.x_max();        // get the size of our window
int y_size = win3.y_max();
int x_grid = 80;
int y_grid = 40;
```

```
Lines grid;
for (int x=x_grid; x<x_size; x+=x_grid)
    grid.add(Point(x,0),Point(x,y_size));        // vertical line
for (int y = y_grid; y<y_size; y+=y_grid)
    grid.add(Point(0,y),Point(x_size,y));       // horizontal line
```

Note how we get the dimension of our window using x_max() and y_max(). This is also the first example where we are writing code that computes which objects we want to display. It would have been unbearably tedious to define this grid by defining one named variable for each grid line. From that code, we get

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_473_0.png)
