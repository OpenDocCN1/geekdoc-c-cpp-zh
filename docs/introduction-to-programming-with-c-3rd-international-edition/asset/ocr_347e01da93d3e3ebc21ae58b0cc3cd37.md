```
16 {
17     return color;
18 }
19
20 void GeometricObject::setColor(const string& color)
21 {
22     this->color = color;
23 }
24
25 bool GeometricObject::isFilled() const
26 {
27     return filled;
28 }
29
30 void GeometricObject::setFilled(bool filled)
31 {
32     this->filled = filled;
33 }
34
35 string GeometricObject::toString() const
36 {
37     return "Geometric Object";
38 }
```

Listings 15.15, 15.16, 15.17, and 15.18 show the files for the new Circle and Rectangle classes derived from the abstract GeometricObject.

# Listing 15.15 DerivedCircleFromAbstractGeometricObject.h

```
1 #ifndef CIRCLE_H
2 #define CIRCLE_H
3
4 #include "AbstractGeometricObject.h"
5
6 class Circle: public GeometricObject
7 {
8 public:
9     Circle();
10     Circle(double);
11     Circle(double radius, const string& color, bool filled);
12     double getRadius() const;
13     void setRadius(double);
14     double getArea() const;
15     double getPerimeter() const;
16     double getDiameter() const;
17
18 private:
19     double radius;
20 }; // Must place semicolon here
21
22 #endif
```

# Listing 15.16 DerivedCircleFromAbstractGeometricObject.cpp

```
1 #include "DerivedCircleFromAbstractGeometricObject.h"
2
3 // Construct a default circle object
4 Circle::Circle()
```