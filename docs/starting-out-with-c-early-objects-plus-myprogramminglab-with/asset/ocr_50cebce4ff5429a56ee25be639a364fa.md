prevents errors from occurring if delete is accidentally called on the pointer again. The delete operator is designed to have no effect when used on a null pointer.

# 10.10 Focus on Software Engineering: Returning Pointers from Functions

**CONCEPT:** Functions can return pointers, but you must be sure the item the pointer references still exists.

It is often useful for a function to dynamically allocate storage for an object, fill the object with data, and return its address. Consider a function that returns for a given positive integer n the sequence of the first n integer squares. For example, if the function is passed the value 4, it returns an array whose elements are 1, 4, 9, and 16.

When called, the function allocates an array of the given size, sets the elements of the array to the required values, and returns the address of the base of the array.

```
int *squares(int n)
{
   // Allocate an array of size n
   int *sqrarray = new int[n];

   // Fill the array with squares
   for (int k = 0; k < n; k++)
      sqrarray[k] = (k + 1) * (k + 1);

   // Return base address of allocated array
   return sqrarray;
}
```

Program 10-15 shows another example. This program contains a function that returns a pointer to an array of random numbers. The function accepts an integer size, dynamically allocates an array of the given size, and then populates the array with random values. The function uses the system clock to seed the random number generator. Notice that the array containing the random numbers is only deleted after the function main is done with it.

# Program 10-15

```
// This program demonstrates a function that returns
// a pointer.
#include <iostream>
#include <cstdlib> // For rand and srand
#include <ctime> // For the time function
using namespace std;

// Function prototype
int *getRandomNumbers(int);
```