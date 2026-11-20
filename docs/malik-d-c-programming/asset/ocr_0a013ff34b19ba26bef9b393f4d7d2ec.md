The debugging sections in this book are designed to help you understand the debugging process. However, as you will realize, debugging can be a tiresome process. If your program is very bad, do not debug. Throw it away and start over.

# QUICK REVIEW

+   1. C++ has three looping (repetition) structures: `while`, `for`, and `do...while`.
+   2. The syntax of the `while` statement is:
+      ```
+      while (expression)
+          statement
+      ```
+   3. In C++, `while` is a reserved word.
+   4. In the `while` statement, the parentheses around the `expression` (the decision maker) are important; they mark the beginning and end of the expression.
+   5. The `statement` is called the body of the loop.
+   6. The body of the `while` loop must contain a statement that eventually sets the expression to `false`.
+   7. A counter-controlled `while` loop uses a counter to control the loop.
+   8. In a counter-controlled `while` loop, you must initialize the counter before the loop, and the body of the loop must contain a statement that changes the value of the counter variable.
+   9. A sentinel is a special value that marks the end of the input data. The sentinel must be similar to, yet differ from, all the data items.
+   10. A sentinel-controlled `while` loop uses a sentinel to control the loop. The `while` loop continues to execute until the sentinel is read.
+   11. An EOF-controlled `while` loop uses an end-of-file marker to control the loop. The `while` loop continues to execute until the program detects the end-of-file marker.
+   12. In the Windows console environment, the end-of-file marker is entered using `Ctrl+z` (hold the `Ctrl` key and press `z`). In the UNIX environment, the end-of-file marker is entered using `Ctrl+d` (hold the `Ctrl` key and press `d`).
+   13. A `for` loop simplifies the writing of a counter-controlled `while` loop.
+   14. In C++, `for` is a reserved word.
+   15. The syntax of the `for` loop is:
+      ```
+      for (initialization statement; loop condition; update statement)
+          statement
+      ```
+      `statement` is called the body of the `for` loop.
+   16. Putting a semicolon at the end of the `for` loop (before the body of the `for` loop) is a semantic error. In this case, the action of the `for` loop is empty.