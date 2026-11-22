Library functions simplify programmers' tasks by providing ready and tested routines that can be called and used in our programs. Examples are also given on how to use various library functions in our main programs.

# 2.10 Exercises

+   1. Write a C program to set bits 0 and 7 of PORTC to logic 1.
+   2. Write a C program to count down continuously and send the count to PORTB.
+   3. Write a C program to multiply each element of a 10 element array with number 2.
+   4. It is required to write a C program to add two matrices P and Q. Assume that the dimension of each matrix is 3 x 3 and store the result in another matrix called W.
+   5. What is meant by program repetition? Describe the operation of the while, do-while, and for loops in C.
+   6. What is an array? Write example statements to define the following arrays:
+      a. An array of 10 integers.
+      b. An array of 30 floats.
+      c. A two-dimensional array having 6 rows and 10 columns.
+   7. How many times do each of the following loops iterate and what is the final value of the variable j in each case?
+      a. `for(j = 0; j < 5; j++)`
+      b. `for(j = 1; j < 10; j++)`
+      c. `for(j = 0; j < 10; j++)`
+      d. `for(j = 0; j <= 10; j += 2)`
+      e. `for(j = 10; j > 0; j -= 2)`
+   8. Write a program to calculate the average value of the numbers stored in an array. Assume that the array is called M and it has 20 elements.
+   9. Derive equivalent if-else statements for the following tests:
+      a. `(a > b) ? 0 : 1`
+      b. `(x < y) ? (a > b) : (c > d)`
+   10. What can you say about the following for loop:
+       ```
+       Cnt = 0;
+       for(;;)
+       {
+       Cnt++;
+       }
+       ```