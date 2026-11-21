# SUMMARY

# Common Pitfalls

+   - Using = instead of == for equality

+   - Not using quotes when comparing a string variable to a string, such as in
+   ```
+   letter == y
+   ```
+   instead of
+   ```
+   letter == 'y'
+   ```

+   - Confusing && and ||

+   - Confusing || and xor

+   - Putting a space in two-character operators (e.g., typing " < = " instead of "<=").

+   - Not spelling out an entire logical expression. An example is typing
+   ```
+   radius || height <= 0
+   ```
+   instead of
+   ```
+   radius <= 0 || height <= 0
+   ```
+   or typing
+   ```
+   letter == 'y' || 'Y'
+   ```
+   instead of
+   ```
+   letter == 'y' || letter == 'Y'
+   ```

Note that these are logically incorrect, but would not result in error messages. Note also that the expression "letter == 'y' || 'Y'" will ALWAYS be true, regardless of the value of the variable letter, since 'Y' is a nonzero value and therefore a true expression.

+   - Writing conditions that are more complicated than necessary, such as
+   ```
+   if (x <= 5) == 1
+   ```
+   instead of just
+   ```
+   if (x < 5)
+   ```

+   - Using an if statement instead of an if-else statement for error-checking; for example,
+   ```
+   if error occurs
+   print error message
+   end
+   continue rest of code
+   ```