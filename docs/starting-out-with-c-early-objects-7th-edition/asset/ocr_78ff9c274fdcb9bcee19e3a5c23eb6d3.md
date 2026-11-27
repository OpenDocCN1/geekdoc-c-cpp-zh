```
// This program demonstrates that an array element can be passed
// to a function just like any other variable.
#include <iostream>
using namespace std;

// Function prototype
void showValues(int []);

int main()
{
   const int ARRAY_SIZE = 8;
   int values[ARRAY_SIZE] = {5, 10, 15, 20, 25, 30, 35, 40};

   for (int index = 0; index < ARRAY_SIZE; index++)
      showValues(values[index]);

   cout << endl;
   return 0;
}

//**************************************************************
// Definition of function showValue. *
// This function displays the integer *
// value passed to its num parameter. *
//**************************************************************

void showValues(int num)
{
   cout << num << " ";
}
```

```
Program Output
5 10 15 20 25 30 35 40
```

Because the showValue function simply displays the contents of num and doesn't need to work directly with the array itself, there is no need for the function to access it by value. If the function needed access to the original array elements, they would be passed by reference.

If the function were written to accept the entire array as an argument, the parameter would be set up differently. In the following function definition, the parameter nums is followed by an empty set of brackets. This indicates that the argument will be an entire array, not a single value.

void showValues(int nums[], int size)
{
   for (int index = 0; index < size; index++)