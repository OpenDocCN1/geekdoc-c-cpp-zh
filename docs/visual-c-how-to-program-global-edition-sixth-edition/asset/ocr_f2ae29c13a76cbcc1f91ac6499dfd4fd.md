# 6.16 (Displaying a Bar Chart)

One interesting application of computers is to display graphs and bar charts. Write an app that reads three numbers between 1 and 30. For each number that’s read, your app should display the same number of adjacent asterisks. For example, if your app reads the number 7, it should display *******

# 6.17 (Calculating Sales)

A website sells three products whose retail prices are as follows: product 1, $2.98; product 2, $4.50; and product 3, $9.98. Write an app that reads a series of pairs of numbers as follows:

+   a) product number
+   b) quantity sold

Your app should use a switch statement to determine the retail price for each product. It should calculate and display the total retail value of all products sold. Use a sentinel-controlled loop to determine when the app should stop looping and display the final results.

# 6.18 (Modified Compound-Interest Program)

In the future, you may work with other programming languages that do not have a type like decimal which supports precise monetary calculations. In those languages, you should perform such calculations using integers. Modify the app in Fig. 6.6 to use only integers to calculate the compound interest. Treat all monetary amounts as integral numbers of pennies. Then break the result into its dollars and cents portions by using the division and remainder operations, respectively. Insert a period between the dollars and cents portions when you display the results.

Assume that i = 1, j = 2, k = 3 and m = 2. What does each of the following statements display?

+   a) Console.WriteLine( i == 1 );
+   b) Console.WriteLine( j == 3 );
+   c) Console.WriteLine( ( i == 1 ) && ( j < 4 ) );
+   d) Console.WriteLine( ( m != 99 ) && ( k < m ) );
+   e) Console.WriteLine( ( j >= i ) || ( k == m ) );
+   f) Console.WriteLine( ( k + m < j ) | ( 3 - j > k ) );
+   g) Console.WriteLine( ! ( k > m ) );

# 6.20 (Calculating the Value of log x)

Calculate the value of log x ( 0 < x <= 2 ) from the infinite series

log x = (x - 1) - 1/2 (x - 1)^2 + 1/3 (x - 1)^3 - ...

The user can enter the number of terms to calculate. The app should calculate and display the value of log x up to the number of terms entered by the user.

# 6.21 (Pythagorean Triples)

A right triangle can have sides whose lengths are all integers. The set of three integer values for the side lengths of a right triangle is called a Pythagorean triple (http://en.wikipedia.org/wiki/Pythagorean_triple). The side lengths must satisfy the relationship that the sum of the squares of two of the sides is equal to the square of the hypotenuse. Write an app to find all Pythagorean triples for side1, side2 and the hypotenuse, all no larger than 500. Use a triple-nested loop that tries all possibilities. This method is an example of “brute force” computing. You’ll learn in more advanced computer science courses that there are many interesting problems for which there’s no known algorithmic approach other than using sheer brute force.

# 6.22 (Modified Triangle Program)

Modify Exercise 6.15 to combine your code from the four separate triangles of asterisks such that all four patterns display side by side. Make clever use of nested for loops.