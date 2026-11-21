+   2. The hyperbolic sine for an argument x is defined as:
+   hyperbolicsine(x) = (e^x - e^-x) / 2
+   Write an anonymous function to implement this. Compare yours with the built-in function sinh.

+   3. Create a set of anonymous functions to do length conversions and store them in a file named lenconv.mat. Call each a descriptive name, such as cmtoinch to convert from centimeters to inches.

+   4. In the Face Centered Cubic crystal structure of some metals, the cube edge length L is related to the atomic radius R by the equation L = 2R√2. Write an anonymous function that will calculate L given R.

+   5. Write an anonymous function to convert from fluid ounces to milliliters. The conversion is one fluid ounce is equivalent to 29.57 milliliters.

+   6. Write an anonymous function to implement the following quadratic: 3x^2 - 2x + 5. Then, use fplot to plot the function in the range from –6 to 6.

+   7. Write a function that will receive data in the form of x and y vectors, and a handle to a plot function and will produce the plot. For example, a call to the function would look like wsfn(x, y, @har).

+   8. Write a function plot2fnhand that will receive two function handles as input arguments, and will display in two Figure Windows plots of these functions, with the function names in the titles. The function will create an x vector that ranges from 1 to n (where n is a random integer in the inclusive range from 4 to 10). For example, if the function is called as follows:
+   >> plot2fnhand(@sqrt, @exp)
+   and the random integer is 5, the first Figure Window would display the sqrt function for x = 1:5 and the second Figure Window would display exp(x) for x = 1:5.

+   9. Use feval as an alternative way to accomplish the following function calls:
+   abs(-4)
+   size(zeros(4))
+   Use feval twice for this one!

+   10. There is a built-in function function called cellfun that evaluates a function for every element of a cell array. Create a cell array, then call the cellfun function, passing the handle of the length function and the cell array to determine the length of every element in the cell array.

+   11. Assume that the vector of structures 'Parts' has been created and initialized as follows:

| partNo | Parts | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 1 | 123 | 2.05 | 2.1 | 2.07 | 2.11 |
| 2 | 456 | 3.5 | 3.6 | 3.45 | 3.8 |