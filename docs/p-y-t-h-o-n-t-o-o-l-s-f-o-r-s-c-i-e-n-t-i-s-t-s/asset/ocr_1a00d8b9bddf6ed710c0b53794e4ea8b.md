Specifying axis 0 tells the function to compute the down the rows. In the following example, this yields a 1D array of five elements, equal to the number of columns:

```
In [194]: arr.sum(axis=0)
Out[194]: array([172, 170, 102, 94, 143])
```

These functions can also be called without the axis keyword:

```
In [195]: arr.mean(1)
Out[195]: array([ 39.2 , 36.2 , 60.8 ])
```

Table 18-6 lists some useful statistical methods for arrays. You can use the whole array or specify an axis.

| Function | Description |
|---|---|
| argmin | Index of the element with the minimum value |
| argmax | Index of the element with the maximum value |
| count_nonzero | Counts the number of non-zero values in an array |
| cumprod | Cumulative product of elements starting with index 1 |
| cumsum | Cumulative sum of elements starting with index 0 |
| mean | Arithmetic mean of elements |
| min | Minimum value of elements |
| max | Maximum value of elements |
| std | Standard deviation of elements |
| sum | Sum of the elements |
| var | Variance of the elements |

Note that NumPy also comes with the apply_along_axis() aggregate function that lets you supply the statistical function, axis, and array as arguments.

Here's an example using the previous array:

```
In [196]: np.apply_along_axis(np.mean, axis=1, arr=arr)
Out[196]: array([ 37.4 , 31. , 74.4])
```

You can also define your own functions and pass them to apply_along axis():

```
In [197]: def cube(x):
    ...
    return x ** 3
```

```
In ...: np.apply_along_axis(cube, axis=1, arr=arr)
Out[168]:
array([(164125, 456533, 0, 1000, 13824,
   [ 4096, 59319, 830584, 1331, 9261,
   [357911, 157464, 512, 389017, 941192]), dtype=int32)
```