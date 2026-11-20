```
int j;
for (j=0; j < 100; j++)
{
...
if ( doneWithIteration ) continue; // Skip to the next iteration
...
}
```

When the continue statement is executed, control passes to the next iteration of the loop. In a while or do loop, the control expression is evaluated for the next iteration. In a for loop, the iteration (third) expression is evaluated and then the control (second) expression is evaluated. Coding a continue statement that is not enclosed by a loop causes a compiler error.

# Comma Expression

A comma expression consists of two or more expressions separated by commas:

```
expression1, expression2, ..., expressionN
```

The expressions are evaluated in order from left to right and the value of the entire expression is the value of the right-most sub-expression.

The principal use of the comma operator is to initialize and update multiple loop variables in a for statement. As the loop in the following example iterates, j goes from 0 to MAX-1 and k goes from MAX-1 to 0:

```
for ( j=0, k=MAX-1; j < MAX; j++, k--)
```

```
{
// Do something
}
```

When a comma expression is used in a for loop, only the side effects of evaluating the sub-expressions (initializing and incrementing or decrementing j and k in the preceding example) are important. The value of the comma expression is discarded.

# switch

A switch branches to different statements based on the value of an integer expression.

The form of a switch statement is shown here:

```
switch ( integer_expression )
{
case value1:
statement
break;
case value2:
statement
break;
```