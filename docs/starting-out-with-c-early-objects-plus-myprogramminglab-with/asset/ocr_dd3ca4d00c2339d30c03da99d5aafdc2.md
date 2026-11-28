# Program 11-8 (continued)

```
~NumberArray() { if (arraySize > 0) delete [] aPtr; }
void print() const;
void setValue(double value);
};

Contents of NumberArray2.cpp
1 #include <iostream>
2 #include "NumberArray2.h"
3 using namespace std;
4
5 //***************************************************************
6 // Copy constructor allocates a new *
7 // array and copies into it the entries *
8 // of the array in the other object. *
9 //***************************************************************
10 NumberArray::NumberArray(NumberArray &obj)
11 {
12 arraySize = obj.arraySize;
13 aPtr = new double[arraySize];
14 for(int index = 0; index < arraySize; index++)
15 aPtr[index] = obj.aPtr[index];
16 }
17
18 //***************************************************************
19 // Constructor allocates an array of the *
20 // given size and sets all its entries to the *
21 // given value. *
22 //***************************************************************
23 NumberArray::NumberArray(int size, double value)
24 {
25 arraySize = size;
26 aPtr = new double[arraySize];
27 setValue(value);
28 }
29
30 //***************************************************************
31 // Sets all the entries of the array to the same value. *
32 //***************************************************************
33 void NumberArray::setValue(double value)
34 {
35 for(int index = 0; index < arraySize; index++)
36 aPtr[index] = value;
37 }
38
39 //***************************************************************
40 // Prints all the entries of the array. *
41 //***************************************************************
42 void NumberArray::print() const
43 {
44 for(int index = 0; index < arraySize; index++)
45 cout << aPtr[index] << " ";
46 }
```