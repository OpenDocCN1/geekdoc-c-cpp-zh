# Figure 7-11

![](bbox=[0.25, 0.13, 0.76, 0.24])

It's important to note that if an array is partially initialized, the uninitialized elements will be set to zero. The uninitialized elements of a string array will contain empty strings. This is true even if the array is defined locally. (If a local array is completely uninitialized, its elements will contain “garbage,” like all other local variables.) Program 7-9 shows the contents of the array numbers after it is partially initialized.

# Program 7-9

```
// This program has a partially initialized array.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 7;
   int numbers[SIZE] = {1, 2, 4, 8}; // Initialize first 4 elements
   cout << "Here are the contents of the array:\n";
   for (int index = 0; index < SIZE; index++)
      cout << numbers[index] << " ";
   cout << endl;
   return 0;
}
```

# Program Output

Here are the contents of the array:
1 2 4 8 0 0 0

If you leave an element uninitialized, you must leave all the elements that follow it uninitialized as well. C++ does not provide a way to skip elements in the initialization list. For example, the following is not legal:

```
int array[6] = {2, 4, , 8, , 12}; // NOT Legal!
```

# Implicit Array Sizing

It's possible to define an array without specifying its size, as long as you provide an initialization list. C++ automatically makes the array large enough to hold all the initialization values. For example, the following definition creates an array with five elements:

```
double ratings[] = {1.0, 1.5, 2.0, 2.5, 3.0};
```