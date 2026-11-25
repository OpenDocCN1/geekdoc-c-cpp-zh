We can use Ellipse like this:

```
Ellipse e1 (Point(200,200),50,50);
Ellipse e2 (Point(200,200),100,50);
Ellipse e3 (Point(200,200),100,150);
```

This gives us three ellipses with a common center but different-size axes:

![](bbox=[0.233, 0.27, 0.85, 0.59])

Note that an Ellipse with major()==minor() looks exactly like a circle.

Another popular view of an ellipse specifies two foci plus a sum of distances from a point to the foci. Given an Ellipse, we can compute a focus. For example:

```
Point focus1() const
{
    if (h<=w)     // foci are on the x axis:
        return (center(),x+int(sqrt(double(w*w-h*h))),center(),y);
    else          // foci are on the y axis:
        return (center(),x,center(),y+int(sqrt(double(h*h-w*w))));
}
```