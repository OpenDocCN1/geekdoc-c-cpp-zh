"silly" inputs.

+   [5] Do the testing and fix any bugs that you missed when you commented.
+   [6] Add a predefined name k meaning 1000.
+   [7] Give the user a square root function sqrt(), for example, sqrt(2+6.7). Naturally, the value of sqrt(x) is the square root of x; for example, sqrt(9) is 3. Use the standard-library sqrt() function to implement that calculator sqrt(). Remember to update the comments, including the grammar.
+   [8] Catch attempts to take the square root of a negative number and print an appropriate error message.
+   [9] Allow the user to use pow(x,i) to mean "Multiply x with itself i times"; for example, pow(2.5,3) is 2.5*2.5*2.5. Require i to be an integer using the technique we used for % (§6.5).
+   [10] Change the "declaration keyword" from let to #.
+   [11] Change the "quit keyword" from quit to exit. That will involve defining a string for quit just as we did for let in §6.8.2.

# Review

+   [1] What is the purpose of working on the program after the first version works? Give a list of reasons.
+   [2] Why does 1+2; q typed into the calculator not quit after it receives an error?
+   [3] Why did we choose to make a constant character called number?
+   [4] We split main() into two separate functions. What does the new function do and why did we split main()?
+   [5] Why do we split code into multiple functions? State principles.
+   [6] What is the purpose of commenting?
+   [7] What is the use of symbolic constants?
+   [8] Why do we care about code layout?
+   [9] How do we handle % (remainder) of floating-point numbers?
+   [10] What does is_declared() do and how does it work?
+   [11] The input representation for let is more than one character. How is it accepted as a single token in the modified code?
+   [12] What are the rules for what names can and cannot be in a calculator program?
+   [13] Why is it a good idea to build a program incrementally?
+   [14] When do you start to test?
+   [15] When do you retest?
+   [16] How do you decide what should be a separate function?
+   [17] How do you choose names for variables and functions? List possible reasons.
+   [18] What should be in comments and what should not?
+   [19] When do we consider a program finished?