+   6) Write a program that asks the user to enter two positive integers, the height and length of a parallelogram and prints a parallelogram of that size with stars to the screen. For example, if the height were 3 and the length were 6, the following would be printed:
+   ******
+   ******
+   ******
+   or if the height was 4 and the length was 2, the following would be printed:
+   **
+   **
+   **
+   **

+   7) Write a program that prompts the user to enter a positive odd integer, n, representing the height of a diamond, and print the diamond to the screen. For example, with n = 5, the following should be printed:
+   *
+   ***
+   *****
+   ***
+   *

+   8) Write a program that prints out all ordered triplets of integers (a,b,c) with a < b < c such that a+b+c = 15. (If you’d like, instead of the sum being 15, you can have the user enter an integer greater than or equal to 6.) You should print out one ordered triplet per line.

+   9) Write a game that helps kids practice multiplication. Prompt the user to enter how many problems they want and the maximum value for each operand. Create the appropriate number of multiplication problems, prompting the user to enter the answer to each. Keep track of how many problems they get correct and how much time they take. After the problems are finished, print out the total number of problems solved correctly, the percentage of problems solved correctly and the amount of time taken, in seconds. In the following example, total_sec will equal the amount of time in seconds that the code segment took. This method only works if the segment of code takes several seconds or more.

```
int start = time(0);
// Put code segment here
int end = time(0);
int total_sec = end-start;
```