```
```
int j = to - 1;
while (i < j)
{
  ++i; while (a[i] < pivot) { ++i; }
  --j; while (a[j] > pivot) { --j; }
  if (i < j) { swap(a[i], a[j]); }
}
return j;
}
```
```

On average, the quicksort algorithm is an O(n log(n)) algorithm. Because it is simpler, it runs faster than merge sort in most cases. There is just one unfortunate aspect to the quicksort algorithm. Its _worst-case_ run-time behavior is O(n^2). Moreover, if the pivot element is chosen as the first element of the region, that worst-case behavior occurs when the input set is already sorted—a common situation in practice. By selecting the pivot element more cleverly, we can make it extremely unlikely for the worst-case behavior to occur. Such "tuned" quicksort algorithms are commonly used because their performance is generally excellent. For example, the C library contains a function qsort that implements the quicksort algorithm.

# ## 12.6 Searching

Searching for an element in an array is an extremely common task. As with sorting, the right choice of algorithms can make a big difference.

# ### 12.6.1 Linear Search

Suppose you need to find the telephone number of your friend. If you have a telephone book, you can look up your friend's name quickly, because the telephone book is sorted alphabetically. However, now suppose you have a telephone number and you must know to whom it belongs (without actually calling the number). You could look through the telephone book, one number at a time, until you find the number. This would obviously be a tremendous amount of work.

A linear search examines all values in an array until it finds a match or reaches the end.

This thought experiment shows the difference between a search through an unsorted data set and a search through a sorted data set.

If you want to find a number in an array of values in arbitrary order, you must look through all elements until you have found a match or until you reach the end. This is called a _linear_ or _sequential search_.

Here is a function that performs a linear search through an array of integers a for a given value (see ch12/search.cpp). The function then returns the index of the match, or -1 if the value does not occur in a.

```
```
int linear_search(int a[], int size, int value)
{
  for (int i = 0; i < size; ++)
  {
    if (a[i] == value)
    {
      return i;
    }
  }
}
```
```