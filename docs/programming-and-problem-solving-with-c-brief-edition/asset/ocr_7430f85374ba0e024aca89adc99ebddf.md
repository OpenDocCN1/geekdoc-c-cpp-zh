to be 100 in the preceding statement, the computer stores 62.4 into the next memory location past the end of the array, destroying whatever value was previously found there. It is entirely the programmer's responsibility to make sure that an array index does not step off either end of the array.

Array-processing algorithms often use For loops to step through the array elements one at a time. Here is a loop to zero out our 100-element alpha array (i is an int variable):

```
for (i = 0; i < 100; i++)
alpha[i] = 0.0;
```

We could also write the first line as

```
for (i = 0; i <= 99; i++)
```

However, C++ programmers commonly use the first version so that the number in the loop test (100) is the same as the array size. With this pattern, it is important to remember to test for less-than, not less-than-or-equal.

The following program shows what happens when you access places beyond the array bounds.

```
// This program creates an array of four
// items, stores values into the four
// places, and overruns the array by two places
//

#include <iostream>
using namespace std;

int main ()
{
    int data[4];
    for (int i = 1; i <= 4; i++) // Fill all 4 places of array
        data[i] = 1;
    for (int i = 1; i <= 6; i++) // Print 6 places – error
        cout << data[i] << endl;
    return 0;
}
```

Output:

```
1
2
3
4
0
-1881139893
```