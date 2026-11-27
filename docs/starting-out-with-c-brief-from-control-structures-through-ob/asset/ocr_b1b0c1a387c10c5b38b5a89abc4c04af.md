You can use the overloaded [] operator to create an array class, like the following one. The class behaves like a regular array, but performs the bounds-checking that C++ lacks.

# Contents of IntArray.h

```
// Specification file for the IntArray class
#ifndef INTARRAY_H
#define INTARRAY_H

class IntArray
{
private:
   int *aptr;          // Pointer to the array
   int arraySize;      // Holds the array size
   void subscriptError(); // Handles invalid subscripts
public:
   IntArray(int);      // Constructor
   IntArray(const IntArray &); // Copy constructor
   ~IntArray();        // Destructor
   int size() const    // Returns the array size
   { return arraySize; }
   int &operator[](const int &); // Overloaded [] operator
};
#endif
```

# Contents of IntArray.cpp

```
// Implementation file for the IntArray class
#include <iostream>
#include <cstdlib>   // For the exit function
#include "IntArray.h"
using namespace std;

//***********************************************************
// Constructor for IntArray class. Sets the size of the *
// array and allocates memory for it.                    *
//***********************************************************
IntArray::IntArray(int s)
{
   arraySize = s;
   aptr = new int [s];
   for (int count = 0; count < arraySize; count++)
      *(aptr + count) = 0;
}

//***********************************************************
// Copy Constructor for IntArray class.                   *
//***********************************************************
```