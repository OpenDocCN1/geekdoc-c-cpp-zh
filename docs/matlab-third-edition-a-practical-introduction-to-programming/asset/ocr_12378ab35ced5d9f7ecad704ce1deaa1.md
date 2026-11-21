# Loop Statements and Vectorizing Code

+   looping statements
+   counted loops
+   conditional loops
+   action
+   vectorized code
+   iterate
+   loop or iterator variable
+   echo printing
+   running sum
+   running product
+   preallocate
+   nested loop
+   outer loop
+   inner loop
+   infinite loop
+   factorial
+   sentinel
+   counting
+   error-checking

+   5.1 The for Loop ......... 148
+   5.2 Nested for Loops ......... 155
+   5.3 while Loops ......... 162
+   5.4 Loops with Vectors and Matrices: Vectorizing ......... 172
+   5.5 Timing ......... 181

Consider the problem of calculating the area of a circle with a radius of 0.3 cm. A MATLAB® program is certainly not needed to do that; you'd use your calculator instead and punch in π * 0.3². However, if a table of circle areas is desired, for radii ranging from 0.1 cm to 100 cm in steps of 0.05 (e.g., 0.1, 0.15, 0.2, etc.), it would be very tedious to use a calculator and write it all down. One of the great uses of programming languages and software packages, such as MATLAB, is the ability to repeat a process such as this.

This chapter will cover statements in MATLAB that allow other statement(s) to be repeated. The statements that do this are called looping statements, or loops. There are two basic kinds of loops in programming: counted loops and conditional loops. A counted loop is a loop that repeats statements a specified number of times (so, ahead of time it is known how many times the statements are to be repeated). In a counted loop, for example, you might say "repeat these statements 10 times". A conditional loop also repeats statements, but ahead of time it is not known how many times the statements will need to be repeated. With a conditional loop, for example, you might say "repeat these statements until this condition becomes false". The statement(s) that are repeated in any loop are called the action of the loop.