Tracing values through a sequence, called a **walk-through**, is a valuable tool to learn and practice. Try it in the sequence above. You will learn more about how to walk through a sequence of C++ statements later in this chapter.

Suppose that x, y, and z are `int` variables. The following is a legal statement in C++:
`x = y = z;`

In this statement, the first value of z is assigned to y, and then the new value of y is assigned to x. Because the assignment operator, =, is evaluated from right to left, the **associativity** of the assignment operator is said to be from right to left.

# Saving and Using the Value of an Expression

Now that you know how to declare variables and put data into them, you can learn how to save the value of an expression. You can then use this value in a later expression without using the expression itself, thereby answering the question raised earlier in this chapter. To save the value of an expression and use it in a later expression, do the following:

+   1. Declare a variable of the appropriate data type. For example, if the result of the expression is an integer, declare an `int` variable.
+   2. Assign the value of the expression to the variable that was declared, using the assignment statement. This action saves the value of the expression into the variable.
+   3. Whenever the value of the expression is needed, use the variable holding the value. The following example further illustrates this concept.

# EXAMPLE 2-15

Suppose that you have the following declaration:

```
int a, b, c, d;
int x, y;
```

Further suppose that you want to evaluate the expressions `-b + (b^2 - 4ac)` and `-b - (b^2 - 4ac)` and assign the values of these expressions to x and y, respectively. Because the expression `b^2 - 4ac` appears in both expressions, you can first calculate the value of this expression and save its value in d. You can then use the value of d to evaluate the expressions, as shown by the following statements:

```
d = b * b - 4 * a * c;
x = -b + d;
y = -b - d;
```