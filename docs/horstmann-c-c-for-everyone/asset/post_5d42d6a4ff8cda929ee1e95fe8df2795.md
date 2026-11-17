
For example, suppose we start with a range

![](img/a735f9b626e35f219906b2e4385b73b7_551_0.png)

Here is a partitioning of the range. Note that the partitions aren't yet sorted.

![](img/a735f9b626e35f219906b2e4385b73b7_551_1.png)

You'll see later how to obtain such a partition. In the next step, sort each partition, by recursively applying the same algorithm on the two partitions. That sorts the entire range, because the largest element in the first partition is at most as large as the smallest element in the second partition.

![](img/a735f9b626e35f219906b2e4385b73b7_551_2.png)

Quicksort is implemented recursively as follows:

```cpp
void sort(int a[], int from, int to)
{
   if (from >= to) { return; }
   int p = partition(a, from, to);
   sort(a, from, p);
   sort(a, p + 1, to);
}
```

Let us return to the problem of partitioning a range. Pick an element from the range and call it the _pivot_. There are several variations of the quicksort algorithm. In the simplest one, we'll pick the first element of the range, a[from], as the pivot.

Now form two regions a[from] . . . a[i], consisting of values at most as large as the pivot and a[j] . . . a[to], consisting of values at least as large as the pivot. The region a[i + 1] . . . a[j - 1] consists of values that haven't been analyzed yet. (See Figure 3.) At the beginning, both the left and right areas are empty; that is, i = from - 1 and j = to + 1.

![](img/a735f9b626e35f219906b2e4385b73b7_551_3.png)

Then keep incrementing i while a[i] < pivot and keep decrementing j while a[j] > pivot. Figure 4 shows i and j when that process stops.

![](img/a735f9b626e35f219906b2e4385b73b7_551_4.png)

Now swap the values in positions i and j, increasing both areas once more. Keep going while i < j. Here is the code for the partition function:

```cpp
int partition(int a[], int from, int to)
{
   int pivot = a[from];
   int i = from - 1;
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

On average, the quicksort algorithm is an O(n log(n)) algorithm. Because it is simpler, it runs faster than merge sort in most cases. There is just one unfortunate aspect to the quicksort algorithm. Its _worst-case_ run-time behavior is O(n^2). Moreover, if the pivot element is chosen as the first element of the region, that worst-case behavior occurs when the input set is already sorted—a common situation in practice. By selecting the pivot element more cleverly, we can make it extremely unlikely for the worst-case behavior to occur. Such "tuned" quicksort algorithms are commonly used because their performance is generally excellent. For example, the C library contains a function qsort that implements the quicksort algorithm.

## 12.6 Searching

Searching for an element in an array is an extremely common task. As with sorting, the right choice of algorithms can make a big difference.

### 12.6.1 Linear Search

Suppose you need to find the telephone number of your friend. If you have a telephone book, you can look up your friend's name quickly, because the telephone book is sorted alphabetically. However, now suppose you have a telephone number and you must know to whom it belongs (without actually calling the number). You could look through the telephone book, one number at a time, until you find the number. This would obviously be a tremendous amount of work.

A linear search examines all values in an array until it finds a match or reaches the end.

This thought experiment shows the difference between a search through an unsorted data set and a search through a sorted data set.

If you want to find a number in an array of values in arbitrary order, you must look through all elements until you have found a match or until you reach the end. This is called a _linear_ or _sequential search_.

Here is a function that performs a linear search through an array of integers a for a given value (see ch12/search.cpp). The function then returns the index of the match, or -1 if the value does not occur in a.

```cpp
int linear_search(int a[], int size, int value)
{
  for (int i = 0; i < size; ++i)
  {
    if (a[i] == value)
    {
      return i;
    }
  }
  return -1;
}
```

A linear search locates a value in an array in O(n) steps.

How long does a linear search take? If you assume that the value is present in the array a, then the average search visits n/2 elements. If it is not present, then all n elements must be inspected to verify the absence. Either way, a linear search is an O(n) algorithm.

### 12.6.2 Binary Search

Now consider searching for an item in an array that has been previously sorted. Of course, you could still do a linear search, but it turns out you can do much better than that.

Here is a typical example data set:

| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] |
|---|---|---|---|---|---|---|---|
| 14 | 43 | 76 | 100 | 115 | 290 | 400 | 511 |

and you want to see whether the value 123 is in the data set. The last point in the first half of the data set, a[3], is 100. It is smaller than the value you are looking for; hence, you should look in the second half of the data set for a match, that is, in the array

| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] |
|---|---|---|---|---|---|---|---|
| 14 | 43 | 76 | 100 | 115 | 290 | 400 | 511 |

Now the last value of the first half of this array is 290, hence, the value must be located in the array

| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] |
|---|---|---|---|---|---|---|---|
| 14 | 43 | 76 | 100 | 115 | 290 | 400 | 511 |

The last value of the first half of this very short array is 115, which is smaller than the value that you are searching, so you must look in the second half:

| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] |
|---|---|---|---|---|---|---|---|
| 14 | 43 | 76 | 100 | 115 | 290 | 400 | 511 |

It is trivial to see that you don't have a match, because 123 != 290. If you wanted to insert 123 into the array, you would need to insert it just before a[5].

A binary search locates a value in a sorted array by determining whether the value occurs in the first half or the second half, then repeating the search in one of the halves.

This search process is called a binary search, because the size of the search is cut in half in each step. Cutting in half works only because you know that the array of values is sorted.

The following function implements a binary search in a sorted array of integers (see ch12/bsearch.cpp). It returns the position of the match if the search succeeds, or -1 if the value is not found in the array:

```cpp
int binary_search(int a[], int from, int to, int value)
{
   if (from > to)
   {
      return -1;
   }

   int mid = (from + to) / 2;
   if (a[mid] == value)
      return mid;
   else if (a[mid] < value)
   {
      return binary_search(a, mid + 1, to, value);
   }
   else
   {
      return binary_search(a, from, mid - 1, value);
   }
}
```

Now determine the number of element visits required to carry out a search. Use the same technique as in the analysis of merge sort. Because you look at the middle element, which counts as one comparison, and then search either the left or the right array, you have

$$T(n) = T\left(\frac{n}{2}\right) + 1$$

Using the same equation,

$$T\left(\frac{n}{2}\right) = T\left(\frac{n}{4}\right) + 1$$

By plugging this result into the original equation, you get

$$T(n) = T\left(\frac{n}{4}\right) + 2$$

This generalizes to

$$T(n) = T\left(\frac{n}{2^k}\right) + k$$

As in the analysis of merge sort, you make the simplifying assumption that $n$ is a power of 2, $n = 2^m$, where $m = \log_2(n)$. Then you obtain

$$T(n) = 1 + \log_2(n)$$

Therefore, binary search is an $O(\log(n))$ algorithm.

This result makes intuitive sense. Suppose that $n$ is 100. Then after each search, the size of the search range is cut in half, to 50, 25, 12, 6, 3, and 1. After seven comparisons we are done. This agrees with our formula, because $\log_2(100) = 6.64386$, and indeed the next larger power of 2 is $2^7 = 128$.

Because a binary search is so much faster than a linear search, is it worthwhile to sort an array first and then use a binary search? It depends. If you only search the array once, then it is more efficient to pay for an $O(n)$ linear search than for an $O(n \log(n))$ sort and $O(\log(n))$ binary search. But if one makes a number of searches in the same array, then sorting it is definitely worthwhile.

> A binary search locates a value in a sorted array in $O(\log(n))$ steps.

![](img/a735f9b626e35f219906b2e4385b73b7_554_0.png)

- 17. Suppose you need to look through 1,000,000 records to find a telephone number. How many records do you expect to search before finding the number?
- 18. What happens when you execute the binary search algorithm on an array that is not sorted?
