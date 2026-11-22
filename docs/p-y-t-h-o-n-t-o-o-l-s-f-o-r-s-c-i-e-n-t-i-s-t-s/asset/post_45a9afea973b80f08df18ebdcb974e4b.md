
algorithms and performs high-level mathematical calculations in a highly efficient manner. NumPy also makes it easier to work with large, uniform datasets with millions of samples.

You can't understand NumPy if you don't understand arrays, so in this chapter, we'll focus on these features first and then look at some of the library's basic functionality. For further study, visit the official site (https://numpy.org/), which contains both “quickstart” and more detailed tutorials and guides.

## Introducing the Array

In computer science, an array is a data structure that contains a group of elements (values or variables) of the same size and data type (referred to as dtypes in NumPy). An array can be indexed by a tuple of nonnegative integers, by Booleans, by another array, or by integers.

Here's an example of a two-dimensional array of integers, comprising a grid of two rows and three columns. Because arrays use square brackets, they look a lot like Python lists:

```
array([[0, 1, 2],
       [3, 4, 5]])
```

To select an element from this array, you can use standard indexing and slicing techniques. For example, to select the element 2, you would index first the row and then the column, using [0][2] (remember: Python starts counting at 0, not 1).

There are several reasons why you might want to work with arrays. Accessing individual elements by index is extremely efficient, making run-times constant regardless of the array size. In fact, arrays let you perform complex computations on entire blocks of data without the need to loop through and access each element one at a time. As a result, NumPy-based algorithms run orders of magnitude faster than those in native Python.

In addition to being faster, arrays store data in contiguous memory blocks, resulting in a significantly smaller memory footprint than built-in Python sequences, like lists. A list, for example, is basically an array of pointers to (potentially) heterogeneous Python objects stored in non-contiguous blocks, making it much less compact than a NumPy array. Consequently, arrays are often the preferred data structure for storing data reliably and efficiently. The popular OpenCV computer vision library, for example, manipulates and stores digital images as NumPy arrays.

## Describing Arrays Using Dimension and Shape

Understanding arrays requires knowledge of their layout. The number of dimensions in an array is the number of indexes needed to select an element from the array. You can think of a dimension as an array’s axis.

The number of dimensions in an array, also called its rank, can be used to describe the array. Figure 18-1 is a graphical example of one-, two-, and three-dimensional arrays.

![](img/3b0a354c7b79ca72ad906e36596b24ff_526_0.png)

The shape of an array is a tuple of integers representing the size of the array along each dimension, starting with the first dimension (axis 0). Example shape tuples are shown below each array in Figure 18-1. The number of integers in these tuples equals the array’s rank.

A one-dimensional array, also referred to as a vector, has a single axis. This is the simplest form of array and is the NumPy equivalent to Python’s 1st data type. Here’s an example of how the 1D array in Figure 18-1 looks in Python:

```
array([5, 4, 9])
```

Arrays with more than one dimension are basically arrays within arrays. An array with both rows and columns is called a 2D array. The 2D array in Figure 18-1 has a shape tuple of (2, 3) because the length of its first axis (0) is 2 and the length of its second axis (1) is 3.

A 2D array is used to represent a matrix. You might remember from math class that these are rectangular grids of elements such as numbers or algebraic expressions, arranged in rows and columns and enclosed by square brackets. Matrices store data in an elegant and compact manner, and despite containing many elements, each matrix is treated as one unit.

Here’s an example of the 2D array in Figure 18-1 rendered in Python:

```
array([[4.1, 2.0, 6.7],
       [0.3, 9.4, 2.2]])
```

An array with three or more dimensions is called a tensor. As mentioned earlier, arrays can have any number of dimensions. Here’s an example of the 3D array in Figure 18-1:

```
array([[[0., 1., 1.],
        [0., 1., 1.],
        [1., 1., 0., 1.]],
       [[0., 0., 0., 0.],
        [0., 0., 0., 0.],
        [1., 1., 0., 1.]]])
```

Tensors can be difficult to visualize in a two-dimensional display, but Python tries to help you out. Note how a blank line separates the two stacked matrices that comprise the 3D grid. You can also determine the rank of an array by counting the number of square brackets at the start of the output. Three square brackets in a row means that you're dealing with a 3D array.

## Creating Arrays

NumPy handles arrays through its ndarray class, also known by the alias array. The ndarray name is short for N-dimensional, as this class can handle any number of dimensions. NumPy ndarrays have a fixed size at creation and can't grow like a Python list or tuple. Changing the size of an ndarray creates a new array and deletes the original.

NOTE You should know numpy.array is not the same as array.array, found in the Python Standard Library. The latter is only a one-dimensional array and has limited functionality compared to NumPy arrays.

NumPy comes with several built-in functions for creating ndarrays. These let you create arrays outright or convert existing sequence data types, like tuples and lists, to arrays. Table 18-1 lists some of the more common creation functions. We'll look at some of these in more detail in the sections that follow. You can find a complete listing of creation functions at https://numpy.org/doc/stable/reference/routines.array-creation.html.

| Function | Description |
|---|---|
| array | Convert (copy) input sequence to an ndarray by inferring or specifying a dtype |
| asarray | Like array but with fewer options and does not create a copy by default |
| arange | Like built-in range() function but returns an ndarray instead of a list |
| linspace | Return evenly spaced numbers over a specified interval |
| ones | Produce an ndarray of all 1s with a given shape and dtype |
| ones_like | Produce a ones ndarray of the same shape and dtype as an input array |
| zeros | Produce an ndarray of all 0s with a given shape and dtype |
| zeros_like | Produce a zeros ndarray of the same shape and dtype as an input array |
| empty | Allocate new memory for a new unpopulated ndarray of a given shape |
| empty_like | Allocate new memory for a new unpopulated ndarray based on an input array |
| full | Produce an ndarray of a given shape and dtype with all values set to a fill value |
| full_like | Take an input array and produce a filled array of the same shape and dtype |
| eye | Return a square 2D array with ones on the diagonal and zeros elsewhere |
| identity | Like eye but without the option to specify the index of the diagonal |

Because arrays must contain data of the same type, the array needs to know the dtype that's being passed to it. You'll have the choice of letting the functions infer the most suitable dtype (although you'll want to check the result) or providing the dtype explicitly as an additional argument.

Some commonly used dtypes are listed in Table 18-2. The Code column lists the shorthand arguments you can pass to the functions in single quotes, such as `dtype='int8'`. For a full list of supported data types, visit https://numpy.org/doc/stable/user/basics.types.html.

## Table 18-2: Common NumPy Data Types

| Type | Code | Description |
|---|---|---|
| bool | ? | Boolean type (True and False). |
| object | O | Any Python object type. |
| string_ | S | Fixed-length ASCII string type with 1 byte per character. The n parameter represents the length of the longest string such as 'S15'. |
| unicode_ | U | Fixed-length Unicode type with number of bytes platform specific. The n parameter represents the longest length, such as 'U15'. |
| int8, uint8 | i1, u1 | Signed and unsigned 8-bit (1 byte) integer types. |
| int16, uint16 | i2, u2 | Signed and unsigned 16-bit integer types. |
| int32, uint32 | i4, u4 | Signed and unsigned 32-bit integer types. |
| int64, uint64 | i8, u8 | Signed and unsigned 64-bit integer types. |
| float32 | f4 or f | Single-precision floating-point type. |
| float64 | f8 or d | Double-precision floating-point type compatible with Python float. |
| float128 | f16 or g | Extended-precision floating-point type. |
| complex64 | c8 | Complex number represented by two 32-bit floats. |
| complex128 | c16 | Complex number represented by two 64-bit floats. |
| complex256 | c32 | Complex number represented by two 128-bit floats. |

For string and Unicode dtypes, the length of the longest string or Unicode object must be included in the dtype argument. For example, if the longest string in a dataset has 12 characters, the assigned dtype should be 'S12'. This is necessary because all the ndarray elements should be of the same size. There's no way to create variable-length strings, so you must ensure that enough memory is allocated to hold every possible string in the dataset. When using `existing_input`, such as when converting a list of strings to an array, NumPy can make this calculation for you.

Because the amount of memory used by the dtypes is automatically assigned (or can be input), NumPy knows how much memory to allocate when creating ndarrays. The choices in Table 18-2 give you plenty of control over how data is stored in memory, but don't let that intimidate you. Most of the time, all you'll need to know is the basic type of data you're using, such as a float or integer.
