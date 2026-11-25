
![](img/6af7720f6819df1efc73b9c641320024_331_0.png)

As a user interface designed for simplicity, Line works quite well. You don't need to be Einstein to guess that
Line vertical (Point(150,50),Point(150,150));
creates a (vertical) line from (150,50) to (150,150). There are, of course, implementation details, but you don't have to know them to make Lines. The implementation of Line's constructor is correspondingly simple:

```
Line::Line(Point p1, Point p2) // construct a line from two points
{
    add(p1); // add p1 to this shape
    add(p2); // add p2 to this shape
}
```

That is, it simply “adds” two points. Adds to what? And how does a Line get drawn in a window? The answer lies in the Shape class. As we’ll describe in Chapter 12, Shape can hold points defining lines, knows how to draw lines defined by pairs of Points, and provides a function add() that allows an object to add a Point to its Shape. The key point (sic!) here is that defining Line is trivial. Most of the implementation work is done by “the system” so that we can concentrate on writing simple classes that are easy to use.

From now on we’ll also leave out the definition of the Simple_window (§14.3) and the calls of attach() and set_label(). Those are just more “scaffolding” that we need for a complete program but that adds little to the discussion of specific Shapes.

## 11.3 Lines

As it turns out, we rarely draw just one line. We tend to think in terms of objects consisting of many lines, such as triangles, polygons, paths, mazes, grids, bar graphs, mathematical functions, graphs of data, etc. One of the simplest such “composite graphical object classes” is Lines:

```
struct Lines : Shape { // related lines
    Lines(initializer_list<Point*> lst = {}); // by default, an empty list
    void draw_specific(Painter& painter) const override;
    void add(Point p1, Point p2);
};
```

The override means “use this draw_specific rather than Shape’s for Lines” (§12.3.3).

A Lines object is simply a Shape (§12.2) that consists of a collection of lines, each defined by a pair of Points. For example, had we considered the two lines from the Line example in §11.2 as part of a single graphical object, we could have defined them like this:

```
Lines y;
y.add(Point{100,100}, Point{200,100}); // first line: horizontal
y.add(Point{150,50}, Point{150,150}); // second line: vertical
```

This gives output that is indistinguishable (to the last pixel) from the Line version:

![](img/6af7720f6819df1efc73b9c641320024_332_0.png)

The only way we can tell that this is a different window is that we labeled them differently.

The difference between a set of Line objects and a set of lines in a Lines object is completely one of our view of what’s going on. By using Lines, we have expressed our opinion that the two lines belong together and should be manipulated together. For example, we can change the color of all lines that are part of a Lines object with a single command. On the other hand, we can give lines that are individual Line objects different colors. As a more realistic example, consider how to define a grid. A grid consists of a number of evenly spaced horizontal and vertical lines. However, we think of a grid as one “thing,” so we define those lines as part of a Lines object:

```
int x_size = win3.x_max();        // I get the size of our window
int y_size = win3.y_max();
int x_grid = 80;
int y_grid = 40;
```

```
Lines grid;
for (int x=x_grid; x<x_size; x+=x_grid)
    grid.add(Point(x,0),Point(x,y_size));    // vertical line
for (int y = y_grid; y<y_size; y+=y_grid)
    grid.add(Point(0,y),Point(x_size,y));    // horizontal line
```

Note how we get the dimensions of our window using x_max() and y_max()). This is also the first example where we are writing code that computes which objects we want to display. It would have been unbearably tedious to define this grid by defining one named variable for each grid line. From that code, we get

![](img/6af7720f6819df1efc73b9c641320024_333_0.png)

Let's return to the design of Lines. How are the member functions of class Lines implemented? Lines provides just two constructors and two operations.

The add() function simply adds a line defined by a pair of points to the set of lines to be displayed, and asks for the modified object to be redrawn in the Window:

```
void Lines::add(Point p1, Point p2)
{
    Shape::add(p1);
    Shape::add(p2);
    redraw();
}
```

Yes, the Shape:: qualification is needed because otherwise the compiler would see add(p1) as an (illegal) attempt to call Lines' add() rather than Shape's add().

The draw_specific() function draws the lines defined using add():

```
void Lines::draw_specific(Painter& painter) const
{
    if (color().visibility())
    for (int i=1; i<number_of_points(); i+=2)
    painter.draw_line(point(i-1),point(i));
}
```

That is, Lines::draw_specific() takes two points at a time (starting with points 0 and 1) and draws the line between them using the underlying library's line-drawing function (Painter::draw_line()). A Painter is an object that holds the information about how an object is to be displayed on a screen. It defines the mapping from the concepts (such as Color and Line_style) in our interface library to the Qt versions of such concepts represented as a QPainter. QPainter is a complex and highly optimized class that we will not describe. Efficient quality rendering of information is a non-trivial art and here we will just use painters in simple ways, such as to draw a straight line.

For this example, we simply used the default color (black). Visibility is a property of the Lines' Color object (§11.4), so we have to check that the lines are meant to be visible before drawing them. We don't need to check that the number of points is even – Lines' add() can add only pairs of points. The functions number_of_points() and point() are defined in class Shape (§12.2) and have their obvious meaning.

As we explain in §12.2.3, draw_specific() is called by draw() that in turn is called “the system” when a Shape needs to appear. These two functions provide read-only access to a Shape's points. The member function draw_specific() is defined to be const (see §8.7.4) because it doesn't modify the shape.

### 11.3.1 Initialization

The Lines constructor takes an initializer_list of pairs of Points, each defining a line. Given that initializer-list constructor (§17.3), we can simply define Lines starting out with 0, 1, 2, 3, ... lines. For example, the first Lines example could be written like this:

```
Lines x = {
    {Point{100,100}, Point{200,100}}, // first line: horizontal
    {Point{150,50}, Point{150,150}} // second line: vertical
};
```

or even like this:

```
Lines x = {
    {{100,100}, {200,100}}, // first line: horizontal
    {{150,50}, {150,150}} // second line: vertical
};
```

The initializer-list constructor is easily defined; just check that the number of points is even and let Shape's list constructor do the work:

```
void Lines::Lines(initializer_list<Point> lst)
    : Shape(lst)
{
    if (lst.size() % 2)
        error("odd number of points for Lines");
}
```

The initializer_list type is defined in the standard library (§17.3, §20.2.2).

The default constructor, Lines(), simply sees an empty list () and creates an empty object (containing no lines): the model constructor with no points and then add()ing pairs of points as needed is more flexible than any constructor could be. In particular, it allows us to add lines later.

## 11.4 Color

Color is the type we use to represent color. We can use Color like this:

```
grid.set_color(Color::red);
```

This colors the lines defined in grid red so that we get

![](img/6af7720f6819df1efc73b9c641320024_335_0.png)

Color defines the notion of a color and gives symbolic names to a few of the more common colors:

```
struct Color {
    enum Color_type {
        red, blue, green,
        yellow, white, black,
        magenta, cyan, dark_red,
        dark_green, dark_yellow, dark_blue,
        dark_magenta, dark_cyan,
        palette_index,
        rgb
    };
    enum Transparency { invisible = 0, visible=255 };

    Color(Color_type c) :ct(c), v{visible} { } // named colors
    Color(Color_type cc, Transparency vv) :ct{cc}, v{vv} { }
    Color(int cc) // choose from palette of 256 popular colors
        :ct(Color_type::palette_index), v{visible} { }
    Color(Transparency vv) :ct(Color_type::black), v{vv} { }
    Color(int r, int g, int b) :ct(Color_type::rgb), rgb_color{r,g,b}, v{visible} { } // RGB

    int as_int() const { return c; }
    int red_component() const { return rgb_color.r; }
    int green_component() const { return rgb_color.g; }
    int blue_component() const { return rgb_color.b; }
    Color_type type() const { return ct; }

    char visibility() const { return v; }
    void set_visibility(Transparency vv) { v=vv; }

    private:
        int c = 0;
        Color_type ct = black;
        struct Rgb { int r; int g; int b; };
        Rgb rgb_color = {0,0,0};
        Transparency v;
};
```

The purpose of Color is

- To hide the implementation's notion of color
- To map between integer encodings of colors and the implementation's notion of color
- To give the color constants a scope
- To provide a simple version of transparency (visible and invisible)

As ever, when a class represents something in the real world that people can see and care about, complexity and alternatives creep in.

You can pick colors

- From the list of named colors, for example, Color::dark_blue.
- By picking from a small "palette" of colors that most screens display well by specifying a value in the range 0–255; for example, Color(99) is a dark green (§11.7.3).
