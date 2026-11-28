# Program 11-9 (continued)

```
double *aPtr;
int arraySize;
public;
// Overloaded operator function
void operator=(const NumberArray &right);
// Constructors and other member functions
NumberArray(const NumberArray &);
NumberArray(int size, double value);
~NumberArray() { if (arraySize > 0) delete [] aPtr; }
void print() const;
void setValue(double value);
};
```

# Contents of overload.cpp

```
#include <iostream>
#include "overload.h"
using namespace std;
//***************************************************************
// The overloaded operator function for assignment. *
//***************************************************************
void NumberArray::operator=(const NumberArray &right)
{
   if (arraySize > 0) delete [] aPtr;
   arraySize = right.arraySize;
   aPtr = new double[arraySize];
   for (int index = 0; index < arraySize; index++)
      aPtr[index] = right.aPtr[index];
}
//***************************************************************
// Copy constructor. *
//***************************************************************
NumberArray::NumberArray(const NumberArray &obj)
{
   arraySize = obj.arraySize;
   aPtr = new double[arraySize];
   for (int index = 0; index < arraySize; index++)
      aPtr[index] = obj.aPtr[index];
}
//***************************************************************
// Constructor. *
//***************************************************************
NumberArray::NumberArray(int size1, double value)
{
   arraySize = size1;
   aPtr = new double[arraySize];
   setValue(value);
}
```