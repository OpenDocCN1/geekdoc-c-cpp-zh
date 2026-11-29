![](bbox=[0.308, 0.133, 0.775, 0.317])

Figure 12.1: Logic of a while loop

As with everything else we’ve learned so far, syntax is important. The structure is simple enough, as the pseudocode below shows:

```
```
while (BooleanExpression)
{
    statement;
    statement;
    // whatever else needs to be done
}
```
```

The important thing to remember here is to be sure you have some statement to eventually allow the loop to exit. When the Boolean expression is `false`, remember, the loop is finished.

Also, note that, like an `if` statement, the braces are not necessary if there is only one statement following the line with the `while` keyword and Boolean expression. It is recommended to use the braces with only one statement? For your own sanity, and that of others reading your code, yes. Do you have to? No, but some organizations’ coding standards might say otherwise, because it makes the code easier to read and edit. So remember, it’s best to start with good habits early.