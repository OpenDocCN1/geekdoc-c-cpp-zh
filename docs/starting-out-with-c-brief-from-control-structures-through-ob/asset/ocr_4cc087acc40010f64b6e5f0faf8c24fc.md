# Contents of IntegerList.h

```
1 // Specification file for the IntegerList class.
2 #ifndef INTEGERLIST_H
3 #define INTEGERLIST_H
4
5 class IntegerList
6 {
7 private:
8     int *list; // Pointer to the array.
9     int numElements; // Number of elements.
10     bool isValid(int); // Validates subscripts.
11 public:
12     IntegerList(int); // Constructor
13     ~IntegerList(); // Destructor
14     void setElement(int, int); // Sets an element to a value.
15     int getElement(int, int); // Returns an element.
16 };
17 #endif
```

# Contents of IntegerList.cpp

```
1 // Implementation file for the IntegerList class.
2 #include <iostream>
3 #include <cstddef>
4 #include "IntegerList.h"
5 using namespace std;
6
7 //************************************************************
8 // * The constructor sets each element to zero. *
9 //************************************************************
10
11 IntegerList::IntegerList(int size)
12 {
13     list = new int[size];
14     numElements = size;
15     for (int ndx = 0; ndx < size; ndx++)
16         list[ndx] = 0;
17 }
18
19 //************************************************************
20 // * The destructor releases allocated memory. *
21 //************************************************************
22
23 IntegerList::~IntegerList()
24 {
25     delete [] list;
26 }
27
```