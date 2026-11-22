| Function | Description |
| :--- | :--- |
| square | Compute the square of each element |
| modf | Return the fractional and integral parts of array as a new array |
| isnan | Return Boolean array indicating NaN (Not a Number) values |
| degrees | Convert elements representing radians to degrees |
| radians | Convert elements representing degrees to radians |
| cos, sin, tan | Compute cosine, sine, or tangent for each element |
| cosh, sinh, tanh | Compute hyperbolic cosine, sine, or tangent for each element |
| arccos, arcsin, arctan | Compute inverse trigonometric functions per element |
| arccosh, arcsinh, arctanh | Compute inverse hyperbolic trigonometric functions per element |
| sort | arr.sort() sorts in-place; np.sort() returns a sorted copy |

Universal functions that accept two arrays as input and return a single array are called *binary ufuncs*. The following binary functions find the maximum and minimum values in two arrays and return them in new arrays:

```
In [185]: a = np.array([1, 2, 500])
In [186]: b = np.array([0, 2, -1])
In [187]: np.maximum(a, b)
Out[187]: array([ 1, 2, 500])
In [188]: np.minimum(a, b)
Out[188]: array([ 0, 2, -1])
```

Some other binary functions are listed in Table 18-5.

| Function | Description |
| :--- | :--- |
| add | Add arrays element by element |
| subtract | Subtract second argument array from first argument array by element |
| multiply | Multiply arrays element by element |
| divide | Divide arrays element by element |
| floor_divide | Divide arrays and truncate the remainder |
| power | Raise elements in first array to powers in second array |
| maximum, fmax | Return the maximum value by element, ignoring NaN values for fmax |
| minimum, fmin | Return the minimum value by element, ignoring NaN values for fmax |