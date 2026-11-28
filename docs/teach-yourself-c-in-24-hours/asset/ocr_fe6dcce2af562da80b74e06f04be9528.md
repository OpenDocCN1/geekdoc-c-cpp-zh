The getSpeed() function is declared on line 8 of Listing 9.1 and its inline implementation is provided. Lines 10–19 provide more inline functions.

Line 1 of Listing 9.2 is a preprocessor directive to include the header file Tricycle.hpp in the source code.

# Classes with Other Classes as Member Data

It is not uncommon to build a complex class by declaring simpler classes and including them in the declaration of the more complicated class.

For example, you might declare a Wheel class, Motor class, Transmission class, and so forth, and then combine them into a Car class. This declares a “has-a” relationship: A car has a motor, it has wheels, and it has a transmission.

Consider a second example. A rectangle is composed of four lines. Each line is defined by two points. A point is defined by x and y coordinates. Listing 9.3 shows a complete declaration of a Rectangle class as it might appear in Rectangle.hpp.

Because a rectangle is defined as four lines connecting four points, and each point refers to a coordinate on a graph, a Point class is first declared to hold the x and y coordinates of each point. Listing 9.4 shows a complete declaration of both classes.

# LISTING 9.3 The Full Text of Rectangle.hpp

```
1: #include <iostream>
2:
3: class Point
4: {
5:     // no constructor, use default
6: public:
7:     void setX(int newX) { x = newX; }
8:     void setY(int newY) { y = newY; }
9:     int getX() const { return x; }
10:    int getY() const { return y; }
11: private:
12:    int x;
13:    int y;
14: };
15:
16: class Rectangle
17: {
18: public:
19:   Rectangle(int newTop, int newLeft, int newBottom, int newRight);
20:   ~Rectangle() {}
21:
22:   int getTop() const { return top; }
23:   int getLeft() const { return left; }
24:   int getBottom() const { return bottom; }
```