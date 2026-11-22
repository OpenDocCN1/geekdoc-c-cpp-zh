You can also flatten the original array in place by using the shape() function and passing it the number of elements in the array:

```
In [129]: arr2d.shape = (8)
```

```
In [130]: arr2d
Out[130]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

Remember, you can get the size of an array by calling its size attribute using dot notation.

# Swapping an Array’s Columns and Rows

When analyzing data, it’s good to examine it in multiple ways. Figure 18-8 shows average temperature data by month for three Texas cities. How you present the data, either by month or by location, can be beneficial depending on the questions you’re trying to answer as well as how much space you have for printing the information in a report.

| | Wichita Falls | Amarillo | Austin |
|---|---|---|---|
| Jan | 42 | 37 | 51.1 |
| Feb | 45.9 | 40.3 | 55 |
| Mar | 54 | 47.8 | 61.7 |
| Apr | 62.6 | 56.3 | 69.3 |

| | Wichita Falls | Amarillo | Austin |
|---|---|---|---|
| Jan | 42 | 45.9 | 54 | 62.6 |
| Feb | 37 | 40.3 | 47.8 | 56.3 |
| Mar | 51.1 | 55 | 61.7 | 69.3 |
| Austin | | | |

Figure 18-8 The average monthly temperatures (°F) for three Texas cities displayed by month and by city

Just as Microsoft Excel lets you easily invert columns and rows, NumPy provides the handy transpose() function for this operation:

```
In [131]: arr2d = np.arange(8).reshape(2, 4)
```

```
In [132]: arr2d
Out[132]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

```
In [133]: arr2d.transpose()
Out[133]:
array([[0, 4],
       [1, 5],
       [2, 6],
       [3, 7]])
```

This is still a view of the original array. To create a new array, you can add the copy() function, like so:

```
In [134]: arr2d_transposed = arr2d.transpose().copy()
```