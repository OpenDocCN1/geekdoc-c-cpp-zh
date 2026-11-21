```
Case Else
    'code that runs if bad status was set
End Select
End Sub
```

# Looping

There are many times in your code when you need to execute a set of statements more than once. In these cases, you need to create a loop. The most common scenarios are looping through code a set number of times, looping until a condition becomes `true` or `false`, or looping through code once per element in a collection of objects. (See the section “Working with Groups of Items” later in this chapter.)

# For...Next

The `For...Next` construct enables you to execute a block of code statements a set number of times. This is accomplished through a counter that increments a set number of steps each time the loop executes. After the counter has reached a max value, the looping completes.

In C#, you write a `for` statement inside parentheses. The `for` statement has three parts: counter declaration, condition for the counter, and counting step. Each part is separated by a semicolon. The following code shows an example of executing a code block once for each employee’s direct report.

# C#

[Click here to view code image]()

```
for (int i = 0; i < numDirectReports; i++)
{
    //update employee based on num of direct report
}
```

In Visual Basic, your `For` statement is a little more readable. You indicate the counter, the initial value, and the `To` value. Optionally, you can add the `Step` keyword to indicate how many times you want to increment the counter each time through the loop. Here is a code example:

# VB

[Click here to view code image]()

```
For i As Integer = 1 To numDirectReports
    'update employee based on num of direct reports
Next
```