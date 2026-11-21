One reason for using an integer type for a variable is to save space in memory.

# QUICK QUESTION!

What would happen if you go beyond the range for a particular type? For example, the largest integer that can be stored in int8 is 127, so what would happen if we type cast a larger integer to the type int8? >> int8(200) lowest value in the range, its value would be -128. This is an example of what is called saturation arithmetic >> int8(200) ans = 127 >> int8(-130) ans = -128

# Answer

The value would be the largest in the range; in this case 127. If, instead, we use a negative number that is smaller than the lowest value in the range, its value would be -128. This is an example of what is called saturation arithmetic

# PRACTICE 1.1

+   - Calculate the range of integers that can be stored in the types int16 and uint16. Use intmin and intmax to verify your results.
+   - Enter an assignment statement and view the type of the variable in the Workspace Window. Then, change its type and view it again. View it also using whos.

# 1.4 NUMERICAL EXPRESSIONS

Expressions can be created using values, variables that have already been created, operators, built-in functions, and parentheses. For numbers, these can include operators, such as multiplication, and functions, such as trigonometric functions. An example of such an expression is:

```
>> 2 * sin(1.4)
ans =
1.9709
```

# 1.4.1 The Format Function and Ellipsis

The default in MATLAB is to display numbers that have four decimal places, as shown in the previous example. (The default means if you do not specify otherwise, this is what you get.) The format command can be used to specify the output format of expressions.

There are many options, including making the format short (the default) or long. For example, changing the format to long will result in 15 decimal places. This will remain in effect until the format is changed back to short, as demonstrated in the following: