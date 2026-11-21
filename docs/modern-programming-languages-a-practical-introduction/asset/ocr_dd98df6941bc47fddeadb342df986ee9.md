operands are evaluated or not; just make the second operand something whose evaluation would cause an error and then see if the error occurs.

```
- true orelse 1 div 0 = 0;
val it = true : bool
```

Evaluating the expression 1 div 0 should cause an error, but no error occurs because the expression is not evaluated. Operators like this are called short-circuiting operators. (To be perfectly accurate, orelse and andalso are not really operators in ML. They are just keywords. All true ML operators evaluate all their operands. But to keep things simple, we will continue to call them operators.) The operators seen so far are all left-associative and fall into these six precedence levels:

![](bbox=[0.265, 0.356, 0.414, 0.553])

ML has additional operators and additional precedence levels, and it allows programs to define new operators and specify their precedence. However, this book will not require any further operators.

# 5.5 Conditional Expressions

If the language you know best is an imperative language, you are probably already familiar with if-then and if-then-else statements. However, you may not have used an if-then-else expression like ML's conditional:

```
- if 1 < 2 then #"x" else #"y";
val it = #"x" : char
- if 1 > 2 then 34 else 56;
val it = 56 : int
- (if 1 < 2 then 34 else 56) + 1;
val it = 35 : int
```