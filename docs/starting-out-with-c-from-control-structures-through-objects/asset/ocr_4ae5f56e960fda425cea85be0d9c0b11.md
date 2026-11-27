```
// Display the values in the array.
for (int x = 0; x < SIZE; x++)
    cout << table[x] << " ";
cout << endl;

// Use the standard ++ operator on array elements.
for (int x = 0; x < SIZE; x++)
    table[x]++;

// Display the values in the array.
for (int x = 0; x < SIZE; x++)
    cout << table[x] << " ";
cout << endl;

return 0;
}
```

```
Program Output
0 2 4 6 8 10 12 14 16 18
5 7 9 11 13 15 17 19 21 23
6 8 10 12 14 16 18 20 22 24
```

Program 14-13 demonstrates the IntArray class's bounds-checking capability.

# Program 14-13

```
// This program demonstrates the IntArray class's bounds-checking ability.
#include <iostream>
#include "IntArray.h"
using namespace std;

int main()
{
    const int SIZE = 10; // Array size

    // Define an IntArray with 10 elements.
    IntArray table(SIZE);

    // Store values in the array.
    for (int x = 0; x < SIZE; x++)
        table[x] = x;

    // Display the values in the array.
    for (int x = 0; x < SIZE; x++)
        cout << table[x] << " ";
    cout << endl;

    // Attempt to use an invalid subscript.
    cout << "Now attempting to use an invalid subscript.\n";
    table[SIZE + 1] = 0;

    return 0;
}
```