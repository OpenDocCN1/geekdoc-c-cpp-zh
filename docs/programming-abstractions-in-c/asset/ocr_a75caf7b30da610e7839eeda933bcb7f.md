# Increment and decrement operators

Beyond the shorthand assignment operators, C++ offers a further level of abbreviation for particularly common programming operations of adding or subtracting 1 to a variable. Adding 1 to a variable is called *incrementing* it; subtracting 1 is called *decrementing* it. To indicate these operations in an extremely compact form, C++ uses the operators `++` and `--`. For example, the statement

```
x++;
```

in C++ has the same effect on the variable `x` as

```
x += 1;
```

which is itself short for

```
x = x + 1;
```

Similarly,

```
y--;
```

has the same effect as

```
y -= 1;
```

or

```
y = y - 1;
```

As it happens, these operators are more intricate than the previous examples would suggest. To begin with, each of these operators can be written in two ways. The operator can come after the operand to which it applies, as in

```
x++
```

or before the operand, as in

```
++x
```

The first form, in which the operator follows the operand, is called the *postfix* form, the second, the *prefix* form.

If all you do is execute the `++` operator in isolation—as you do in the context of a separate statement or the standard *for* loop patterns—the prefix and postfix operators have precisely the same effect. You notice the difference only if you use