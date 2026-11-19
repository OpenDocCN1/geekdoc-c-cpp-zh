```
```cpp
void Rectangle::setWidth(double width)
{
   this->width = (width >= 0) ? width : 0;
}

// Return the height of this rectangle
double Rectangle::getHeight() const
{
   return height;
}

// Set a new height
void Rectangle::setHeight(double height)
{
   this->height = (height >= 0) ? height : 0;
}

// Return the area of this rectangle
double Rectangle::getArea() const
{
   return width * height;
}

// Return the perimeter of this rectangle
double Rectangle::getPerimeter() const
{
   return 2 * (width + height);
}

// Redefine the toString function, to be covered in Section 15.5
string Rectangle::toString() const
{
   return "Rectangle object";
}
```
```

Listing 15.7 gives a test program that uses these three classes—GeometricObject, Circle, and Rectangle.

# LISTING 15.7 TestGeometricObject.cpp

```
```cpp
#include "GeometricObject.h"
#include "DerivedCircle.h"
#include "DerivedRectangle.h"
#include <iostream>
using namespace std;

int main()
{
   GeometricObject shape;
   shape.setColor("red");
   shape.setFilled(true);
   cout << shape.toString() << endl
      << " color: " << shape.getColor()
      << " filled: " << (shape.isFilled() ? "true" : "false") << endl;

   Circle circle(5);
   circle.setColor("black");
   circle.setFilled(false);
   cout << circle.toString() << endl
      << " color: " << circle.getColor()
```
```