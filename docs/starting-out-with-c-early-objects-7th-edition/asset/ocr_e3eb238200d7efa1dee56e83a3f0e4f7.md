changes made to the reference variable are actually performed on the argument referenced by the variable. Array parameters work very much like reference variables. They give the function direct access to the original array. Any changes made to the array parameter are actually made to the original array used as the argument. This ability to modify an array's contents is used in Program 8-17. This program doubles the contents of each element in the array.

# Program 8-17

```
// This program uses a function to double the value of
// each element of an array.
#include <iostream>
using namespace std;

// Declare arraytype to be an alias for an array of ints
typedef int ArrayType[];

// Function prototype
void doubleValues(ArrayType, int);
void showValues(ArrayType, int);

int main()
{
    const int ARRAY_SIZE = 7;
    int numbers[] = {1, 2, 3, 4, 5, 6, 7};

    // Display the original values.
    cout << "The array values are:\n";
    showValues(numbers, ARRAY_SIZE);

    // Double the values in the array
    doubleValues(numbers, ARRAY_SIZE);

    // Display the new values
    cout << "After calling doubleValues, the values are:\n";
    showValues(numbers, ARRAY_SIZE);

    return 0;
}
```