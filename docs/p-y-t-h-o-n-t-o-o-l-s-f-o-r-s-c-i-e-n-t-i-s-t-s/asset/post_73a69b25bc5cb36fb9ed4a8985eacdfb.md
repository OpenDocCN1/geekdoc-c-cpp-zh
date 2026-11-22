
## TEST YOUR KNOWLEDGE

6. Create a 2D ndarray of size 30 and shape (5, 6). Then, slice the array to sample the values highlighted in gray:

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 |

7. Resample the array from Question 6 to retrieve the elements highlighted in gray:

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 |

8. Slicing an ndarray produces:

- a. A new array object
- b. A copy of the source array
- c. A view of the source array
- d. A Python list object

9. Slicing a 2D array with a combination of a scalar index and another slice produces:

- a. A 2D array
- b. A 1D array
- c. A single element (0D array)
- d. None of the above

10. What is the rank of this array?

```
array([[[ 0, 1, 2, 3],
        [ 4, 5, 6, 7]],
       [[ 8, 9, 10, 11],
        [12, 13, 14, 15]]],
      [[[16, 17, 18, 19],
        [20, 21, 22, 23]],
       [[24, 25, 26, 27],
        [28, 29, 30, 31]]]])
```

## Manipulating Arrays

NumPy provides tools for working with existing arrays. Common manipulations include reshaping arrays, swapping their axes, and merging and splitting arrays. These come in handy for jobs like rotating, enlarging, and translating images and for fitting machine learning models.

## Shaping and Transposing

NumPy comes with functions to change the shape of arrays and to transpose arrays (invert columns with rows) and swap axes. You’ve already been working with one of these, the reshape() function.

One thing to be aware of with reshape() is that, like all NumPy assignments, it creates a view of an array rather than a copy. In the following example, reshaping the arr1d array produces only a temporary change to the array:

```
In [114]: arr1d = np.array([1, 2, 3, 4])
```

```
In [115]: arr1d.reshape(2, 2)
Out[115]:
array([[1, 2],
       [3, 4]])
```

```
In [116]: arr1d
Out[116]: array([1, 2, 3, 4])
```

This behavior is useful when you want to temporarily change the shape of the array for use in a computation, without copying any data.

Likewise, assigning an array to a new variable just creates another reference to the source array. In the following example, despite assigning the reshaped arr1d array to a new variable named arr2d, changing values in arr2d also changes the corresponding values in arr1d:

```
In [117]: arr2d = arr1d.reshape(2, 2)
```

```
In [118]: arr2d
Out[118]:
array([[1, 2],
       [3, 4]])
```

```
In [119]: arr2d[0] = 42
```

```
In [120]: arr2d
Out[120]:
array([[42, 42],
       [3, 4]])
```

```
In [121]: arr1d
Out[121]: array([42, 42, 3, 4])
```

Obviously, this type of behavior can really trip you up. As mentioned earlier, if you want to create a distinct ndarray object from an existing array, use the copy() function.

To modify an array in place rather than just create a view, use the shape() function and pass it a shape tuple:

```
In [122]: arr1d.shape = (2, 2)

In [123]: arr1d
Out[123]:
array([[42, 42],
       [3, 4]])
```

Compare this code to In [114] - Out [116]. Here, the source array is permanently changed.

## Flattening an Array

There are times when you'll want to use 1D arrays as input to some process, even though your data is of a higher dimension. For example, standard plotting routines typically expect simple data structures, such as a list or single flat array. Likewise, image data is generally converted to 1D arrays before being fed to the input layer of a neural network.

Going from a higher dimension array to a 1D array is known as flattening. The ravel() function lets you do this while making a view of the array. Here's an example:

```
In [124]: arr2d = np.arange(8).reshape(2, 4)

In [125]: arr2d
Out[125]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [126]: arr1d = arr2d.ravel()

In [127]: arr1d
Out[127]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

To create a copy of the array when flattening, you can use the flatten() method of the ndarray object. Because this produces a copy rather than a view, it's a bit slower than ravel(). Here's the syntax:

```
In [128]: arr2d.flatten()
Out[128]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

You can also flatten the original array in place by using the shape() function and passing it the number of elements in the array:

```
In [129]: arr2d.shape = (8)

In [130]: arr2d
Out[130]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

Remember, you can get the size of an array by calling its size attribute using dot notation.

## Swapping an Array’s Columns and Rows

When analyzing data, it’s good to examine it in multiple ways. Figure 18-8 shows average temperature data by month for three Texas cities. How you present the data, either by month or by location, can be beneficial depending on the questions you’re trying to answer as well as how much space you have for printing the information in a report.

| | Wichita Falls | Amarillo | Austin |
|---|---|---|---|
| Jan | 42 | 37 | 51.1 |
| Feb | 45.9 | 40.3 | 55 |
| Mar | 54 | 47.8 | 61.7 |
| Apr | 62.6 | 56.3 | 69.3 |

| | Jan | Feb | Mar | Apr |
|---|---|---|---|---|
| Wichita Falls | 42 | 45.9 | 54 | 62.6 |
| Amarillo | 37 | 40.3 | 47.8 | 56.3 |
| Austin | 51.1 | 55 | 61.7 | 69.3 |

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

For higher-dimension arrays, you can pass transpose() a tuple of axis numbers in the order you desire. Let's transpose a 3D array so that the axes are reordered with the third axis first, the first axis second, and the second axis unchanged:

```
In [135]: arr3d = np.arange(12).reshape(2, 2, 3)
```

```
In [136]: arr3d
Out[136]:
array([[[ 0,  1,  2],
        [ 3,  4,  5]],

       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

```
In [137]: arr3d.transpose((2, 1, 0))
Out[137]:
array([[[ 0,  6],
        [ 3,  9]],

       [[ 1,  7],
        [ 4, 10]],

       [[ 2,  8],
        [ 5, 11]]])
```

Another method for swapping axes is swapaxes(). It takes a pair of axes and rearranges the array, returning a view of the array. Here's an example:

```
In [138]: arr3d
Out[138]:
array([[[ 0,  1,  2],
        [ 3,  4,  5]],

       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

```
In [139]: arr3d.swapaxes(0, 1)
Out[139]:
array([[[ 0,  2],
        [ 6,  8]],

       [[ 1,  3],
        [ 7,  9]],

       [[ 4,  5],
        [10, 11]]])
```

## Joining Arrays

NumPy provides several functions that let you merge, or stack, multiple existing arrays into a new array. Let's begin by making two 2D arrays, the first composed of zeros, and the second composed of ones:

```
In [140]: zeros = np.zeros((3, 3))
```

```
In [141]: ones = np.ones((3, 3))
```

Now let's vertically stack the two arrays using the vstack() function. This will add the second array to the first as new rows along axis 0:

```
In [142]: np.vstack((zeros, ones))
Out[142]:
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.],
       [1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

The hstack() function adds the second array as new columns on the first:

```
In [143]: np.hstack((zeros, ones))
Out[143]:
array([[0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.]])
```

The row_stack() and column_stack() functions stack 1D arrays to form new 2D arrays. For example:

```
In [144]: x = np.array([1, 2, 3])
In [145]: y = np.array([4, 5, 6])
In [146]: z = np.array([7, 8, 9])
In [147]: np.row_stack((x, y, z))
Out[147]:
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
```

```
In [148]: np.column_stack((x, y, z))
Out[148]:
array([[1, 4, 7],
       [2, 5, 8],
       [3, 6, 9]])
```

You also can accomplish column stacking along axis 2 using the depth stacking function dstack((x, y, z)). This function is like hstack(), except that it first converts 1D arrays to 2D column vectors.

## Splitting Arrays

NumPy also lets you divide, or split, arrays. As with joining, you can perform splitting both vertically and horizontally.
