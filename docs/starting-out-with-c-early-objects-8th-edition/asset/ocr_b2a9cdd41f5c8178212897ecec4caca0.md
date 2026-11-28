# Program 11-9 (continued)

```
//***************************************************************
//Sets the value stored in all entries of the array. *
//***************************************************************
void NumberArray::setValue(double value)
{
    for(int index = 0; index < arraySize; index++)
        aPtr[index] = value;
}

//***************************************************************
//Print out all entries in the array. *
//***************************************************************
void NumberArray::print() const
{
    for(int index = 0; index < arraySize; index++)
        cout << aPtr[index] << " ";
}
```

# Contents of Pr11-9.cpp

```
// This program demonstrates overloading of
// the assignment operator.
#include <iostream>
#include <iomanip>
#include "overload.h"
using namespace std;

int main()
{
    NumberArray first(3, 10.5);
    NumberArray second(5, 20.5);

    // Display the values of the two objects
    cout << setprecision(2) << fixed << showpoint;
    cout << "First object's data is ";
    first.print();
    cout << endl << "Second object's data is ";
    second.print();

    // Call the overloaded operator
    cout << "\nNow we will assign the second object "
        << "to the first." << endl;
    first = second;

    // Display the new values of the two objects
    cout << "First object's data is ";
    first.print();
    cout << endl << "The second object's data is ";
    second.print();

    return 0;
}
```