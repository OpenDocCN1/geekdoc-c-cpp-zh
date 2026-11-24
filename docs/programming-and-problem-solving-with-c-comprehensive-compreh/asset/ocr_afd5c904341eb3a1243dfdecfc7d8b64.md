Here's an example in a program that repeatedly outputs “Hello!” on the screen:

![](bbox=[0.153, 0.136, 0.846, 0.432])

In the Hello program, **loopCount** is the loop control variable. It is set to 1 before loop entry. The While statement tests the expression

**loopCount <= 10**

and executes the loop body as long as the expression is **true**. Inside the loop body, the main action we want to be repeated is the output statement. The last statement in the loop body increments **loopCount** by adding 1 to it.

Notice the form of the statement in which we increment the loop control variable:

**variable = variable + 1;**

This statement adds 1 to the current value of the variable, and the result replaces the old value. Variables that are used this way are called **counters**. In the Hello program, **loopCount** is incremented with each iteration of the loop—we use it to count the iterations. The loop control variable of a count-controlled loop is always a counter.

Of course, we've encountered another way of incrementing a variable in C++. The incrementation operator (++) increments the variable that is its operand. The statement