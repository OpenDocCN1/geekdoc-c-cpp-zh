# Decision Making and Looping

# 6.1 INTRODUCTION

We have seen in the previous chapter that it is possible to execute a segment of a program repeatedly by introducing a counter and later testing it using the if statement. While this method is quite satisfactory for all practical purposes, we need to initialize and increment counter and test its value at appropriate place in the program for the completion of loop. For example, suppose we want to compute the sum of squares of all integers from 1 to 10, we can write a program using the if statement as follows.

```
sum = 0;
n = 1;
loop: sum = sum + n*n;
if (n == 10)
    goto print;
n = n+1;
goto loop;
print: ...
```

+   1. Initializes the variable n.
+   2. Computes the square of n and adds it to sum.
+   3. Tests the value of n to see whether it is equal to 10 or not. If it is equal to 10, then the program prints the results.
+   4. If n is less than 10, then it is incremented by one and the control goes back to compute the sum again.

The program evaluates the statement sum = sum + n*n; 10 times. That is, the loop is executed 10 times. This number can be increased or decreased easily by modifying the relational expression appropriately in the statement if (n == 10). On such occasions where the exact number of repetitions are known, there are more convenient methods of looping in C. These looping capabilities enable us to develop concise programs involving repetitive processes without the use of goto statements.

In looping, a sequence of statements are executed until some conditions for termination of the loop is satisfied. A program loop therefore consists of two segments, one known as the body of the loop and the other known as the control statement. The control statement tests certain conditions and then directs the repeated execution of the statements contained in the body of the loop.

Depending on the position of the control statement in the loop, a control structure may be classified either as the entry-controlled loop or as the exit-controlled loop. The flow charts in Fig. 6.1 illustrate these structures. In the entry-controlled loop, the control conditions are tested before the start of the loop execution. If the conditions are not satisfied, then the body of the loop will not be executed. In the case of an exit-controlled loop, the test is performed at the end of the body of the loop and therefore the body is executed unconditionally for the first time. The entry-controlled and exit-controlled loops are also known as pre-test and post-test loops respectively.

![](bbox=[0.55, 0.46, 0.85, 0.8])

Fig. 6.1 Loop control structures

The test conditions should be carefully stated in order to perform the desired number of loop executions. It is assumed that the test condition will eventually transfer the control out of the loop. In case, due to some reason it does not do so, the control sets up an infinite loop and the body is executed over and over again.