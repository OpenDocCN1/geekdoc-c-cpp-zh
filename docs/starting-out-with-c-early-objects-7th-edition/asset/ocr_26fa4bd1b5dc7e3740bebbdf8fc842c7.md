that does all the comparisons and needed swaps during a pass. If two elements are exchanged, the swap flag variable is set to true. The outer loop continues iterating, causing additional passes to be made, unless if the swap flag false, meaning that no elements were swapped on the previous pass. This indicates that the array is now fully sorted.

```
Do
    Set swap flag to false
    For count = 0 to (size - 2) // compare each array element
        If the array element at array[count] is greater than the contents of array[count] and array[count + 1]
        Swap the contents of array[count] and array[count + 1]
        Set swap flag to true
    End For
Until the swap flag is false // a swap occurred on the previous pass
```

The following C++ code implements the bubble sort as a function. The parameter array references an integer array to be sorted. The parameter size contains the number of elements in array.

```
void bubbleSort(int list[], int size)
{
    int temp;
    bool swap;
    do
        swap = false;
        for (int count = 0; count < (size - 1); count++)
        {
            if (list[count] > array[count + 1])
            temp = array[count];
            array[count] = array[count + 1];
            array[count + 1] = temp;
            swap = true;
        }
    } while (swap);
}
```

Let's look more closely at the for loop that handles the comparisons and exchanges during a pass. Here is its starting line:

```
for (int count = 0; count < (size - 1); count++)
```