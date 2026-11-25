The label and notches objects are left public so that a user can manipulate them. For example, you can give the notches a different color from the line and move() the label to a more convenient location. Axis is an example of an object composed of several semi-independent objects.

The Axis constructor places the lines and adds the “notches” if number_of_notches is greater than zero:

```
Axis::Axis(Orientation d, Point xy, int length, int n, string lab)
    :label(Point(0,0), lab)
{
    if (length<0) error("bad axis length");
    switch (d)
    case Axis::x:
    { Shape::add(xy); // axis line
    Shape::add(Point(xy.x+length,xy.y));

    if (0<n) { // add notches
        int dist = length/n;
        int x = xy.x+dist;
        for (int i = 0; i<n; ++i) {
            notches.add(Point(x,xy.y),Point(x,xy.y-5));
            x += dist;
        }
    }

    label.move(length/3,xy.y+20); // put the label under the line
    break;
    }
    case Axis::y:
    { Shape::add(xy); // a y axis goes up
    Shape::add(Point(xy.x,xy.y-length));

    if (0<n) { // add notches
        int dist = length/n;
        int y = xy.y-dist;
        for (int i = 0; i<n; ++i) {
            notches.add(Point(xy,x,y),Point(xy.x+5,y));
            y -= dist;
        }
    }
```