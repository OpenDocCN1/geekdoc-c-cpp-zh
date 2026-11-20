Write a recursive function, gcd, that takes as parameters two integers and returns the greatest common divisor of the numbers. Also, write a program to test your function.

+   13. **(Ackermann's Function)** The Ackermann's function is defined as follows:
+   
+   A(m, n) = \begin{cases} n + 1, & \text{if } m = 0 \\ A(m - 1, 1), & \text{if } n = 0 \\ A(m - 1, A(m, n - 1)), & \text{otherwise,} \end{cases}
+   
+   in which m and n are nonnegative integers. Write a recursive function to implement Ackermann's function. Also write a program to test your function. What happens when you call the function with m = 4 and n = 3?

+   14. Write a recursive function to implement the recursive algorithm of Exercise 16 (reversing the elements of an array between two indices). Also, write a program to test your function.

+   15. Write a recursive function to implement the recursive algorithm of Exercise 17 (multiplying two positive integers using repeated addition). Also, write a program to test your function.

+   16. Write a recursive function to implement the recursive algorithm of Exercise 18 (determining the number of ways to select a set of things from a given set of things). Also, write a program to test your function.

+   17. **(Recursive Sequential Search)** The sequential search algorithm given in Chapter 8 is nonrecursive. Write and implement a recursive version of the sequential search algorithm.

+   18. In the Programming Example, Converting a Number from Decimal to Binary, given in this chapter, you learned how to convert a decimal number into the equivalent binary number. Two more number systems, octal (base 8) and hexadecimal (base 16), are of interest to computer scientists. In fact, in C++, you can instruct the computer to store a number in octal or hexadecimal. (Appendix C describes these number systems.) The digits in the octal number system are 0, 1, 2, 3, 4, 5, 6, and 7. The digits in the hexadecimal number system are 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, and F. So A in hexadecimal is 10 in decimal, B in hexadecimal is 11 in decimal, and so on. The algorithm to convert a positive decimal number into an equivalent number in octal (or hexadecimal) is the same as discussed for binary numbers. Here, we divide the decimal number by 8 (or octal) and by 16 (for hexadecimal). Suppose a_i represents the number a to the base b. For example, 75_10 means 75 to the base 10 (that is decimal), and 83_16 means 83 to the base 16 (that is, hexadecimal). Then 753_10 = 1361_8 and 753_10 = 2F1_16. Write a program that uses a recursive function to convert a number in decimal to base 8 or base 16.