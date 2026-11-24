3 & 7 and 4 & 8 are compared and inserted at the appropriate places.

+   (b) Next the separation is reduced by half. In this case it is 2. Now there will be comparisons and insertions between the elements as given below: 1 & 3, 2 & 4, 3 & 5, 4 & 6, 5 & 7, 6 & 8. Here the comparison is made between elements separated by index 2.

+   (c) Then the separation is divided by 2, which means 1. Thus all elements will be sorted.

This method is found to be more efficient since the elements have already been ordered well and hence the number of insertions will be less.

Let use use the previous example to understand the concept and appreciate the conclusion.

The numbers are : 40, 50, 10, 30, and 9

Here 5/2 = 2.

Therefore at the first pass, numbers separated by 2 will be compared and inserted at the right place.

# Steps at first pass

+   (a) Is a[0] > a[2] - Yes therefore a[0] = 10, a[2] = 40

+   (b) Is a[1] > a[3] - Yes therefore a[1] = 30, a[3] = 50

+   (c) Is a[2] > a[4] a[2] = 40 a[4] = 9 - Yes therefore a[2] = 9 a[4] = 40.

Now we have the array ordered as 10, 30, 90, 50, 40.

# Second pass

Since now separation = separation/2 = 1, the array will be sorted with no separation. You can conclude the array can be sorted using insertion sort very easily since a good amount of work has been done at the stage of first pass itself.

The algorithm for shell sort i.e., the improved insertion sort is given below:

```
for (sep = n / 2 ; sep > 0 ; sep = sep / 2)
for (i = sep ; i < n ; i ++)
for (j = i - sep ; j >= 0 ; j = j - sep )
{ while (a[j] > a [j + sep])
exchange }
```

There are three loops and a while loop.

Let us analyze whether the algorithm is what we discussed.

Here n = 5

The three for loops are written below with n = 5.

```
For (sep = 5/2; sep > 0 ; sep = sep/2)
```