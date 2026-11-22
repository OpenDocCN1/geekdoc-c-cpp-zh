You'll need to be careful when changing the data type, however, as the result may no longer be a linear space due to rounding.

As with arange(), you can reshape the array on the fly. Here, we produce a 2D array with the same linspace() arguments:

```
In [38]: np.linspace(0, 20, 6).reshape(2, 3)
Out[38]:
array([[ 0., 4., 8.],
       [12., 16., 20.]])
```

It's possible to create sequences with uneven spacing. The np.logspace() function, for example, creates a logarithmic space with numbers evenly spaced on a log scale.

The linspace() function lets you control the number of elements in an array, something that can be challenging to do when using arange(). Arrays of evenly spaced numbers are useful when working with mathematical functions of continuous variables. Likewise, linear spaces come in handy when you need to evenly sample an object, such as a waveform. To see some useful examples of linspace() in action, visit https://realpython.com/np-linspace-numpy/.

Along these lines, the meshgrid() function creates a rectangular grid out of two given 1D arrays. The resulting indexing matrix holds in each cell the x and y coordinates for each point in the 2D space. Whereas meshgrid() is useful when plotting and interpolating 2D arrays, the mgrid() function calls meshgrid() to produce a dense “meshgrid” with multiple dimensions.

# Creating Prefilled Arrays

For convenience, NumPy lets you create ndarrays using prefilled ones, zeros, random values, or values of your own choosing. You can even create an empty array with no predefined values. These arrays are commonly used when you need a structure for holding computation results, for training machine learning applications, for creating image masks, for performing linear algebra, and so on.

To create a zero-filled array, simply pass the zero() function a shape tuple, as follows:

```
In [39]: np.zeros((3, 3))
Out[39]:
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.]])
```

To create an array filled with ones, repeat the process with the ones() function:

```
In [40]: np.ones((3, 3))
Out[40]:
```