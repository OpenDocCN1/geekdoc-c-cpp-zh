# Selection-Sort

Selection-Sort searches the whole unsorted array and put the largest value at the end of it. This algorithm is having the same Time Complexity, but performs better than both bubble and Insertion-Sort as less number of comparisons required. The sorted array is created backward in Selection-Sort.

| 5 | 6 | 2 | 4 | 7 | 3 | 1 | Swap |
|---|---|---|---|---|---|---|---|
| 5 | 6 | 2 | 4 | 1 | 3 | 7 | Swap |
| 5 | 3 | 2 | 4 | 1 | 6 | 7 | Swap |
| 1 | 3 | 2 | 4 | 5 | 6 | 7 | No Swap |
| 1 | 3 | 2 | 4 | 5 | 6 | 7 | Swap |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | No Swap |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | |

# Example 6.4:

```
void SelectionSort(int* arr, int size)
{
    int i, j, max, temp;
    for (i = 0; i < size - 1; i++)
    {
        max = 0;
        for (j = 1; j < size - 1 - i ; j++)
        {
            if (arr[j] > arr[max])
            {
                max = j;
            }
        }
        temp = arr[size - 1 - i];
        arr[size - 1 - i] = arr[max];
        arr[max] = temp;
    }
}
```