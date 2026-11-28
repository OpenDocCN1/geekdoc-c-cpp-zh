# Program 18-9 (continued)

```
int partition(int arr[], int start, int end)
{
    // The pivot element is taken to be the element at
    // the start of the subrange to be partitioned
    int pivotValue = arr[start];
    int pivotPosition = start;

    // Rearrange the rest of the array elements to
    // partition the subrange from start to end
    for (int pos = start + 1; pos <= end; pos++)
    {
        if (arr[pos] < pivotValue)
        {
            // arr[scan] is the "current" item.
            // Swap the current item with the item to the
            // right of the pivot element
            swap(arr[pivotPosition + 1], arr[pos]);
            // Swap the current item with the pivot element
            swap(arr[pivotPosition], arr[pivotPosition + 1]);
            // Adjust the pivot position so it stays with the
            // pivot element
            pivotPosition++;
        }
    }
    return pivotPosition;
}

//**************************************************************
// Output an array's elements. *
//**************************************************************
void outputArray(const int arr[], int size)
{
    for (int k = 0; k < size; k++)
        cout << arr[k] << " ";
    cout << endl;
}
```

# Program Output

The original array is :
34 -45 78 32 90 45
The sorted array is:
-45 32 34 45 78 90

> NOTE: The friend concept should be used with caution, since it circumvents the protection afforded the members of the class by declaring them private. Notice that in our case, the start and end members of the Range class are never modified by the friend function qSort.