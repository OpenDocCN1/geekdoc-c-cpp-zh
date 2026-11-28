```
V =
[ 1  1  4.2  3.7
  1  2  3.2  3.7
  1  3  9.2  4.2
  2  1  1.7  1.0
  2  2  1.9  5.0
  3  1  9.5  1.3
  ... ]
```

But you will probably find it more convenient (and we recommend) if you create at least two matrices, one containing the subject identifier and the other containing the X variables (and omit the within-subject "time" identifier altogether):

```
V1 = [ 1
       1
       1
       2
       2
       3
       ... ]

V2 = [ 4.2  3.7
       3.2  3.7
       9.2  4.2
       1.7  1.0
       1.9  5.0
       9.5  1.3
       ... ]
```

In the above, matrix V1 contains the subject identifier, and matrix V2 contains the data for all the X, matrices in

```
\sum_{i=1}^{K} f(X_i)
```

If your calculation is

```
\sum_{i=1}^{K} f(X_i, Y_i, \dots)
```

create additional V matrices, V3 corresponding to Yi, and so on.

To create these matrices, use [M-5] st_view()

```
st_view(V1, ., "idvar")
st_view(V2, ., ("x1", "x2"), "tobs")
```

although you could use [M-5] st_data() if you preferred. Using st_view() will save memory. You can also construct V1, V2, ... however you wish, they are just matrices. Be sure that the matrices align, for example: that row 4 of one matrix corresponds to row 4 of another. We did that above by assuming a time variable had been included (or constructed) in the dataset.

# Use of panelsetup()

panelsetup(Vi, idcol, ...) sets up panel processing, returning a K x 2 matrix that contains a row for each panel. The row records the first and last observation numbers (row numbers in V) that correspond to the panel.