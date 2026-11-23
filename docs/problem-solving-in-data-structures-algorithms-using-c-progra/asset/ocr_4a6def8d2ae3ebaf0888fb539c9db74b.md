# Binary Search

How do we search a word in a dictionary? In general, we go to some approximate page (mostly middle) and start searching from that point. If we see the word that we are searching is same then we are done with the search. Else, if we see the page is before the selected pages, then apply the same procedure for the first half otherwise to the second half. Binary Search also works in the same way. We get the middle point from the sorted array and start comparing with the desired value.

Note: Binary search requires the array to be sorted otherwise binary search cannot be applied.

# Example 5.3

```
/* Binary Search Algorithm – Iterative Way */
int Binarysearch(int arr[], int size, int value)
{
    int low = 0;
    int high = size-1;
    int mid;
    while (low <= high)
    {
        mid = low + (high-low)/2; /* To avoid the overflow */
        if (arr[mid] == value)
        return mid;
        else if (arr[mid] < value)
        low = mid + 1;
        else
        high = mid - 1;
    }
    return -1;
}
```

Time Complexity: O(logn). We always take half input and throwing out the other half. So the recurrence relation for binary search is T(n) = T(n/2) + c. Using master theorem (divide and conquer), we get T(n) = O(logn)