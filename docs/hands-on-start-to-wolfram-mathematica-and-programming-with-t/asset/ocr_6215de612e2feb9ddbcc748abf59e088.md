The bin widths do not have to be equal. The following example chooses unequal widths of 1 to 3, 3 to 4 and 4 to 6. The resulting visualization represents these unequal bin sizes with wider rectangles.

```
Histogram[{1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 5, 5}, {{1, 3, 4, 6}}]
```

![](bbox=[0.105, 0.213, 0.488, 0.382])

> Manipulate can be used to adjust the bin widths of a histogram, which can be useful with a large dataset where it is difficult to guess the most useful bin width.

Similar to a histogram, WordCloud is a function that can be used to visualize the most common elements in a list. WordCloud takes a list of any type of elements and displays the elements in a format where their size is based on the number of occurrences in the list. The most commonly-recurring elements are large, and elements that occur less frequently are small.

In the following example, the variable cloudNum is used to store a list of 10 random integers.

```
cloudNum = RandomInteger[{1, 10}, 10]
```

```
{6, 9, 6, 3, 7, 2, 5, 10, 7, 3}
```