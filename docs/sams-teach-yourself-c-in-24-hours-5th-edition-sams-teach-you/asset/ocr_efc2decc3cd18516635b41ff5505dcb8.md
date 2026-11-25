# LISTING 9.3 Continued

```
int getRight() const { return right; }
Point getUpperLeft() const { return upperLeft; }
Point getLowerLeft() const { return lowerLeft; }
Point getUpperRight() const { return upperRight; }
Point getLowerRight() const { return lowerRight; }
void setUpperRight(Point location);
void setUpperLeft(Point location);
void setLowerRight(Point location);
void setLowerLeft(Point location);
void setTop(int newTop);
void setLeft (int newLeft);
void setBottom (int newBottom);
void setRight (int newRight);
int getArea() const;
private:
    Point upperLeft;
    Point upperRight;
    Point lowerLeft;
    Point lowerRight;
    int top;
    int left;
    int bottom;
    int right;
};
```

# LISTING 9.4 The Full Text of Rectangle.cpp

```
#include "Rectangle.hpp"
Rectangle::Rectangle(int newTop, int newLeft, int newBottom, int newRight)
{
    top = newTop;
    left = newLeft;
    bottom = newBottom;
    right = newRight;
    upperLeft.setX(left);
    upperLeft.setY(top);
    upperRight.setX(right);
    upperRight.setY(top);
    lowerLeft.setX(left);
    lowerLeft.setY(bottom);
    lowerRight.setX(right);
    lowerRight.setY(bottom);
}
void Rectangle::setUpperLeft(Point location)
{
    upperleft = location;
```