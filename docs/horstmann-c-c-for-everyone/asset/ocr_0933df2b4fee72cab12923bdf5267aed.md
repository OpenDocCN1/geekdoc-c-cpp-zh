Now the unsorted region is only two elements long; keep to the same successful strategy. The minimum element is 12. Swap it with the first value, 17:

![](bbox=[0.5, 0.12, 0.64, 0.15])

That leaves you with an unprocessed region [12], but of course a region of length 1 is always sorted. You are done. Here is the C++ code:

```
for (int unsorted = 0; unsorted < size - 1; unsorted++)
{
    // Find the position of the minimum
    int min_pos = unsorted;
    for (int i = unsorted + 1; i < size; i++)
        if (values[i] < values[min_pos]) { min_pos = i; }
    // Swap the minimum into the sorted area
    if (min_pos != unsorted)
    {
        double temp = values[min_pos];
        values[min_pos] = values[unsorted];
        values[unsorted] = temp;
    }
}
```

This algorithm is simple to understand, but it is not very efficient. Computer scientists have studied sorting algorithms extensively and discovered significantly better algorithms. The sort function of the C++ library provides one such algorithm—see Special Topic 6.1 on page 263.

# Special Topic 6.3 Binary Search

![](bbox=[0.08, 0.58, 0.18, 0.66])

When an array is sorted, there is a much faster search algorithm than the linear search of Section 6.2.6.

Consider the following sorted array values:

![](bbox=[0.47, 0.63, 0.66, 0.65])

We would like to see whether the value 15 is in the array. Let's narrow our search by finding whether the value is in the first or second half of the array. The last point in the first half of the data set, values[3], is 9, which is smaller than the value we are looking for. Hence, we should look in the second half of the array for a match, that is, in the sequence:

![](bbox=[0.47, 0.74, 0.66, 0.77])

Now the last value of the first half of this sequence is 17, hence, the value must be located in the sequence:

![](bbox=[0.47, 0.82, 0.66, 0.84])

The last value of the first half of this very short sequence is 12, which is smaller than the value that we are searching, so we must look in the second half:

![](bbox=[0.47, 0.89, 0.66, 0.92])