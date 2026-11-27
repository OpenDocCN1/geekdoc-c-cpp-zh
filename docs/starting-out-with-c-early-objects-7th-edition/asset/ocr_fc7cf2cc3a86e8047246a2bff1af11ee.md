address of an individual element in an array. For instance, &numbers[1] gets the address of numbers[1]. This technique is used in Program 10-8.

# Program 10-8

```
// This program uses the address of each element in the array.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int SIZE = 8;
   double donations[SIZE] = {5, 100, 5.25, 0.5, 0.25, 0.1, 0.1};
   double *doublePtr; // Pointer to a double

   // Use the pointer to display the values in the array.
   cout << setprecision(2);
   cout << "The donations are:\n";
   for (int count = 0; count < SIZE; count++)
   {
      doublePtr = &donations[count];
      cout << *doublePtr << " ";
   }
   cout << endl;
   return 0;
}
```

Program Output
Here are the values in the array:
5 100 5.25 0.5 0.25 0.1 0.1

The only difference between array names and pointer variables is that you cannot change the address an array name points to. For example, given the following definitions:

```
double donations[20], total[20];
```

These statements are legal:

```
ptr = total; // Make ptr point to totals.
dptr = total; // Make dptr point to totals.
```

But these are illegal: