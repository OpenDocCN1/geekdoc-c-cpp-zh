# LISTING 10.3 PassObjectByValue.cpp

```
#include <iostream>
// CircleWithPrivateDataFields.h is defined in Listing 9.9
#include "CircleWithPrivateDataFields.h"
using namespace std;

void printCircle(Circle c)
{
    cout << "The area of the circle of "
         << c.getRadius() << " is " << c.getArea() << endl;
}

int main()
{
    Circle myCircle(5.0);
    printCircle(myCircle);

    return 0;
}
```

The area of the circle of 5 is 78.5397

The `Circle` class defined `CircleWithPrivateDataFields.h` from Listing 9.9 is included in line 3. The parameter for the `printCircle` function is defined as `Circle` (line 6). The `main` function creates a `Circle` object `myCircle` (line 14) and passes it to the `printCircle` function by value (line 15). To pass an object argument by value is to copy the object to the function parameter. So the object `c` in the `printCircle` function is independent of the object `myCircle` in the main function, as shown in Figure 10.9a.

![](bbox=[0.145, 0.575, 0.825, 0.655])

**FIGURE 10.9** You can pass an object to a function (a) by value or (b) by reference.

Listing 10.4 gives an example that passes an object by reference.

# LISTING 10.4 PassObjectByReference.cpp

```
#include <iostream>
#include "CircleWithPrivateDataFields.h"
using namespace std;

void printCircle(Circle & c)
{
    cout << "The area of the circle of "
         << c.getRadius() << " is " << c.getArea() << endl;
}

int main()
{
    Circle myCircle(5.0);
```