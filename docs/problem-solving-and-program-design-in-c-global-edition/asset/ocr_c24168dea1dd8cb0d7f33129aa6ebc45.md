# Programming Projects

+   1. Define a structure type auto_t to represent an automobile. Include components for the make and model (strings), the odometer reading, the manufacture and purchase dates (use another user-defined type called date_t), and the gas tank (use a user-defined type tank_t with components for tank capacity and current fuel level, giving both in gallons). Write I/O functions scan_date, scan_tank, scan_auto, print_date, print_tank, and print_auto, and also write a driver function that repeatedly fills and displays an auto structure variable until eof is encountered in the input file.
+   
+   Here is a small data set to try:
+   Mercury Sable 99842 1 18 2001 5 30 1991 16 12.5
+   Mazda Navajo 123961 2 20 1993 6 15 1993 19.3 16.7

+   2. An iron manufacturing company maintains data about all of its employees, including every employee's name, unique ID, age, native city, contact number, the department to which she or he belongs, and gross salary. The company wants a program that can sort the employees based on their native city in order to easily trace how many employees belong to the same region. Write a C program module by using 'strcmp' to sort all the available names of cities in an ascending order.

+   3. A number expressed in scientific notation is represented by its mantissa (a fraction) and its exponent (an integer). Define a type sci_not_t that has separate components for these two parts. Define a function scan_sci that takes from the input source a string representing a positive number in scientific notation, and breaks it into components for storage in a sci_not_t structure. The mantissa of an input value (m) should satisfy this condition: 0.1 <= m < 1.0. Also, write functions to compute the sum, difference, product, and quotient of two sci_not_t values. All these functions should have a result type of sci_not_t and should ensure that the result's mantissa is in the prescribed range. Define a print_sci function as well. Then, create a driver program to test your functions. Your output should be of this form:
+   
+   Values input: 0.25000e3 0.2000e1
+   Sum: 0.25200e3
+   Difference: 0.24800e3
+   Product: 0.50000e3
+   Quotient: 0.12500e3