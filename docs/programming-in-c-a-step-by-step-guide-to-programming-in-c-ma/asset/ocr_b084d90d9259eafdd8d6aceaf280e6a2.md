Generally, the syntax of a for loop is
for(expr1; expr2; expr3) statement(s)
(Here we see that the **for** loop has three control expressions. As always, the statement can be a brace-enclosed block.)

Many loops are set up to cause some variable to step through a range of values, or, more generally, to set up an initial condition and then modify some value to perform each succeeding loop as long as some condition is true. The three expressions in a **for** loop encapsulate these conditions: expr1 sets up the initial condition, expr2 tests whether another trip through the loop should be taken, and expr3 increments or updates things after each trip through the loop and prior to the next one. Consider the following :

```
for (i = 0; i < 10; i = i + 1)
printf("i is %d\n", i);
```

In the above example, we had i = 0 as expr1, i < 10 as expr2 , i = i + 1 as expr3, and the call to **printf** as statement, the body of the loop. So the loop began by setting i to 0, proceeded as long as i was less than 10, printed out i's value during each trip through the loop, and added 1 to i between each trip through the loop.

When the compiler sees a for loop, first, expr1 is evaluated. Then, expr2 is evaluated, and if it is true, the body of the loop (statement) is executed. Then, expr3 is evaluated to go to the next step, and expr2 is evaluated again, to see if there is a next step. During the execution of a for loop, the sequence is:

+   expr1
+   expr2
+   statement
+   expr3
+   expr2