Second, you can write next to each other two or more `for` statements that reuse the same variable name because each variable is in a different scope, as shown in the following code:

```
for (int i = 0; i < 10; i++)
{
    ...
}
```

```
for (int i = 0; i < 20; i += 2) // okay
{
    ...
}
```

# Writing do Statements

The `while` and `for` statements both test their Boolean expression at the start of the loop. This means that if the expression evaluates to `false` on the first test, the body of the loop does not run, not even once. The `do` statement is different; its Boolean expression is evaluated after each iteration, so the body always executes at least once.

The syntax of the `do` statement is as follows (don't forget the final semicolon):

```
do
    statement
while (BooleanExpression);
```

You must use a statement block if the body of the loop comprises more than one statement.

Here's a version of the example that writes the values 0 through 9 to the console, this time constructed using a `do` statement:

```
int i = 0;
do
{
    Console.WriteLine(i);
    i++;
}
while (i < 10);
```

# The break and continue Statements

In Chapter 4, you saw the `break` statement being used to jump out of a `switch` statement. You can also use a `break` statement to jump out of the body of an iteration statement. When you break out of a loop, the loop exits immediately and execution continues at the first statement after the loop. Neither the update nor the continuation condition of the loop is rerun.