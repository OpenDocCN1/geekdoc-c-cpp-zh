Q. I need to calculate the double of a number after it’s divided by three. Do you see any problem with using the following code to do this?

```
int result = Number / 3 << 1;
```

A. Yes! Why didn’t you simply use parentheses to make this line simpler for other programmers to read?

Q. My application divides two integer values 5 and 2:

```
int num1 = 5, num2 = 2;

int result = num1 / num2;
```

On execution, the result contains the value 2. Isn’t this wrong?

A. Not at all. Integers are not meant to contain decimal data. The result of this operation is hence 2 and not 2.5. If 2.5 is the result you expect, change all data types to *float* or *double*, which are meant to handle floating-point (decimal) operations.

# Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience in using what you’ve learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain that you understand the answers before continuing to the next lesson.

# Quiz

+   1. If you are writing an application to divide numbers, which data type would be best: <u>int</u> or <u>float</u>?
+   2. What is the value of 32 / 7?
+   3. What is the value of 32.0 / 7?
+   4. Is `sizeof(...)` a function?
+   5. You need to compute the double of a number, add 5 to it, and then double it again. Would the following line do this?
+   
+      `int result = number << 1 + 5 << 1;`
+   
+   6. What is the result of an XOR operation where the XOR operands both evaluate to true?

# Exercises

+   1. Improve on the code in Quiz Question 5, using parentheses to provide clarity.
+   2. What is the value of `result` stored by the following expression?
+   
+      `int result = number << 1 + 5 << 1;`
+   
+   3. Write a program that asks the user to input two Boolean values and demonstrates the