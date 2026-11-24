```
printf("\\nsum of sine series is %f", sum);
}
```

# Self Assessment Questions

+   8.A __________ loop starts out like an if statement .

+   9.while is an entry-controlled loop. (True/False)

# 4.7 The do...while loop

The do...while loop is used in a situation where we need to execute the body of the loop before the test is performed. Therefore, the body of the loop may not be executed at all if the condition is not satisfied at the very first attempt. Where as while loop makes a test of condition before the body of the loop is executed.

For above reasons while loop is called an entry-controlled loop and do..while loop is called an exit-controlled loop. do while loop takes the following form:

```
do
{
Body of the loop
}
while ( expression);
```

On reaching the do statement , the program proceeds to evaluate the body of the loop first. At the end of the loop, the conditional expression in the while statement is evaluated. If the expression is true, the program continues to evaluate the body of the loop once again. This process continues as long as the expression is true. When the expression becomes