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

# Joining Arrays

NumPy provides several functions that let you merge, or stack, multiple existing arrays into a new array. Let's begin by making two 2D arrays, the first composed of zeros, and the second composed of ones:

```
In [140]: zeros = np.zeros((3, 3))
```

```
In [141]: ones = np.ones((3, 3))
```