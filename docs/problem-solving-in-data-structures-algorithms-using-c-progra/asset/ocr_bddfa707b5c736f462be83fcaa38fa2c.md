```
int i, j;
int max = arr[0], count = 1, maxCount = 1;
for (i = 0; i < size; i++)
{
    count = 1;
    for (j = i + 1; j < size; j++)
    if (arr[i] == arr[j])
    count++;
    if (count > maxCount)
    {
    max = arr[i];
    maxCount = count;
    }
}
return max;
}
```

Second approach: Sorting, Sort all the elements in the array and after this in a single scan, we can find the counts. Sorting algorithms take O(n.log(n)) time and single scan take O(n) time. The Time Complexity of an algorithm is O(n.log(n)) and Space Complexity is O(1)

# Example 5.10

```
int getMax(int arr[], int size)
{
    int max = arr[0], maxCount = 1, curr = arr[0], currCount = 1;
    int i;
    Sort(arr, size);
    for (i = 1; i < size; i++)
    {
    if (arr[i] == arr[i - 1])
    currCount++;
    else
    {
```