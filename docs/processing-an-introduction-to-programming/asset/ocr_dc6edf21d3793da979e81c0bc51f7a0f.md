```
for (int count = 1; count <= 5; count = count + 1)
{
    println(count);
}
```

When we run this new version of the program, we see the same console output as before:

+   1
+   2
+   3
+   4
+   5

Notice that this for statement does indeed meet all three requirements of a counting loop:

+   1) Declare and initialize a counting variable.
+   2) Define a loop condition that uses the counting variable.
+   3) Inside the loop, change the value of the counting variable in such a way that the loop condition eventually becomes false, ending the loop.

```
for (int count = 1; count <= 5; count = count + 1)
{
    println(count);
}
```

Thus, a for statement can actually be thought of as simply a more compact way of writing the same kind of counting loop that we can construct with a while statement.

Save the ForCount program. We will continue working with it in the next sections.

# Tracing the Action of the for Statement

The action of the for statement that we have written in our ForCount program is the same as that of the counting loop we wrote with a while statement. Let's trace this action so that we can understand it more clearly.

Our for statement starts by declaring the variable count and initializing it to 1.

![](bbox=[0.13, 0.79, 0.85, 0.87])

Next, the loop condition is checked to see if it is true. If it is false, then the body of the for statement will not be performed even once. However, in our current for statement, the loop condition is indeed true.