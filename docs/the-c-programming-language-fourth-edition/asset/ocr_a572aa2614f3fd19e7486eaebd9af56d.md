```
d = 2.0; // two unrelated uses of d
```

In addition to the logical benefits of declaring variables in conditions, doing so also yields the most compact source code.

A declaration in a condition must declare and initialize a single variable or const.

# 9.5 Iteration Statements

A loop can be expressed as a for-, while-, or do-statement: while ( condition ) statement

```
do statement while ( expression ) ;
```

```
for ( for-init-statement condition
```

```
; expression
```

```
) statement
```

opt

opt

for ( for-declaration : expression ) statement A for-init-statement must be either a declaration or an expression-statement. Note that both end with a semicolon.

The statement of a for-statement (called the controlled statement or the loop body) is executed ptg10564057

repeatedly until the condition becomes false or the programmer breaks out of the loop some other way (such as a break, a return, a throw, or a goto).

More complicated loops can be expressed as an algorithm plus a lambda expression (§11.4.2).

# 9.5.1 Range-for Statements