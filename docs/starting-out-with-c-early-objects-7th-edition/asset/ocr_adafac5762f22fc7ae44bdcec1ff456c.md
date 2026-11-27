```
// This program demonstrates how an overloaded constructor
// that accepts an argument can be invoked for multiple objects.
#include <iostream>
#include <iomanip>
using namespace std;

// Declaration for the Circle class.
class Circle
{
   private:
      double radius; // Member variable

   public:
      Circle(double); // Constructor prototype
      double getArea(); // Member function prototype
};

//**************************************************
// The constructor accepts an argument for the
// circle's radius.
//**************************************************
Circle::Circle(double r)
{
   radius = r;
}

//**************************************************
// The getArea member function returns the area
// of the circle whose radius is stored in the
// radius member variable.
//**************************************************
double Circle::getArea()
{
   return 3.14 * radius * radius;
}

//**************************************************
// Function main
//**************************************************
int main()
{
   // Define an array of 4 Circle objects. Use an initialization list
   // to call the 1-argument constructor for the first 3 objects.
   // The default constructor will be called for the final object.
   Circle circle[3] = { 2.5, 4.0, 5.0 };
   cout << "Here are the areas of the 4 circles.\n";
   for (int index = 0; index < NUM_CIRCLES; index++)
   {
      cout << "circle " << (index + 1) << ": " << circle[index].getArea() << endl;
   }
   return 0;
}
```

```
Program Output
Here are the areas of the 4 circles.
circle 1: 0.00
circle 2: 19.625
circle 3: 50.24
circle 4: 78.5
```

To use a constructor that requires more than one argument, the initializer must take the form of a function call. For example, look at the following function definition statement. It invokes the 3-argument constructor for each of three Circle objects.

```
Circle circle[3] = { Circle(0.0, 2.0, 1.0),
                     Circle(2.0, 5.0, 1.0),
                     Circle(2.5, 4.0, 1.0) };
```

circle[0] will have its radius variable set to 4.0, its context variable set to 2, and its context variable set to 1. circle[1] will have its radius