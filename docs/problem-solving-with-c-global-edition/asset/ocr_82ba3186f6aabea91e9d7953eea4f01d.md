want the computer to perform the following statement ten times, with the value of n equal to 1 the first time and with n increased by 1 each subsequent time.

```
sum = sum + n;
```

The following is one way to accomplish this with a while statement:

```
sum = 0;
n = 1;
while (n <= 10)
{
    sum = sum + n;
    n++;
}
```

Although a while loop will do here, this sort of situation is just what the **for** statement (also called the **for** loop) was designed for. The following **for** statement will neatly accomplish the same task:

```
sum = 0;
for (n = 1; n <= 10; n++)
    sum = sum + n;
```

Let's look at this for statement piece by piece.

First, notice that the while loop version and the for loop version are made by putting together the same pieces. They both start with an assignment statement that sets the variable sum equal to 0. In both cases, this assignment statement for sum is placed before the loop statement itself begins. The loop statements themselves are both made from the pieces.

```
n = 1; n <= 10; n++ and sum = sum + n;
```

These pieces serve the same function in the for statement as they do in the while statement. The for statement is simply a more compact way of saying the same thing. Although other things are possible, we will only use for statements to perform loops controlled by one variable. In our example, that would be the variable n. With the equivalence of the previous two loops to guide us, let's go over the rules for writing a for statement.

A for statement begins with the keyword for followed by three things in parentheses that tell the computer what to do with the controlling variable. The beginning of a for statement looks like the following:

```
for (Initialization_Action; Boolean_Expression; Update_Action)
```

The first expression tells how the variable is initialized, the second gives a Boolean expression that is used to check for when the loop should end, and the last expression tells how the loop control variable is updated after each iteration of the loop body. For example, the above for loop begins

```
for (n = 1; n <= 10; n++)
```