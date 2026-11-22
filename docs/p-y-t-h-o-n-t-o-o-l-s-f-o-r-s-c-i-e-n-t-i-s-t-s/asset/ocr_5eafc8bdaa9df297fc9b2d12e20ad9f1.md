within that 3D array. The next two numbers are treated as the shape tuple for these 2D arrays, representing its rows and columns, respectively. Here’s an example:

```
In [94]: arr3d = np.arange(24).reshape(2, 3, 4)

In [94]: arr3d
Out[94]:
array([[[ 0, 1, 2, 3],
        [ 4, 5, 6, 7],
        [ 8, 9, 10, 11]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])

```

When you look at the output, you should see two separate 2D arrays of shape (3, 4) stacked one atop the other. These are demarcated by a space in the output as well as by a new set of square brackets around the second 2D array.

Because the array contains two matrices, the 3D component to the shape tuple is 2. This number comes first, so you can think of the shape tuple as recording the number of plans, rows, and columns.

To see how this works, let’s use indexes to retrieve the value 20 in the array. We can use the array’s shape tuple (plans, rows, columns) to guide us:

```
In [95]: arr3d[1, 2, 0]
Out[95]: 20

```

First, we had to choose the second 2D array, which has an index of 1 because Python starts counting at 0. Next, we selected the third row using 2. Finally, we selected the first column using 0. The key is to work your way through the shape tuple in order. The dimension of the array will let you know how many indexes you’ll need (three for a 3D array, four for a 4D array, and so on).

Slicing also follows the order of the shape tuple. For example, to get a view of the arr3d array’s lower 2D array, you would enter 1 for the plan and then use the colon shorthand notation to select all of its rows and columns:

```
In [96]: arr3d[1, :, :]
Out[96]:
array([[12, 13, 14, 15],
       [16, 17, 18, 19],
       [20, 21, 22, 23]])

```

For reference, Figure 18-5 shows some example slices through a 3D array, along with the resulting shapes.