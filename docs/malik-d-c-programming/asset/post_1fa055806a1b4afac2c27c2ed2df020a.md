
As shown in Figure 18-21, pivot is in the first array position. Elements in the lower sublist are less than pivot; elements in the upper sublist are greater than or equal to pivot. The variable smallIndex contains the index of the last element of the lower sublist; the variable index contains the index of the next element that needs to be moved, either in the lower sublist or in the upper sublist. As explained in Step 2, if the next element of the list (that is, list[index]) is less than pivot, we advance smallIndex to the next array position and swap list[index] with list[smallIndex]. Next, we illustrate Step 2.

Suppose that the list is as given in Figure 18-22.

| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] | [8] | [9] | [10] | [11] | [12] | [13] |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 32 | 55 | 87 | 13 | 78 | 96 | 52 | 48 | 22 | 11 | 58 | 66 | 88 | 45 |

### FIGURE 18-22 List before sorting

Step 1 requires us to determine the pivot and swap it with the first array element. For the list in Figure 18-22, the middle element is at the position (0 + 13) / 2 = 6. That is, pivot is at position 6. Therefore, after swapping pivot with the first array element, the list is as shown in Figure 18-23. (Notice that in Figure 18-23, 52 is swapped with 32.)

| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] | [8] | [9] | [10] | [11] | [12] | [13] |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 52 | 55 | 87 | 13 | 78 | 96 | 32 | 48 | 22 | 11 | 58 | 66 | 88 | 45 |
*pivot*

### FIGURE 18-23 List after moving pivot to the first array position

Suppose that after executing Step 2 a few times, the list is as shown in Figure 18-24.

| pivot | lower sublist | | | | | | | upper sublist | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 52 | 13 | 32 | 48 | 22 | 96 | 87 | 55 | 78 | 11 | 58 | 66 | 88 | 45 |
| | | | | smallIndex | | | | index | | | | | |

### FIGURE 18-24 List after a few iterations of Step 2

As shown in Figure 18-24, the next element of the list that needs to be moved into a sublist is indicated by `index`. Because `list[index] < pivot`, we need to move the element `list[index]` into the lower sublist. To do so, we first advance `smallIndex` to the next array position and then swap `list[smallIndex]` with `list[index]`. The resulting list is as shown in Figure 18-25. (Notice that 11 is swapped with 96.)

![](img/aa84ba351d82a9d82a66bc1df372151c_1352_0.png)

### FIGURE 18-25 List after moving 11 into the lower sublist

Now consider the list in Figure 18-26.

![](img/aa84ba351d82a9d82a66bc1df372151c_1352_1.png)

### FIGURE 18-26 List before moving 58 into a sublist

For the list in Figure 18-26, `list[index]` is 58, which is greater than pivot. Therefore, `list[index]` is to be moved into the upper sublist. This is accomplished by leaving 58 at its position and increasing the size of the upper sublist by one, to the next array position. After moving 58 into the upper sublist, the list is as shown in Figure 18-27.

![](img/aa84ba351d82a9d82a66bc1df372151c_1352_2.png)

### FIGURE 18-27 List after moving 58 into the upper sublist

After moving the elements that are less than pivot into the lower sublist and elements that are greater than pivot into the upper sublist (that is, after completely executing Step 2), the resulting list is as shown in Figure 18-28.

![](img/aa84ba351d82a9d82a66bc1df372151c_1353_0.png)

### FIGURE 18-28 List elements after arranging into the lower sublist and upper sublist

Next, we execute Step 3 and move 52, pivot, to the proper position in the list. This is accomplished by swapping 52 with 45. The resulting list is as shown in Figure 18-29.

![](img/aa84ba351d82a9d82a66bc1df372151c_1353_1.png)

### FIGURE 18-29 List after swapping 52 with 45

As shown in Figure 18-29, Steps 1, 2, and 3 in the preceding algorithm partition the list into two sublists. The elements less than pivot are in the lower sublist; the elements greater than or equal to pivot are in the upper sublist.

To partition the list into the lower and upper sublists, we need to keep track of only the last element of the lower sublist and the next element of the list that needs to be moved into either the lower sublist or the upper sublist. In fact, the upper sublist is between the two indices smallIndex and index.

We now write the function, partition, to implement the preceding partition algorithm. After rearranging the elements of the list, the function partition returns the location of pivot so that we can determine the starting and ending locations of the sublists. The definition of the function partition is:

```cpp
template <class elemType>
int partition(elemType list[], int first, int last)
{
    elemType pivot;

    int index, smallIndex;

    swap(list, first, (first + last) / 2);

    pivot = list[first];
    smallIndex = first;

    for (index = first + 1; index <= last; index++)
        if (list[index] < pivot)
        {
            smallIndex++;
            swap(list, smallIndex, index);
        }

    swap(list, first, smallIndex);

    return smallIndex;
} // end partition
```

Note that the formal parameters first and last specify the starting and ending indices, respectively, of the sublist of the list to be partitioned. If first = 0 and last = length - 1, the entire list is partitioned.

As you can see from the definition of the function partition, certain elements of the list need to be swapped. The following function, swap, accomplishes this task. (Notice that this swap function is the same as the one given earlier in this chapter for the selection sort algorithm.)

```cpp
template <class elemType>
void swap(elemType list[], int first, int second)
{
    elemType temp;

    temp = list[first];
    list[first] = list[second];
    list[second] = temp;
} // end swap
```

Once the list is partitioned into lowerSublist and upperSublist, we again apply the quick sort function to sort the two sublists. Because both sublists are sorted using the same quick sort algorithm, the easiest way to implement this algorithm is to use recursion. Therefore, this section gives the recursive version of the quick sort algorithm. As explained previously, after rearranging the elements of the list, the function partition returns the index of pivot so that the starting and ending indices of the sublists can be determined.

Given the starting and ending indices of a list, the following function, recQuickSort, implements the recursive version of the quick sort algorithm:

```cpp
template <class elemType>
void recQuickSort(elemType list[], int first, int last)
{
   int pivotLocation;

   if (first < last)
   {
      pivotLocation = partition(list, first, last);
      recQuickSort(list, first, pivotLocation - 1);
      recQuickSort(list, pivotLocation + 1, last);
   }
} //end recQuickSort
```

Finally, we write the quick sort function, quickSort, that calls the function recQuickSort on the original list:

```cpp
template <class elemType>
void quickSort(elemType list[], int length)
{
   recQuickSort(list, 0, length - 1);
} //end quickSort
```

We leave it as an exercise for you to write a program to test the quick sort algorithm. See Programming Exercise 10 at the end of this chapter.

## Analysis: Quick Sort

The general analysis of the quick sort algorithm is beyond the scope of this book. However, let us determine the number of comparisons in the worst case. Suppose that L is a list of n elements, n >= 0. In a quick sort, all of the sorting work is done by the function partition. From the definition of the function partition, it follows that to partition a list of length k, the function partition makes k - 1 key comparisons. Also, in the worst case, after partition, one sublist is of length k - 1, and the other sublist is of length 0.

It follows that in the worst case, the first call of the function partition makes n - 1 key comparisons. In the second call, the function partition partitions a list of length n - 1, so it makes n - 2 key comparisons, and so on. We can now conclude that to sort a list of length n, in the worst case, the total number of key comparisons made by a quick sort is:

(n - 1) + (n - 2) + ... + 2 + 1 = n(n - 1)/2 = O(n^2).

Table 18-10 summarizes the behavior of the quick sort algorithm for a list of length n.
