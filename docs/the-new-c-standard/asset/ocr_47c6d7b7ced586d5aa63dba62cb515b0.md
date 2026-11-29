# Commentary

The conditional operator is not necessary in that it is possible to implement the functionality it provides using other operators, statements, and sometimes preprocessing directives. However, C source code is sometimes automatically generated and C includes a preprocessor. The automated generation of C source code is sometimes easier if conditional tests can be performed within an expression.

The second operand of a conditional-expression is expression which means that the ? : tokens effectively act as brackets for the second expression; no parentheses are required. For instance, a ? (b , c) : d , e can also be written as a ? b , c : d , e. The conditional operator associates to the right.

# C++

```
conditional-expression: logical-or-expression logical-or-expression ? expression : assignment-expression
```

By supporting an assignment-expression as the third operand, C++ enables the use of a throw-expression, for instance:

```
z = can_i_deal_with(this) ? 42 : throw X;
```

Source developed using a C++ translator may contain uses of the conditional operator that are a constraint violation if processed by a C translator. For instance, the expression x?a:b=c will need to be rewritten as x?a:(b=c).

# Other Languages

In other languages (e.g., Algol 68) statements can return values (they are treated as expressions). For such languages the functionality of a conditional expression is provided by using an if statement (within an expression context). BCPL supports conditional expressions, using the syntax: expression -> expression , expression ,

# Common Implementations

MetaWare High C (in nonstandard mode), some versions of pcc, and gcc support the syntax:

```
conditional-expression:
logical-or-expression
logical-or-expression ? expression : assignment-expression
```

gcc allows the second operand to be omitted. The expression x ? : y is treated as equivalent to x ? x : y; gcc also supports compound expressions, which allow if statements to appear within an expression.

# Coding Guidelines

Most developers do not have sufficient experience with the conditional operator to be familiar with its precedence level relative to other operators. Using parentheses removes the possibility of developers mistakenly using the incorrect precedence.