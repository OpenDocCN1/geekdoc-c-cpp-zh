| arr[0] | arr[1] | arr[2] | arr[3] | arr[4] |
|---|---|---|---|---|
| 0x5A00 | 0x5A04 | 0x5A08 | 0x5A0C | 0x5A10 |
| (Addresses) | | | | |

Because the addresses grow larger for each subsequent element in the array, the following if statements are all true:

```
if (arr[1] > arr[0])
if (arr < &arr[4])
if (arr == &arr[0])
if (&arr[2] != &arr[3])
```

> > NOTE: Comparing two pointers is not the same as comparing the values the two pointers point to. For example, the following if statement compares the addresses stored in the pointer variables ptr1 and ptr2:
> >
> > if (ptr1 < ptr2)
> >
> > The following statement, however, compares the values that ptr1 and ptr2 point to:
> >
> > if (*ptr1 < *ptr2)

The capability of comparing addresses gives you another way to be sure a pointer does not go beyond the boundaries of an array. Program 10 initializes the pointer nums with the starting address of the array set. The nums pointer is then stepped through the array set until the address it contains is equal to the address of the last element of the array. Then the pointer is stepped backward through the array until it points to the first element.

# Program 10

```
// This program uses a pointer to display the contents
// of an integer array.
#include <iostream>
using namespace std;

int main()
{
   int set[8] = {5, 10, 15, 20, 25, 30, 35, 40};
   int *nums = set; // Make nums point to set

   // Display the numbers in the array.
   cout << "The numbers in set are:\n";
   cout << *nums << " "; // Display first element
```