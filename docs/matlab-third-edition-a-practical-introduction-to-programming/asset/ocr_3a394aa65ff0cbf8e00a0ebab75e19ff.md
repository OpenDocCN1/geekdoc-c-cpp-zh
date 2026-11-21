+   - solve for one of the unknowns and then substitute into the other equation to solve for the other unknown
+   - find the determinant D
+   - How many solutions are there? One? None? Infinite?

30. For a 2 x 2 system of equations, Cramer's rule states that the unknowns x are fractions of determinants. The numerator is found by replacing the column of coefficients of the unknown b by constants b. So:

$$x_1 = \frac{\begin{vmatrix} b_1 & a_{12} \\ b_2 & a_{22} \end{vmatrix}}{D} \text{ and } x_2 = \frac{\begin{vmatrix} a_{11} & b_1 \\ a_{21} & b_2 \end{vmatrix}}{D}$$

Use Cramer's rule to solve the following 2 x 2 system of equations:

+   - -3x_1 + 2x_2 = -1
+   - 4x_1 - 2x_2 = -2

31. Write a function to implement Cramer's rule (see previous exercise).

32. Write a function to return the inverse of a 2 x 2 matrix.

33. Given the following 2 x 2 system of equations:

+   - 3x_1 + x_2 = 2
+   - 2x_1 - 4

Use all methods presented in the text to solve it and to visualize the solution. Do all of the math by hand and then also use MATLAB.

34. For the following set of equations:

+   - 2x_1 + 2x_2 + x_3 = 2
+   - x_2 + 2x_3 = 1
+   - x_1 + x_2 + 3x_3 = 3

+   - put this in the augmented matrix [A|b]
+   - solve using Gauss
+   - solve using Gauss-Jordan
+   - create the matrix A and vector b in MATLAB; find the inverse and determinant of A. Solve for x.

35. Given the following system of equations

+   - x_1 - 2x_3 + x_3 = 2
+   - 2x_1 - 5x_2 + 3x_3 = 6
+   - x_1 + 2x_2 + 2x_3 = 4
+   - 2x_1 + 3x_3 = 6

write this in matrix form and use either Gauss or Gauss-Jordan to solve it. Check your answer using MATLAB.

36. Write a function myrefinv that will receive a square matrix A as an argument, and will return the inverse of A. The function cannot use the built-in inv function; instead, it must augment the matrix with I and use ref to reduce it to the form [I A^-1]. Here are examples of calling it: