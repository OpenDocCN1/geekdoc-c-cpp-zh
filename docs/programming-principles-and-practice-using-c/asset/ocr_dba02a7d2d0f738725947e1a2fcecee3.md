hexagon." On the other hand, if we changed one of the points of a rectangle, the result would still be a rectangle. In fact, we didn't find a need for set_point(s) in our example classes and code, so set_point() is there, just to ensure that the rule that we can read and set every attribute of a Shape holds. For example, if we wanted a Mutable_rectangle, we could derive it from Rectangle and provide operations to change the points.

We made the vector of Points, points, private to protect it against undesired modification. To make it useful, we also need to provide access to it:

```
void Shape::set_point(int i, Point p)    // not used; not necessary so far
{
    points[i] = p;
}
```

```
Point Shape::point(int i) const
{
    return points[i];
}
```

```
int Shape::number_of_points() const
{
    return points.size();
}
```

In derived class member functions, these functions are used like this:

```
void Lines::draw_lines() const
    // draw lines connecting pairs of points
{
    for (int i=1; i<number_of_points(); i+=2)
        fl_line(points(i-1).x_point(i-1),y_point(i),x_point(i),y);
}
```

You need not worry about all those trivial access functions. Are they not inefficient? Do they slow down the program? Do they increase the size of the program? No, they will all be compiled away ("inlined") by the compiler. Calling number_of_points() will take up exactly as many bytes of memory and execute exactly as many instructions as calling points.size() directly.

These access control considerations and decisions are important. We could have provided this close-to-minimal version of Shape:

```
struct Shape {    // close-to-minimal definition — too simple — not used
    Shape();
    void draw() const;    // deal with color and call draw_lines
}
```