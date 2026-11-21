```
case x of
  - | `b` :: `c` :: `t` => c |
  - | `b` :: `t` => b |
  a :: `>` => a |
  nil => 0
```

The case expression can easily do everything the conditional expression can do. Any expression of the form if exp1 then exp2 else exp3 can be rewritten as a two-rule case expression like this:

```
case exp1 of
  true => exp2 |
  false => exp3
```

From the perspective of the ML system, it makes no difference whether you write a conditional expression or the equivalent case expression. Of course, from the perspective of the human reader, the conditional expression is easier to read and understand, so you should use the case expression only when you need its extra flexibility.

# 9.3 Function Values and Anonymous Functions

When the ML language system starts up, many variables are already defined and bound. This includes all the predefined functions like ord and operators like ~:

```
- ordj
val it = fn : char -> int
- ~j
val it = fn : int -> int
```

Function names, like ord, and operator names, like ~, are variables just like any others in ML. They are variables that happen to be bound, initially, to functions. That is what ML is reporting in the example above; ord is a variable whose value is a function of type char -> int, and ~ is a variable whose value is a function of type int -> int.

The definition val x = 7 binds x to the integer 7. In the same way, this next example binds x to the function denoted by the ~ operator.

```
- val x = ~
val x = fn : int -> int
- x 3;
val it = ~3 : int
```