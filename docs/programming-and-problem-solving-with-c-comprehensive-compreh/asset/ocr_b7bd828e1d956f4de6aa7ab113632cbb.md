main function should handle user input and pass that data to a recursive function called Fib that takes an integer value N as input and returns the Nth Fibonacci number.

+   2. Write a recursive function that will display all permutations of characters in a user-provided string.

+   3. The greatest common divisor (GCD) of two positive integers is the largest integer that divides the numbers exactly. For example, the GCD of 14 and 21 is 7; for 13 and 22, it is 1; and for 45 and 27, it is 9. We can write a recursive formula for finding the GCD, given that the two numbers are called a and b, as:
+   
+   GCD(a, b) = a, if b = 0
+   
+   GCD(a, b) = GCD(b, a%b), if b > 0
+   
+   Implement this recursive formula as a recursive C++ function, and write a driver program that allows you to test it interactively.

+   4. Write a C++ program to output the binary (base-2) representation of a decimal integer. The algorithm for this conversion is to repeatedly divide the decimal number by 2, until it is 0. Each division produces a remainder of 0 or 1, which becomes a digit in the binary number. For example, if we want the binary representation of decimal 13, we would find it with the following series of divisions:
+   
+   13/2 = 6       remainder 1
+   6/2 = 3        remainder 0
+   3/2 = 1        remainder 1
+   1/2 = 0        remainder 1
+   
+   Thus the binary representation of 13 (decimal) is 1101. The only problem with this algorithm is that the first division generates the low-order binary digit, the next division generates the second-order digit, and so on, until the last division produces the highorder digit. Thus, if we output the digits as they are generated, they will be in reverse order. You should use recursion to reverse the order of output.

+   5. Change the program for Problem 4 so that it works for any base up to 10. The user should enter the decimal number and the base, and the program should output the number in the given base.

+   6. Write a C++ program using recursion to convert a number in binary (from 1 to 10) to a decimal number. The algorithm states that each successive digit in