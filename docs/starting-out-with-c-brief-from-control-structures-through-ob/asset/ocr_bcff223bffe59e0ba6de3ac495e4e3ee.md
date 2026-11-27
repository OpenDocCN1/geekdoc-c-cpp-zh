# # Converting Algebraic Expressions to Programming Statements

In algebra it is not always necessary to use an operator for multiplication. C++, however, requires an operator for any mathematical operation. Table 3-5 shows some algebraic expressions that perform multiplication and their equivalent C++ expressions.

| Algebraic Expression | Operation | C++ Equivalent |
|---|---|---|
| 6B | 6 times B | 6 * B |
| (3)(12) | 3 times 12 | 3 * 12 |
| 4xy | 4 times x times y | 4 * x * y |

When converting some algebraic expressions to C++, you may have to insert parentheses that do not appear in the algebraic expression. For example, look at the following expression:

$$x = \frac{a + b}{c}$$

To convert this to a C++ statement, a + b will have to be enclosed in parentheses:

```
x = (a + b) / c;
```

Table 3-6 shows more algebraic expressions and their C++ equivalents.

| Algebraic Expression | C++ Expression |
|---|---|
| y = 3x^5 / 2 | y = x / 2 * 3; |
| z = 3bc + 4 | z = 3 * b * c + 4; |
| a = (3x + 2) / (4a - 1) | a = (3 * x + 2) / (4 * a - 1) |

# ## No Exponents Please!

Unlike many programming languages, C++ does not have an exponent operator. Raising a number to a power requires the use of a library function. The C++ library isn't a place where you check out books, but a collection of specialized functions. Think of a library function as a "routine" that performs a specific operation. One of the library functions is called pow, and its purpose is to raise a number to a power. Here is an example of how it's used:

```
area = pow(4.0, 2.0);
```

This statement contains a call to the pow function. The numbers inside the parentheses are arguments. Arguments are data being sent to the function. The pow function always raises the first argument to the power of the second argument. In this example, 4 is raised to the power of 2. The result is returned from the function and used in the statement where the function call appears. In this case, the value 16 is returned from pow and assigned to the variable area. This is illustrated in Figure 3-3.