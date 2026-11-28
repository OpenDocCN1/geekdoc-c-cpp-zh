# Program 11-8 (continued)

# Contents of Pr11-8.cpp

```
// This program demonstrates the use of copy constructors.
#include <iostream>
#include <iomanip>
#include "NumberArray2.h"

using namespace std;

int main()
{
   NumberArray first(3, 10.5);

   // Make second a copy of first object
   NumberArray second = first;

   // Display the values of the two objects
   cout << setprecision(2) << fixed << showpoint;
   cout << "Value stored in first object is ";
   first.print();
   cout << "\nValue stored in second object is ";
   second.print();
   cout << "\nOnly the value in second object will "
        << " be changed.\n";

   // Now change value stored in second object
   second.setValue(20.5);

   // Display the values stored in the two objects
   cout << "Value stored in first object is ";
   first.print();
   cout << endl << "Value stored in second object is ";
   second.print();
   return 0;
}
```

# Program Output

Value stored in first object is 10.50 10.50 10.50
Value stored in second object is 10.50 10.50 10.50
Only the value in second object will be changed.
Value stored in first object is 10.50 10.50 10.50
Value stored in second object is 20.50 20.50 20.50

> NOTE: A copy constructor must have a single parameter that is a reference to the same class. Forgeting the & that identifies reference parameters will result in compiler errors.

The copy constructor is also automatically called by the compiler to create a copy of an object whenever an object is being passed by value in a function call. It is for this reason that the parameter to the copy constructor must be passed by reference; if it was passed by value when the constructor was called, then the constructor would immediately have to be