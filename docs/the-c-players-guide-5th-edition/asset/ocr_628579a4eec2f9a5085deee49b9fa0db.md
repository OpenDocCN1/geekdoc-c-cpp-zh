# # LEVEL 11

# ## LOOPING

# **Speedrun**

+   - Loops repeat code.
+   - **while** loop: `while (condition) { ... }`
+   - **do/while** loop: `do { ... } while (condition);`
+   - **for** loop: `for (initialization; condition; update) { ... }`
+   - **break** exits the loop. **continue** immediately jumps to the next iteration of the loop.

In Level 3, we learned that listing statements one after the next causes them to run in that order. In Levels 9 and 10, we learned that we could use **if** statements and switches to skip over statements and pick which of many instructions to run. In this level, we'll discuss the third and final essential element of procedural programming: the ability to go back and repeat code—a *loop*.

C# has four types of loops. We discuss three of these here and save the fourth for the next level.

# ## **THE WHILE LOOP**

The first loop type is the **while** loop. A **while** loop repeats code over and over for as long as some given condition evaluates to **true**. Its structure closely resembles an **if** statement:

```
```
while ( condition )
{
    // This code is repeated as long as the condition is true.
}
```
```

A **while** loop can be placed around a single statement. The above code just happens to use a block.

The following code illustrates a **while** loop that displays the numbers 1 through 5:

```
```
int x = 1;
while (x <= 5)
{
```
```