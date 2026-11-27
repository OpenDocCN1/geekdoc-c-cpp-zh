You can use the overloaded [] operator to create an array class, like the following one. The class behaves like a regular array, but performs the bounds-checking that C++ lacks.

# Contents of IntArray.h

```
1 // Specification file for the IntArray class
2 #ifndef INTARRAY_H
3 #define INTARRAY_H
4
5 class IntArray
6 {
7 private:
8    int *aptr;          // Pointer to the array
9    int arraySize;      // Holds the array size
10   void subscriptError(); // Handles invalid subscripts
11 public:
12   IntArray(int);       // Constructor
13   IntArray(const IntArray &); // Copy constructor
14   ~IntArray();         // Destructor
15
16   int size() const     // Returns the array size
17   { return arraySize; }
18
19   int &operator[](const int &); // Overloaded [] operator
20 };
21 #endif
```

# Contents of IntArray.cpp

```
1 // Implementation file for the IntArray class
2 #include <iostream>
3 #include <cstdlib>   // For the exit function
4 #include "IntArray.h"
5 using namespace std;
6
7 /***********************************************************
8  * Constructor for IntArray class. Sets the size of the   *
9  * array and allocates memory for it.                      *
10 ***********************************************************/
11
12 IntArray::IntArray(int s)
13 {
14    arraySize = s;
15    aptr = new int [s];
16    for (int count = 0; count < arraySize; count++)
17       *(aptr + count) = 0;
18 }
19
20 /***********************************************************
21  * Copy Constructor for IntArray class.                    *
22 ***********************************************************/
23
```