# 2.2 Functions as values

Perhaps surprisingly, a new name may also be given to a function. The name then has the same properties as the function:

```
[ tw = twice ]
```

```
Miranda tw ::
num->num
```

```
Miranda tw 4
8
```

This shows that functions are not only “black boxes” that translate values to other values, but are values in themselves. They may also be passed as parameters to other functions, as will be shown in Chapter 4.

Thus, entering a function’s name without parameters is the equivalent of entering a constant value. However, because the function has no meaningful value (it would not generally be useful for the system to print out the code definition for the function), the system responds with an indication that the value of a function has been requested:

```
Miranda twice
<function>
```

This principle explains the error message for the following incorrect attempt to apply twice:

```
Miranda twice twice 3
type error in expression
cannot unify num->num with num
```

The error arises because the argument to twice is a function, which contradicts the expected type of num. The above error message highlights the fact that twice is a value itself, of type (num->num).

The major difference between a function and other values is that two functions may not be tested for equality—even if they have precisely the same code, or always result in the same value. For example, the expression (tw = twice) will give rise to an error. This difference is reflected in that the show keyword merely reports that a function is a function rather than echoes its code.

```
Miranda show twice
<function>
```