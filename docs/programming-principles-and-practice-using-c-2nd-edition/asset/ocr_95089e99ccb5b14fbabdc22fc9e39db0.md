# 13.16 Mark

A Point is simply a location in a Window. It is not something we draw or something we can see. If we want to mark a single Point so that we can see it, we can indicate it by a pair of lines as in §13.2 or by using Marks. That’s a bit verbose, so we have a simple version of Marks that is initialized by a point and a character. For example, we could mark the centers of our circles from §13.12 like this:

```
Mark m1 (Point(100,200),'x');
Mark m2 (Point(150,200),'y');
Mark m3 (Point(200,200),'2');
c1.set_color(Color::blue);
c2.set_color(Color::red);
c3.set_color(Color::green);
```

This produces

![](bbox=[0.16, 0.4, 0.78, 0.72])

A Mark is simply a Marks with its initial (and typically only) point given immediately:

```
struct Mark : Marks {
Mark(Point xy, char c) : Marks(string(1,c))
{
add(xy);
}
```