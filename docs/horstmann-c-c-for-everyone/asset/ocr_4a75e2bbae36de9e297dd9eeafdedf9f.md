When you define a variable *inside* the loop body, the variable is created for each iteration of the loop and removed after the end of each iteration. For example, consider the interest variable in this loop:

```
while (balance < TARGET)
{
    year++;
    double interest = balance * RATE / 100;
    balance = balance + interest;
} // interest no longer defined here
```

In contrast, the balance and years variables were defined *outside* the loop body. That way, the same variable is used for all iterations of the loop.

# Figure 2 Execution of the doubLin Loop

![](bbox=[0.24, 0.28, 0.88, 0.92])