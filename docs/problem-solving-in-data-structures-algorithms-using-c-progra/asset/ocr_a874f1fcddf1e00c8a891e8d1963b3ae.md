```
{
    maxCount = count[arr[i]];
    max = arr[i];
}
}
return max;
}
```

# Majority element in an Array

Given an array of n elements. Find the majority element, which appears more than n/2 times. Return 0 in case there is no majority element.

First approach: Exhaustive search or Brute force, for each element in array find how many times this particular value appears in array. Keep track of the maxCount and when some element count is greater than maxCount then update the maxCount. This is done using two for loop, first loop to select the element and second loop to count the occurrence of that element.

Once we have the final, maxCount we can see if it is greater than n/2, if it is greater than we have a majority if not we do not have any majority.

The Time Complexity is O(n^2) + O(1) = O(n^2) and Space Complexity is O(1)

# Example 5.12

```
int getMajority(int arr[], int size)
{
    int i, j;
    int max=0, count=0 , maxCount=0;
    for(i = 0; i < size; i++)
    {
        for(j = i+1; j < size; j++)
        if(arr[i] == arr[j])
        count++;
    if(count > maxCount)
```