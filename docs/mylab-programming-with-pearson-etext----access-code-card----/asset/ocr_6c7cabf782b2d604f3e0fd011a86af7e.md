tiple increment expressions. For example, there may be several control variables in a single for statement that must be initialized and incremented.

> **Good Programming Practice 5.2**
> Place only expressions involving the control variables in the initialization and increment sections of a `for` statement.

# Expressions in the for Statement's Header Are Optional

The three expressions in the for statement header are optional (but the two semicolon separators are required). If the `loopContinuationCondition` is omitted, C++ assumes that the condition is true, thus creating an infinite loop. One might omit the initialization expression if the control variable is initialized earlier in the program. One might omit the increment expression if the increment is calculated in statements in the body of the `for` or if no increment is needed.

# Increment Expression Acts Like a Standalone Statement

The increment expression in the for statement acts like a standalone statement at the end of for statement's body. Therefore, for integer counters, the expressions

```
counter = counter + 1
counter += 1
++counter
counter++
```

are all equivalent in the increment expression (when no other code appears there). The integer variable being incremented here does not appear in a larger expression, so both pre-incrementing and postincrementing actually have the same effect.

> **Common Programming Error 5.2**
> Placing a semicolon immediately to the right of the right parenthesis of a `for` header makes the body of that `for` statement an empty statement. This is usually a logic error.

# for Statement: Notes and Observations

The initialization, loop-continuation condition and increment expressions of a for statement can contain arithmetic expressions. For example, if `x = 2` and `y = 10`, and `x` and `y` are not modified in the loop body, the for header

```
for ( unsigned int j = x; j <= 4 * x * y; j += y / x )
```

is equivalent to

```
for ( unsigned int j = 2; j <= 80; j += 5 )
```

The "increment" of a for statement can be negative, in which case it's really a decrement and the loop actually counts downward (as shown in Section 5.4).

If the loop-continuation condition is initially false, the body of the for statement is not performed. Instead, execution proceeds with the statement following the for.

Frequently, the control variable is printed or used in calculations in the body of a for statement, but this is not required. It is common to use the control variable for controlling repetition while never mentioning it in the body of the for statement.