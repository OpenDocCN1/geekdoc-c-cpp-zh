+   b) 1, 2, 4, 8, 16, 32.
+   c) 10, 20, 30, 40.

# 6.14 (Floor and Ceil)

Write two methods myFloor and myCeil that take a positive double num variable in myFloor(double num) and int myCeil(double num). The myFloor method takes num and returns the largest integer number that is less than or equal to x. The myCeil function takes num and finds the smallest number that is greater than or equal to x. Do not use any Math class methods. Incorporate this method into an application that sends a double value to the functions and tests their ability to calculate the required output.

# 6.15 (Hypotenuse Calculations)

(Hypotenuse Calculations) Define a method hypotenuse that calculates the hypotenuse of a right triangle when the lengths of the other two sides are given. The method should take two arguments of type double and return the hypotenuse as a double. Incorporate this method into an application that reads values for side1 and side2 and performs the calculation with the hypoteneuse method. Use Math methods pow and sqrt to determine the length of the hypotenuse for each of the triangles in Fig. 6.14. [Note: Class Math also provides method hypot to perform this calculation.]

| Triangle | Side 1 | Side 2 |
|---|---|---|
| 1 | 3.0 | 4.0 |
| 2 | 5.0 | 12.0 |
| 3 | 8.0 | 15.0 |

Fig. 6.14 | Values for the sides of triangles in Exercise 6.15.

# 6.16 (Multiples)

(Multiples) Write a method isMultiple that determines, for a pair of integers, whether the second integer is a multiple of the first. The method should take two integer arguments and return true if the second is a multiple of the first and false otherwise. [Hint: Use the remainder operator.] Incorporate this method into an application that inputs a series of pairs of integers (one pair at a time) and determines whether the second value in each pair is a multiple of the first.

# 6.17 (Divisible by 5)

(Divisible by 5) Write method isDivisible that uses the remainder operator (%) to determine whether ten input integers are divisible by 5 or not. The method should take an integer argument and return true if the integer is divisible by 5 and false otherwise. Incorporate this method into an application that inputs a sequence of integers (one at a time) and determines the result.

# 6.18 (Displaying a Square of Asterisks)

(Displaying a Square of Asterisks) Write a method squareOfAsterisks that displays a solid square (the same number of rows and columns) of asterisks whose side is specified in integer parameter side. For example, if side is 4, the method should display

```
****
****
****
****
```

Incorporate this method into an application that reads an integer value for side from the user and outputs the asterisks with the squareOfAsterisks method.

# 6.19 (Displaying a Square of Any Character)

(Displaying a Square of Any Character) Modify the method created in Exercise 6.18 to receive a second parameter of type char called fill1Character. Form the square using the char provided as an argument. Thus, if side is 5 and fill1Character is #, the method should display