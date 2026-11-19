```
class Rectangle: public GeometricObject
{
public:
Rectangle();
Rectangle(double width, double height);
Rectangle(double width, double height,
const string& color, bool filled);
double getWidth() const;
void setWidth(double);
double getHeight() const;
void setHeight(double);
double getArea() const;
double getPerimeter() const;
string toString() const;
private:
double width;
double height;
}; // Must place semicolon here
#endif
```

The `Rectangle` class is implemented in Listing 15.6.

# Listing 15.6 DerivedRectangle.cpp

```
#include "DerivedRectangle.h"

// Construct a default rectangle object
Rectangle::Rectangle()
{
width = 1;
height = 1;
}

// Construct a rectangle object with specified width and height
Rectangle::Rectangle(double width, double height)
{
setwidth(width);
setheight(height);
}

Rectangle::Rectangle(
double width, double height, const string& color, bool filled)
{
setWidth(width);
setHeight(height);
setColor(color);
setFilled(filled);
}

// Return the width of this rectangle
double Rectangle::getWidth() const
{
return width;
}

// Set a new radius
```