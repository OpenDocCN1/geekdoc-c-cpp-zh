
++m; or m++;
--m; or m--;
m += 1; is equivalent to m = m + 1;
m -= 1; is equivalent to m = m - 1;

We use the increment and decrement statements in for and while loops extensively. While ++m and m++ mean the same thing when they form statements independently, they behave differently when they are used in expressions on the right-hand side of an assignment statement: Consider the following:

```
m = 5;
y = m++;
```

In this case, the value of y and m would be 6. Suppose, if we rewrite the above statement as

```
m = 5;
y = ++m;
```

then, the value of y would be 5 and m would be 6. A prefix operator first adds 1 to the operand and then the result is assigned to the variable on the left. On the other hand, a postfix operator first assigns the value to the variable on the left and then increments the operand.

Similar is the case, when we use ++ (or --) in subscripted variables. That is, the statement is equivalent to

```
a[i++] = 10;
i = i + 1;
```

The increment and decrement operators can be used in complex statements. Example:

```
m = n++ + j--;
```

Old value of n is used in evaluating the expression. n is incremented after the evaluation. Some compilers require a space on either side of n++ or ++m.

## Rules for ++ and -- Operators

- Increment and decrement operators are unary operators and they require variable as their operands.
- When postfix ++ (or --) is used with a variable in an expression, the expression is evaluated first using the original value of the variable and then the variable is incremented (or decremented) by one.
- When prefix ++ (or --) is used in an expression, the variable is incremented (or decremented) first and then the expression is evaluated using the new value of the variable.
- The precedence and associativity of ++ and -- operators are the same as those of unary + and unary -.

## 3.7 CONDITIONAL OPERATOR

A ternary operator pair "?:" is available in C to construct conditional expressions of the form

```
exp1 ? exp2 : exp3
```

where exp1, exp2, and exp3 are expressions.

The operator '?' works as follows: exp1 is evaluated first. If it is nonzero (true), then the expression exp2 is evaluated and becomes the value of the expression. If exp1 is false, exp3 is evaluated and its value becomes the value of the expression. Note that only one of the expressions (either exp2 or exp3) is evaluated.

For example, consider the following statements.

```
a = 10;
b = 15;
x = (a > b) ? a : b;
```

In this example, x will be assigned the value of b. This can be achieved using the if..else statements as follows:

```
if (a > b)
    x = a;
else
    x = b;
```

## 3.8 BITWISE OPERATORS

C has a distinction of supporting special operators known as bitwise operators for manipulation of data at bit level. These operators are used for testing the bits, or shifting them right or left. Bitwise operators may not be applied to float or double. Table 3.6 lists the bitwise operators and their meanings. They are discussed in detail in Appendix I.

| Operator | Meaning |
| :--- | :--- |
| & | bitwise AND |
| \| | bitwise OR |
| ^ | bitwise exclusive OR |
| << | shift left |
| >> | shift right |

## 3.9 SPECIAL OPERATORS

C supports some special operators of interest such as comma operator, sizeof operator, pointer operators (& and *) and member selection operators (. and ->). The comma and sizeof operators are discussed in this section while the pointer operators are discussed in Chapter 11. Member selection operators which are used to select members of a structure or union are discussed in Chapters 10 and 11. ANSI committee has introduced two preprocessor operators known as “string-izing” and “token-pasting” operators (# and ##). They will be discussed in Chapter 14.

### The Comma Operator

The comma operator can be used to link the related expressions together. A comma-linked list of expressions are evaluated left to right and the value of right-most expression is the value of the combined expression. For example, the statement

```
value = (x = 10, y = 5, x*y);
```

first assigns the value 10 to x, then assigns 5 to y, and finally assigns 15 (i.e. 10 + 5) to value. Since comma operator has the lowest precedence of all operators, the parentheses are necessary. Some applications of comma operator are:

- In for loops:
  - for ( n = 1, m = 10, n <= m; n++, m++)
- In while loops:
  - while ( c = getchar( ), c != '10' )
- Exchanging values:
  - t = x, x = y, y = t;

### The sizeof Operator

The sizeof is a compile time operator and, when used with an operand, it returns the number of bytes the operand occupies. The operand may be a variable, a constant or a data type qualifier.

- Examples:
  - m = sizeof(sum);
  - n = sizeof (long int);
  - k = sizeof (235L);

The sizeof operator is normally used to determine the lengths of arrays and structures when their sizes are not known to the programmer. It is also used to allocate memory space dynamically to variables during execution of a program.

Example 3.3 In Fig. 3.3, the program employs different kinds of operators. The results of their evaluation are also shown for comparison.

Notice the way the increment operator ++ works when used in an expression. In the statement

```
c = ++a - b;
```

new value of a (= 16) is used thus giving the value 6 to c. That is, a is incremented by 1 before it is used in the expression. However, in the statement

```
d = b++ + a;
```

the old value of b (=10) is used in the expression. Here, b is incremented by 1 after it is used in the expression.

We can print the character % by placing it immediately after another % character in the control string. This is illustrated by the statement

```
printf("%a%b = %d\n", a, b);
```

The program also illustrates that the expression c > d ? 1 : 0 assumes the value 0 when c is less than d and 1 when c is greater than d.

![](img/acff8e5ea467309778ced9af87769659_36_0.png)

Fig. 3.3 Further illustration of arithmetic operators

## 3.10 ARITHMETIC EXPRESSIONS

An arithmetic expression is a combination of variables, constants, and operators arranged as per the syntax of the language. We have used a number of simple expressions in the examples discussed so far. C can handle any complex mathematical expressions. Some of the examples of C expressions are shown in Table 3.6. Remember that C does not have an operator for exponentiation.

| Algebraic expression | C expression |
|---|---|
| a x b - c | a * b - c |
| (m+n)(x+y) | (m+n)*(x+y) |
| ab/c | a*b/c |
| 3x^2+2x+1 | 3*x*x+2*x+1 |
| x/y + c | x/y+c |

## 3.11 EVALUATION OF EXPRESSIONS

Expressions are evaluated using an assignment statement of the form:

```
variable = expression;
```

Variable is any valid C variable name. When the statement is encountered, the expression is evaluated first and the result then replaces the previous value of the variable on the left hand side. All variables used in the expression must be assigned values before evaluation is attempted. Examples of evaluation statements are

```
x = a * b - c;
y = b / c * a;
z = a - b / c + d;
```

The blank space around an operator is optional and adds only to improve readability. When these statements are used in a program, the variables a, b, c, and d must be defined before they are used in the expressions.

Example 3.4 The program in Fig. 3.4 illustrates the use of variables in expressions and their evaluation.

Output of the program also illustrates the effect of presence of parentheses in expressions. This is discussed in the next section.

```
Program
main()
{
float a, b, c, x, y, z;
```

```
a = 9;
b = 12;
c = 3;
x = a - b / 3 + c * 2 - 1;
y = a - b / (3 + c) * (2 - 1);
z = a - (b / (3 + c) * 2) - 1;
printf("x = %f\n", x);
printf("y = %f\n", y);
printf("z = %f\n", z);
}
```

```
Output
x = 10.000000
y = 7.000000
z = 4.000000
```

Fig. 3.4 Illustrations of evaluation of expressions

## 3.12 PRECEDENCE OF ARITHMETIC OPERATORS

An arithmetic expression without parentheses will be evaluated from left to right using the rules of precedence of operators. There are two distinct priority levels of arithmetic operators in C:

- High priority * / %
- Low priority + -

The basic evaluation procedure includes two 'left-to-right passes through the expression. During the first pass, the high priority operators (if any) are applied as they are encountered. During the second pass, the low priority operators (if any) are applied as they are encountered. Consider the following evaluation statement that has been used in the program of Fig. 3.4

```
x = a-b/c * 2-1
```

When a = 9, b = 12, and c = 3, the statement becomes x = 9-12/3 * 2-1

and is evaluated as follows

```
First pass
Step1: x = 9-4*2-1
Step2: x = 9-8-1
```
