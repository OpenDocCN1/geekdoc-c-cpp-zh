# Program 8-16

```
// This program demonstrates passing different arrays to a function.
#include <iostream>
using namespace std;
// Declare arrayType to be an alias for an array of ints
typedef int arrayType[];
void showValues(arrayType, int); // Function prototype
int main()
{
   const int SIZE1 = 8;
   const int SIZE2 = 5;
   int set1[] = {5, 10, 15, 20, 25, 30, 35, 40};
   int set2[] = {2, 4, 6, 8, 10};
   cout << "Here are the values stored in array set1: ";
   showValues(set1, SIZE1); // Pass set 1 to showValues
   cout << "Here are the values stored in array set2: ";
   showValues(set2, SIZE2); // Pass set 2 to showValues
   return 0;
}
/***************************************************************
 * showValues *
 * This function displays the contents of an integer array *
 * when passed the array's address and its size as arguments.*
 ***************************************************************/
void showValues (arrayType nums, int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << " ";
   cout << endl;
}
```

# Program Output

Here are the values stored in array set1: 5 10 15 20 25 30 35 40
Here are the values stored in array set2: 2 4 6 8 10

Notice that when set1 and set2 are declared in lines 14 and 15, no size declarator is used. We could have used one, but recall that a size declarator is not required when an initialization list is used.

Recall also, from Chapter 6, that when a reference variable is used as a parameter, it gives the function access to the original argument. Any changes made to the reference variable are actually performed on the argument referenced by the variable. Array parameters work very much like reference variables. They give the function direct access to the original array. Any changes made to the array parameter are actually made to the original array used as the argument. The function doubleArray in Program 8-17 uses this capability to double the contents of each element in the array.