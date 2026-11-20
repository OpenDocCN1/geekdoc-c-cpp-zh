where, S = ( a + b + c ) / 2. Write a function to calculate the area of the triangle.

(c) Write a function to compute the distance between two points and use it to develop another function that will compute the area of the triangle whose vertices are A(x1, y1), B(x2, y2), and C(x3, y3). Use these functions to develop a function which returns a value 1 if the point (x, y) lines inside the triangle ABC, otherwise returns a value 0.

(d) Write a function to compute the greatest common divisor given by Euclid's algorithm, exemplified for J = 1980, K = 1617 as follows:

+   1980 / 1617 = 1       1980 - 1 * 1617 = 363
+   1617 / 363 = 4        1617 - 4 * 363 = 165
+   363 / 165 = 2         363 - 2 * 165 = 33
+   5 / 33 = 5            165 - 5 * 33 = 0

Thus, the greatest common divisor is 33.

![](bbox=[0.13, 0.46, 0.37, 0.49])

+   3 ways to call a function :

+   1) Call by value - when values are passed to the called function

+   2) Call by reference - when addresses are passed to the called function

+   3) Mixed call - when values and addresses are passed to the called function

+   Pointers are variables which hold addresses of other variables

+   Address, Reference, Memory Location, Cell number are same

+   & - Address of operator, * - Value at address or Indirection operator

+   &, * - Pointer operators

+   & can be used only with a variable

+   * can be used with variable, constant or expression

+   variable is same as *&variable