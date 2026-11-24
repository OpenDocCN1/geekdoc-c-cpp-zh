![](bbox=[0.03, 0.02, 0.36, 0.26])

One of the most common tasks in data processing is sorting. For example, a list of employees often needs to be displayed in alphabetical order or sorted by salary. In this chapter, you will learn several sorting methods as well as techniques for comparing their performance. These techniques are useful not just for sorting algorithms, but also for analyzing other algorithms.

Once a list of elements is sorted, one can rapidly locate individual elements. You will study the binary search algorithm that carries out this fast lookup.

# 12.1 Selection Sort

In this section, we show you the first of several sorting algorithms. A sorting algorithm rearranges the elements of a collection so that they are stored in sorted order. To keep the examples simple, we will discuss how to sort a list of integers before going on to sorting strings or more complex data. Consider the following list values:

```
[0] [1] [2] [3] [4]
11 9 17 5 12
```

> The selection sort algorithm sorts a list by repeatedly finding the smallest element and moving it to a sorted tail region unsorted tail region and moving it to the front.

An obvious first step is to find the smallest element. In this case the smallest element is 5, stored in values[3]. We should move the 5 to the beginning of the list. Of course, there is already an element stored in values[0], namely 11. Therefore we cannot simply move values[3] into values[0] without moving the 11 somewhere else. We don't yet know where the 11 should end up, but we know for certain that it should not be in values[0]. We simply get it out of the way by swapping it with values[3]:

```
[0] [1] [2] [3] [4]
5 9 17 11 12
```

Now the first element is in the correct place. The darker color in the figure indicates the portion of the list that is already sorted.

![](bbox=[0.4, 0.7, 0.83, 0.93])

In selection sort, pick the smallest element and swap it with the first one. Pick the smallest element of the remaining ones and swap it with the next one, and so on.