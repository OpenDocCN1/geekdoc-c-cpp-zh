# Figure 8-10

![](bbox=[0.22, 0.12, 0.765, 0.24])

Notice in Figure 8-10 that the uninitialized elements have all been set to zero. This is what happens when a numeric array is partially initialized. When an array of string objects is partially initialized, the uninitialized elements will all contain empty strings, that is, strings of length 0. This is true even if the partially initialized array is defined locally. If a local array is *completely* uninitialized, however, its elements will contain “garbage,” just like other local variables. Program 8-8 shows the contents of the numbers array after it is partially initialized.

# Program 8-8

```
// This program has a partially initialized array.
#include <iostream>
using namespace std;

int main ()
{
   const int SIZE = 7;
   int numbers[SIZE] = {1, 2, 4, 8}; // Initialize the first 4 elements

   cout << "Here are the contents of the array:\n";
   for (int index = 0; index < SIZE; index++)
      cout << numbers[index] << " ";
   cout << endl;
   return 0;
}
```

# Program Output

```
Here are the contents of the array:
1 2 4 8 0 0 0
```

Although an array initialization list can have fewer values than the array has elements, it is not allowed to have *more* values than the array can hold. The following statement would be illegal because the `numbers` array can only hold 7 values, but the initialization list contains 8 values.

```
int numbers[7] = {1, 2, 4, 8, 3, 5, 7, 9}; // NOT legal!
```

Also, if you leave an element uninitialized, you must leave all the elements that follow it uninitialized as well. C++ does not provide a way to skip elements in the initialization list. Here is another example that is illegal.

```
int numbers[7] = {1, , 4, , 3, 5, 7}; // NOT legal!
```