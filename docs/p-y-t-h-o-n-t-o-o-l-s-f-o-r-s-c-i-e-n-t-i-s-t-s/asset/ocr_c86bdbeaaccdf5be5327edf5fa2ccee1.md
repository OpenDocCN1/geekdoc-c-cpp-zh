# # Boolean Indexing

In addition to using numerical indexing and slicing, you can select elements in arrays using conditions and Boolean operators. This lets you extract elements without any prior knowledge of where they are in the array. For example, you might have hundreds of monitor wells around a landfill, and you want to find all the wells that detect the pollutant toluene above a certain threshold value. With Boolean indexing, not only can you identify these wells, but you can also create a new array based on the output.

To illustrate, the following condition searches an array for any elements that are integers greater than or equal to four:

```
```python
In [102]: arrid = np.array([1, 2, 3, 4, 5])
```
```

```
```python
In [103]: print(arrid > 4)
Out[103]: [False False False False True]
```
```

As you can see, Python will return an array of Boolean values containing True values where the condition is satisfied. Note that this syntax works for ndarrays of any dimension.

NumPy can also use the Booleans behind the scenes, allowing you to slice a NumPy array based on a conditional:

```
```python
In [104]: a_slice = arrid[arrid > 4]
```
```

```
```python
In [105]: a_slice
Out[105]: array([4, 5])
```
```

Comparing two arrays also produces a Boolean array. In this example we flag as True all the values in arr_2 that are greater than those in arr_1:

```
```python
In [106]: arr_1 = np.random.randint(3, 4)
```
```

```
```python
In [107]: arr_2 = np.random.randint(3, 4)
```
```

```
```python
In [108]: arr_2 > arr_1
Out[108]:
array([[ True, True, False, True],
       [True, False, True, False],
       [False, True, True, True]])
```
```

A common use of Boolean indexing is to partition a grayscale image into a foreground and background segments, a process called _thresholding_. This produces a binary image based on a cutoff value. Here’s an example in which we create a 2D image array and then threshold on values above 4:

```
```python
In [109]: img = np.array([
       [2, 13, 14, 4, 16, 1, 11, 10, 9],
       [11, 14, 12, 3, 15, 1, 10, 12, 11],
       [10, 12, 12, 1, 14, 3, 10, 12, 12],
```
```