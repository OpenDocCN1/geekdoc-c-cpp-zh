# 3.4 Simple Arithmetic Expressions

Now that we have looked at declaration and assignment, let's consider how to calculate with values of numeric types. Calculations are performed with expressions. Here, we look at simple expressions that involve at most one operator so that we may examine each operator in detail. Later, we move on to compound expressions that combine multiple operations.

# Arithmetic Operators

Expressions are made up of constants, variables, and operators. The following are all valid expressions:

```
alpha + 2   rate - 6.0   4 - alpha   rate   alpha * num
```

The operators allowed in an expression depend on the data types of the constants and variables in the expression. The arithmetic operators are

+   - + Unary plus
+   - - Unary minus
+   - + Addition
+   - - Subtraction
+   - * Multiplication
+   - / Floating-point division (floating-point result) Integer division (no fractional part)
+   - % Modulus (remainder from integer division)

> Unary operator An operator that has just one operand.
> Binary operator An operator that has two operands.

The first two operators are unary operators—they take just one operand. The remaining five are binary operators, taking two operands. Unary plus and minus are used as follows:

```
-54   +259.65   -rate
```

Programmers rarely use the unary plus constant. Without any sign, a numeric constant is assumed to be positive anyway.

You may not be familiar with integer division and modulus (%). Let's look at these operations more closely. Note that * is used only with integers. When you divide one integer by another, you get an integer quotient and a remainder. Integer division gives only the integer quotient, and % gives only the remainder. (If either operand is negative, the sign of the remainder may vary from one C++ compiler to another.)

```
3 / 6   1/2
2\6   2\7
6   6
0 <- 6 % 2   1 <- 7 % 2
```