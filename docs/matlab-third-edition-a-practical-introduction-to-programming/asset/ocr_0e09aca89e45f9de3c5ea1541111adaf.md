Sorting a row vector results in another row vector. Sorting a column vector results in another column vector. Note that if we did not have the ‘descend’ option, flipplr (for a row vector) or flipud (for a column vector) could be used after sorting.

For matrices, the sort function will by default sort each column. To sort by rows, the dimension 2 is specified. For example,

```
>> mat
mat =
   4   6   2
   8   3   7
   9   7   1
```

```
>> sort(mat) % sorts by column
ans =
   4   3   1
   8   6   2
   9   7   7
```

```
>> sort(mat,2) % sorts by row
ans =
   2   4   6
   3   7   8
   1   7   9
```

# ## 12.3.1 Sorting Vectors of Structures

When working with a vector of structures, it is common to sort based on a particular field of the structures. For example, recall the vector of structures used to store information on different software packages that was created in Chapter 8.

| | item_no | cost | price | code |
|---|---|---|---|---|
| 1 | 123 | 19.99 | 39.95 | g |
| 2 | 456 | 5.99 | 49.99 | l |
| 3 | 587 | 11.11 | 33.33 | w |

Here is a function that sorts this vector of structures in ascending order based on the price field.