Here's an example using the vsplit() function. First, let's create an array:

```
```
In [149]: source = np.arange(24).reshape((4, 6))

In [150]: source
Out[150]:
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```
```

To split the source array in half vertically (axis=0), pass the vsplit() function the array and 2 as arguments:

```
```
In [151]: split1, split2 = np.vsplit(source, 2)

In [152]: split1
Out[152]:
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11]])

In [153]: split2
Out[153]:
array([[12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```
```

To split the source array in half horizontally (axis=1), pass hsplit() the array and 2 as arguments:

```
```
In [154]: split1, split2 = np.hsplit(source, 2)

In [155]: split1
Out[155]:
array([[ 0,  1,  2],
       [ 6,  7,  8],
       [12, 13, 14],
       [18, 19, 20]])

In [156]: split2
Out[156]:
array([[ 3,  4,  5],
       [ 9, 10, 11],
       [15, 16, 17],
       [21, 22, 23]])
```
```

In the previous examples, the array split must result in an equal division. With the split() function, you can split an array into multiple arrays along an axis. You pass the function the original array and the indexes for the