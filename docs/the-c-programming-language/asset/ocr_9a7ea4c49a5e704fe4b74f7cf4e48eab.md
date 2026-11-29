sense only as the base of some class derived from it. This can be seen from the fact that it is not possible to provide sensible definitions for its virtual functions:

```
```cpp
class Shape {
public:
    virtual void rotate(int) { throw runtime_error("Shape::rotate"); }  // illegal
    virtual void draw() const { throw runtime_error("Shape::draw"); }
    // ...
};
```
```

Trying to make a shape of this unspecified kind is silly but legal:

```
```cpp
Shape s;  // silly: "shapeless shape"
```
```

It is silly because every operation on s will result in an error. A better alternative is to declare the virtual functions of class Shape to be pure virtual functions. A virtual function is “made pure” by the “pseudo initializer” = 0:

```
```cpp
class Shape {        // abstract class
public:
    virtual void rotate(int) = 0;        // pure virtual function
    virtual void draw() const = 0;       // pure virtual function
    virtual bool is_closed() const = 0;  // pure virtual function
    // ...
    virtual ~Shape();                    // virtual
};
```
```

A class with one or more pure virtual functions is an abstract class, and no objects of that abstract class can be created:

```
```cpp
Shape s;  // error: variable of abstract class Shape
```
```

An abstract class is intended as an interface to objects accessed through pointers and references (to preserve polymorphic behavior). Consequently, it is usually important for an abstract class to have a virtual destructor (§3.2.4, §21.2.2). Because the interface provided by an abstract class cannot be used to create objects using a constructor, abstract classes don’t usually have constructors. An abstract class can be used only as an interface to other classes. For example:

```
```cpp
class Point { /* ... */ };

class Circle : public Shape {
public:
    void rotate(int) override { }
    void draw() const override;
    bool is_closed() const override { return true; }

    Circle(Point p, int r);
private:
    Point center;
    int radius;
};
```
```