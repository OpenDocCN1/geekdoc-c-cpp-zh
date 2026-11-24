Note that color and style apply to all lines of a shape. That is one of the advantages of grouping many lines into a single graphics object, such as a Lines, Open_polyline, or Polygon. If we want to control the color or style for lines separately, we must define them as separate Lines. For example:

```
horizontal.set_color(Color::red);
vertical.set_color(Color::green);
```

This gives us

![](bbox=[0.21, 0.282, 0.78, 0.592])

# 13.6 Open_polyline

An Open_polyline is a shape that is composed of a series of connected line segments defined by a series of points. Phy is the Greek word for "many", and polyline is a fairly conventional name for a shape composed of many lines. For example:

```
Open_polyline opl;
opl.add(Point(100,100));
opl.add(Point(150,200));
opl.add(Point(250,250));
opl.add(Point(300,200));
```

This draws the shape that you get by connecting the points: