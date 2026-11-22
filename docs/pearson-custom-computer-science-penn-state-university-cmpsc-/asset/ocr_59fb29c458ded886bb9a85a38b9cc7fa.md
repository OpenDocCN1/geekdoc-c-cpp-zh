```
temp.area = 314.159; // Store the area
return temp; // Return the temporary structure
}
```

Notice that the getCircleData function has a return data type of Circle. That means the function returns an entire Circle structure when it terminates. The return value can be assigned to any variable that is a Circle structure. The following statement, for example, assigns the function's return value to the Circle structure variable named myCircle:

```
myCircle = getCircleData();
```

After this statement executes, myCircle.radius will be set to 10.0, myCircle.diameter will be set to 20.0, and myCircle.area will be set to 314.159.

When a function returns a structure, it is always necessary for the function to have a local structure variable to hold the member values that are to be returned. In the getCircleData function, the values for diameter, radius, and area are stored in the local variable temp. The temp variable is then returned from the function.

Program 7 is a modification of Program 2. The function getInfo gets the circle's diameter from the user and calculates the circle's radius. The diameter and radius are stored in a local structure variable, round, which is returned from the function.

# Program 7

```
// This program uses a function to return a structure. This
// is a modification of Program 2.
#include <iostream>
#include <iomanip>
#include <cmath> // For the pow function
using namespace std;
// Constant for pi.
const double PI = 3.14159;
// Structure declaration
struct Circle
{
   double radius; // A circle's radius
   double diameter; // A circle's diameter
   double area; // A circle's area
};
// Function prototype
Circle getInfo();
int main()
{
   Circle c; // Define a structure variable
   // Get data about the circle.
   c = getInfo();
```