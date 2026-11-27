```
with the
// pivot element.
precondition: s.
}
return pivotPosition;
```

The swap function used in partition is part of the standard template library. You need to include the algorithm header file to use it.

# Program 14-2 demonstrates the QuickSort algorithm in action.

# Program 14-9

```
// This program demonstrates the QuickSort algorithm.
# include <iostream>
# include <vector>
using namespace std; // needed for swap function
// Function prototypes
void quickSort(vector <int>, int, int);
int partition(vector <int>, int, int);
int main()
{
    // Array to be sorted.
    const int SIZE = 10;
    int array[SIZE] = {17, 53, 9, 2, 30, 1, 82, 64, 26, 5};
    // Display the array to be sorted.
    cout << "The array before the QuickSort"
         << " sort:" << endl;
    for (int k = 0; k < SIZE; k++)
        cout << array[k] << " ";
    cout << endl << endl;
    // Sort the array using QuickSort.
    quickSort(array, 0, SIZE - 1);
    // Display the sorted array.
    cout << "The sorted array is" << endl;
    for (int k = 0; k < SIZE; k++)
        cout << array[k] << " ";
    cout << endl;
    return 0;
}
```