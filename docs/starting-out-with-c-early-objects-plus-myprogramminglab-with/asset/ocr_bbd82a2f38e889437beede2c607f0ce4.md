# 5.6 The for Loop

**CONCEPT:** The for loop is a pretest loop that combines the initialization, testing, and updating of a loop control variable in a single loop header.

![](bbox=[0.05, 0.21, 0.15, 0.26])

In general, there are two categories of loops: conditional loops and count-controlled loops. A conditional loop executes as long as a particular condition exists. For example, an input validation loop executes as long as the input value is invalid. When you write a conditional loop, you have no way of knowing the number of times it will iterate.

Sometimes you know the exact number of iterations that a loop must perform. A loop that repeats a specific number of times is known as a count-controlled loop. For example, if a loop asks the user to enter the sales amounts for each month in the year, it will iterate twelve times. In essence, the loop counts to twelve and asks the user to enter a sales amount each time it makes a count. A count-controlled loop must possess three elements:

+   1. It must initialize a counter variable to a starting value.
+   2. It must test the counter variable by comparing it to a final value. When the counter variable reaches its final value, the loop terminates.
+   3. It must update the counter variable during each iteration. This is usually done by incrementing the variable.

Count-controlled loops are so common that C++ provides a type of loop specifically for them. It is known as the for loop. The for loop is specifically designed to initialize, test, and update a counter variable. Here is the format of the for loop.

```
for (initialization; test; update)
{
    statement;
    statement;
    // Place as many statements
    // here as necessary.
}
```

As with the other loops you have used, if there is only one statement in the loop body, the braces may be omitted.

The first line of the for loop is the loop header. After the key word for, there are three expressions inside the parentheses, separated by semicolons. (Notice there is no semicolon after the third expression.) The first expression is the initialization expression. It is typically used to initialize a counter to its starting value. This is the first action performed by the loop and it is only done once.

The second expression is the test expression. It tests a condition in the same way the test expression in the while and do-while loop does, and controls the execution of the loop. As long as this condition is true, the body of the for loop will repeat. The for loop is a pretest loop, so it evaluates the test expression before each iteration.

The third expression is the update expression. It executes at the end of each iteration. Typically, this is a statement that increments the loop's counter variable.