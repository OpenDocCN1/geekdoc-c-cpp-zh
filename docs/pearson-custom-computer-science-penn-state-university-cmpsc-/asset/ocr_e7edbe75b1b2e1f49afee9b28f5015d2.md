```
}
} while (swap);
}
```

Inside the function is a for loop nested inside a do-while loop. The for loop sequences through the entire array, comparing each element with its neighbor and swapping them if necessary. Anytime two elements are exchanged, the flag variable swap is set to true.

The for loop must be executed repeatedly until it can sequence through the entire array without making any exchanges. This is why it is nested inside a do-while loop. The do-while loop sets swap to false, and then executes the for loop. If swap is set to true after the for loop has finished, the do-while loop repeats.

Here is the starting line of the for loop:

```
for (int count = 0; count < size - 1; count++)
```

The variable count holds the array subscript values. It starts at zero and is incremented as long as it is less than size - 1. The value of size is the number of elements in the array, and count stops just short of reaching this value because the following line compares each element with the one after it:

```
if (array[count] > array[count + 1])
```

When array[count] is the next-to-last element, it will be compared to the last element. If the for loop were allowed to increment count past size - 1, the last element in the array would be compared to a value outside the array.

Let's look at the if statement in its entirety:

```
if (array[count] > array[count + 1])
{
    temp = array[count];
    array[count] = array[count + 1];
    array[count + 1] = temp;
    swap = true;
}
```

If array[count] is greater than array[count + 1], the two elements must be exchanged. First, the contents of array[count] are copied into the variable temp. Then the contents of array[count + 1] is copied into array[count]. The exchange is made complete when the contents of temp (the previous contents of array[count]) are copied to array[count + 1]. Last, the swap flag variable is set to true. This indicates that an exchange has been made.

Program 4 demonstrates the bubble sort function in a complete program.

# Program 4

```
// This program uses the bubble sort algorithm to sort an
// array in ascending order.
#include <iostream>
using namespace std;

// Function prototypes
void sortArray(int [], int);
void showArray(const int [], int);
```