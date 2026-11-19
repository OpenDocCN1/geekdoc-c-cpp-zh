# **7.27 (Sorted?) Write the following function that returns true if the list is already sorted in increasing order:**

```
bool isSorted(const int list[], int size)
```

Write a test program that prompts the user to enter a list and displays whether the list is sorted or not. Here is a sample run. Note that the first number in the input indicates the number of the elements in the list. This number is not part of the list. Assume the maximum list size is 80.

```
Enter list: 8 10 1 5 16 61 9 11 1 [Enter]
The list is not sorted
```

```
Enter list: 10 1 1 3 4 4 5 7 9 11 21 [Enter]
The list is already sorted
```

# **7.28 (Partition of a list) Write the following function that partitions the list using the first element, called a pivot:**

```
int partition(int list[], int size)
```

After the partition, the elements in the list are rearranged so that all the elements before the pivot are less than or equal to the pivot and the element after the pivot are greater than the pivot. The function also returns the index where the pivot is located in the new list. For example, suppose the list is {5, 2, 9, 3, 6, 8}. After the partition, the list becomes {3, 2, 5, 9, 6, 8}. Implement the function in a way that takes size number of comparisons.

Write a test program that prompts the user to enter a list and displays the list after the partition. Here is a sample run. Note that the first number in the input indicates the number of the elements in the list. This number is not part of the list. Assume the maximum list size is 80.

```
Enter list: 8 10 1 5 16 61 9 11 1 [Enter]
After the partition, the list is 9 1 5 1 10 61 11 16
```

# **7.29 (Area of a polygon) Write a program that prompts the user to enter the points of a convex polygon and display its area. Assume that the polygon has six end points and the points are entered clockwise. For the definition of a convex polygon, see www.mathopenref.com/polygonconvex.html. Hint: The total area of a polygon is the sum of the areas of the small triangles as shown in Figure 7.11.**

![](bbox=[0.305, 0.805, 0.545, 0.885])

FIGURE 7.11 A convex polygon can be divided into small nonoverlapping triangles.