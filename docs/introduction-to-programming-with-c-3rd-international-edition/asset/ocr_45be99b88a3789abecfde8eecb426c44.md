The for-loop statement starts with the keyword for, followed by a pair of parentheses enclosing initial-action, loop-continuation-condition, and action-after-each-iteration, followed by the loop body enclosed inside braces. initial-action, loop-continuation-condition, and action-after-each-iteration are separated by semicolons.

control variable

A for loop generally uses a variable to control how many times the loop body is executed and when the loop terminates. This is called a control variable. The initial-action often initializes a control variable, the action-after-each-iteration usually increments or decrements the control variable, and the loop-continuation-condition tests whether the control variable has reached a termination value. For example, the following for loop displays Welcome to C++! 100 times:

```
int i;
for (i = 0; i < 100; i++)
{
    cout << "Welcome to C++!\n";
}
```

The flowchart of the statement is shown in Figure 5.3b. The for loop initializes i to 0, then repeatedly executes the output statement and evaluates i++ while i is less than 100.

initial-action

The initial-action, i = 0, initializes the control variable, i. The loop-continuation-condition, i < 100, is a Boolean expression. The expression is evaluated right after the initialization and at the beginning of each iteration. If this condition is true, the loop body is executed. If it is false, the loop terminates and the program control turns to the line following the loop.

action-after-each-iteration

The action-after-each-iteration, i++, is a statement that adjusts the control variable. This statement is executed after each iteration. It increments the control variable. Eventually, the value of the control variable should force the loop-continuation-condition to become false. Otherwise, the loop is infinite.

The loop control variable can be declared and initialized in the for loop. Here is an example:

```
for (int i = 0; i < 100; i++)
{
    cout << "Welcome to C++!\n";
}
```

omitting braces

If there is only one statement in the loop body, as in this example, the braces can be omitted as shown below:

```
for (int i = 0; i < 100; i++)
    cout << "Welcome to C++!\n";
```

declare control variable

> **Tip**
> 
> The control variable must be declared inside the control structure of the loop or before the loop. If the loop control variable is used only in the loop, and not elsewhere, it is good programming practice to declare it in the initial-action of the for loop. If the variable is declared inside the loop control structure, it cannot be referenced outside the loop. In the preceding code, for example, you cannot reference i outside the for loop, because it is declared inside the for loop.

for loop variations

> **Note**
> 
> The initial-action in a for loop can be a list of zero or more comma-separated variable declaration statements or assignment expressions. For example: