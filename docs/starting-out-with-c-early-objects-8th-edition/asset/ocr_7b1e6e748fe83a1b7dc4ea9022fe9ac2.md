Program 7-5 modifies Program 7-2 to include a constructor that initializes an object's member data. The constructor is defined outside of the class.

# Program 7-5

```
// This program uses a constructor to initialize a member variable.
#include <iostream>
#include <cmath>
using namespace std;

// Circle class declaration
class Circle
{ private:
    double radius;

public: // Member function prototypes
    Circle();
    void setRadius(double);
    double getArea();
};

// Circle member function implementation section

/**********************************************************************
* Circle::Circle
* This is the constructor. It initializes
* the radius class member variable.
**********************************************************************/
Circle::Circle()
{ radius = 1.0;
}

/**********************************************************************
* Circle::setRadius
* This function validates the value passed
* to it before assigning it to the radius
* member variable.
**********************************************************************/
void Circle::setRadius(double r)
{ if (r >= 0.0)
    radius = r;
// else leave it set to its previous value
}

/**********************************************************************
* Circle::getArea
* This function calculates and returns the
* Circle object's area. It does not need any
* parameters because it can directly access
* the member variable radius.
**********************************************************************/
```