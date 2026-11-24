# Figure 1 Flowchart of a while Loop

![](bbox=[0.68, 0.1, 0.93, 0.48])

A while loop executes instructions repeatedly while a condition is true.

In Python, the while statement implements such a repetition (see Syntax 4.1). It has the form while condition : statements

As long as the condition remains true, the statements inside the while statement are executed. These statements are called the body of the while statement.

In our case, we want to increment the year counter and add interest while the balance is less than the target balance of $20,000:

```
while balance < TARGET :
    year = year + 1
    interest = balance * RATE / 100
    balance = balance + interest
```

A while statement is an example of a loop. If you draw a flowchart, the flow of execution loops again to the point where the condition is tested (see Figure 1).

# Syntax 4.1 while Statement

### Syntax
`while condition :`
`statements`

This variable is initialized outside the loop and updated in the loop.
`balance = 10000.0`

If the condition never becomes false, an infinite loop occurs. See page 161.

```
balance = 10000.0
.
.
while balance < TARGET :
    interest = balance * RATE / 100
    balance = balance + interest
```

Beware of "off-by-one" errors in the loop condition. See page 161.
Put a colon here! See page 95.
These statements are executed while the condition is true.
Statements in the body of a compound statement must be indented to the same column position. See page 95.