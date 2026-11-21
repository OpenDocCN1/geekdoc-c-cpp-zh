
## How to code for loops

Figure 5-7 shows how to use a for statement to code a for loop. This type of loop is useful when you need to increment or decrement a counter variable that determines how many times the loop is going to be executed.

To code a for loop, you start by coding the for keyword followed by three expressions enclosed in parentheses and separated by semicolons. The first expression is an initialization expression that typically declares a counter variable and assigns a starting value to it. The second expression is a Boolean expression that specifies the condition under which the loop executes. And the third expression is an increment expression that determines how the counter variable is incremented or decremented each time the loop is executed.

The first example in this figure illustrates how to use these expressions. Here, the initialization expression declares a counter variable named i with the int type and assigns an initial value of 0 to it. Next, the Boolean expression specifies that the loop will be repeated as long as the counter is less than 5. Then, the increment expression adds 1 to the counter at the end of each repetition of the loop. When this loop is executed, the numbers 0 through 4 will be stored as a string variable like this:

0 1 2 3 4

This figure shows how to code this loop using a single statement or a block of statements. If you code more than one statement within the loop, you must enclose the statements in braces. But if you code only a single statement, the braces are optional.

The next example calculates the sum of the numbers 8, 6, 4, and 2. In this example, the sum variable is declared before the loop so it will be available outside the block of statements that are executed by the loop. Then, the initialization expression initializes the counter variable to 8, the Boolean expression specifies that the loop will execute as long as the counter is greater than zero, and the increment expression uses an assignment operator to subtract 2 from the counter variable with each repetition of the loop. Within the loop, the value of the counter variable is added to the value that’s already stored in the sum variable. As a result, the final value for the sum variable is 20.

The last example shows how to code a for loop that calculates the future value of a series of monthly payments. Here, the loop executes one time for each month. If you compare this example with the last example in figure 5-6, you can see how a for loop improves upon a while loop when a counter variable is required.

Although it isn’t shown in this figure, it’s possible to declare a counter variable before the for loop. Then, this variable can be accessed outside the loop. However, if you need to access a counter variable outside of a loop, it’s usually easier to use a while or do-while loop as described in figure 5-6.

## The syntax of the for statement

```
for (initializationExpression; booleanExpression; incrementExpression)
{
   statements
}
```

## A for loop that stores the numbers 0 through 4 in a string

### With a single statement

```
String numbers = "";
for (int i = 0; i < 5; i++)
   numbers += i + "";
```

### With a block of statements

```
String numbers = "";
for (int i = 0; i < 5; i++)
{
   numbers += i;
   numbers += "";
}
```

## A for loop that adds the numbers 8, 6, 4, and 2

```
int sum = 0;
for (int j = 8; j > 0; j -= 2)
{
   sum += j;
}
```

## A for loop that calculates a future value

```
for (int i = 1; i <= months; i++)
   futureValue = (futureValue + monthlyPayment) *
                 (1 + monthlyInterestRate);
```

## Description

- The for statement is useful when you need to increment or decrement a counter that determines how many times the for loop is executed.

- Within the parentheses of a for loop, you code an initialization expression that declares a counter variable and assigns a starting value to it, a Boolean expression that specifies the condition under which the loop executes, and an increment expression that indicates how the counter variable should be incremented or decremented each time the loop is executed.

## Loops that use break and continue statements

In most cases, the statements within the loop are executed in the order that they're coded, and the loop ends when the Boolean expression for the loop evaluates to false. However, for some loops, you may need to use jump statements to control the order in which the statements are executed. Figure 5-8 presents two of those statements. You can use the break statement to jump out of a loop, and you can use the continue statement to jump to the start of a loop.

The first example in this figure shows how the break statement works. Here, a while loop calculates a future value as described in figure 5-6. If the future value becomes greater than 100,000, however, this loop assigns a string literal to the message variable, and it executes a break statement to end the loop.

The second example shows how to use the continue statement to jump to the beginning of a loop. When control is transferred to the beginning of the loop, the expressions that control the loop's operation are executed again. As a result, this will cause the counter variable to be incremented, and it will cause the Boolean expression to be evaluated again.

## A loop with a break statement

```
String message = "";
int i = 1;
while (i <= months)
{
    futureValue = (futureValue + monthlyPayment) *
                  (1 + monthlyInterestRate);
    if (futureValue > 100000)
    {
        message = "Future value is too large.";
        break;
    }
}
```

## A loop with a continue statement

```
String numbers = "";
for (int i = 1; i < 6; i++)
{
    numbers += i;
    numbers += "\n";
    if (i < 4)
        continue;
    numbers += "Big\n";
}
```

## The result of the previous loop

- 1
- 2
- 3
- 4
- Big
- 5
- Big

## Description

- You can code a `break` statement to jump out of a loop.
- You can code a `continue` statement to jump to the start of a loop.

## Debugging techniques for programs with loops

When you code programs that use loops, debugging often becomes more difficult because it's sometimes hard to tell how the loop is operating. As a result, you may want to use the debugging techniques that are summarized in figure 5-9. These techniques let you stop the execution of a program and enter break mode when a loop starts. Then, you can observe the operation of the loop one statement at a time.

To stop the execution of a program and enter break mode, you set a breakpoint. To do that, you can click the margin indicator bar at the left-hand side of the Code Editor window. The breakpoint is then marked by a red dot. Later, when the application is run, execution will stop just prior to the statement at the breakpoint.

Once in break mode, a yellow arrowhead marks the next statement that will be executed, which is called the execution point. At this point, you can use the debugging windows to display the current values of the variables used by the loop and to watch how these variables change each time through the loop. For example, you can use the Locals window to display the current values of the variables within the scope of the current method. If this window isn't displayed by default, you can display it by selecting the Locals item from the Windows submenu of the Debug menu.

While in break mode, you can also step through the statements in the loop one statement at a time. To do that, you repeatedly press the F11 key or click the Step Into button on the Debug toolbar. This lets you observe exactly how and when the variable values change as the loop executes. Once you understand how the loop works, you can remove the breakpoint and press the F5 key to continue normal execution.

Of course, these techniques are also useful for debugging problems that don't involve loops. If, for example, you can't figure out what's wrong with a complex set of nested if statements, you can set a breakpoint at the start of the statement. Then, when the program enters break mode, you can step through the clauses in the statement to see exactly how the expressions are being evaluated.
