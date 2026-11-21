
## Loops that use break and continue statements

In most cases, the statements within the loop are executed in the order that they're coded, and the loop ends when the Boolean expression for the loop evaluates to false. However, for some loops, you may need to use jump statements to control the order in which the statements are executed. Figure 5-8 presents two of those statements. You use the break statement to jump to the end of a loop, and you use the continue statement to jump to the start of a loop.

The first example in this figure shows how the break statement works. Here, a while loop calculates a future value as described in figure 5-6. If the future value becomes greater than 100,000, however, this loop assigns a string literal to the message variable, and it executes a break statement to end the loop.

The second example shows how to use the continue statement to jump to the beginning of a loop. When control is transferred to the beginning of the loop, the expressions that control the loop's operation are executed again. As a result, this will cause the counter variable to be incremented, and it will cause the Boolean expression to be evaluated again.

In addition to the break and continue statements, C# provides other jump statements you can code within loops. You'll learn about most of these statements as you progress through this book. One statement you won't learn about, however, is the goto statement. That's because goto statements often result in code that's difficult to read and maintain. As a result, it's generally considered a good coding practice to avoid using them.

## A loop with a break statement

```
string message = null;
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
    i++;
}
```

## A loop with a continue statement

```
string numbers = null;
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

1
2
3
Big
5
Big

## Description

- You use a break statement to jump out of a loop.
- You use a continue statement to jump to the start of a loop.

## Debugging techniques for programs with loops

When you code programs that use loops, debugging often becomes more difficult because it’s sometimes hard to tell how the loop is operating. As a result, you may want to use the debugging techniques that are summarized in figure 5-9. These techniques let you stop the execution of a program and enter break mode when a loop starts. Then, you can observe the operation of the loop one statement at a time.

To stop the execution of a program and enter break mode, you set a breakpoint. To do that, you can click the margin indicator bar at the left side of the Code Editor window. The breakpoint is then marked by a red dot. Later, when the application is run, execution will stop just prior to the statement at the breakpoint.

Once in break mode, a yellow arrowhead marks the next statement that will be executed, which is called the execution point. At this point, you can use the debugging windows to display the current values of the variables used by the loop and to watch how these variables change each time through the loop. For example, you can use the Locals window to display the current values of the variables within the scope of the current method. If this window isn’t displayed by default, you can display it by selecting the Locals item from the Windows submenu of the Debug menu.

While in break mode, you can also step through the statements in the loop one statement at a time. To do that, you repeatedly press the F11 key or click the Step Into button on the Debug toolbar. This lets you observe exactly how and when the variable values change as the loop executes. Once you understand how the loop works, you can remove the breakpoint and press the F5 key to continue normal execution.

Of course, these techniques are also useful for debugging problems that don’t involve loops. If, for example, you can’t figure out what’s wrong with a complex set of nested if statements, you can set a breakpoint at the start of the statement. Then, when the program enters break mode, you can step through the clauses in the statement to see exactly how the expressions are being evaluated.

## A for loop with a breakpoint and an execution point

![](img/02fb839fef7d0d6dbcc9389ed7c298da_172_0.png)

## How to set and clear breakpoints

- To set a breakpoint, click in the margin indicator bar to the left of a statement. Or, press the F9 key to set a breakpoint at the cursor insertion point. Then, a red dot will mark the breakpoint.
- To remove a breakpoint, use either technique for setting a breakpoint. To remove all breakpoints at once, use the Delete All Breakpoints command in the Debug menu.

## How to work in break mode

- In break mode, a yellow arrowhead marks the current execution point, which points to the next statement that will be executed.
- To step through your code one statement at a time, press the F11 key or click the Step Into button on the Debug toolbar.
- To continue normal processing until the next breakpoint is reached, press the F5 key.

## Description

- When you set a breakpoint at a specific statement, the program stops before executing that statement and enters break mode. Then, you can step through the execution of the program one statement at a time.
- In break mode, the Locals window displays the current values of the variables in the scope of the current method. If this window isn't displayed, you can display it by selecting the Locals item from the Windows submenu of the Debug menu.

## The Future Value application

Now that you've learned the statements for coding loops, I'll present a new application that uses a loop to calculate the future value of a monthly investment.

## The design and property settings for the form

Figure 5-10 presents the design for the Future Value form. To calculate a future value, the user must enter the monthly investment amount, the yearly interest rate, and the number of years the investment will be made into the three text boxes on the form. Then, when the user clicks the Calculate button or presses the Enter key, the application calculates the future value and displays it in the last text box on the form.

To make it easy for you to develop this form, this figure also lists the property settings for the form and its controls. Since these settings are similar to the ones you used for the Invoice Total form, you shouldn't have any trouble understanding how they work.

## The Future Value form

![](img/02fb839fef7d0d6dbcc9389ed7c298da_174_0.png)

## The property settings for the form

| Default name | Property | Setting |
|---|---|---|
| Form1 | Text | Future Value |
| | AcceptButton | btnCalculate |
| | CancelButton | btnExit |

## The property settings for the controls

| Default name | Property | Setting |
|---|---|---|
| label1 | Text | Monthly Investment: |
| label2 | Text | Yearly Interest Rate: |
| label3 | Text | Number of Years: |
| label4 | Text | Future Value: |
| textBox1 | Name | txtMonthlyInvestment |
| textBox2 | Name | txtYearlyInterestRate |
| textBox3 | Name | txtYears |
| textBox4 | Name | txtFutureValue |
| | ReadOnly | True |
| | TabStop | False |
| button1 | Name | btnCalculate |
| | Text | &Calculate |
| button2 | Name | btnExit |
| | Text | E&xit |

## Additional property settings

- The TextAlign property of each of the labels is set to MiddleLeft.
- The TabIndex properties of the controls are set so the focus moves from top to bottom and left to right.

## The code for the form

Figure 5-11 presents the code for the Future Value form. Like the code for the Invoice Total form, this code consists of two event handlers: one for the Click event of the Calculate button and one for the Click event of the Exit button. Here, most of the processing occurs in the event handler for the Click event of the Calculate button.

The first three statements in this event handler declare and initialize the variables that will be used to store the values that the user enters into the three text boxes. Here, the ToDecimal and ToInt32 methods of the Convert class are used to convert the string values that are returned from the Text property of the text boxes to the appropriate numeric data types.

The next two statements perform calculations that convert the yearly values entered by the user to monthly values. That way, all of the variables used in the future value calculation will be in terms of months. The first statement converts the number of years to months by multiplying the years by 12. The second statement divides the yearly interest rate by 12 to get a monthly interest rate, and then divides that result by 100 to convert the number to a percentage.

The next group of statements uses a for loop to calculate a new future value for each month of the investment. Here, the variable that stores the future value is declared before the loop so it can be used after the loop finishes its processing. Then, within the loop, the single assignment statement that calculates the future value is executed once for each month. Since this loop contains a single statement, it doesn't require braces. However, to clearly identify the start and end of the loop, I decided to include these braces anyway.

Within the loop, the arithmetic expression adds the monthly investment amount to the future value, which has an initial value of zero. Then, the expression multiplies that sum by 1 plus the monthly interest rate. If, for example, the monthly investment amount is $100 and the monthly interest rate is 1% (or .01), the future value is $101 after the expression is executed the first time through the loop:

```
(0 + 100) * (1 + .01) = 100 * 1.01 = 101
```

And the future value is $203.01 after the expression is executed the second time:

```
(101 + 100) * (1 + .01) = 201 * 1.01 = 203.01
```

Continue this process for as many months as the user indicates, and the future value will contain the correct result for a series of equal monthly investments.

After the loop ends, the next statement formats the future value and displays it on the form. To do that, the ToString method converts a decimal value to a string that uses the currency format. Then, this string value is assigned to the Text property of the Future Value text box. Finally, the last statement moves the focus to the Monthly Investment text box to prepare for the next calculation.

To keep this program simple, it doesn't validate the data that's entered by the user. As a result, an exception will occur if the user enters nonnumeric data in one of the text boxes. In chapter 7, you'll learn how to add data validation to this program to prevent exceptions like this.
