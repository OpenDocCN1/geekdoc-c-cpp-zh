# Program 13

```
// This program demonstrates a pointer to const parameter
#include <iostream>
using namespace std;

void displayValues(const int *, int);

int main()
{
   // Array sizes
   const int SIZE = 6;

   // Define an array of const ints.
   const int array1[SIZE] = { 1, 2, 3, 4, 5, 6 };

   // Define an array of nonconst ints.
   int array2[SIZE] = { 2, 4, 6, 8, 10, 12 };

   // Display the contents of the const array.
   displayValues(array1, SIZE);

   // Display the contents of the nonconst array.
   displayValues(array2, SIZE);
   return 0;
}

//****************************************************************

// The displayValues function uses a pointer to *
// parameter to display the contents of an array. *
//****************************************************************

void displayValues(const int *numbers, int size)
{
   // Display all the values.
   for (int count = 0; count < size; count++)
      cout << *(numbers + count) << " ";
   cout << endl;
}
```

# Program Output

1 2 3 4 5 6
2 4 6 8 10 12

NOTE: When you are writing a function that uses a pointer parameter, and the function is not intended to change the data the parameter points to, it is always a good idea to make the parameter a pointer to const. Not only will this protect you from writing code in the function that accidentally changes the argument, but the function will be able to accept the addresses of both constant and nonconstant arguments.