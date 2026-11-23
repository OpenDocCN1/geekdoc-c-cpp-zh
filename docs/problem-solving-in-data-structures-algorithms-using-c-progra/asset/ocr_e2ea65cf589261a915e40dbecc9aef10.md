```
currCount = 1;
 curr = arr[i];
 }
 if (currCount > maxCount)
 {
 maxCount = currCount;
 max = curr;
 }
 }
 return max;
 }
```

Third approach: Counting. This approach is only possible if we know the range of the input. If we know that, the elements in the array are in the range 0 to n-1. We can reserve and array of length n and when we see an element we can increase its count. In just one single scan, we know the duplicates. If we know the range of the elements, then this is the fastest way to find the max count.

Counting approach just uses array so to increase count take constant time O(1) so the total Time Complexity of the algorithm is O(n) time. Space Complexity for creating count array is also O(n).

```
Example 5.11
#define N 100
int getMax(int arr[], int size)
{
    int max = arr[0], maxCount = 1;
    int *count = (int *)calloc(sizeof(int), N);
    int i;

    for (i = 0; i < size; i++)
    {
        count[arr[i]]++;
        if (count[arr[i]] > maxCount)
```