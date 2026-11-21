Do the following on paper:

+   - Write the equations in matrix form Ax = h
+   - Solve by finding the inverse A^-1 and then x = A^-1 b

Now, get into MATLAB and check your answers.

# 12.2.2 Gauss and Gauss-Jordan elimination

For 2 x 2 systems of equations, there are solution methods that are well-defined and simple. However, for larger systems of equations, finding solutions is frequently not as straightforward.

Two related methods of solving systems of linear equations will be described here: Gauss elimination and Gauss-Jordan elimination. They are both based on the observation that systems of equations are equivalent if they have the same solution set. Also, performing simple operations on the rows of a matrix, called elementary row operations (EROs), result in equivalent systems. These fall into three categories:

+   1. Scaling: This changes a row by multiplying it by a nonzero scalar r1 -> ri.
+   2. Interchange rows: For example, interchanging rows r1 and ri is written as r1 <-> ri
+   3. Replacement: Replace a row by adding to it (or subtracting from it) a multiple of another row. For a given row ri, this is written as ri + -srj -> ri

Note that when replacing row ri, nothing is multiplied by it. Instead, row ri is multiplied by a scalar s (which could be a fraction) and that is added to or subtracted from ri. For example, for the matrix

![](bbox=[0.5, 0.645, 0.65, 0.7])

an example of interchanging rows would be r1 <-> r3, which would yield:

![](bbox=[0.45, 0.735, 0.75, 0.79])

Now, starting with this matrix, an example of scaling would be 2r2 -> r2, which means all elements in row 2 are multiplied by 2. This yields:

![](bbox=[0.45, 0.85, 0.75, 0.91])