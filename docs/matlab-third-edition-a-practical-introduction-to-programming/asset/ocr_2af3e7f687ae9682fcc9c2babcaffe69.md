23. Write a function myupp that will receive an integer argument n and will return an n x n upper triangular matrix of random integers.

24. When using Gauss elimination to solve a set of algebraic equations, the solution can be obtained through back substitution when the corresponding matrix is in its upper triangular form. Write a function istriu that receives a matrix variable and returns a logical 1 if the matrix is in upper triangular form or a logical 0 if not. This problem two ways: use loops and built-in functions.

25. We have seen that a square matrix is symmetric if aij = aji for all i, j. We say that a square matrix is skew symmetric if aij = -aji for all i, j. Note that this means that all of the values on the diagonal must be 0. Write a function that will receive a square matrix as an input argument, and will return logical 1 for true if the matrix is skew symmetric or logical 0 for false if not.

26. Analyzing electric circuits can be accomplished by solving sets of equations. For a particular circuit, the voltages V1, V2, and V3 are found through the system:
V1 = 5
-6V1 + 10V2 - 3V3 = 0
-V2 + 5V3 = 0
Put these equations in matrix form and solve in MATLAB.

27. Re-write the following system of equations in matrix form:
4x1 - x2 + 3x3 = 10
-2x1 + 3x2 + x3 - 5x4 = -3
x1 + x2 - x3 + 2x4 = 2
3x1 + 2x2 - 4x3 = 4
Set it up in MATLAB and use any method to solve.

28. For the following 2 x 2 system of equations:
-3x1 + x2 = -4
-6x1 + 2x2 = 4
rewrite the equations, in MATLAB, as equations of straight lines and plot them to find the intersection
solve for one of the unknowns and then substitute into the other equation to solve for the other unknown
find the determinant D
How many solutions are there? One? None? Infinite?

29. For the following 2 x 2 system of equations:
-3x1 + x2 = -2
-6x1 + 2x2 = 4
rewrite the equations as equations of straight lines and plot them to find the intersection