
## Quick Select

Quick select is very similar to Quick-Sort in place of sorting the whole array we just ignore the one-half of the array at each step of Quick-Sort and just focus on the region of array on which we are interested.

### Example 6.8:

```
void quickSelect(int arr[], int lower, int upper, int k)
{
    if (upper <= lower)
        return;
    int pivot = arr[lower];
    int start = lower;
    int stop = upper;
    while (lower < upper)
    {
        while (arr[lower] <= pivot)
        {
            lower++;
        }
        while (arr[upper] > pivot)
        {
            upper--;
        }
        if (lower < upper)
        {
            swap(arr, upper, lower);
        }
    }
    swap(arr, upper, start); //upper is the pivot position
    if (k < upper)
        quickSelect(arr, start, upper - 1, k); //pivot -1 is the upper for left sub array.
    if (k > upper)
        quickSelect(arr, upper + 1, stop, k); // pivot + 1 is the lower for right sub array.
}

int quickSelect(int *a, int count, int index)
{
    quickSelect(a, 0, count - 1, index - 1);
    return a[index - 1];
}
```

### Complexity Analysis:

| Worst Case Time Complexity | O(n²) |
| Best Case Time Complexity | O(logn) |
| Average Time Complexity | O(logn) |
| Space Complexity | O(nlogn) |

## Bucket Sort

Bucket sort is the simplest and most efficient type of sorting. Bucket sort has a strict requirement of a predefined range of data.

Like, sort how many people are in which age group. We know that the age of people can vary between 1 and 130.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_198_0.png)

### Example 6.9:

```
void BucketSort(int array[], int n, int range)
{
    int i, j;
    int* count = (int*)malloc(range * sizeof(int));

    for (i = 0; i < range; i++)
    {
        count[i] = 0;
    }

    for (i = 0; i < n; i++)
    {
        count[array[i]]++;
    }

    j = 0;

    for (i = 0; i < range; i++)
    {
        for (; count[i]>0; (count[i])--)
        {
            array[j++] = i;
        }
    }
    free(count);
}
```

### Analysis:

Line 4: We have created a count array to store counts.
Line 6-9: count array elements are initialized to zero.
Line 11-14: Index corresponding to input array is incremented.
Line: 18-24: Finally, the information stored in count array is saved in the array.

### Complexity Analysis:

| Data structure | Array |
|---|---|
| Worst case performance | O(n+k) |
| Average case performance | O(n+k) |
| Worst case Space Complexity | O(k) |

Where k - is number of distinct elements.
n – is the total number of elements in array.

## Generalized Bucket Sort

There are cases when the element falling into a bucket are not unique but are in the same range. When we want to sort an index of a name, we can use the pointer bucket to store names.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_200_0.png)

The buckets are already sorted and the elements inside each bucket can be kept sorted by using an Insertion-Sort algorithm. We are leaving this generalized bucket sort implementation to the reader of this book. The similar data structure will be defined in the coming chapter of Hash-Table using separate chaining.

## Heap-Sort

Heap-Sort we have already studied in the Heap chapter.

### Complexity Analysis:

| Data structure | Array |
|---|---|
| Worst case performance | O(nlogn) |
| Average case performance | O(nlogn) |
| Worst case Space Complexity | O(1) |

## Tree Sorting

In-order traversal of the binary search tree can also be seen as a sorting algorithm. We will see this in binary search tree section of tree chapter.

### Complexity Analysis:

| Worst Case Time Complexity | O(n²) |
| Best Case Time Complexity | O(nlogn) |
| Average Time Complexity | O(nlogn) |
| Space Complexity | O(n) |
| Stable Sorting | Yes |

## External Sort (External Merge-Sort)

When data need to be sorted is huge. Moreover, it is not possible to load it completely in memory (RAM) for such a dataset we use external sorting. Specific data is sorted using external Merge-Sort algorithm. First data are picked in chunks and it is sorted in memory. Then this sorted data is written back to disk. Whole data are sorted in chunks using Merge-Sort. Now we need to combine these sorted chunks into final sorted data.

Then we create queues for the data, which will read from the sorted chunks. Each chunk will have its own queue. We will pop from this queue and these queues are responsible for reading from the sorted chunks. Let us suppose we have K different chunks of sorted data each of length M.

The third step is using a Min-Heap, which will take input data from each of this queue. It will take one element from each queue. The minimum value is taken from the Heap and added to the final sorted element output. Then queue from which this min element is inserted in the heap will again popped and one more element from that queue is added to the Heap. Finally, when the data is exhausted from some queue that queue is removed from the input list. Finally, we will get a sorted data came out from the heap.

We can optimize this process further by adding an output buffer, which will store data coming out of Heap and will do a limited number of the write operation in the final Disk space.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_204_0.png)

Note: No one will be asking to implement external sorting in an interview, but it is good to know about it.

## Comparisons of the various sorting algorithms.

| Sort | Average Time | Best Time | Worst Time | Space | Stability |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Bubble Sort | O(n²) | O(n²) | O(n²) | O(1) | Stable |
| Modified Bubble Sort | O(n²) | O(n) | O(n²) | O(1) | Stable |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | Unstable |
| Insertion Sort | O(n²) | O(n) | O(n²) | O(1) | Stable |
| Heap Sort | O(n*log(n)) | O(n*log(n)) | O(n*log(n)) | O(1) | Unstable |
| Merge Sort | O(n*log(n)) | O(n*log(n)) | O(n*log(n)) | O(n) | Stable |
| Quick Sort | O(n*log(n)) | O(n*log(n)) | O(n²) | O(n) worst case O(log(n)) average case | Unstable |
| Bucket Sort | O(n k) | O(n k) | O(n k) | O(n k) | Stable |

## Selection of Best Sorting Algorithm

No sorting algorithm is perfect. Each of them has their own pros and cons. Let us read one by one:

**Quick-Sort**: When you do not need a stable sort and average case performance matters more than worst-case performance. When data is random, we prefer the Quick-Sort. Average case Time Complexity of Quick-Sort is **O(nlogn)** and worst-case Time Complexity is **O(n^2)**. Space Complexity of Quick-Sort is **O(logn)** auxiliary storage, which is stack space used in recursion.

**Merge-Sort**: When you need a stable sort and Time Complexity of **O(nlogn)**, Merge-Sort is used. In general, Merge-Sort is slower than Quick-Sort because of lot of copy happening in the merge phase. There are two uses of Merge-Sort when we want to merge two sorted linked lists and Merge-Sort is used in external sorting.

**Heap-Sort**: When you do not need a stable sort and you care more about worst-case performance than average case performance. It has guaranteed to be **O(nlogn)** time complexity, and uses **O(1)** auxiliary space, meaning that you will not unpredictably run out of memory on very large inputs.

**Insertion-Sort**: When we need a stable sort, When N is guaranteed to be small, including as the base case of a Quick-Sort or Merge-Sort. Worst-case Time Complexity is **O(n^2)**, it has a very small constant, so for smaller input size it performs better than Merge-Sort or Quick-Sort. It is also useful when the data is already pre-sorted in this case its best case running time is **O(N)**.

**Bubble-Sort**: Where we know the data is very nearly sorted. Say only two elements are out of place. Then in one pass, Bubble Sort will make the data sorted and in the second pass, it will see everything is sorted and then exit. Only takes 2 passes of the array.

**Selection-Sort**: Best Worst Average Case running time all **O(n^2)**. It is only
