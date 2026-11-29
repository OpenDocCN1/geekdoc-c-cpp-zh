```
term
term:
term / primary
term * primary
primary
primary:
number // number is a floating-point literal
name // name is an identifier
name = expression
- primary y
( expression )
```

# Section 10.2.1

# The Parser

243

In other words, a program is a sequence of expressions separated by semicolons. The basic units of an expression are numbers, names, and the operators *, /, +, - (both unary and binary), and = (assignment). Names need not be declared before use.

I use a style of syntax analysis called recursive descent; it is a popular and straightforward top-down technique. In a language such as C++, in which function calls are relatively cheap, it is also efficient. For each production in the grammar, there is a function that calls other functions. Terminal symbols (for example, end, number, +, and -) are recognized by a lexical analyzer