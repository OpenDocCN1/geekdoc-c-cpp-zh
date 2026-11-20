bine these building blocks to utilize proven program-construction and problem-solving techniques. You used the break statement to exit a switch statement and to immediately terminate a loop, and used a continue statement to terminate a loop's current iteration and proceed with the loop's next iteration. This chapter also introduced Java's logical operators, which enable you to use more complex conditional expressions in control statements. In Chapter 6, we examine methods in greater depth.

# Summary

# Section 5.2 Essentials of Counter-Controlled Iteration

+   Counter-controlled iteration (p. 217) requires a control variable, the initial value of the control variable, the increment by which the control variable is modified each time through the loop (also known as each iteration of the loop) and the loop-continuation condition that determines whether looping should continue.

+   You can declare a variable and initialize it in the same statement.

# Section 5.3 For Iteration Statement

+   The while statement can be used to implement any counter-controlled loop.

+   The for statement (p. 218) specifies all the details of counter-controlled iteration in its header.

+   When the for statement begins executing, its control variable is declared and initialized. If the loop-continuation condition is initially true, the body executes. After executing the loop's body, the increment expression executes. Then the loop-continuation test is performed again to determine whether the program should continue with the next iteration of the loop.

+   The general format of the for statement is

```
for (initialization; loopContinuationCondition; increment) {
   statements
}
```

where the initialization expression names the loop's control variable and provides its initial value, loopContinuationCondition determines whether the loop should continue executing and increment modifies the control variable's value, so that the loop-continuation condition eventually becomes false. The two semicolons in the for header are required.

+   Most for statements can be represented with equivalent while statements as follows:

```
initialization;
while ( loopContinuationCondition ) {
   statements
   increment;
}
```

+   Typically, for statements are used for counter-controlled iteration and while statements for sentinel-controlled iteration.

+   If the initialization expression in the for header declares the control variable, the control variable can be used only in that for statement—it will not exist outside the for statement.

+   The expressions in a for header are optional. If the loopContinuationCondition is omitted, Java assumes that it's always true, thus creating an infinite loop. You might omit the initialization expression if the control variable is initialized before the loop. You might omit the increment expression if the increment is calculated with statements in the loop's body or if no increment is needed.