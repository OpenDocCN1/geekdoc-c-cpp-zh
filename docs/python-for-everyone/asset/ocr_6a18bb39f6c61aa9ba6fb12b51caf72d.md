![](bbox=[0.25, 0.08, 0.8, 0.15])

Partitioning a Range

Then keep incrementing i while values[i] < pivot and keep decrementing j while values[j] > pivot. The figure below shows i and j when that process stops.

![](bbox=[0.25, 0.24, 0.8, 0.33])

Extending the Partitions

Now swap the values in positions i and j, increasing both areas once more. Keep going while i < j. Here is the code for the partition function:

```
def partition(values, start, to) :
    pivot = values[start]
    i = start - 1
    j = to + 1
    while i < j :
        i = i + 1
        while values[i] < pivot :
            i = i + 1
        j = j - 1
        while values[j] > pivot :
            j = j - 1
        if i < j :
            temp = values[i] # Swap the two elements.
            values[i] = values[j]
            values[j] = temp
    return j
```

On average, the quicksort algorithm is an O(n log(n)) algorithm. There is just one unfortunate aspect to the quicksort algorithm. Its worst-case run-time behavior is O(n^2). Moreover, if the pivot element is chosen as the first element of the region, that worst-case behavior occurs when the input set is already sorted—a common situation in practice. By selecting the pivot element more cleverly, we can make it extremely unlikely for the worst-case behavior to occur. Such "tuned" quicksort algorithms are commonly used, because their performance is generally excellent.

![](bbox=[0.55, 0.76, 0.88, 0.92])

In quicksort, one partitions the elements into two groups, holding the smaller and larger elements. Then one sorts each group.