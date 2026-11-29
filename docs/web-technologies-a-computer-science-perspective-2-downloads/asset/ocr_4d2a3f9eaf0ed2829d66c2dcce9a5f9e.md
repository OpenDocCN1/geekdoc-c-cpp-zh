certain subtle errors if you use var rather than assignments to create all variables (but I'll leave the details to the exercises).

# 4.6 Statements

JavaScript has three types of statements. First, there is the expression statement, that is, a statement that consists entirely of an expression. Typical expression statements include assignment and increment statements, such as

```
i = 5;
j++;
```

The second type is the block statement, which is simply a set of statements enclosed in braces ( { and } ). Finally, there are statements that begin with keywords such as var and if, which are (of course) called keyword statements.

We have already met the var statement, which is JavaScript's one statement for declaring a variable. Syntactically, the var keyword is followed by a variable declaration list, which is a comma-separated list of identifiers. Each identifier in a variable declaration list may optionally be followed by an equals sign (=) and then an arbitrary expression that acts as an initializer. So the JavaScript code

```
var i, msg="hi", o=null;
```

declares three variables named i, msg, and o, assigning them values of types Undefined, String, and Null, respectively.

Table 4.5 lists the JavaScript keyword statements that have direct analogs in Java and C++. I assume that you're already familiar with these statements as they're used in Java, so I won't cover them in detail here. Instead, Figure 4.7 illustrates the use of several of

TABLE 4.5 Some JavaScript Keyword Statements

| Statement Name | Syntax |
| :--- | :--- |
| If-then | `if (expr) stmt` |
| If-then-else | `if (expr) stmt else stmt` |
| Do | `do stmt while (expr)` |
| While | `while (expr) stmt` |
| For | `for (part1 ; part2 ; part3) stmt` |
| Continue | `continue` |
| Break | `break` |
| Return-void | `return` |
| Return-value | `return expr` |
| Switch | `switch (expr) { cases }` |
| Try | `try try-block catch-part` |
| Throw | `throw expr` |