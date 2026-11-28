```
static double calculateArea(double radius) {
    return PI * radius * radius;
}
};
...
```

In this example, `PI` is a static member of the `Circle` class. It is shared by all objects of the class and can be accessed using the class name (`Circle::PI`). The `calculateArea()` method is also declared as static and can be called using the class name (`Circle::calculateArea()`).

# ### Friend Functions

Friend functions are functions that are not members of a class but have access to its private and protected members. They can be declared as friends inside a class to grant them special access privileges.

```
...cpp
class Rectangle {
private:
    double length;
    double width;

public:
    Rectangle(double len, double wid) {
```