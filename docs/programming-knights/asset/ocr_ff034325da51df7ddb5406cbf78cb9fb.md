# How Assignment Statements Are Evaluated

The order of execution of an assignment statement is as follows:

+   1) The value of the arithmetic expression on the right is determined using the current values of the variables in this expression. Note: There may also be constants in this expression.
+   2) This value is then stored in the variable on the left hand side.

Before the last assignment statement, our picture in memory is as follows:

| dimes | nickels | totalcents |
|---|---|---|
| 8 | 6 | |

Now, at this point in time, we must evaluate the expression on the right-hand side of the assignment statement which is:

```
10*dimes + 5*nickels
```

Since dimes is equal to 8 currently, and nickels is equal to 6, we must evaluate the expression:

```
10*8 + 5*6
```

This expression is equal to 80 + 30, using standard order of operations (which will be covered shortly), which is 110.

Then, we change the value of the variable on the right-hand side, totalcents, to equal this value, 110. Our picture after executing this last assignment statement is:

| dimes | nickels | totalcents |
|---|---|---|
| 8 | 6 | 110 |

# Increment Statement

Now, let's look at one more example that contains an assignment statement:

```
int age;
age = 20;
age = age + 1;
```

Here is the picture of memory after the first statement:

| age |
|---|
| |

The second statement gives age a value:

| age |
|---|
| 20 |