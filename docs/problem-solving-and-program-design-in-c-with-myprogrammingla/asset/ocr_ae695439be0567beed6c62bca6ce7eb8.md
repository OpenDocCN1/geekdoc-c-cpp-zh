Represent the (x, y) coordinates of the connected points as two arrays of at most 20 type double values. For one of your tests, use the following data set, which defines a polygon whose area is 25.5 square units.

| x | y |
|---|---|
| 4 | 0 |
| 4 | 7.5 |
| 7 | 7.5 |
| 7 | 3 |
| 9 | 0 |
| 7 | 0 |
| 4 | 0 |

Implement the following functions:

**get_corners**—Takes as parameters an input file, arrays x and y, and the arrays’ maximum size. Fills the arrays with data from the file (ignoring any data that would overflow the arrays) and returns as the function value the number of (x, y) coordinates stored in the arrays.

**output_corners**—Takes as parameters an output file and two type double arrays of the same size and their actual size, and outputs to the file contents of the two arrays in two columns.

**polygon_area**—Takes as parameters two arrays representing the (x, y) coordinates of the corners of a closed polygon and their actual size and returns as the function value the area of the closed polygon.

![](bbox=[0.18, 0.63, 0.25, 0.67])

+   3. A point mass consists of a 3-D location and an associated mass, such as
+   Location: (6, 0, -2)  Mass: 3g

In a system of point masses, let p1, p2,..,pn be the n 3-D points and m1, m2,..,mn be their associated masses. If m is the sum of the masses, the center of gravity C is calculated as

C = 1/m(m1p1 + m2p2 + · · · + mnpn)

Write a program that repeatedly inputs point-mass system data sets from an input file until an input operation fails. For each data set, display the location matrix, the mass vector, n, and the center of gravity.

Each data set includes a location matrix (a matrix in which each row is a point), a one-dimensional array of masses, and the number of point masses, n.