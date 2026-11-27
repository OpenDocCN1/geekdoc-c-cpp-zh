address of the array. Not only is pointer notation then used with the array name, but subscript notation is used with the pointer.

# Program 10-7

```
// This program uses subscript notation with a pointer.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_COINS = 5;
   double coins[NUM_COINS] = { 0.05, 0.1, 0.25, 0.5, 1.0};
   double *doublePtr;      // Pointer to a double
   int count;              // Array index

   // Assign the address of the coins array to doublePtr.
   doublePtr = coins;

   // Display the contents of the coins array.
   cout << fixed << showpoint << setprecision(2);
   cout << "Here are the values in the coins array:\n";

   // Use the subscript with the pointer!
   for (count = 0; count < NUM_COINS; count++)
      cout << *(doublePtr + count) << " ";
   cout << endl;

   // Display the contents of the coins array again, but
   // this time use pointer notation with the array name
   cout << "Here are the values in the coins array again:\n";
   for (count = 0; count < NUM_COINS; count++)
      cout << *(coins + count) << " ";
   cout << endl;

   return 0;
}
```

# Program Output

```
Here are the values in the coins array:
0.05 0.10 0.25 0.50 1.00
Here are the values in the coins array again:
0.05 0.1 0.25 0.5 1
```

Notice that the address operator is not needed when an array's address is assigned to a pointer. Since the name of an array is already an address, use of the & operator would be incorrect. You can, however, use the address operator to get the