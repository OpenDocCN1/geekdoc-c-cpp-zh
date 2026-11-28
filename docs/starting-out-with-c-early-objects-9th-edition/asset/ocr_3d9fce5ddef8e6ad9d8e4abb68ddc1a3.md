```
if (arraySize > 0)
{
    delete[] aPtr;
}
//**********************************************************************
// Move assignment operator. *
//**********************************************************************
NumberArray & NumberArray::operator=(NumberArray& right)
{
    cout << "Move assignment is running\n"; // Trace
    if (this != &right)
    {
        swap(arraySize, right.arraySize);
        swap(aPtr, right.aPtr);
    }
    return *this;
}
//**********************************************************************
// Move constructor. *
//**********************************************************************
NumberArray::NumberArray(NumberArray & temp)
{
    // "Steal" the resource from the temp object
    this->arraySize = temp.arraySize;
    this->aPtr = temp.aPtr;
    // Put the temp object in a safe state
    // for its destructor to run
    temp.arraySize = 0;
    temp.aPtr = nullptr;
}
}
```

# Program 11-15

```
// This program demonstrates move constructor
// the move assignment operator.
#include <iostream>
#include "overload3.h"
using namespace std;
NumberArray makeArray(); //Prototype
int main()
{
    NumberArray first;
    first = makeArray();
    NumberArray second = makeArray();
    cout << endl << "The object's data is ";
    first.print();
```