the file and also the curve (from week 1 through the snow-gone week). The snow-gone week number will also be printed in the title. The x-axis should range from 0 to the snow-gone week number, and the y-axis from 0 to the maximum snow accumulation.

+   15. Store the following complex numbers in variables and print them in the form a + bi.
+   
+   \(\frac{3-2i}{\sqrt{3}}\)

+   16. Create the following complex variables:
+   c1 = 2 - 4i;
+   c2 = 5 + 3i;
+   
+   Perform the following operations on them:
+   * add them
+   * multiply them
+   * get the complex conjugate and magnitude of each
+   * put them in polar form.

+   17. Represent the expression \(x^3 - 2z^2 + 3 - 5i\) as a row vector of coefficients and store this in a variable `compoly`. Use the `roots` function to solve \(z^2 x^2 + 3 - 5i = 0\). Also, find the value of `compoly` when \(z = 2\) using `polyval`.

+   18. Determine how to use the `polar` function to plot the magnitude and angle of a complex number in polar form.

+   19. The real parts and imaginary parts of complex numbers are stored in separate variables, for example:
+   
+   ```
+   >> rp = [1.1 3 6];
+   >> ip = [2 0.3 4.9];
+   ```
+   
+   Determine how to use the `complex` function to combine these separate parts into complex numbers, for example:
+   
+   `1.1000 + 2.0000i 3.0000 + 0.3000i 6.0000 + 4.9000i`

+   20. Given the following matrices:
+   
+   \( A = \begin{bmatrix} 3 & 2 & 1 \\ 0 & 5 & 2 \\ 1 & 0 & 3 \end{bmatrix} \quad B = \begin{bmatrix} 2 \\ 1 \\ 3 \end{bmatrix} \quad I = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \)
+   
+   Perform the following MATLAB operations, if they can be done. If not, explain why.
+   
+   `I + A`
+   `A .* I`
+   `trace(A)`

+   21. Write a function `issquare` that will receive an array argument, and return **logical 1** for `true` if it is a square matrix, or **logical 0** for `false` if it is not.

+   22. What is the value of the trace of an \(n \times n\) identity matrix?