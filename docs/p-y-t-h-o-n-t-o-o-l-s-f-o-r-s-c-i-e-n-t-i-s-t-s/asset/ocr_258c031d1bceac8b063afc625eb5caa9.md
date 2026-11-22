```
In [48]: arrid.size
Out[48]: 4
```

To get the array's dtype, enter:

```
In [49]: arrid.dtype
Out[49]: dtype('int32')
```

Note that, even if you have a 64-bit machine, the default dtype for numbers may be 32-bit, such as int32 or float32. To ensure that you're using 64-bit numbers, you can specify the dtype when creating the array, as follows (for int64):

```
In [50]: test = np.array([5, 4, 9], dtype='int64')
```

```
In [51]: test.dtype
Out[51]: dtype('int64')
```

To get the array's strides, access the strides attribute with dot notation:

```
In [52]: arrid.strides
Out[52]: (4,)
```

When using strings in arrays, the dtype needs to include the length of the longest string. NumPy can generally figure this out on its own, as follows:

```
In [53]: arrid_str = np.array(['wheat', 'soybeans', 'corn'])
```

```
In [54]: arrid_str.dtype
Out[54]: dtype('<U8')
```

Note how the unicode (0) dtype includes the number 8, which is the length of soybeans, the longest string item.

To see the data type and number of bits each item occupies, call the name attribute on dtype, as follows:

```
In [55]: arrid_str.dtype.name
Out[55]: 'str256'
```

In this case, each item in the array is a string occupying 256 bits (8 characters x 32 bits). This is different from the itemsize attribute, which just displays the size of an individual character in bytes:

```
In [56]: arrid_str.itemsize
Out[56]: 32
```