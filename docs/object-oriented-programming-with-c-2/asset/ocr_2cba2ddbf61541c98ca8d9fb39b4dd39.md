# Explanation

In the above program, all the assignment statements are of the form:
Result = operand1 arithmetic-operator operand2; In each of the assignments, the expression on the right-hand side of the assignment operator gets evaluated and the result of the expression is assigned to the variable on the left-hand side of the assignment operator. The values of the collecting variables are displayed.

# 4.3.1 Types of Arithmetic Expressions

Depending on the type of operands used, arithmetic expressions are further classified as:

Integer mode expressions: If all the operands of an expression are integers (char, unsigned char, int, short, long, unsigned int), the expression is called an integer mode expression. The resultant value of an integer mode expression is always an integer.

# EXAMPLE

4 + 5 is an integer mode expression
= 9 is an integer

Real mode expressions: If all the operands used in an expression are real values (float, double, double) then it is called a real mode expression. The resultant value of a real mode expression is always value of float type.

# EXAMPLE

5.4 + 4.0 is a real mode expression
= 9.4 is a value of float type

Mixed mode expressions: If some operands are of integer type and some are of float type in an expression then it is called a mixed mode expression. The resultant value of a mixed mode expression will always be of float type.

# EXAMPLE

5.4 + 4 is a mixed mode expression

# 4.3.2 Precedence of Arithmetic Operators and Associativity

In reality, an arithmetic expression can even have more than one arithmetic operator wherein each operator is surrounded by two operands (Except unary operators).

# EXAMPLE

```
int a = 4, b = 5, c = 6;
a + b + c
```

The above expression has two operators: + and *. While evaluating the expression, if we consider part of the expression consisting of + first, and * next, the value obtained would be 9 * 6 = 54. On the other hand, if we take * first and + next, the value of the expression turns out to be 4 + 30 = 34. As observed, there are two possible outcomes. This is ambiguous. This problem is eliminated by associating relative