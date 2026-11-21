# Using switch statements

Sometimes when you write a cascading if statement, each of the if statements look similar because they all evaluate an identical expression. The only difference is that each if compares the result of the expression with a different value.

For example, consider the following block of code that uses an if statement to examine the value in the day variable and determine which day of the week it is:

```
if (day == 0)
{
    dayName = "Sunday";
}
else if (day == 1)
{
    dayName = "Monday";
}
else if (day == 2)
{
    dayName = "Tuesday";
}
else if (day == 3)
{
    ...
}
else
{
    dayName = "Unknown";
}
```

Often in these situations, you can rewrite the cascading if statement as a switch statement to make your program more efficient and more readable.

# Understanding switch statement syntax

The syntax of a switch statement is as follows (switch, case, and default are keywords):

```
switch ( controllingExpression )
{
    case constantExpression :
        statements
        break;
    case constantExpression :
        statements
        break;
    ...
    default :
        statements
        break;
}
```

The controllingExpression, which must be enclosed in parentheses, is evaluated once. Control then jumps to the block of code identified by the constantExpression, whose value is equal to the result of the controllingExpression. (The constantExpression identifier is also called a case label.)