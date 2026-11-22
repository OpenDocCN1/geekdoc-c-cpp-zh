The value of an expression using the conditional is the value of either its second or third operand, depending on the value of the first operand. This evaluation could be expressed in pseudocode as

```
if c
    result value is r1
else
    result value is r2
```

The conditional might be used in defining a macro to find the minimum of two values,

```
#define MIN(x,y) (((x) <= (y)) ? (x) : (y))
```

(v) Sequential evaluation The comma operator , evaluates its two operands in sequence, yielding the value of the second operand as the value of the expression. The value of the first operand is discarded. Following are two examples of the comma’s use. In the first example, the value of the comma’s application is actually used: It is assigned to x. In the second example, the comma is merely a device to allow execution of two assignments in a context where only one expression is permitted.

# EXAMPLE C.1

The effect of the assignment statement

```
x = (i += 2, a[i]);
```

is the same as the effect of these two statements:

```
i += 2;
x = a[i];
```

Notice that the parentheses around the comma expression in the first version are essential since the precedence of the assignment operator is higher than the precedence of the comma. Here are “before” and “after” snapshots of memory:

| Before | After |
| :--- | :--- |
| a[0] 4.2 | a[0] 4.2 |
| [1] 12.1 | [1] 12.1 |
| [2] 6.8 | [2] 6.8 |
| [3] 10.5 | [3] 10.5 |
| i 1 | i 3 |
| x ? | x 10.5 |