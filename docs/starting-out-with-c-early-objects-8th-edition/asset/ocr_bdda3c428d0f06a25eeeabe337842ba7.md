# Program 7-2 (continued)

```
// Get and display each circle's area
cout << "The area of circle1 is " << circle1.getArea() << endl;
cout << "The area of circle2 is " << circle2.getArea() << endl;

return 0;
}
```

Program Output is the same as for Program 7-1.

# Naming Conventions for Class Member Functions

Program 7-3 provides another example using classes and objects. It declares and implements a Rectangle class that has two private member variables and five public member functions. Notice that the names of the member functions in Program 7-3 all begin with the word set or the word get. Functions setLength and setWidth are mutator, or set, functions. It is common to name a mutator with the word set followed by the name of the member variable whose value it is setting. As you would expect, the setLength function sets the value of the length member variable and the setWidth function sets the value of the width member variable.

Member functions getLength and getWidth are accessor, or get, functions. It is common to name an accessor with the word get followed by the name of the member variable whose value it is getting. Function getLength returns the value stored in the length member variable, while getWidth returns the value stored in the width member variable. The member function getArea also has a name that begins with get because it gets and returns the area, even though it calculates this value rather than retrieving it from a member variable.

# Program 7-3

```
// This program implements a Rectangle class.
#include <iostream>
using namespace std;

// Rectangle class declaration
class Rectangle
{
private:
    double length;
    double width;
public:
    void setLength(double);
    void setWidth(double);
    double getLength();
    double getWidth();
    double getArea();
};
```

(program continues)