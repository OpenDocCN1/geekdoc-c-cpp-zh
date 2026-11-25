![](bbox=[0.245, 0.11, 0.795, 0.43])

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