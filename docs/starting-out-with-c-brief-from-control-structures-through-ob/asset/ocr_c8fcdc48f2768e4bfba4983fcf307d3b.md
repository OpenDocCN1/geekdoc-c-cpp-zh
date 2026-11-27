```
class Cube : public Rectangle
{
protected:
    double height;
    double volume;
public:
    // Default constructor
    Cube() : Rectangle()
    { height = 0.0; volume = 0.0; }

    // Constructor #2
    Cube(double, double, double);

    double getHeight() const
    { return height; }

    double getVolume() const
    { return volume; }
};

// Cube class constructor #2
Cube::Cube(double w, double len, double h) : Rectangle(w, len)
{
    height = h;
    volume = getArea() * h;
}
```

The base class constructor is always executed before the derived class constructor. When the Rectangle constructor finishes, the cube constructor is then executed.

Any literal value or variable that is in scope may be used as an argument to the derived class constructor. Usually, one or more of the arguments passed to the derived class constructor are, in turn, passed to the base class constructor. The values that may be used as base class constructor arguments are

+   - Derived class constructor parameters
+   - Literal values
+   - Global variables that are accessible to the file containing the derived class constructor definition
+   - Expressions involving any of these items

Program 15-5 shows the Rectangle and Cube classes in use.

# Program 15-5

```
1 // This program demonstrates passing arguments to a base
2 // class constructor.
3 #include <iostream>
4 #include "Cube.h"
5 using namespace std;
6
```