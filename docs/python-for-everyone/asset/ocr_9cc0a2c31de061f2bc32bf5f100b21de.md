```
for i in range(n) :
    if values[i] != values2[i] :
        raise RuntimeError("Incorrect sort result.")

startTime = time()
insertionSort(values)
endTime = time()
print("Elapsed time with insertion sort: %.3f seconds " % (endTime - startTime))
```

We make sure to sort the same list with all three algorithms. Also, we check that the result of the Shell sort is correct by comparing it against the result of the quicksort algorithm.

Finally, we compare with the insertion sort algorithm. The results show that Shell sort is a dramatic improvement over insertion sort:

```
Enter list size: 2000
Elapsed time with Shell sort: 0.210 seconds
Elapsed time with quicksort: 0.128 seconds
Elapsed time with insertion sort: 44.220 seconds
```

However, quicksort outperforms Shell sort. For this reason, Shell sort is not used in practice, but it is still an interesting algorithm that is surprisingly effective.

You may also find it interesting to experiment with Shell's original column sizes. In the shell1Sort function, simply replace

```
c = 3 * c + 1
with
    c = 2 * c
```

You will find that the algorithm is about three times slower than the improved sequence. That is still much faster than plain insertion sort.

You will find a program shellTimer.py that compares Shell sort to quicksort and insertion sort in the companion code.

# CHAPTER SUMMARY

# Describe the selection sort algorithm.

![](bbox=[0.07, 0.64, 0.2, 0.72])

+   The selection sort algorithm sorts a list by repeatedly finding the smallest element of the unsorted tail region and moving it to the front.

# Measure the running time of a function.

+   To measure the running time of a function, get the current time immediately before and after the function call.

# Use big-Oh notation to describe the running time of an algorithm.

+   Computer scientists use big-Oh notation to describe the growth rate of a function.

+   Selection sort is an O(n^2) algorithm. Doubling the data set means a fourfold increase in processing time.

+   Insertion sort is an O(n^2) algorithm.

![](bbox=[0.8, 0.83, 0.9, 0.92])