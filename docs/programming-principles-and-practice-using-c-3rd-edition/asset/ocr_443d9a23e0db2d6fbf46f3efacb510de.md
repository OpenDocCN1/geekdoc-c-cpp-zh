a comment to be comprehensible to people other than the original programmer. We recommend using named functions for anything that doesn't easily fit on a line or two.

The lambda introducer can be used to give the lambda expression access to local variables (§21.2.3).

# 13.4 Axis

We use Axis wherever we present data (e.g., §13.6.4) because a graph without information that allows us to understand its scale is most often suspect. An Axis consists of a line, a number of “notches” on that line, and a text label. The Axis constructor computes the axis line and (optionally) the lines used as notches on that line:

```
struct Axis : Shape {     // representation left public
    enum Orientation { x, y, z };
    Axis(Orientation d, Point xy, int length, int number_of_notches=0, string label = "");
    void draw_specifics(Painter& painter) const override;
    void move(int dx, int dy) override;
    void set_color(Color c);
    Text label;
    Line line;
    Lines notches;
};
```

The label and notches objects are left public so that a user can manipulate them. For example, you can give the notches a different color from the line and move() the label to a more convenient location. Axis is an example of an object composed of several semi-independent objects.

The Axis constructor places the lines and adds the “notches” if number_of_notches is greater than zero:

```
Axis::Axis(Orientation d, Point xy, int length, int n, string lab)
    :label(Point(0,0),lab), line(xy, (d==x) ? Point(xy.x+length,xy.y) : Point(xy.x,xy.y-length))
{
    if (length<0) error("bad axis length");
    switch (d) {
    case Axis::x:
        if (1<n) {        // add notches
            int dist = length/n;
            int x = xy.x+dist;
            for (int i = 0; i<n; ++i) {
                notches.add(Point(x,xy.y),Point(x,xy.y-5));
                x += dist;
            }
        }
    }
}
```