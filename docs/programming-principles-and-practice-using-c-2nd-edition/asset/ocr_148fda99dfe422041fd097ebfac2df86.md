the Polygon class. A Rectangle is characterized by its top left corner plus a width and height:

```
Rectangle r (Point(200,200), 100, 50);    // top left corner, width, height
win.attach(r);
win.set_label("Canvas #6");
win.wait_for_button();
```

From that, we get

![](bbox=[0.2, 0.27, 0.82, 0.58])

Please note that making a polyline with four points in the right places is not enough to make a Rectangle. It is easy to make a Closed polyline that looks like a Rectangle on the screen (you can even make an Open polyline that looks just like a Rectangle); for example:

```
Closed_polyline poly_rect;
poly_rect.add(Point(100,50));
poly_rect.add(Point(200,50));
poly_rect.add(Point(200,100));
poly_rect.add(Point(100,100));
win.attach(poly_rect);
```