# Circle

# Triangle

# Smiley

The arrows represent inheritance relationships. For example, class Circle is derived from class Shape. To represent that simple diagram in code, we must first specify a class that defines the general properties of all shapes:

# Section 3.2.4

# Class Hierarchies

69

```
class Shape {
public:
    virtual Point center() const =0;
// pure virtual
    virtual void move(Point to) =0;
    virtual void draw() const = 0;
// draw on current "Canvas"
    virtual void rotate(int angle) = 0;
    virtual ~Shape() {
// destructor
// ...
};
```