Example 6.13 shows the base class definition.

```
EXAMPLE 6.13 src/derivation/shape1/shapes.h

[ . . . ]

class Shape {
public:
    virtual double area() = 0;
    virtual QString getName() = 0;
    virtual QString getDimensions() = 0;
    virtual ~Shape() {}
};
```

+   1. An abstract base class.
+   2. Pure virtual function.

getName(), area(), and getDimensions() are pure virtual functions. Because they are defined to be pure virtual, no function definition is required in the Shape class. Any concrete derived class must override and define all pure virtual base class functions for instantiation to be permitted. In other words, any derived class that does not override and define all pure virtual base class functions is, itself, an abstract class.

Example 6.14 shows the derived class definitions.

```
EXAMPLE 6.14 src/derivation/shape1/shapes.h

[ . . . ]

class Rectangle : public Shape {
public:
    Rectangle(double h, double w) :
        m_Height(h), m_Width(w) {}
    double area();
    QString getName();
    QString getDimensions();

protected:
    double m_Height, m_Width;
};

class Square : public Rectangle {
public:
    Square(double h)
```