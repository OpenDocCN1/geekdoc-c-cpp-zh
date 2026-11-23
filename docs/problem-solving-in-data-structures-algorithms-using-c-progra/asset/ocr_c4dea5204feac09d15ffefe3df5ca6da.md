1,2,3,4,5,6,7,8,9,10 => 5,6,7,8,9,10,1,2,3,4
1,2,3,4,5,6,7,8,9,10 => 4,3,2,1,10,9,8,7,6,5 => 5,6,7,8,9,10,1,2,3,4

# Analysis:

+   - Rotating array is done in two parts trick. In the first part, we first reverse elements of array first half and then second half.
+   - Then we reverse the whole array there by completing the whole rotation.

# Find the largest sum contiguous subarray.

Given an array of positive and negative integers, find a contiguous subarray whose sum (sum of elements) is maximized.

# Program 1.13

```
int maxSubArraySum(int a[], int size)
{
    int maxSoFar = 0, maxEndingHere = 0;
    for (int i = 0; i < size; i++)
    {
        maxEndingHere = maxEndingHere + a[i];
        if (maxEndingHere < 0)
            maxEndingHere = 0;
        if (maxSoFar < maxEndingHere)
            maxSoFar = maxEndingHere;
    }
    return maxSoFar;
}
```

# Analysis:

+   - Maximum subarray in an array is found in a single scan. We keep track of global maximum sum so far and the maximum sum, which include the current element.
+   - When we find global maximum value so far is less than the maximum value containing current value we update the global maximum value.
+   - Finally return the global maximum value.