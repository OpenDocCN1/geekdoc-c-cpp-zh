

```cpp
5 class GeometricObject
6 {
7 public:
8    GeometricObject();
9    GeometricObject(const string& color, bool filled);
10   string getColor() const;
11   void setColor(const string& color);
12   bool isFilled() const;
13   void setFilled(bool filled);
14   string toString() const;
15 private:
16   string color;
17   bool filled;
18 };
19 // Must place semicolon here
20 #endif
```

![](img/a3e51f581794c1a71fc8822a36605679_585_0.png)

### FIGURE 15.1 The GeometricObject class is the base class for Circle and Rectangle.

The GeometricObject class is implemented in Listing 15.2. The toString function (lines 35–38) returns a string that describes the object. The string operator + is used to concatenate two strings and returns a new string object.

## LISTING 15.2 GeometricObject.cpp

```cpp
#include "GeometricObject.h"
GeometricObject::GeometricObject()
{
    color = "white";
    filled = false;
}
GeometricObject::GeometricObject(const string& color, bool filled)
{
    this->color = color;
    this->filled = filled;
}
string GeometricObject::getColor() const
{
    return color;
}
void GeometricObject::setColor(const string& color)
{
    this->color = color;
}
bool GeometricObject::isFilled() const
{
    return filled;
}
void GeometricObject::setFilled(bool filled)
{
    this->filled = filled;
}
string GeometricObject::toString() const
{
    return "Geometric Object";
}
```

The class definition for Circle is shown in Listing 15.3. Line 5 defines that the Circle class is derived from the base class GeometricObject. The syntax

![](img/a3e51f581794c1a71fc8822a36605679_586_0.png)

tells the compiler that the class is derived from the base class. So, all public members in GeometricObject are inherited in Circle.

## LISTING 15.3 DerivedCircle.h

```cpp
#ifndef CIRCLE_H
#define CIRCLE_H
#include "GeometricObject.h"
class Circle: public GeometricObject
6 {
7   public:
8     Circle();
9     Circle(double);
10    Circle(double radius, const string& color, bool filled);
11    void getRadius() const;
12    void setRadius(double);
13
14    double getArea() const;
15    double getPerimeter() const;
16    double getDiameter() const;
17    string toString() const;
18
19   private:
20    double radius;
21   }; // Must place semicolon here
22 #endif
```

The Circle class is implemented in Listing 15.4.

## LISTING 15.4 DerivedCircle.cpp

```cpp
#include "DerivedCircle.h"

// Construct a default circle object
Circle::Circle()
{
  radius = 1;
}

// Construct a circle object with specified radius
Circle::Circle(double radius)
{
  setRadius(radius);
}

// Construct a circle object with specified radius,
// color and filled values
Circle::Circle(double radius, const string& color, bool filled)
{
  setRadius(radius);
  setColor(color);
  setFilled(filled);
}

// Return the radius of this circle
double Circle::getRadius() const
{
  return radius;
}

// Set a new radius
void Circle::setRadius(double radius)
{
  this->radius = (radius >= 0) ? radius : 0;
}

// Return the area of this circle
double Circle::getArea() const
38 {
39     return radius * radius * 3.14159;
40 }
41
42 // Return the perimeter of this circle
43 double Circle::getPerimeter() const
44 {
45     return 2 * radius * 3.14159;
46 }
47
48 // Return the diameter of this circle
49 double Circle::getDiameter() const
50 {
51     return 2 * radius;
52 }
53
54 // Redefine the toString function
55 string Circle::toString() const
56 {
57     return "Circle object";
58 }
```

The constructor Circle(double radius, const string& color, bool filled) is implemented by invoking the setColor and setFilled functions to set the color and filled properties (lines 17-22). These two public functions are defined in the base class GeometricObject and are inherited in Circle. So, they can be used in the derived class. You might attempt to use the data fields color and filled directly in the constructor as follows:

```cpp
Circle::Circle(double radius, const string& c, bool f)
{
    this->radius = radius; // This is fine
    color = c; // Illegal since color is private in the base class
    filled = f; // Illegal since filled is private in the base class
}
```

This is wrong, because the private data fields color and filled in the GeometricObject class cannot be accessed in any other class than in the GeometricObject class itself. The only way to read and modify color and filled is through their get and set functions. The class Rectangle is defined in Listing 15.5. Line 5 defines that the Rectangle class is derived from the base class GeometricObject. The syntax

![](img/a3e51f581794c1a71fc8822a36605679_588_0.png)

tells the compiler that the class is derived from the base class. So, all public members in GeometricObject are inherited in Rectangle.

## LISTING 15.5 DerivedRectangle.h

```cpp
#ifndef RECTANGLE_H
#define RECTANGLE_H

#include "GeometricObject.h"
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

## LISTING 15.6 DerivedRectangle.cpp

```cpp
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
    setWidth(width);
    setHeight(height);
}

Rectangle::Rectangle(double width, double height,
                     const string& color, bool filled)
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

Listing 15.7 gives a test program that uses these three classes—GeometricObject, Circle, and Rectangle.

## LISTING 15.7 TestGeometricObject.cpp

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
21 << " filled: " << (circle.isFilled() ? "true" : "false")
22 << " radius: " << circle.getRadius()
23 << " area: " << circle.getArea()
24 << " perimeter: " << circle.getPerimeter() << endl;

    Rectangle rectangle(2, 3);
    rectangle.setColor("orange");
    rectangle.setFilled(true);

    cout << rectangle.toString() << endl
    << " filled: " << (rectangle.isFilled() ? "true" : "false")
    << " width: " << rectangle.getWidth()
    << " height: " << rectangle.getHeight()
    << " area: " << rectangle.getArea()
    << " perimeter: " << rectangle.getPerimeter() << endl;

    return 0;
}
```

Geometric Object
color: red filled: true
Circle object
color: black filled: false radius: 5 area: 78.5397 perimeter: 31.4159
Rectangle object
color: black filled: false width: 2 height: 3 area: 6 perimeter: 10

The program creates a GeometricObject and invokes its functions setColor, setFilled, toString, getColor, and isFilled in lines 9–14.

The program creates a Circle object and invokes its functions setColor, setFilled, toString, getColor, isFilled, getRadius, getArea, and getPerimeter in lines 16–24. Note that the setColor and setFilled functions are defined in the GeometricObject class and inherited in the Circle class.

The program creates a Rectangle object and invokes its functions setColor, setFilled, toString, getColor, isFilled, getWidth, getHeight, getArea, and getPerimeter in lines 26–35. Note that the setColor and setFilled functions are defined in the GeometricObject class and inherited in the Rectangle class.

Note the following points about inheritance:

- Private data fields in a base class are not accessible outside the class. Therefore, they cannot be used directly in a derived class. They can, however, be accessed/mutated through public accessor/mutator if defined in the base class.
- Not all is-a relationships should be modeled using inheritance. For example, a square is not a rectangle, but you should not define a Square class to extend a Rectangle class, because there is nothing to extend (or supplement) from a rectangle to a square. Rather, you should define a Square class to extend the GeometricObject class. For class A to extend class B, A should contain more detailed information than B.
- Inheritance is used to model the is-a relationship. Do not blindly extend a class just for the sake of reusing functions. For example, it makes no sense for a Tree class to extend a Person class, even though they share common properties such as height and weight. A derived class and its base class must have the is-a relationship.
- C++ allows you to derive a derived class from several classes. This capability is known as multiple inheritance, which is discussed in Supplement IV.A.

