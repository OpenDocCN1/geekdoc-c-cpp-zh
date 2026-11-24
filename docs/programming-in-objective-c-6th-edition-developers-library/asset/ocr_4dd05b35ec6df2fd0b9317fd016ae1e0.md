which statements are contained within each `for` statement.

# for Loop Variants

Before leaving this discussion of the `for` loop, we should mention some of the syntactic variations that are permitted in forming this loop. When writing a `for` loop, you might discover that you want to initialize more than one variable before the loop begins, or perhaps you want to evaluate more than one expression each time through the loop. You can include multiple expressions in any of the fields of the `for` loop, as long as you separate such expressions by commas. For example, in the `for` statement that begins

![](bbox=[0.0, 0.18, 0.3, 0.2])

```
for ( i = 0, j = 0; i < 10; ++i )
...
```

the value of `i` is set to `0` and the value of `j` is set to `0` before the loop begins. The two expressions `i = 0` and `j = 0` are separated from each other by a comma, and both expressions are considered part of the `init_expression` field of the loop. As another example, the `for` loop that starts

![](bbox=[0.0, 0.35, 0.3, 0.37])

```
for ( i = 0, j = 100; i < 10; ++i, j -= 10 )
...
```

sets up two index variables: `i` and `j`, which are initialized to `0` and `100`, respectively, before the loop begins. Each time after the body of the loop is executed, the value of `i` is incremented by `1` and the value of `j` is decremented by `10`.

Just as you might need to include more than one expression in a particular field of the `for` statement, you also might need to omit one or more fields from the statement. You can do this simply by omitting the desired field and marking its place with a semicolon. The most common application for the omission of a field in the `for` statement occurs when no initial expression needs to be evaluated. You can simply leave the `init_expression` field blank in such a case, as long as you still include the semicolon:

```
for ( ; j != 100; ++j )
...
```

This statement might be used if `j` were already set to some initial value before the loop was entered.

A `for` loop that has its `looping_condition` field omitted effectively sets up an infinite loop—that is, a loop that theoretically will be executed forever. Such a loop can be used as long as some other means is used to exit from the loop (such as executing a `return`, `break`, or `goto` statement, as discussed later in this book).

You can also define variables as part of your initial expression inside a `for` loop. This is done using the typical ways we’ve defined variables in the past. For example, the following can be used to set up a `for` loop with an integer variable counter both defined and initialized to the value `1`, like so:

![](bbox=[0.0, 0.88, 0.3, 0.9])

```
for ( int counter = 1; counter <= 5; ++counter )
```

The variable `counter` is known only throughout the execution of the `for` loop (it’s called a `local` variable) and cannot be accessed outside the loop.