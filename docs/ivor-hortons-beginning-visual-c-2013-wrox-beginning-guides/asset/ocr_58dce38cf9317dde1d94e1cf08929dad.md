This is fairly self-explanatory. The first statement in `main()` creates four variables, `num1` through `num4`, and initializes them to zero. The variable `num4` receives the value of the last of the series of three assignments, the value of an assignment operation being the value assigned to the left-hand side. The parentheses in the assignment for `num4` are essential. You could try executing this without them to see the effect. Without the parentheses, the first expression in the series of expressions separated by commas in the series will become:

```
num4 = num1 = 10L
```

So, `num4` will have the value `10L`.

Of course, expressions separated by the comma operator don't have to be assignments. You could equally well write the following:

```
long num1 (1L), num2 (10L), num3 (100L), num4 {};
num4 = (++num1, ++num2, ++num3, ++num3);
```

The effect of the assignment statement will be to increment the variables `num1`, `num2`, and `num3` by 1, and to set `num4` to the value of the last expression, which will be `101L`. This example is aimed at illustrating the effect of the comma operator and is not an example of how to write good code.

# The Sequence of Calculation

So far, I haven't talked about how you arrive at the sequence of calculations involved in evaluating an expression. It corresponds to what you have learned at school when dealing with basic arithmetic operators, but there are many other operators in C++. To understand what happens with these, you need to look at the mechanism used in C++ to determine this sequence. It's referred to as _operator precedence_.

# Operator Precedence

Operator precedence orders the operators in a priority sequence. In any expression, operators with the highest precedence are executed first, followed by operators with the next highest precedence, and so on, down to those with the lowest precedence. The precedence of the operators is as follows:

| PRECEDENCE | OPERATORS | ASSOCIATIVITY |
| :--- | :--- | :--- |
| 1 | :: | None |
| 2 | () [] -> . postfix ++ postfix -- typeid const_cast dynamic_cast static_cast reinterpret_cast | Left |