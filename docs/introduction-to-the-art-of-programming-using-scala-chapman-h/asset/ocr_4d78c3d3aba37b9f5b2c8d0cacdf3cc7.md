```
if(i<=0 || v>=a(i-1)) a(i)=v else {
  a(i)=a(i-1)
  insert(v,i-1)
}
}
if(i<a.length) {
  insert(a(i),i)
  insertionSort(a,i+1)
}
}
```

The insertion sort is quite nice and neat as a recursive function. The fact that it does not have a full swap helps with that.

For the max sort and the insertion sort, the use of recursion is only a change in presentation. It does not really alter how they run or how efficient they are. The recursion in these functions is only used for iteration, nothing more. However, recursion also opens the door to some more efficient sorts. The next two subsections describe two of these.

# 15.6.1 Divide and Conquer Sorts

Recursion that calls itself multiple times opens up a new style of problem solving called DIVIDE AND CONQUER. The idea is exactly what the name sounds like. You take a big problem, divide it up, conquer/solve the pieces, then build a solution to the larger problem from the solutions to the pieces. The divide and conquer approach is very general and can be applied to many types of problems. In this section, we will look at two different sort algorithms that are built on this idea.

# 15.6.1.1 Merge Sort

The first sort we want to consider is the MERGE SORT. The general idea of a merge sort is that we are given a collection that we break into two even pieces. Each of those pieces is sorted individually and then the sorted results are merged back together.

This is a fast sort algorithm because the merge operation is O(n). The reason for this is that when you want the lowest element from either collection, you do not have to look through all the elements, you only need to consider the elements at the low ends of the two collections. That means you only do one comparison. To find the next lowest element you again do one comparison. So you can make a sorted collection of n elements from two smaller sorted collections with only n - 1 comparisons. The fact that you are repeatedly cutting the collection in half means that you get down to a single element in log2(n) cuts. This gives an overall performance of O(nlog(n)). For large values of n, this is much better than the O(n^2) performance of earlier sorts.

There is one minor problem with the merge sort, it can not be done in-place. Recall that this means that it takes additional memory at least proportional to n to complete the sort. A well-crafted merge sort can get everything done with one additional Array of length n. Getting the memory usage down to that level is a bit complex so we will leave that for chapter 28. In this chapter, we will use the inability to do the sort in-place as an excuse for showing you the sort using Lists, which require extra work space anyway because they are immutable.

The first solution that we will look at is all recursive. It has a recursive mergeSort