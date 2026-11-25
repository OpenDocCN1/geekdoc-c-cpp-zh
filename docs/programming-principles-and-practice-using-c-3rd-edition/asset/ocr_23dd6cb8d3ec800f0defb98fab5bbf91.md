The trouble is that Polygon’s invariant “the points represent a polygon” can’t be verified until all points have been defined; that is, we are not – as strongly recommended – establishing Polygon’s invariant in its constructor. We considered removing add() and requiring that a Polygon always be completely specified by an initializing list with at least three points, but that would have complicated uses where a program generated a sequence of points.

# 11.7.2 Rectangle

The most common shape on screen is a rectangle. The reasons for that are partly cultural (most of our doors, windows, pictures, walls, bookcases, pages, etc. are also rectangular) and partly technical (keeping a coordinate within rectangular space is simpler than for any other shaped space). Anyway, rectangles are so common that GUI systems support them directly rather than treating them simply as polygons that happen to have four corners and right angles.

```
struct Rectangle : Shape {
    Rectangle(Point xy, int ww, int hh);
    Rectangle(Point x, Point y);

    void draw_specific(Painter& painter) const override;

    int height() const { return h; }
    int width() const { return w; }

private:
    int w;    // width
    int h;    // height
};
```

We can specify a rectangle by two points (top left and bottom right) or by one point (top left) and a width and a height. The constructors can be defined like this:

```
Rectangle::Rectangle(Point xy, int ww, int hh)
:w(ww ), h(hh )
{
    if (h<=0 || w<=0)
        error("Bad rectangle: non-positive side");
    add(xy);
}
```

```
Rectangle::Rectangle(Point x, Point y)
:w{ y.x – x.x }, h{ y.y – x.y }
{
    if (h<=0 || w<=0)
        error("Bad rectangle: first point is not top left");
    add(x);
}
```

Each constructor initializes the members h and w appropriately (using the member initialization syntax; see §8.2) and stores away the top left corner point in the Rectangle’s base Shape (using add()). In addition, it does a simple sanity check; we don’t really want Rectangles with non-positive width or height.