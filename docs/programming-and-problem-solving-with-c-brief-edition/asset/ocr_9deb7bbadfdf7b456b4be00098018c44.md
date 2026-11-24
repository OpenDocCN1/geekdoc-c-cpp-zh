Before we look any farther at If statements, take another look at the syntax template for the If-Then-Else. According to the template, there is no semicolon at the end of an If statement. In all of the program fragments we have seen so far—the worker's pay, division-by-zero, and string search examples—there seems to be a semicolon at the end of each If statement. Actually, these semicolons belong to the statements in the else-clauses in those examples; assignment statements end in semicolons, as do output statements. The If statement doesn't have its own semicolon at the end.

# Blocks (Compound Statements)

In our division-by-zero example, suppose that when the divisor is equal to zero we want to do two things: print the error message _and_ set the variable named `result` equal to a special value like 9999. We would need two statements in the same branch, but the syntax template seems to limit us to one.

What we really want to do is turn the else-clause into a _sequence_ of statements. This is easy. Recall from Chapter 2 that the compiler treats the block (compound statement)

```
{
:
}
```

like a single statement. If you put a { } pair around the sequence of statements you want in a branch of the If statement, the sequence of statements becomes a single block. For example:

```
if (divisor != 0)
    result = dividend / divisor;
else
{
    cout << "Division by zero is not allowed." << endl;
    result = 9999;
}
```

If the value of divisor is 0, the computer both prints the error message and sets the value of result to 9999 before continuing with whatever statement follows the If statement.

Blocks can be used in both branches of an If-Then-Else, as shown in the following program.

![](bbox=[0.15, 0.69, 0.95, 0.95])