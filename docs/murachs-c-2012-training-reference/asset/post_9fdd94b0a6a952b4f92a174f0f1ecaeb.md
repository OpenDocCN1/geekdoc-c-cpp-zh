
## How to code loops

C# provides three different statements for controlling the execution of loops. These statements provide the C# implementations of the iteration structure.

### How to code while and do-while loops

Figure 5-6 shows how to use the while statement and do-while statement to code while loops and do-while loops. The difference between these two types of loops is that the Boolean expression is evaluated at the beginning of a while loop and at the end of a do-while loop. As a result, the statements in a while loop are executed zero or more times, while the statements in a do-while loop are always executed at least once.

When coding while loops, it’s common to use a counter variable to execute the statements in a loop a certain number of times. This is illustrated in the first example in this figure. Here, the counter variable is an int type named i, and this counter is initialized to 1. Notice that the last statement in the loop increments the counter with each iteration of the loop. As a result, the first statement in this loop will be executed as long as the counter variable is less than 5. Incidentally, it is a common coding practice to name counter variables with single letters like i, j, and k.

Most of the time, you can use either of these two types of loops to accomplish the same task. For instance, the second example in this figure uses a while loop to calculate the future value of a series of monthly payments at a specified interest rate, and the third example uses a do-while loop to perform the same calculation.

When you code loops, it’s important to remember that any variables that you declare within the loop have block scope so they can’t be used outside of the loop. That’s why all of the variables used in the loops shown here have been declared outside of the loops. That way, you can use these variables after the loops have finished executing.

When you code loops, it’s possible to code an infinite loop, which is a loop that never ends. That can happen, for example, if you forget to code a statement that increments the counter variable so the condition in the while or do-while loop never becomes false. Then, you can use the Break All command in the Debug toolbar to enter break mode and debug the program as shown later in this chapter. Or, you can use the Stop Debugging command to end the application.

### The syntax of the while statement

```
while (booleanExpression)
{
   statements
}
```

### A while loop that adds the numbers 1 through 4

```
int i = 1, sum = 0;
while (i <= 5)
{
   sum += i;
   i++;
}
```

### A while loop that calculates a future value

```
int i = 1;
while (i <= months)
{
   futureValue = (futureValue + monthlyPayment) *
      (1 + monthlyInterestRate);
   i++;
}
```

### The syntax of the do-while statement

```
do
{
   statements
}
while (booleanExpression);
```

### A do-while loop that calculates a future value

```
int i = 1;
do
{
   futureValue = (futureValue + monthlyPayment) *
      (1 + monthlyInterestRate);
   i++;
}
while (i <= months);
```

### Description

- When you use a while statement, the condition is tested before the while loop is executed. When you use a do-while statement, the condition is tested after the do-while loop is executed.
- A while or do-while loop executes the block of statements within its braces as long as its Boolean expression is true.
- If a loop requires more than one statement, you must enclose the statements in braces. Then, any variables or constants that are declared in the block have block scope. If a loop requires just one statement, you don’t have to enclose the statement in braces.
- If the conditional expression never becomes false, the loop never ends. Then, the program goes into an infinite loop that you can cancel by using the Break All or Stop Debugging commands from the Debug toolbar.

Figure 5-6 How to code while and do-while loops

### How to code for loops

Figure 5-7 shows how to use a for statement to code a for loop. This type of loop is useful when you need to increment or decrement a counter variable that determines how many times the loop is going to be executed.

To code a for loop, you start by coding the for keyword followed by three expressions enclosed in parentheses and separated by semicolons. The first expression is an initialization expression that typically declares a counter variable and assigns a starting value to it. The second expression is a Boolean expression that specifies the condition under which the loop executes. And the third expression is an increment expression that determines how the counter variable is incremented or decremented each time the loop is executed.

The first example in this figure illustrates how to use these expressions. Here, the initialization expression declares a counter variable named i with the int type and assigns an initial value of 0 to it. Next, the Boolean expression specifies that the loop will be repeated as long as the counter is less than 5. Then, the increment expression adds 1 to the counter at the end of each repetition of the loop. When this loop is executed, the numbers 0 through 4 will be stored as a string variable like this:

```
0 1 2 3 4
```

This figure shows how to code this loop using a single statement or a block of statements. If you code more than one statement within a loop, you must enclose the statements in braces. But if you code only a single statement, the braces are optional.

The next example calculates the sum of the numbers 8, 6, 4, and 2. In this example, the sum variable is declared before the loop so it will be available outside the block of statements that are executed by the loop. Then, the initialization expression initializes the counter variable to 8, the Boolean expression specifies that the loop will execute as long as the counter is greater than zero, and the increment expression uses an assignment operator to subtract 2 from the counter variable with each repetition of the loop. Within the loop, the value of the counter variable is added to the value that's already stored in the sum variable. As a result, the final value for the sum variable is 20.

The last example shows how to code a for loop that calculates the future value of a series of monthly payments. Here, the loop executes one time for each month. If you compare this example with the last example in figure 5-6, you can see how a for loop improves upon a while loop when a counter variable is required.

Although it isn't shown in this figure, it's possible to declare a counter variable before the for loop. Then, this variable can be accessed outside the loop. However, if you need to access a counter variable outside of a loop, it's usually easier to use a while or do-while loop as described in figure 5-6.

You can also declare a counter variable within a for loop without specifying a type. To do that, you code the var keyword in place of the type. Then, the type is inferred from the value that's assigned to the variable. In most cases, though, you'll specify a type instead of using the var keyword.

### The syntax of the for statement

```
for (initializationExpression; booleanExpression; incrementExpression)
{
    statements
}
```

### A for loop that stores the numbers 0 through 4 in a string

### With a single statement

```
string numbers = null;
for (int i = 0; i < 5; i++)
    numbers += i + " ";
```

### With a block of statements

```
string numbers = null;
for (int i = 0; i < 5; i++)
{
    numbers += i;
    numbers += " ";
}
```

### A for loop that adds the numbers 8, 6, 4, and 2

```
int sum = 0;
for (int j = 8; j > 0; j-=2)
{
    sum += j;
}
```

### A for loop that calculates a future value

```
for (int i = 1; i <= months; i++)
{
    futureValue = (futureValue + monthlyPayment) *
        (1 + monthlyInterestRate);
}
```

### Description

- The for statement is useful when you need to increment or decrement a counter that determines how many times the for loop is executed.
- Within the parentheses of a for loop, you code an initialization expression that declares a counter variable and assigns a starting value to it, a Boolean expression that specifies the condition under which the loop executes, and an increment expression that indicates how the counter variable should be incremented or decremented each time the loop is executed.
