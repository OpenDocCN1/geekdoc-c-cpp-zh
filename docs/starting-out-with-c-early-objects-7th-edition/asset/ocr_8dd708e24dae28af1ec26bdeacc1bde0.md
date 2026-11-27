```
// Set all the entries of the array to the same value. *
// *
// *
// Fill a NumArray with double values
void for_each_index (double * array, int array_size)
{
    for(int index = 0; index < array_size; index++)
        array[index] = value;
}
// *
// Write all the entries of the array .... *
// *
void print_index(double * array)
{
    for(int index = 0; index < array_size; index++)
        cout << array[index] << " ";
}
}
```

# Contents of fill.cpp

```
// This program demonstrates the deficiencies of
// valarray's copy constructor.
#include <valarray>
#include <iostream>
#include "NumArray.h"
using namespace std;
int
main()
{
    // Create an object
    NumArray first(10, 10.0);
    // Make a copy of the object.
    NumArray second = first;
```