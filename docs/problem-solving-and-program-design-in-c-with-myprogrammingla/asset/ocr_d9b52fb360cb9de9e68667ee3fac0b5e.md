+   c. for (celsius = CSTEP;
+    celsius >= CBEGIN;
+    celsius += CLIMIT);

+   d. for (celsius = CLIMIT;
+    celsius <= CSTEP;
+    celsius += CBEGIN);

+   3. What is the least number of times that the body of a while loop can be executed? Answer the question for the body of a for loop.

+   4. What values are assigned to n, m, and p, given these initial values?
+   
+   [i: 4] [j: 8]
+   
+   n = i++ * --j;
+   m = i + j--;
+   p = ++i + j;

+   5. Rewrite the code shown in Exercise 4 so that the effect is equivalent but no increment/decrement operator appears in an expression with another arithmetic operator.

+   6. What errors do you see in the following fragment? Correct the code so it displays all multiples of 4 from 0 through 100.
+   
+   ```c
+   for (mult4 = 0;
+   mult4 < 100;
+   mult4 += 4;
+   printf("%d\n", mult4);
+   ```

+   7. a. Trace the following program fragment:
+   
+   ```c
+   j = 10;
+   for (i = 1; i <= 5; ++i) {
+   printf("%d %d\n", i, j);
+   j -= 2;
+   }
+   ```

+   b. Rewrite the previous program fragment so that it produces the same output but uses 0 as the initial value of i.

# Programming

+   1. Write a loop that displays a table of angle measures along with their sine and cosine values. Assume that the initial and final angle measures (in degrees) are available in init_degree and final_degree (type int variables), and that the change in angle measure between table entries is given by step_degree (also a type int variable). Remember that the math library's sin and cos functions take arguments that are in radians.

+   2. Write a program to display a centimeters-to-inches conversion table. The smallest and largest number of centimeters in the table are input values. Your table should give conversions in 10-centimeter intervals. One centimeter equals 0.3937 inch.