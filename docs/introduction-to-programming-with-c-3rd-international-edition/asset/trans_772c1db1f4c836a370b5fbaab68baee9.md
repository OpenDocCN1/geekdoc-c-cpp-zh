

![](img/ee1edca5e149dc7b6a059a942086b278_607_0.png)

### 图 15.2 新的 GeometricObject 类包含抽象函数。

GeometricObject 类与普通类类似，但你无法从中创建对象，因为它是抽象类。如果你尝试从 GeometricObject 创建对象，编译器将报告错误。清单 15.14 提供了 GeometricObject 类的实现。

## 清单 15.14 AbstractGeometricObject.cpp

```
#include "AbstractGeometricObject.h"   // include header

GeometricObject::GeometricObject()
{
    color = "white";
    filled = false;
}

GeometricObject::GeometricObject(const string& color, bool filled)
{
    setColor(color);
    setFilled(filled);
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

清单 15.15、15.16、15.17 和 15.18 显示了从抽象 GeometricObject 派生的新 Circle 和 Rectangle 类的文件。

## 清单 15.15 DerivedCircleFromAbstractGeometricObject.h

```
#ifndef CIRCLE_H
#define CIRCLE_H

#include "AbstractGeometricObject.h"

class Circle: public GeometricObject
{
public:
    Circle();
    Circle(double);
    Circle(double radius, const string& color, bool filled);
    double getRadius() const;
    void setRadius(double);
    double getArea() const;
    double getPerimeter() const;
    double getDiameter() const;

private:
    double radius;
}; // Must place semicolon here

#endif
```

## 清单 15.16 DerivedCircleFromAbstractGeometricObject.cpp

```
#include "DerivedCircleFromAbstractGeometricObject.h"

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

// Construct a circle object with specified radius, color, filled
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
{
  return radius * radius * 3.14159;
}

// Return the perimeter of this circle
double Circle::getPerimeter() const
{
  return 2 * radius * 3.14159;
}

// Return the diameter of this circle
double Circle::getDiameter() const
{
  return 2 * radius;
}
```

## 清单 15.17 DerivedRectangleFromAbstractGeometricObject.h

```
#ifndef RECTANGLE_H
#define RECTANGLE_H
#include "AbstractGeometricObject.h"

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

private:
  double width;
  double height;
}; // Must place semicolon here

#endif
```

## 清单 15.18 DerivedRectangleFromAbstractGeometricObject.cpp

```
#include "DerivedRectangleFromAbstractGeometricObject.h"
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

// Construct a rectangle object with width, height, color, filled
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
  this->width = (width > 0) ? width : 0;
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
```

你可能会疑惑，抽象函数 getArea 和 getPerimeter 是否应该从 GeometricObject 类中移除。清单 15.19 中的以下示例展示了在 GeometricObject 类中定义它们的好处。

此示例展示了一个程序，该程序创建两个几何对象（一个圆和一个矩形），调用 equalArea 函数来检查两个对象的面积是否相等，并调用 displayGeometricObject 函数来显示这些对象。

## 清单 15.19 TestAbstractGeometricObject.cpp

```
#include "AbstractGeometricObject.h"       // include header file
#include "DerivedCircleFromAbstractGeometricObject.h"
#include "DerivedRectangleFromAbstractGeometricObject.h"
#include <iostream>
using namespace std;

// A function for comparing the areas of two geometric objects
bool equalArea(const GeometricObject& g1,
    const GeometricObject& g2)
{
    return g1.getArea() == g2.getArea();       // dynamic binding
}

// A function for displaying a geometric object
void displayGeometricObject(const GeometricObject& g)
{
    cout << "The area is " << g.getArea() << endl;       // dynamic binding
    cout << "The perimeter is " << g.getPerimeter() << endl;       // dynamic binding
}

int main()
{
    Circle circle(5);
    Rectangle rectangle(5, 3);

    cout << "Circle info: " << endl;
    displayGeometricObject(circle);
    cout << "\nRectangle info: " << endl;
    displayGeometricObject(rectangle);

    cout << "\nThe two objects have the same area? " <<
    (equalArea(circle, rectangle) ? "Yes" : "No") << endl;

    return 0;
}
```

```
Circle info:
The area is 78.5397
The perimeter is 31.4159

Rectangle info:
The area is 15
The perimeter is 16

The two objects have the same area? No
```

该程序在第 23–24 行创建一个 `Circle` 对象和一个 `Rectangle` 对象。
在 `GeometricObject` 类中定义的纯虚函数 `getArea()` 和 `getPerimeter()` 在 `Circle` 类和 `Rectangle` 类中被重写。
当调用 `displayGeometricObject(circle)`（第 27 行）时，将使用 `Circle` 类中定义的 `getArea` 和 `getPerimeter` 函数；当调用 `displayGeometricObject(rectangle)`（第 30 行）时，将使用 `Rectangle` 类中定义的 `getArea` 和 `getPerimeter` 函数。C++ 会在运行时根据对象的类型动态确定调用哪个函数。
同样，当调用 `equalArea(circle, rectangle)`（第 33 行）时，由于 `g1` 是圆，因此对 `g1.getArea()` 使用 `Circle` 类中定义的 `getArea` 函数；同样，由于 `g2` 是矩形，因此对 `g2.getArea()` 使用 `Rectangle` 类中定义的 `getArea` 函数。
请注意，如果 `getArea` 和 `getPerimeter` 函数未在 `GeometricObject` 中定义，则无法在此程序中定义 `equalArea` 和 `displayGeometricObject` 函数。因此，你现在看到了在 `GeometricObject` 中定义抽象函数的好处。

- 15.18 如何定义纯虚函数？
- 15.19 以下代码有什么问题？

```
class A
{
public:
   virtual void f() = 0;
};

int main()
{
   A a;
   return 0;
}
```

