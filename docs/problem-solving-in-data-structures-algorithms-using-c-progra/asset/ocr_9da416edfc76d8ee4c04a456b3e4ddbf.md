# Problems in Searching

# Print Duplicates in Array

Given an array of n numbers, print the duplicate elements in the array.

First approach: Exhaustive search or Brute force, for each element in array find if there is some other element with the same value. This is done using two for loop, first loop to select the element and second loop to find its duplicate entry.

# Example 5.5

```
void printRepeating(int arr[], int size)
{
    int i, j;
    printf(" Repeating elements are ");
    for(i = 0; i < size; i++)
        for(j = i+1; j < size; j++)
            if(arr[i] == arr[j])
                printf(" %d ", arr[i]);
}
```

The Time Complexity is O(n^2) and Space Complexity is O(1)

Second approach: Sorting, Sort all the elements in the array and after this in a single scan, we can find the duplicates.

# Example 5.6

```
void printRepeating(int arr[], int size)
{
    int i;
    Sort(arr, size);
    printf(" Repeating elements are ");
    for(i = 1; i < size; i++)
    {
        if(arr[i] == arr[i-1])
```