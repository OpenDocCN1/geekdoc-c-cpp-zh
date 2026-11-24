+   P11.23 Generalize the program for solving the eight queens problem to the n queens problem. Your program should prompt for the value of n and display the solutions.

+   P11.24 Using backtracking, write a program that solves summation puzzles in which each letter should be replaced by a digit, such as send + more = money Other examples are base + ball = games and kyoto + osaka = tokyo.

+   P11.25 The recursive computation of Fibonacci numbers can be sped up significantly by keeping track of the values that have already been computed. Provide an implementation of the fib function that uses this strategy. Whenever you return a new value, also store it in an auxiliary list. However, before embarking on a computation, consult the list to find whether the result has already been computed. Compare the running time of your improved implementation with that of the original recursive implementation and the loop implementation.

+   Graphics P11.26 The Koch Snowflake. A snowflake-like shape is recursively defined as follows. Start with an equilateral triangle:

![](bbox=[0.58, 0.37, 0.62, 0.39])

Next, increase the size by a factor of three and replace each straight line with four line segments:

![](bbox=[0.56, 0.43, 0.64, 0.47])

Repeat the process:

![](bbox=[0.51, 0.5, 0.69, 0.61])

Write a program that draws the iterations of the snowflake shape. Prompt the user to press ENTER, after which the next iteration is produced.

+   1. Suppose we omit the statement. When computing the area of a triangle with side length 1, we compute the area of the triangle with side length 0, and then add 1, to arrive at the correct area.

+   2. You would compute the smaller area recursively, then return smallerArea + sideLength + sideLength - 1.

Of course, it would be simpler to compute the area simply as sideLength * sideLength. The results are identical because 1 + 0 + 2 + 1 + 3 + 2 + ... + n + n - 1 = n(n + 1)/2 + (n - 1)n/2 = n^2